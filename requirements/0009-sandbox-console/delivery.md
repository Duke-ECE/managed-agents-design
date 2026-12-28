# Delivery Plan

Status: Not started

## Work by repository

- [ ] P0: Inventory current lifecycle/status contracts and agree tab placement and release semantics (design, backend, sandbox-manager).
- [ ] P0: Define owner-scoped status/release API; release additive proto changes first if needed (protos, backend, sandbox-manager).
- [ ] P0: Implement Sandbox tab with status, TTL countdown, limits, loading/empty/error states, and manual refresh (frontend).
- [ ] P0: Add confirmed release control, duplicate-action protection, cleanup-failure visibility, and chat/tool-state coordination (frontend, backend, runtime).
- [ ] P1: Show command output and tool failures; distinguish actual tool execution from model text (frontend).
- [ ] P1: Test unauthorized access, active-command races, expiry, release retry, and desktop/mobile layouts (owning repositories).
- [ ] P1: Document local opt-in, cost limits, rollback, and a single bounded end-to-end smoke test (docs, deploy).
- [ ] P2: Evaluate read-only workspace browsing and explicit recreation separately; no implicit pause/resume or renewal.

## Pull requests and versions

Planning only. No implementation PRs or releases yet.

## Verification

Acceptance criteria are proposed in [design.md](design.md); no sandbox-tab implementation tests have run.

## Migration, rollout, and rollback

Preserve the existing local pilot. Release contracts before consumer updates where required. Ship the tab behind an explicit feature flag initially; disable that flag to roll back presentation without deleting sessions. Production rollout requires separate approval and green CI.

## Outcome and deviations

Backlog recorded on 2026-12-28. Implementation intentionally deferred to the next development session.
