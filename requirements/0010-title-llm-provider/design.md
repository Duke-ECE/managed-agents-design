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

- Deterministic fallback, user-rename pinning, retitling, and explicit title
  refresh remain a follow-up title-system improvement.
- The current implementation uses a configured title provider for all
  automatic titles, including chats that use a custom model. Product may
  later decide to limit it to users with platform LLM access.
- Project names have no provider or automatic generation yet.
