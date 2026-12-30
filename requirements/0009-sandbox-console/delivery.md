# Delivery Plan

Status: Core lifecycle, shared workspaces, and the user-scoped Sandbox usage/policy direction are in local staging. D004 removes the administrator-only Sandbox screen; D007/D008/D009 record the chat workspace/project-display-name, execution-context, timing/trajectory, and recorded-context UI delivered on feature branches; the wider policy catalog and recovery backlog remain open.

## Work by repository

- [x] Record accepted deep-sleep/delayed-OSS lifecycle and initial policy direction; add PRD and lifecycle diagram (design).
- [x] Implement timing-policy validation and deterministic lifecycle decisions in the existing sandbox-manager session slice; verify idle/task/expiry/archive failure boundaries without cloud calls.
- [x] Verify explicit provider pause, read-only paused status, same-instance file recovery and bounded timeout renewal in a paid single-instance probe.
- [x] Implement a bounded regular-file archive codec and verify a tiny OSS upload/destroy/recreate/download/restore path in a separately gated paid probe.
- [x] Implement revisioned workspace/last-archive metadata port, memory and PostgREST adapters, atomic archive-manifest commit, guarded RLS migration and read-only binary preflight; validate SQL in disposable PostgreSQL 17.
- [ ] P0: Verify Go SDK/provider pause/resume/renew, retention bounds and read-only status semantics (sandbox-manager).
- [ ] P0: Define task heartbeats, revisioned policy and lifecycle contracts; release missing proto changes before consumers (protos, runtime, backend, sandbox-manager).
- [ ] P0: Implement durable metadata, operations, quotas and audited policy revisions with PostgREST/memory adapters and timestamped RLS migrations (sandbox-manager).
- [ ] P0: Implement idle deep sleep, rolling leases, same-instance resume, archive-wake scheduling and restart reconciliation (sandbox-manager, runtime).
- [ ] P0: Implement bounded local workspace archive/restore through OSS, commit-before-destroy, manual save and failure recovery (sandbox-manager).
- [x] P0: Implement per-owner policy storage seeded from deployment defaults, with owner policy applied when a workspace allocates compute (sandbox-manager).
- [x] P0: Implement owner-scoped policy get/update with validation, stale-edit conflicts and locked deployment fields; expose it to signed-in users (backend, sandbox-manager).
- [x] P0: Remove administrator-only sandbox inventory/global-policy browser routes and the Sandbox administrator screen; keep the administrator role limited to accounts/platform LLM access and platform LLM provider management (backend, frontend).
- [x] P0: Build the owner-scoped Sandbox page for every signed-in user: usage summary, current sandboxes, project/chat links and user policy editor (frontend).
- [x] P0: Keep Projects as the only project directory; Sandbox project links navigate to Projects/Chat instead of repeating an all-workspaces list (frontend).
- [x] P0: Update the CLI to owner-scoped sandbox listing and policy commands; remove deployment-wide inventory/policy commands (managed-agents-cli).
- [x] P0: Reuse the existing owner-scoped session/workspace status and action APIs for per-session controls; D005 adds the separate owner usage contract (backend, frontend).
- [x] P1: Add an owner-scoped usage/inventory API so Sandbox totals and current-sandbox rows are not limited to paginated chat/workspace reads (protos, backend, sandbox-manager, frontend).
- [x] P1: Publish proto wording for actor-scoped policy RPC use and the owner usage contract (`v0.14.0`) (protos).
- [ ] P1: Move deployment-wide policy defaults/bounds from the legacy manager policy row into explicit deployment configuration (sandbox-manager, polyagent-deploy).
- [x] P1: Verify the Sandbox page with a real non-administrator account (frontend).
- [ ] P0: Implement Sandbox tab with status, TTL countdown, limits, loading/empty/error states, and manual refresh (frontend).
- [ ] P0: Add confirmed release control, duplicate-action protection, cleanup-failure visibility, and chat/tool-state coordination (frontend, backend, runtime).
- [x] P1: Show command output and tool failures; distinguish actual tool execution from model text (frontend).
- [x] P1: Group project-bound chats under collapsed Projects (keeping single-chat projects), add search auto-expand, a persisted resizable chat list, independent project/chat display names, the owner-scoped project-title API/migration, and concurrent owner inventory state loads (frontend, backend, sandbox-manager).
- [x] P1: Fold consecutive tool calls into execution steps, add the read-only session Context dialog, and consolidate turn status and token usage into a composer-adjacent strip (frontend).
- [x] P2: Persist reliable per-turn/tool timing so the chat trace can show a "Completed in …" duration; add the read-only Trajectory view as Chat/Trajectory session-header tabs and dynamic tool-category summaries (agent-runtime, session-manager, frontend).
- [x] P2: Show the system prompt, model configuration, and other context actually recorded in the session transcript from the Context dialog, with the template prompt clearly marked as a fallback (frontend).
- [x] P2: Inject workspace instruction files (for example AGENTS.md) into the runtime from the sandbox workspace, re-probe them per turn within the turn lease, and record them as inspectable session context (agent-runtime, frontend, sandbox-manager).
- [x] P2: Show per-turn injected context in the Chat turn process and Trajectory, and remove the standalone Session context dialog (frontend).
- [x] P2: Show the model's actual tool definitions (names, descriptions, parameter schemas) in the Context view instead of only the agent template's whitelist (agent-runtime, frontend).
- [ ] P1: Test unauthorized access, active-command races, expiry, release retry, and desktop/mobile layouts (owning repositories).
- [ ] P1: Document local opt-in, cost limits, rollback, and a single bounded end-to-end smoke test (docs, deploy).
- [ ] P1: Cover policy conflicts, task/pause races, archival failure, quota pressure, expiry/restart, and end-session cleanup with fake clocks and integration seams.
- [ ] P2: Evaluate read-only workspace browsing; independent provider snapshots remain out of scope.

## Pull requests and versions

The lifecycle contracts are released as `v0.10.0` through `v0.12.0`.
The application changes target opt-in local Compose. Acceptance details and
remaining limits are recorded below.

| Repository | Review | Scope |
| --- | --- | --- |
| sandbox-manager | [PR 7](https://github.com/Duke-ECE/sandbox-manager/pull/7) | Durable lifecycle, OSS archive, workspace bindings and migrations |
| agent-runtime | [PR 8](https://github.com/Duke-ECE/agent-runtime/pull/8) | Whole-turn task leases and sandbox tools |
| managed-agents-backend | [PR 8](https://github.com/Duke-ECE/managed-agents-backend/pull/8) | Authenticated workspace and administrator APIs |
| managed-agents-frontend | [PR 25](https://github.com/Duke-ECE/managed-agents-frontend/pull/25) | Workspace picker and Sandbox console |
| managed-agents-cli | [PR 3](https://github.com/Duke-ECE/managed-agents-cli/pull/3) | Workspace and sandbox commands for local integration |
| managed-agents-docs | [PR 13](https://github.com/Duke-ECE/managed-agents-docs/pull/13) | Local administrator workflow |

Additional dependency: official `github.com/aliyun/alibabacloud-oss-go-sdk-v2 v1.6.2` for signed OSS operations in the opt-in archive test, avoiding custom authentication code. Go remains 1.25.5; existing Kubernetes dependencies remain pinned.

## Verification

Acceptance criteria are in [design.md](design.md) and [prd.md](prd.md).

2026-12-28, initial implementation verification:

- TDD: observed failing timing-validation and lifecycle-decision assertions before implementation, then green tests.
- `go test ./...` passed with `POLYAGENT_ALI_LIVE_TEST=0`; external boundaries are simulated.
- `go test -race ./internal/sessioncube`, `go vet ./...`, `go build -buildvcs=false ./...`, `./scripts/check.sh`, and whitespace checks passed.
- Full test/vet runs initially hit restricted Go-cache filesystem permissions; reran with local execution permission. No paid tests enabled.
- Covered idle pause without archival, active model/task/transfer exclusions, same-instance resume decisions, due archival priority, original recovery deadline, bounded retries/run time, and committed-generation checks before destroy decisions.
- This is a pure planner, not an executor or scheduler. It assumes an externally loaded pinned policy revision. Durable fencing, quotas, cloud adapters, archive verification, API authorization and UI are not verified or implemented by these tests.

No live cloud resource or running Compose service was changed during this implementation step. The timing schema covers only the timing subset of the PRD; the rest of the editable policy catalog remains pending.

### Subsequently authorized paid capability probes (2026-12-28)

The user explicitly authorized autonomous paid sandbox integration testing. Two
bounded probes ran in Hangzhou against the `base` template:

| Probe | Result | Observed duration | Resources |
| --- | --- | --- | --- |
| `TestAlibabaLivePauseResume` | Passed: deep pause observed by GET, same ID resumed, marker preserved, renewed deadline checked | 13.70 seconds | One instance; no independent Snapshot |
| `TestAlibabaLiveArchiveRestore` | Passed: OSS archive digest/readback, source deletion confirmed before replacement, restored text and binary files | 11.53 seconds | Two serial instances; one 273-byte OSS ZIP |

All three test instances were deleted; post-cleanup queries found no running or
paused probe instances. The exact OSS test object was deleted and absence was
verified. No concurrent instances were used by the probes. Wall-clock durations
are not exact metered usage or a billing claim. Compose was not rebuilt/restarted.

The archive codec was developed with failing-first tests for roundtrip, unsafe
paths, duplicate/file-directory collisions, invalid types/modes, digest mismatch,
and byte/file-count bounds. Full `go test ./...`, local race tests for the session
slice and Alibaba adapter, `go vet ./...`, local build and `scripts/check.sh`
passed with all three paid gates explicitly disabled during regression.

These are capability probes, not full application acceptance. Provider retention
maxima, timeout-triggered pause, memory/process recovery, recursive export,
quiescence, durable archive pointer commits, restart recovery, task heartbeat
coordination, scheduler quotas and browser controls remain unverified/pending.
The probe's manifest/digest is held in memory, not committed to the database.
No permanent archive or resource was left behind for a user session.

## Migration, rollout, and rollback

### Workspace metadata milestone (2026-12-28)

Implemented in sandbox-manager only:

- `internal/sessioncube/workspace_store.go`: service-owned deployment/session/owner
  keys, monotonic revision, lifecycle/policy snapshot, provider binding and latest
  archive manifest; commit rejects active/uncertain writers and wrong generation.
- `internal/infrastructure/memory/workspace.go`: reference atomic CAS store,
  detached copies and deployment-scoped keyset listing.
- `internal/infrastructure/postgrest/workspace.go`: insert-only/conditional PATCH,
  owner filters, bounded responses/timeouts, no redirects, sanitized errors.
- `supabase/migrations/20261228180000_sandbox_workspace_states.sql`: RLS with no
  browser policies, service-role access and immutable identity/revision trigger.
- `cmd/server` command `check-workspace-state`: read-only metadata preflight,
  explicitly assembled memory/PostgREST adapters; no cloud actions or scheduler.

Verification: full Go suite, vet, race tests for the session slice, both new
adapters and assembly, whitespace/engineering checks, and the actual memory
preflight binary invocation passed. Concurrent CAS had one winner among twenty
writers. Failed archive metadata writes left the last committed state unchanged.
HTTP adapter tests used loopback external-boundary fixtures, not live Supabase.

The migration and `test/workspace_metadata.sql` executed successfully in a cached
PostgreSQL 17 image with no network, published ports or host mounts. Checks covered
stale CAS, immutable ownership, sequential revision enforcement and denied
anon/authenticated access. The test transaction rolled back, and the disposable
container was stopped/auto-removed; absence was confirmed. No paid cloud resources
were allocated in this milestone, and no remote database migration was applied.

Still pending: applying to the confirmed staging project, runtime write/recovery
wiring, durable operation/task leases, quota transactions, policy audit history,
cloud action fencing/reconciliation and the browser/API work. Metadata CAS alone
does not stop an already-running provider action. The old chat pilot is unchanged;
the read-only preflight is not activation of the new lifecycle.

Preserve the existing pilot until contracts, migrations, storage access and lifecycle tests pass. Release contracts before consumers, seed conservative policy, and explicitly opt into the new lifecycle. For rollback, stop new allocations, archive/drain instances and retain compatible cleanup workers until resources are accounted for; do not deploy the old no-recovery pilot over sleeping instances. Hiding the UI does not stop billing. Production rollout requires separate approval and green CI; paid acceptance also needs a bounded approved test and cleanup verification.

## Outcome and deviations

### Local integration continuation

- User authorized protocol PR merge/version publication after green CI, with no
  production-service deployment. [protos PR 9](https://github.com/Duke-ECE/protos/pull/9)
  passed CI, merged, and was tagged `v0.10.0`. The separate opt-in lifecycle
  service adds task leases, owner-scoped operations and all 27 policy fields;
  it does not activate these capabilities in existing services. Sandbox-manager
  now pins this published version, without local dependency replacements.
- Confirmed local Compose targets the staging Supabase project. Applied
  migration `20261228180000`, ran the
  transactional CAS/RLS test successfully, and registered that migration as
  applied. Production tables and application records were not changed. The real
  PostgREST read-only preflight passed; runtime writes remain unwired.
- Added managed Alibaba operations with ownership checks, read-only inspection,
  explicit pause/resume/renew and bounded destruction confirmation. Managed
  command failures preserve unsaved instances instead of invoking pilot kill.
  Create requests use timeout-pause with auto-resume disabled; this specific
  fallback setting still requires live acceptance before deployment.
- Added OSS upload/read-back/digest verification, immutable version writes,
  bounded downloads, prefix confinement and sanitized errors. It is not yet
  wired to recursive export or the lifecycle worker. No new paid instances or
  OSS objects were allocated in this continuation.
- Local full Go tests and vet passed; the final Alibaba adapter suite and race
  tests passed after adding eventual-deletion confirmation. Tests use simulated
  external HTTP boundaries, not a claim of browser acceptance.

Current local Compose remains the old healthy pilot. Remaining browser-readiness
gates: durable task/operation/quota orchestration, recursive safe export/restore,
policy persistence, service assembly, runtime heartbeats, authenticated gateway
endpoints, session/admin UI, local image rollout and browser acceptance. The user
has explicitly limited further deployment/testing to the local environment;
no checks or deployment changes to public production machines are needed.

Further local work added whole-turn task lease validation and a CAS-backed task
service: active tasks cover model waits, expired leases cannot be renewed,
completed task IDs cannot be immediately reused, closed admission rejects new
tasks, and memory reads detach task capabilities from stored state. A bounded
archive coordinator now exports, encodes, invokes verified upload and commits
the manifest using the original revision; failed uploads do not mark saved.
These additions passed the full Go suite and vet. They remain domain components,
not activated gRPC handlers or browser capabilities. Provider filesystem export,
durable operation fencing and fleet admission must be connected before rollout.

### Local browser acceptance

The opt-in local Compose profile now connects the authenticated Console,
gateway, runtime, lifecycle manager, staging PostgREST, Alibaba compute, and
development OSS. Session operations are persisted and polled by request ID.
The legacy execution service is not registered in lifecycle mode. A deployment
CAS reservation counts both running and sleeping compute and caps the local
test deployment at one instance.

Chrome for Testing verified the following with the staging administrator and
the DeepSeek test agent.

1. Actual write and read tool calls created and read the marker file.
2. After 60 seconds of idle time, the workspace showed Sleeping and Never
   saved. The Resume button returned the same instance to Ready. A subsequent
   read tool call verified the original file.
3. Save and release reached Released and Saved. The next read tool call created
   a replacement and fetched the marker from the restored workspace.
4. The replacement was saved and released through the page. A provider list
   scoped to the local deployment confirmed zero running or paused instances.
   The test transcript and its small committed OSS archive versions remain for
   replay. The final status was also inspected at 390 px width.

The 60-second idle behavior was exercised live. The one-hour release trigger
was exercised with a simulated clock. This profile supports regular-file test
workspaces and confirms archive commits before destruction. Editable admin
policy, standalone Save, automatic end-session cleanup, provider lease renewal,
restart recovery for existing cloud instances, and retries of uncertain
operations still need implementation and acceptance. The browser scope remains
local staging.

### Local admin policy, chat end, and restart acceptance

- The staging admin page saves revisioned idle pause, idle threshold, sleep
  retention, provider lease, and archive timeout. A separate internal policy
  credential restricts manager policy RPCs. The gateway checks the
  administrator role. Store tests cover stale updates, unsupported timing
  values, and new-instance pinning. The rest of the catalog and history/rollback
  controls are pending.
- In the browser, saved a 15-second idle threshold as revision 2. A new
  DeepSeek test session pinned revision 2 and went
  to sleep after its turn. The manager container was restarted while the
  instance was asleep. Its health check recovered, the durable provider ID
  stayed the same, and a subsequent tool call read the marker from that
  same instance. No cloud allocation or wake is initiated by startup inventory.
- Clicked End this chat. The durable operation closed admission, committed
  the workspace archive, and released the provider instance. The cloud
  inventory confirmed zero running or paused instances for the local owner.
  The staged archive and transcript remain as acceptance evidence. Restored
  the 60-second idle value in revision 3 and retained the one-hour sleep
  retention.
- Startup retains uncertainty for interrupted operations and unknown provider
  resources. Automatic repair in these cases, archive retries and lease
  renewal remain outside this local acceptance.

### Shared workspace preparation

The shared-workspace contract is prepared locally from `v0.10.0` on
`feat/shared-workspace-contract`. It adds owner-scoped workspace selection,
immutable session binding, and a separate workspace ID on status responses.
Descriptor tests reproduced the missing fields and methods before the change.
Buf lint, compatibility against `v0.10.0`, generation, and the Go contract
suite passed locally. The contract is unpublished and consumers are unchanged.

### Shared workspace local acceptance

[Protocol PR 10](https://github.com/Duke-ECE/protos/pull/10) passed CI and was
merged and tagged `v0.11.0`. The gateway and manager pin that release. The
runtime continues using session scope and its existing v0.10.0 messages.

The disposable PostgreSQL 17 test passed for migration preservation,
same-owner binding, rejected foreign binding, and denied browser table access.
Migration `20261229010000` was applied and registered on `polyagent-staging`.
Two existing workspace records received bindings. The before/after legacy
archive-pointer fingerprint matched. No transcript or OSS object was rewritten
by the migration.

The local browser showed **New workspace** by default and both migrated
workspaces in the picker. A test session created a workspace and wrote a
marker to `/workspace/share-test.txt`. A second session selected that workspace
and read the marker using the same instance. After ending the first session
via the sidebar, only its
admission was closed, the instance identity and generation stayed the same,
and a fresh read in the second session returned the same marker. The Go tests
also verify that ending one binding while another session holds an active
lease neither ends that task nor schedules release.

The test workspace was archived and released through the second chat, and
provider inventory for the local deployment returned zero running or paused
instances. Its tiny test archive remains available for a repeat read. The old
chat's transcript rendered successfully after the migration.

Backlog recorded on 2026-12-28; implementation began subsequently at the user's request.

### Standalone Sandbox administration in local Compose

[Protocol PR 11](https://github.com/Duke-ECE/protos/pull/11) passed CI and was
merged and tagged `v0.12.0`. The sandbox manager and gateway pin that release.
The staging administrator can open **Sandbox** in the sidebar to see the
manager's recorded instances and lifecycle phases, inspect linked sessions,
and edit the five supported policy settings. The inventory reads existing
metadata without starting or waking instances.

The local browser showed four workspaces and one sleeping instance. It showed
two session bindings under that sleeping workspace and found the released
test workspace by a linked session ID. At 390 px it displayed both bindings
and distinguished open and closed admission. Reloading the edited policy
form restored the saved 60-second idle setting without writing a new revision.
Manager and gateway tests and vet, frontend tests and build, and the docs
build passed. The application containers were updated only in local Compose.

### CLI parity for local staging

The PolyAgent CLI uses the same authenticated HTTP endpoints as the Sandbox
page and chat. It supports listing and selecting workspaces, structured chat
events, sandbox status and lifecycle operations, and administrator inventory
and policy. No protocol or server changes were needed.

D004 subsequently removed the browser-facing administrator inventory and
policy routes. The CLI's `sandbox list` and `sandbox policy` commands now use
owner-scoped session/workspace and policy endpoints, and the deployment-wide
`--max-instances` and `--status all` options are gone.

Against local Compose, the CLI bound a new DeepSeek session to an existing
workspace, consumed a completed stream, checked durable history and ended the
new session while the original binding stayed open. A separate session
created one Alibaba sandbox, wrote a marker, paused and resumed the same
instance, and read the marker back. Save and release completed, and the
manager reported zero tracked instances. The small test archive and ended
chats remain in staging. Go build, vet and tests passed.

### Workspace terminology and abandoned creation recovery

The local console exposes **Workspaces** for users and retains **Sandbox**
for administrator inventory and policy. The chat panel uses **Workspace**
and shows runtime and file status. A workspace row can preselect that
workspace for a new chat. Browser checks covered the workspace picker,
the administrator page, and the ordinary-user redirect from the old route.

The local manager now recovers a create that never recorded a provider ID
after the original task ends, a five-minute grace period passes, and a
successful provider inventory confirms no running or paused instances.
The persisted recovery decision allows cleanup to resume after interruption.
Local CLI verification confirmed that the stuck slot cleared, a real
sandbox accepted a write, and OSS save and release returned the fleet
to zero instances. The single-instance deployment cap remains in effect.

### Configurable deployment capacity

[Protocol PR 12](https://github.com/Duke-ECE/protos/pull/12) published the optional
capacity field in `v0.13.0`. The manager and gateway use that release. The
local staging migration adds an atomic allocation function and indexes
workspace reservations. Each workspace retains its independent allocation.
The default is unlimited. A finite administrator setting counts creating,
running, and sleeping instances and applies to future allocations.

Disposable PostgreSQL tests covered default and explicit unlimited, a finite
limit, released capacity, ownership and denied browser access. Go tests and
race checks covered concurrent execution and admission. In local Compose, two
independent workspaces ran real write calls concurrently with distinct
Alibaba instances, then archived and released them. The administrator form
saved a finite limit of two and returned to unlimited.

Accepted decisions D002/D003 replace the draft no-pause scope with deep sleep, delayed OSS archival, and admin-adjustable policy. D004 removes the administrator-only Sandbox screen and makes sandbox usage/policy owner-scoped for every signed-in user. Requirement status is Implementing, not Completed; detailed contracts/default bounds remain proposed. The prior documentation-only update changed no service, credential, OSS Bucket, or provider setting. Storage provisioning and its tiny verification were separate preparation work, not an end-to-end lifecycle acceptance test.

### User-scoped Sandbox usage and policy (2026-12-29)

D004 removes the administrator-only Sandbox screen. Sandbox is now owner-scoped
for every signed-in user; Projects remains the only project directory. The
administrator role is limited to account/platform LLM access and platform LLM
provider management.

Implemented in the local worktrees:

- sandbox-manager: per-owner policy records seeded from the deployment default
  policy; deployment-owned capacity/provider/archive fields are overlaid on
  every read; owner policy supports the editable idle/sleep subset with
  revision conflicts and idempotent retries; workspace allocation and reused
  released workspaces pin the owner policy; owner policy records are excluded
  from inventory pagination.
- managed-agents-backend: `GET/PUT /api/sandboxes/policy` are signed-in
  owner-scoped routes. The browser-facing `/api/admin/sandboxes` and
  `/api/admin/workspace-policy` routes and the backend `ListSandboxInventory`
  path were removed. `GET /api/admin/members`, member mutation, and
  `/api/admin/users` remain the administrator surface.
- managed-agents-frontend: Sandbox moved to the normal navigation for every
  signed-in user; the administrator-only Sandbox page and policy editor were
  replaced by an owner page with usage totals, current sandboxes, and
  sleep/idle/retention policy editing. Project names link to
  `/workspaces?project=<id>`, and Projects selects that project from the URL.
- managed-agents-cli: `sandbox list` consumes `/api/sandboxes/usage` and only
  shows current sandboxes; `sandbox policy show/set` use
  `/api/sandboxes/policy`. Deployment capacity edits (`--max-instances`) and
  the deployment-wide inventory (`--status all`) were removed. The TypeScript
  SDK was not changed because it exposes session operations only.
- Documentation: root and backend AGENTS role rules, requirement 0009,
  `managed-agents-docs` service/frontend guides, and `polyagent-deploy`
  local validation guidance were updated.

Verification:

- `go vet ./...` and `go test ./...` passed in `sandbox-manager` and
  `managed-agents-backend` (writable local Go cache).
- `node --test test/*.test.mjs` passed all 11 frontend tests; `npm run build`
  passed.
- `go build ./...`, `go vet ./...`, and `go test ./...` passed in
  `managed-agents-cli`.
- `npm run docs:build` passed in `managed-agents-docs`.
- The local Compose images for sandbox-manager, backend, and web were rebuilt
  from the adjacent worktrees and the stack was recreated healthy.
- Browser verification: admin login succeeded; Sandbox appeared in the normal
  navigation; policy GET returned revision 1 and PUT returned revision 2;
  `/workspaces?project=<id>` selected the requested project; no console or
  network errors were recorded. A real non-admin member account then logged in
  and saw the same Sandbox page without LLM Access; its owner usage endpoint
  returned empty usage and policy revision 1. A Playwright-intercepted active
  row verified the project deep link; no synthetic data was persisted. Saving
  policy during the checks created owner policy revisions for the admin test
  account (web revision 2, CLI revision 3). The earlier `is_admin=false`
  override check was only a development simulation of the navigation.
- CLI verification against the local Compose stack: email/password login and
  `whoami` succeeded; `sandbox list --json` returned owner-scoped counts
  (`current: 0`, `files_saved: 9`) through `/api/sandboxes/usage`; the member
  account returned empty usage; `sandbox policy show` returned revision 2 with
  the user fields, and `sandbox policy set` saved revision 3 with the same
  values. The CLI help no longer lists deployment capacity or administrator
  inventory commands.

Remaining follow-ups are recorded in the work list: deployment configuration
for global policy/bounds. Owner usage currently requires shared workspace
identity (`SANDBOX_WORKSPACE_SHARING=1`); status and policy remain available
without it.

### Owner-scoped sandbox usage API (2026-12-29)

D005 adds the dedicated owner usage contract and removes the session fan-out:

- `protos` `v0.14.0` adds `ListOwnedSandboxes`, `OwnedSandbox`,
  `OwnedSandboxUsage`, `SandboxUsageCounts`, and optional owner-facing chat
  titles. The same release clarifies actor-scoped policy RPCs versus
  operator-only revision/rollback/inventory RPCs.
- `sandbox-manager` adds owner workspace inventory through the owner directory
  and exposes only that owner's persistent state and session bindings. It
  excludes provider IDs and deployment-wide inventory metadata from the owner
  projection.
- `managed-agents-backend` adds `GET /api/sandboxes/usage`, derives the owner
  from authentication, aggregates manager pages, enriches titles best-effort
  from the owner's session list, and returns usage counts. The web Sandbox page
  and CLI now make one usage request instead of iterating sessions.
- Verification against the local Compose stack: the admin usage response
  returned 12 owned workspaces with titles and counts; the real member account
  returned empty usage; the web page requested only `/api/me`,
  `/api/sandboxes/policy`, and `/api/sandboxes/usage`, with no per-session
  workspace calls; the CLI admin and member list commands both used the new
  endpoint.

### Sandbox Internet access and first-tool start feedback (2026-12-29)

D006 changes the default provider creation policy and adds a chat start state:

- `sandbox-manager` now passes `AllowInternetAccess` through the Alibaba
  adapter, defaulting to enabled when `ALI_SANDBOX_INTERNET_ACCESS` is unset
  and applying the same setting to disposable and durable lifecycle creation.
  `ALI_SANDBOX_INTERNET_ACCESS=0` disables Internet access; invalid values fail
  startup. The Compose override forwards the variable to the manager.
- The chat view detects the first tool call of a session with no prior tool
  history and shows a dedicated "Starting sandbox" animation in the assistant
  status and tool row until the first tool result. Other waiting and later tool
  states keep the normal spinner.
- Verification: `sandbox-manager` `go vet ./...` and `go test ./...` passed;
  frontend `node --test test/*.test.mjs` (11 tests) and `npm run build` passed.
  The local sandbox-manager and web images were rebuilt and the stack recreated
  healthy. A real browser chat whose first tool call ran
  `curl -sS -m 15 -o /dev/null -w '%{http_code}' https://github.com` showed the
  "Starting sandbox" animation and then returned HTTP `200`. The test session
  was purged, and the documentation build and whitespace checks passed.

### Chat workspace UI and project display names (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` delivers the chat
  workspace layout and grouping in commits `5af9405`, `e8dd3fa`, `a0d60ac`,
  and `9e41cd1`: icon-rail app navigation on chat routes, session title in the
  top header, Agent/Project controls in the composer footer, flattened chat
  styling, hidden system/config transcript turns, project grouping with
  default-collapsed Projects and Recents, single-chat projects retained,
  search auto-expand, cached mapping with skeleton/retry, a draggable persisted
  chat-list divider, inline project/chat rename, and Projects-page project
  rename.
- `managed-agents-backend` branch `feat/project-display-names` commit `f03082f`
  adds the RLS-locked `workspace_titles` table
  (`20261229233500_workspace_titles.sql`), owner-scoped
  `PATCH /api/workspaces/:id/title`, and title overrides in
  `GET /api/workspaces` and `GET /api/sandboxes/usage` without changing chat
  titles. The migration was applied and recorded on the local staging project;
  service-role PostgREST writes/read succeeded, anonymous reads were denied,
  and the migration is listed as applied in
  `supabase_migrations.schema_migrations`.
- `sandbox-manager` branch `perf/owned-inventory-loads` commit `4401ffc`
  loads owned workspace state with bounded concurrent workers while preserving
  directory order and error propagation. Local `/api/sandboxes/usage` latency
  was about 4.8 seconds before the change and about 1.7–2.3 seconds after
  warm-up (the first request after restart was about 4.8 seconds).
- Verification: frontend `npm run build` and 12 Node tests at that milestone;
  backend `go vet ./...`, `go test ./...`, and race tests for the session,
  HTTP transport, and workspace-title packages; sandbox-manager `go vet`,
  `go test ./...`, and race tests for sessioncube/gRPC; browser checks for
  default collapse, toggle, single-chat projects, Recents, search auto-expand,
  cached reload, delayed-projection skeleton without a flat flash, project and
  chat rename, Projects-page rename propagating to Chat, width drag persistence
  and reset, mobile no-overflow, and dark theme. Test project titles and test
  sessions were removed. Both branches remain unmerged pending final
  acceptance of the combined chat workspace batch.

### Chat execution steps, session context, and turn status (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `60740fc`
  adds the tested `chat-timeline` helper module, grouped expandable
  tool-execution steps, the read-only session Context dialog, and the
  composer-adjacent turn status strip; the old inline token and partial
  notices are removed from assistant bubbles. No backend or proto change was
  required.
- Follow-up commit `dcb5784` makes Execution steps two-level: the outer header
  reveals the step rows, each row expands independently for full arguments
  (including write/edit file content) and output, a fully successful group
  shows Completed, and per-tool icons distinguish read/write/edit/shell steps.
- Verification: `npx tsc -b`, `npm run build`, and 18 Node tests passed. Browser
  checks used existing all-success and failed transcripts: the outer header
  started collapsed, expanded to the step rows, and each row expanded
  independently with labeled Arguments/Output; full write content appeared and
  the failed row showed its error. A deterministic mocked SSE turn showed the
  outer header running → Completed, inner Starting sandbox → result, and the
  final token summary; the stop control disappeared after `done`. The Context dialog
  was checked with loaded data (agent, model, custom endpoint, tools, project
  name/id, system prompt, chat id) and with delayed session/agent requests
  (loading labels instead of Unknown/Unavailable); Escape closed it. Mobile
  dialog width fit within the 390px viewport with no horizontal overflow, dark
  theme rendered without errors, and the console reported no errors. The
  mocked-stream verification made no durable transcript or workspace changes;
  the earlier temporary session and empty workspace were removed.

### Chat timing, trajectory, and recorded session context (2026-12-29)

- `agent-runtime` branch `feat/chat-trajectory` commit `b8b81b3` stamps a
  completed turn's system/config/user records with the request start, its
  assistant record with turn completion, and its tool call/result records with
  their execution-start/completion times. `session-manager` branch
  `feat/chat-trajectory` commit `71673c1` passes `TurnMessage.created_at`
  through the append handler and writes valid RFC 3339 values while keeping
  the column default for missing or malformed input. No proto or migration
  changed; the existing field was already present.
- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `5220b9f`
  carries those timestamps into live and durable messages, measures turn and
  tool durations, adds the ranked-category Execution steps title and
  "Completed in …" summary, makes the Context dialog read the transcript's
  recorded system prompt and model config with a labeled template fallback,
  and adds the read-only Trajectory view (initially opened from the composer
  footer). Durations are shown only when two distinct valid timestamps bracket
  the interval.
- At D009, recorded context was limited to what the runtime actually wrote:
  the system prompt (when it changes), the frozen model configuration, and any
  forward-compatible context/instruction role. The runtime did not yet inject
  workspace instruction files such as AGENTS.md, and the Context dialog stated
  that none were recorded; no template text was presented as injected
  instructions. The config record's API key is never displayed. D010 adds the
  actual injection and tool-definition records.
- Verification: agent-runtime `npm run build` and 83 Node tests passed;
  session-manager `go test ./...` passed with its fake PostgREST preserving
  explicit timestamps and exercising the default fallback; frontend
  `npx tsc -b` and 26 Node tests passed. The local session-manager, runtime,
  and web images were rebuilt and the stack recreated healthy.
- Browser verification against the local staging stack: an existing transcript
  showed "Ran 7 commands · 1 failed", a mixed group showed "Ran 2 commands and
  updated 1 file", the Context dialog showed the recorded prompt and model
  config without an API key, and the Trajectory view showed 3 turns and 7
  steps with tokens. A new real session produced a second turn whose live and
  reloaded views both showed "Completed in 3s"; the durable transcript stored
  distinct user/assistant times (for example `00:30:44.815` and
  `00:30:47.899`). A mocked live turn verified a live "Completed in 4s" and
  per-step "Took …" timing with no durable writes. The temporary session,
  bindings, empty workspace, and workspace state were removed.

### Trajectory moved to session-header tabs (2026-12-29)

- Follow-up to D009 on `managed-agents-frontend` branch `feat/chat-ui-batch-1`
  commit `f5dc402`: existing sessions show Chat and Trajectory tabs below the
  header title, and the selected view is stored in the URL
  (`?view=trajectory`; Chat is the default) so refresh and shared links keep it.
  The composer footer no longer carries a Trajectory chip. The read-only
  Trajectory view loads the full durable transcript on activation, lists every
  saved turn with timing, tool steps, and usage, and offers a Refresh action.
  The composer stays available; sending from Trajectory returns to Chat. The
  chat panel stays mounted while hidden, and returning to Chat follows the
  latest turn.
- Shared query helpers (`src/lib/session-view.ts`) parse and build the view
  state, with two Node tests for the default/unknown fallback and preservation
  of unrelated query parameters.
- Verification: `npx tsc -b` and 28 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser checks on the local staging session
  verified Chat/Trajectory tab roles and selection, no Trajectory composer chip,
  the Trajectory view replacing the message list while keeping the composer,
  refresh preserving `?view=trajectory`, Arrow/Home/End keyboard navigation
  with focus retention, sending from Trajectory returning to Chat, the
  mocked turn finishing without durable writes, and no horizontal overflow at
  390px.

### Workspace instruction injection and tool definitions (2026-12-29)

- `agent-runtime` branch `feat/chat-trajectory` commit `36a5e3d` adds workspace
  instruction loading and model-facing tool-definition records. Each turn, inside the
  managed workspace task lease and before the model prompt, the runtime reads
  the root `/workspace/AGENTS.md` (first turn may wake the workspace), bounds it
  to 64 KiB with UTF-8-safe truncation, and injects the content as an escaped
  `<workspace_instructions>` section of the request's system prompt without
  modifying the durable conversation messages. The state is recorded as a
  `role: "instructions"` transcript record when content/status changes; the
  actual tool declarations are recorded as `role: "tools"` when they change.
  Deployments without workspace read capability do not attempt a read.
- `sandbox-manager` branch `perf/owned-inventory-loads` commit `e035a35`
  extends the turn-lease tool path with a read-only execution path: a `read`
  error no longer sets `TaskLeaseUncertain`, so a missing
  `AGENTS.md` cannot fence the remaining tool calls in the same turn. The
  Alibaba provider maps its file-not-found error to `ErrNotFound`, so missing
  files are reported as `missing` rather than generic `unavailable`.
- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `d6ae8ef`
  parses the `instructions` and `tools` records. The Context dialog now shows the
  recorded workspace instruction block with its status (Injected, Injected
  (truncated), Not found, Workspace read unavailable, Empty file) and the
  model-facing tool definitions with descriptions and parameter JSON Schema.
- Verification: agent-runtime `npm run build` and 92 Node tests passed
  (including instruction normalization/escaping/truncation/missing states,
  leased read behavior, request injection, change re-recording, missing
  instruction not fencing the turn, and hydration marker reuse);
  sandbox-manager `go test ./...` passed including a new missing-read lease
  test and file-not-found mapping test; frontend `npx tsc -b` and 29 Node tests
  passed. The sandbox-manager, agent-runtime, and web images were rebuilt and
  the stack recreated healthy.
- Real local-staging browser verification: a fresh session recorded
  `instructions` as `missing`; using the bash tool to write a rule into
  `/workspace/AGENTS.md` and asking the next turn to recall it returned the
  rule word `ZEBRA_42`, and the transcript recorded the file as `included`.
  The Context dialog showed `AGENTS.md — Not found` then
  `AGENTS.md — Injected`, listed the four tool definitions, and expanded the
  `bash` definition to show the `command`/`timeout` parameter schema. The
  temporary session, bindings, workspace and state rows were removed.

### Chat sidebar hover time and project new-chat action (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `a884fd4`:
  chat rows no longer display the relative activity time inline; the hover
  tooltip carries the title and time. Project rows now show a hover-revealed
  **New chat in this project** action beside rename, opening `/chat` with that
  project preselected.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was
  rebuilt and the stack recreated healthy. Browser checks on the local staging
  session verified no inline time matches in the expanded chat list, session
  row tooltips containing the relative time, project hover actions transitioning
  from hidden to visible, and the new-chat picker matching the selected
  project.

### Chat row end/delete more menu (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `d4b6795`:
  chat-row hover actions keep the rename button and collect End chat and
  Delete permanently into a three-dot menu. The menu closes on outside click,
  Escape (returning focus to its trigger), list scroll, and resize; delete
  still opens the existing confirmation dialog.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was
  rebuilt and the stack recreated healthy. Browser checks verified the old
  direct end/delete buttons are gone, the menu lists End chat and Delete
  permanently, focus enters the menu, outside click and Escape close it, Escape
  returns focus to the trigger, and delete opens the cancelable confirmation
  without deleting the chat.

### Wider Context dialog without horizontal scroll (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `906c967`:
  the Context dialog uses `sm:max-w-4xl` and a 90vh cap with a
  `minmax(0,1fr)` dialog grid column and `min-w-0` content. Long instruction
  and tool-definition values wrap or truncate inside the dialog; only vertical
  scrolling remains.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was
  rebuilt and the stack recreated healthy. On the local staging session the
  dialog measured 896 px wide (up from 672 px), its horizontal scroll width
  matched its client width, the expanded-details state showed only vertical
  scrolling, and the 390 px mobile viewport had no page overflow.

### Matching chat and project row heights (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `a864b7d`:
  project rows, chat rows, and their inline rename rows share a fixed 36 px
  height. The ended badge moves inline beside the chat title so ended chats
  stay the same height.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser measurement on the local staging
  session reported 36 px for the project toggle, session row, session button,
  and ended-session button.

### Composer focus outline (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `f4f65c7`:
  the chat message textarea opts out of the global `:focus-visible` outline
  because its surrounding composer card already shows the focus border.
  Other inputs keep their keyboard focus ring.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser check confirmed the textarea outline
  is `none` while focused and while typing, the composer card keeps its accent
  border, and a regular search input still shows its focus outline.

### Matching session and project title sizes (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `bd622c9`:
  chat row titles use 12px to match project row titles; both rows remain 36px
  high.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser measurement reported 12px font size
  and 36px height for both the project row and chat row.

### Shorter chat rows (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `d74c22d`:
  chat rows and their inline rename field use a 32px height while project rows
  remain 36px. Ended chat badges stay inline, so ended chat rows are also 32px.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser measurement reported 36px for the
  project row and 32px for active and ended chat rows.

### Trajectory preserved when switching chats (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `6e27d69`:
  selecting a chat from the sidebar while the Trajectory view is active carries
  `?view=trajectory` to the new session URL, so the new session opens in
  Trajectory rather than Chat. Chat-mode selection remains unchanged.
- Verification: `npx tsc -b` and 29 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. Browser checks switched between two chats
  in Trajectory and confirmed the URL kept `?view=trajectory`, the Trajectory
  tab stayed selected, the chat panel stayed hidden, and the new session's
  recorded turns loaded; switching in Chat mode opened the target chat.

### Per-turn injected context in Chat and Trajectory (2026-12-29)

- `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit `87ad019`
  initially replaces the Session context dialog with per-turn injected context
  (the cumulative display was narrowed by the delta refinement below). A
  completed turn exposes `Completed in …` as a collapse toggle; the latest turn
  starts expanded and lists `Context injection` rows for the recorded system
  prompt, workspace instruction status/content, model-facing tool definitions
  with parameter schemas, model config, and other context. Trajectory shows the
  same per-turn disclosure. The Context button and dialog are removed; agent
  and project metadata remain in the composer chips. No proto or backend
  change was required.
- Per-turn context is derived from transcript context records. Live turns
  attach the persisted snapshot after `done` (short retry for the fire-and-forget
  AppendTurn); a truncated transcript window triggers one full transcript read
  so contexts can be backfilled without changing the loaded message window.
  Tool execution groups no longer carry the completed duration; legacy groups
  without measurable duration keep the `Completed` fallback.
- Tests: frontend `npx tsc -b` and 32 Node tests passed, covering cumulative
  turn-context snapshots, instruction state replacement, config-key exclusion,
  `mergeInjectedContext`, context attachment to user messages, per-turn
  durations, and trajectory context. The web image was rebuilt and the stack
  recreated healthy.
- Browser verification on the local staging session: the Context chip is gone;
  the latest completed turn opens its process with System prompt, `AGENTS.md`,
  Tool definitions, and Model config; collapse/expand works; the same data
  persists after reload; Trajectory shows a Context injection disclosure each
  turn. A newly started session displays the injected context after its first
  simple message without reload. The temporary session, bindings, workspace,
  and state rows were removed.

### Per-turn context delta refinement (2026-12-29)

- Follow-up to `87ad019` on `managed-agents-frontend` branch
  `feat/chat-ui-batch-1`: commit `f200188` maps each user turn to the
  transcript context records written for that turn instead of a cumulative
  snapshot. Unchanged system prompt, tool definitions, model config, and
  instructions are not repeated on later turns. The `Context injection`
  subsection lists only actual injected entries with content; missing or
  unavailable reads are omitted. Base context rows are shown outside that
  subsection only when first recorded or changed. A turn with no new records
  renders a plain `Completed in …` line.
- This matches the harness source structure: `Context injection` rows are
  injected context messages, while the system prompt, tool declarations, and
  model configuration are separate base context. Live turns now attach the
  turn's own records (using a full read only when the window cannot contain
  them); the cumulative merge helper was removed.
- Verification: `npx tsc -b` and 32 Node tests passed; the web image was rebuilt
  and the stack recreated healthy. On the staging `DONE` session the latest
  (second) turn shows only `Context injection · AGENTS.md — Injected`, without
  System prompt, Tool definitions, or Model config; the first turn still keeps
  its first-recorded base rows, and other turns with no new records show just
  `Completed in …`. The temporary test data was already removed.

### Per-chat permission presets (2026-12-30)

- Protos `v0.15.1` (`23f1112`, `e976ba6`) add the additive permission
  contract: session `permission_mode`, `SetPermission`, runtime
  `SetSessionPermission`, and per-call sandbox `permission_mode`. Consumers
  pin `github.com/Duke-ECE/protos v0.15.1`; agent-runtime synced its vendored
  protos to the same version.
- `session-manager` commit `710d05c` stores `permission_mode` (migration
  `20261230010000_session_permission_mode.sql`, default
  `workspace-write`), validates creation, resolves legacy empty values as
  `workspace-write`, and exposes `SetPermission` only for active sessions.
- `managed-agents-backend` commit `4aab4d4` accepts the mode on creation,
  threads it to session-manager and the runtime, reuses it on resume, adds
  `GET /api/sessions/:id` and `PATCH /api/sessions/:id/permission`, and rolls
  the live value back if persistence fails. Ended sessions refuse the switch.
- `agent-runtime` commit `63e20ba` filters model-facing tools for the mode,
  rejects `SetSessionPermission` during an active turn, adds the request-time
  `fileAccess` system section, and forwards `permission_mode` on sandbox tool
  calls. Read-only sessions keep only inspection tools; bash is disabled
  because the workspace path has no read-only process mount.
- `sandbox-manager` commit `02f8aa6` independently rejects write, edit, and
  bash requests carrying `permission_mode=read-only` with `PERMISSION_DENIED`
  before touching the sandbox.
- `managed-agents-frontend` commit `96daf82` adds the composer **Read Only /
  Project Write** chip, session-record lookup for older deep links, live
  switching, inline error reporting, and the local-preview permission route.
- `managed-agents-cli` commit `c2de2a1` adds `sessions create --permission`,
  `chat --permission` for implicit creation, a `PERMISSION` column in
  `sessions list`, `sessions info` for the session record, and
  `sessions permission <id> <mode>` for switching. Unknown modes and
  `--permission` with `--session` are rejected client-side, and `sessions show`
  remains the transcript command. The pending shared-SSE fixture test in the
  checkout is committed separately as `2726bf4`.
- Tests: protos `go test ./...`; session-manager, backend, and sandbox-manager
  `go test ./...`; runtime `npm test` (99 tests); frontend `npx tsc -b` and 39
  Node tests; CLI `go build ./...`, `go vet ./...`, and `go test ./...`; docs
  `npm run docs:build`. Migration
  `20261230010000_session_permission_mode.sql` was applied to the staging
  Supabase project and the column was verified non-null with the
  `workspace-write` default.
- Live stack verification at `http://127.0.0.1:5173`: the web, backend,
  runtime, session-manager, and sandbox-manager containers were rebuilt and
  healthy. The composer showed `Read Only` and `Project Write`, switching from
  the browser updated the session record, and a reload restored `read-only`.
  A session created `read-only` recorded only the `read` tool definition; a
  live switch to `workspace-write` recorded all four tools and the model
  successfully called `write` to create `/workspace/switch-test.txt`; switching
  back to `read-only` recorded only `read` and the model successfully called
  `read` to read the file. No browser console errors were observed.
- Live CLI verification against the same local stack used email/password login,
  `sessions create --permission read-only`, the `PERMISSION` column in
  `sessions list`, `sessions info` returning `read-only`,
  `sessions permission ... workspace-write` followed by `sessions info`
  confirming `workspace-write`, and `sessions delete --yes`. The temporary
  session, workspace binding/workspace/state rows, and CLI session file were
  removed; no sandbox instance was created because no chat turn was sent.
- The initial stack restart found four pre-existing paused provider sandboxes
  with no matching workspace rows (left by an earlier test cleanup). They were
  destroyed, the stack started healthy, and the three temporary sessions,
  their workspace bindings/workspaces/states, and their provider sandboxes
  created for this verification were removed.

### Trajectory role labels (2026-12-30)

- Follow-up on `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit
  `3e9740e`: the read-only Trajectory view now labels each user prompt
  **You** and each assistant reply **Assistant**. Prompts use the same
  right-aligned accent bubble as Chat; replies use a left-aligned neutral
  bubble, so the two roles are clear even in a turn with no tool steps.
- Verification: `npx tsc -b` and 39 Node tests passed; the web image was
  rebuilt and the stack stayed healthy. Browser checks at 1440 px and 390 px
  found the labels in every recorded turn, no horizontal overflow, and no
  console errors. No temporary sessions or workspace rows were created.

### Unified console dropdowns (2026-12-30)

- Follow-up on `managed-agents-frontend` branch `feat/chat-ui-batch-1` commit
  `51da913`: every console native `<select>` now uses a shared
  Radix-based `Select` primitive. The header theme menu, Sessions time range,
  composer Agent and Permission controls, Projects project picker, and LLM
  Access invite/table role pickers all share one portal popup with the
  console's neutral surface, border, and shadow. The checked row uses a neutral
  fill and a check mark instead of the browser's native blue highlight; menus
  near the composer open upward and table/card containers no longer clip them.
- Verification: `npx tsc -b`, 39 Node tests, and `npm run build` passed; the web
  image was rebuilt and the local stack stayed healthy. Browser checks at
  1440 px and 390 px confirmed identical popup styling across the theme, Agent,
  Permission, time range, role, and project selectors, a neutral checked row,
  upward Permission/Agent menus, ArrowDown opening and Escape closing, mouse
  selection for Permission and Agent, no visible native selects, no horizontal
  overflow, and no console errors. Only dropdown popups changed; tabs, active
  navigation, and global focus rings keep their existing accent styling. No
  temporary sessions or workspace rows were created.
