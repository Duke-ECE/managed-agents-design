# Technical Design

Status: Completed

## Problem and goals

Automatic chat titles currently use the session's own LLM configuration. That
can be the platform default model, a user's custom-key agent model, or a
provider-specific endpoint, so title quality, cost, and availability are tied
to the chat model. Administrators have no way to select a smaller or
differently provisioned model for titles.

The goal is an optional platform title provider, managed from Admin → LLM
Access, that is used only for automatic chat titles. Chat replies, frozen
session configuration, transcript records, and title fallback behavior for
unconfigured sessions must remain unchanged.

## Decisions and alternatives

- Extend `public.llm_providers` with `purpose` instead of adding a new table.
  Existing rows become `'chat'`; the title provider is a separate `'title'`
  row written with `is_default=false`. The chat default query explicitly
  selects `purpose='chat'` and `is_default=true`; because the title row is not
  active, even older backend queries cannot mistake it for the chat default.
  The migration adds a unique partial index on active rows per purpose; the
  title row is never active.
- Carry the title model as a separate `CreateSession.title_llm` field rather
  than merging it into the chat `llm` field. The runtime can then prove that
  chat replies and the frozen session configuration never switch providers.
- Manage the provider through admin-only `/api/admin/llm-providers/title`
  routes. Reads expose `configured`, `base_url`, `model`, and `has_api_key`;
  the API key is write-only. A blank key on update preserves the stored key,
  and `DELETE` removes the provider.
- Do not copy the existing chat provider's key into the title row. An
  administrator explicitly adds the provider after choosing its model.

## Data model and contracts

Migration `20261230051500_llm_provider_purpose.sql` adds
`llm_providers.purpose` (`'chat'` or `'title'`, default `'chat'`), a check
constraint, and the unique active-per-purpose index. Existing chat rows are
preserved and the table remains RLS-locked to the service role. The title
provider is stored with `is_default=false`; its selection is by purpose, not
by the chat-default flag.

The admin surface is:

- `GET /api/admin/llm-providers/title` — current configured state and
  metadata, never the key.
- `PUT /api/admin/llm-providers/title` — `{base_url, model, api_key}`; URL and
  model are required, and a new provider requires a key.
- `DELETE /api/admin/llm-providers/title` — removes the row and restores the
  session-model title fallback.

The backend resolves this provider during session creation and resume and
sends it separately as `title_llm`. Protos `v0.16.0` adds
`LlmConfig title_llm = 7` to `runtime.v1.CreateSessionRequest`. The runtime
uses that config for the detached title request only when the complete triple
is present; otherwise it keeps the session's own model. The platform title
request receives the user message used for the title, not the rest of the
conversation.

## Execution and recovery

The backend reads the title row on each new or resumed session; a
missing, incomplete, or failed fetch is logged and leaves `title_llm` unset,
so the session still starts with the existing title behavior. Admin saves are
validated and immediately visible to the backend's direct provider read. The
title request stays fire-and-log and incomplete title results never affect
the chat stream. The runtime's existing title failure handling and delayed
retry are unchanged.

## Verification

Acceptance covers: protos lint/generate/Go tests; backend provider validation,
PostgREST query/write behavior, admin authorization, and `CreateSession`
injection; runtime tests proving the title model serves only titles and a
partial `title_llm` falls back to the session model; frontend typecheck, Node
tests, build, and desktop/mobile browser checks of the admin form; a live
staging migration; and a bounded end-to-end check where a deliberately invalid
title model leaves the title unset while the chat turn completes, proving the
title request did not silently use the session model.

## Open questions

- Deterministic fallback and user-rename pinning remain potential improvements.
  The explicit title refresh is covered below.
- The current implementation uses a configured title provider for all
  automatic titles, including chats that use a custom model. Product may
  later decide to limit it to users with platform LLM access.
- Project names have no provider or automatic generation yet.

## Explicit regeneration

Owners can regenerate an existing chat title from the chat row action menu or
with `polyagent sessions regenerate-title <id>`. Both call
`POST /api/sessions/:id/title/regenerate`. The gateway uses the configured
title provider and sends up to three recent user messages, each capped at 600
characters. Ended chats are supported. On provider or transcript errors, the
stored title stays as it was. The operation updates session metadata through
the existing owner-scoped session-manager interface. It requires neither a
live chat Runtime nor a new protocol or database migration.

### Implementation handoff

Keep the existing owner-scoped HTTP contract. A successful regeneration
returns `200 {"title":"…"}`. Use the current configured title provider and
the existing owner-scoped transcript and title methods. Confirm that missing
identity, another owner's session, empty user history, an unset provider,
and upstream failure make no title write. A successful write affects only
that chat's display title. Ended chats remain eligible.

The execution agent owns implementation and automated regression coverage.
Work in one repository at a time and carry forward the existing local
changes. Return a reviewable diff, commands and results, and any remaining
limitations. The coordinator owns contract decisions, independent review,
real-account acceptance, and any authorized changes to staging records.
Run tests with fixtures and temporary local servers.

#### CLI inventory and bounded regeneration

1. Keep `polyagent sessions regenerate-title <id>` for a user-selected chat.
   Verify its successful response and readable errors for no user history and
   unavailable title generation.
2. Add `polyagent sessions regenerate-titles [--limit N] [--apply]` for
   explicitly scoped maintenance. Default to a dry run and one candidate.
   Accept limits from 1 to 10. Use the signed-in owner's existing session
   list endpoint with `limit` and `offset`. Its response is
   `{"sessions":[{"id":"…","title":"…"}],"has_more":true}`.
   Advance the offset by the number of returned rows and stop on an empty
   page, a missing or false `has_more`, or the candidate limit. Check both
   active and ended rows. Treat a missing or blank title, `New chat`, `Untitled`, and
   `未命名` as eligible after trimming whitespace and folding case.
   Keep other named chats out of the candidate list.
3. In dry run, print IDs, current titles, and the candidate count. Make no
   model request. With `--apply`, re-read each selected session with the
   existing detail endpoint and recheck eligibility before sending the
   existing regeneration request. Process requests sequentially, stop on
   the first error, and report successful updates, skips, and that error.
   Each successful update is durable. Rechecking eligibility narrows the
   race with a manual rename, but the existing title write has no atomic
   expected-title precondition. Run maintenance with that account idle.
4. Cover pagination, limits, stable ID deduplication, the dry-run request
   count, ended chats, named chats, a rename between selection and apply,
   and stopping after an upstream failure. Use fixture tokens and transcripts.
   Run the owning CLI repository's build, vet, and tests.

#### Web and gateway acceptance

- Use the existing chat row action menu. Keep Rename and Regenerate title
  together. During a request show progress and disable another regeneration;
  on failure surface the error and retain the visible title. On success show
  the updated title and confirm it after reload. Exercise an ended chat at
  desktop and narrow widths.
- Verify the gateway uses only recent user excerpts, never assistant output,
  runtime configuration, or tool results. Mock the provider and session
  store for authenticated route tests. Keep project names and transcripts
  untouched.
- Verify one existing chat through the local stack with its staging owner
  account. Preview that account's candidates. Apply to one eligible chat and
  confirm the title in the CLI and browser before approving further batches.
  Keep production deployment paused.
