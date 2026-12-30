# Delivery Plan

Status: Completed

## Work by repository

- **protos** commit `482cde7`, tag `v0.16.0`: additive
  `runtime.v1.CreateSessionRequest.title_llm` (`LlmConfig`, field 7).
  `buf lint`, `buf generate`, and `go test ./...` passed.
- **managed-agents-backend** commit `8d2c39a`: `llm_providers.purpose`
  migration, provider slice, admin-only `/api/admin/llm-providers/title`
  routes, write-only API key handling, and `title_llm` injection for new and
  resumed sessions. The title row is saved with `is_default=false` and is
  selected by purpose, so neither the purpose-filtered chat lookup nor an
  older `is_default`-only query can pick it as the chat default. The
  provider-fetch failure path logs and leaves the session on its existing
  title model.
- **agent-runtime** commit `bd598c1`: uses a complete `CreateSession.title_llm`
  only for the detached title request; chat, frozen configuration, and
  transcript remain on the session LLM, and a partial `title_llm` falls back
  to the session model.
- **managed-agents-frontend** commit `2957769`: Admin → LLM Access title
  provider form (Base URL, model, write-only API key) with update and
  confirmed removal; local preview mocks included.
- **managed-agents-docs** commit `557954d`: service, architecture, deployment,
  and changelog documentation.
- **managed-agents-design**: this requirement and its delivery record.

## Pull requests and versions

No pull requests were opened. The commits were pushed on the existing
feature branches. The title provider is optional and currently **not
configured** in local staging; admins must add Base URL, model, and API key
from Admin → LLM Access.

## Verification

- Backend: `go vet ./...`, `go test ./...`.
- Runtime: `npm test` (101 tests).
- Frontend: `npx tsc -b`, 39 Node tests, `npm run build`.
- Documentation: `npm run docs:build`.
- Cross-service deployment check: `polyagent-deploy/make verify`.
- Migration: `20261230051500_llm_provider_purpose.sql` applied to
  `polyagent-staging` and recorded in
  `supabase_migrations.schema_migrations` (`20261230051500`,
  `llm_provider_purpose`). The existing provider row remained
  `purpose='chat'`; a temporary title row had `purpose='title'` and
  `is_default=false`.
- Live admin API: unconfigured GET, create PUT, configured GET, update PUT
  with an empty key (stored key preserved), and DELETE all returned the
  expected statuses/shapes; no API key was returned to the browser.
- Browser (1440 px and 390 px): the Admin → LLM Access card showed
  Not configured / Configured states, saved and updated the provider, kept
  the key field blank while retaining the stored key, removed the provider
  through the confirmation dialog, and had no horizontal overflow or console
  errors.
- End-to-end: with a temporary title provider pointing at the platform
  endpoint under a deliberately invalid model name, a temporary chat turn
  completed and the session title stayed empty. This proved the title request
  used the platform provider rather than falling back to the session model.
  The temporary session was purged and the temporary provider removed; no
  test data remains.

## Migration, rollout, and rollback

Apply `20261230051500_llm_provider_purpose.sql` before deploying the backend.
Existing rows become `purpose='chat'`. The title-provider endpoints and the
runtime `title_llm` field are additive; a backend that predates them ignores
the purpose column and receives no `title_llm`, so chat behavior is unchanged.
The title provider row is never `is_default`, so rolling back to the older
chat-default query cannot select it. Admins can remove the title provider
before a rollback if they want to drop the auxiliary configuration.

## Outcome and deviations

Delivered the admin-configurable, purpose-scoped title provider and its
end-to-end use for automatic titles with session-model fallback. Not included
from the broader title-system discussion: deterministic fallback, user-rename
pinning, automatic retitling/refresh, project naming, and a general UI for
the platform chat provider. The title provider is currently applied to all
automatic titles when configured; restricting it to platform-LLM members
remains a product decision.
