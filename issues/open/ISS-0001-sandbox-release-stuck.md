# ISS-0001: Recover workspaces after a failed sleep-time release

Status: Open
Priority: P0
Created: 2027-01-01
Repositories: sandbox-manager
Related requirement: [0009 — PolyAgent sandbox console](../../requirements/0009-sandbox-console/README.md)
Owner: unassigned
GitHub issue: https://github.com/L-Rocket/PolyAgent/issues/1

## Problem

A local staging workspace stayed in `archiving` after a sleep-expiry release
failed. The Alibaba provider kept its sandbox in `paused` for days, incurring
billable provider time. The instance was `sbx-5008ce88-f138-4506-8ba6-9768fe64ac9a`
(2 GiB memory), attached to the workspace storage key
`ws-c0807fa5-7380-4522-b3df-31f58057f3f1` for project
`5db9637b-39e5-4970-9989-4e9b127e329e` ("克隆EchoCenter仓库并查看用途").
The sandbox was deleted manually on 2027-01-01 and the provider owner
inventory was confirmed empty.

The durable workspace record stopped at revision 17 with `Phase=archiving`,
`OperationInFlight=true`, `ArchiveAttempts=0`, no `pending_operation`, and one
failed `release` operation, `_sleep_1798583250381296250`. A failed operation is
marked `failed` and its pending slot is cleared, but the lifecycle flags set
before the provider call remain. The release path saves and destroys only at
the very end of its sequence.

The current lifecycle paths then stop making progress:

- The periodic worker runs `RunPendingActions`, which visits only pending
  operations, then `PauseIdle` and `QueueExpiredSleep`. The latter schedules
  another release only for a workspace whose phase is `sleeping`, and its
  request ID is derived from `PausedAt`; the existing release phase and
  operation entry block another request.
- `RecoverOwned` runs at startup and skips a workspace with an in-flight
  operation. `PlanLifecycle` is not wired to an executor, and an in-flight
  operation is planned as `wait`.
- The Alibaba managed create uses timeout `pause`, so a paused instance can
  survive its provider TTL while the local record no longer schedules work.
  The provider inventory is the only reliable source for whether the cloud
  resource still exists.

## Expected behavior

A failed or interrupted sleep-time release must be retried or visibly handed
off, within bounded time and attempts. Once a workspace is no longer needed,
provider compute must not remain billable indefinitely because a local state
transition was interrupted. Retry must not duplicate work or destroy a
workspace whose archive has not succeeded unless the owner explicitly accepts
data loss. The failure must be visible in owner status and operation output
instead of appearing as an ordinary ongoing save.

This is a follow-up problem statement, not an implementation plan. The
lifecycle policy and retry design discussed in the
[sandbox console design](../../requirements/0009-sandbox-console/design.md)
and [decisions](../../requirements/0009-sandbox-console/decisions.md) remain a
reference. The incident exposes an execution/recovery gap, not a request for
an unbounded retry loop or an unconditional delete.

## Scope

In scope: identify the failure point, make failed or interrupted release
recoverable, expose a visible failure state, and prevent indefinite paid
compute retention without losing unsaved files.

Out of scope: an unconditional delete of unsaved workspaces, an unbounded
retry loop, and unrelated sandbox lifecycle changes.

## Development notes

- Relevant code paths: `sandbox-manager/internal/sessioncube/operations.go`,
  `recovery.go`, `controller_release.go`, and
  `cmd/server/workspace_lifecycle.go`; inspect `PlanLifecycle` and the
  provider inventory in `internal/infrastructure/aliyun/managed.go`.
- Verification needed: fake-clock/provider tests for failure, restart,
  retry limits, archive commit-before-destroy, and inventory reconciliation;
  then a bounded staging check that no paused instance remains after the
  recovery path runs.
- Risks and constraints: preserve the last committed archive; never destroy
  unsaved files without explicit owner acceptance; keep retry limits and
  investigate before changing the provider timeout policy.

## Resolution

Not resolved. The incident sandbox was deleted manually, but the lifecycle
recovery gap remains open.
