# Decision Log

## D001: Separate provider by purpose

Status: Accepted

Date: 2026-12-30

### Context

The platform already stores chat providers in `llm_providers`, where the
active default is selected by `is_default`. A title model must be
independently configurable and must not be able to become the chat default.

### Decision

Add `purpose` (`chat` or `title`) to `llm_providers`; existing rows remain
chat. The chat default lookup filters `purpose=chat` and `is_default=true`.
The title provider is the `purpose=title` row and is stored with
`is_default=false`, so it is never selected by the chat default query or by an
older backend that reads only `is_default`.

### Consequences

The providers share one RLS-locked table and admin surface. The migration must
be applied before backend code with the purpose-filtered lookup deploys.
Future auxiliary providers can add a purpose without another table; their
rows must stay inactive so they never join the chat default selection.

### Related work

- [Design](design.md)

## D002: Separate title model from the chat model

Status: Superseded by [D004](#d004-resolve-title-credentials-at-request-time)

Date: 2026-12-30

### Context

The runtime already streams chat requests with a frozen per-session LLM
record. Folding a platform title model into that config would make chat and
title providers indistinguishable.

### Decision

Send the resolved title provider as `CreateSession.title_llm` and use it only
in the detached title request. Keep the chat model, frozen config, and
transcript on `CreateSession.llm`. If `title_llm` is absent or incomplete, use
the session model for titles.

### Consequences

The title model can change without affecting chat behavior. The proto contract
is additive and optional, so existing clients remain compatible. Title
generation failure with a configured provider does not fall back to the
session model at request time; the existing title failure/retry path applies.

### Related work

- [Design](design.md)

## D003: Write-only admin key, explicit removal, no seed copy

Status: Superseded by [D004](#d004-resolve-title-credentials-at-request-time)

Date: 2026-12-30

### Context

Provider API keys must not reach the browser. Operators also need to remove a
misconfigured title provider without editing SQL.

### Decision

Expose the title provider through admin-only GET/PUT/DELETE routes. Reads
return only whether a key is stored. A blank key on update keeps the stored
key. Removal deletes the title row and restores session-model fallback. The
migration does not copy the chat provider's key; an admin explicitly adds the
title provider.

### Consequences

An admin must have credentials ready before titles use the platform provider.
The key remains in the same RLS-locked table and is only sent from the backend
to the runtime. A copied key would have made activation implicit, so this
choice favors explicit configuration.

### Related work

- [Design](design.md)

## D004: Resolve title credentials at request time

Status: Accepted

A live session takes no snapshot of the title provider. Before every title
attempt, the runtime reads the current provider from a private gateway endpoint
using a dedicated service token. An absent or unavailable provider falls back
to the session model. The legacy proto field stays wire compatible and is
ignored by the runtime. A request already in flight can complete.

The admin endpoints keep the credential write-only. A changed HTTPS Base URL
requires an explicit key. A model-only update keeps the current key with a
conditional database write and reports a conflict if the target changed.
Local previews store only credential presence, including when upgrading
browser data from an earlier preview.
