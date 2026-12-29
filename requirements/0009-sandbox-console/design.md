# Technical Design

Status: Proposed implementation; lifecycle direction accepted in D002

## Problem and goals

Separate durable conversations, workspace files, and temporary compute. Use deep sleep for short absences and OSS for long-term file retention. Assume normal provider reliability; still handle API errors, manager restarts, and documented retention expiry. The current pilot has no OSS archival, pause/resume, or rolling renewal; this document describes target behavior, not a deployed capability.

## Decisions and alternatives

Use a session Sandbox panel plus a standalone administrator Sandbox page for inventory and policy. Execute on local `/workspace`, not an OSS mount. Normal idle pause does not upload OSS or create an independent Snapshot. Provider shallow sleep is automatic infrastructure behavior, not an application-managed transition. See the [PRD](prd.md) for editable parameters and acceptance criteria.

The administrator inventory uses the existing `ListWorkspaces` RPC with an
additive v0.12.0 response. It reads the manager's stored lifecycle and binding
metadata and returns one row per workspace, including absent and released compute.
The gateway verifies administrator access; the manager requires the privileged
internal token. Instance counts describe that deployment's tracked manager
records, with uncertainty displayed separately from running and sleeping.

## Data model and contracts

Sandbox-manager owns lifecycle, workspace export/import, operation serialization, quotas, and reconciliation. The gateway checks session ownership for user actions and administrator status for policy edits. Runtime reports task start/end through bounded heartbeat leases, including model waits. Session-manager remains authoritative for session state and history. Browser cloud IDs are not authorization; no provider/storage credentials reach the frontend or sandbox workspace.

Persist workspace ownership/latest archive, instance provider ID/generation/state/deadlines, task leases, asynchronous operations, policy revisions, and audit history. Sandbox-manager owns timestamped migrations, PostgREST adapters and memory fakes. Enable RLS with no browser policies. Atomic database operations enforce leases, uniqueness, quota reservations and fencing; process-local locks alone are insufficient.

Inspect existing RPCs first; release missing additive contracts through protos before consumers. Proposed HTTP capabilities are session status/pause/resume/save/release and administrator policy get/update/history/rollback. Lifecycle writes return operation IDs and require idempotency keys plus expected instance generation. Policy writes require an expected revision. These are proposed contracts, not existing endpoints.

## Execution and recovery

```mermaid
flowchart TD
    A[No instance] --> B[First tool request]
    B --> C[Create and restore committed OSS archive]
    C --> D[Active task]
    D --> E[No active task, transfer, or queued work]
    E -->|New task| D
    E -->|Idle threshold| F[Deep pause without OSS upload]
    F --> G[Sleeping original instance]
    G -->|New task| H[Resume and verify readiness]
    H --> D
    G -->|Sleep retention threshold| I[Wake for archival only]
    I --> J[Quiesce and archive to OSS]
    D -->|Explicit release or end| J
    J --> K{Archive committed?}
    K -->|Yes| L[Destroy and confirm]
    L --> A
    K -->|No| M[Bounded retry and visible unsaved state]
```

Initial configurable thresholds: idle 60 seconds, sleep retention 3,600 seconds from confirmed pause. Model waits within an active turn and long commands without output are not idle. Status polls do not reset activity or intentionally wake instances. Resume the original filesystem/memory; never overwrite it with an old OSS archive. If lost, restore only the latest committed files and disclose unsaved gaps. Ended sessions cannot allocate instances; releasing compute leaves an open conversation reusable.

States: absent, provisioning, restoring, ready, busy, pausing, sleeping, resuming, archiving, releasing, released, unknown, error. Track archive state separately: never_saved, dirty_or_unknown, saving, saved, failed. Sleeping does not mean OSS-saved; unknown does not mean deleted.

### Archive protocol

Start with a size-bounded complete versioned archive and manifest, not a custom incremental storage engine. Save manually or before final destruction, not after every turn or idle pause. Skip upload only when unchanged content is established. Quiesce writers, including child processes; unmanaged persistent background writers are excluded in the first iteration. Validate canonical paths, file counts/sizes, permissions, and symlink boundaries; exclude configured caches/temp data. Upload to a unique version, verify completion/integrity, then atomically commit the latest-version pointer. Only then destroy. Never restore partial uploads. Restore to a staging directory and validate before accepting tools; failure cannot silently become an empty workspace. Retain the last good archive during upload and garbage-collect under explicit retention policy.

### Concurrency and recovery

Serialize lifecycle actions and execution with durable leases and generation fencing. Requests arriving before archival can resume; once archiving starts they queue until release/recreation or a visible failure. End-session first durably rejects new work, then schedules tracked cleanup. Do not replay commands solely because their responses were lost.

Renew active provider leases within a finite continuous-run ceiling. Reserve time for control-plane delay and cleanup. Provider expiry should pause where verified, but does not imply OSS save. Restart reconciliation reads owned instances and persisted deadlines without unconditional connect/resume calls. Schedule archival before provider sleep expiry with a safety margin; its wake consumes active capacity, so reserve scheduling capacity for due archival. Sleeping instances have a separate quota and still incur storage fees.

On archive failure, retry within configured attempt/deadline limits; preserve by deep pause if possible, mark unsaved, and alert an administrator. Persist the original recovery deadline so retries cannot extend spending forever. Do not report a successful normal release or intentionally destroy before archival succeeds. Provider expiry/hard limits may ultimately lose unarchived changes; disclose this risk. Forced destructive release requires explicit data-loss confirmation and audit. No absolute billing cap or no-loss guarantee is claimed.

### Policy application

All tuning parameters in the [catalog](prd.md#administrator-policy-parameters) are editable through the admin UI and validated server-side. Durable revisioned policy is authoritative; environment settings retain secrets, bootstrap defaults and operator/provider safety ceilings. No arbitrary cloud endpoint/key editor is exposed.

New revisions apply to new instances by default. Existing instances keep their applied revision; applying eligible fields to them requires a separate impact preview and confirmation. In-flight operations pin a revision. Do not shorten thresholds retroactively into immediate destruction or prune archives merely on policy save. Rollback creates a new audited revision. Stale writes conflict; invalid updates fail atomically. Missing valid policy blocks new allocations, not cleanup.

## Verification

### Shared workspaces in local staging

A workspace has a durable, opaque ID and an owner. Multiple sessions of that
owner can bind to it. Session-manager remains authoritative for conversation
ownership, active status and transcripts. Sandbox-manager owns workspace identity,
session-to-workspace bindings and execution state. The gateway resolves session
ownership before binding or taking any workspace action. The runtime keeps
sending the authenticated session scope. The manager resolves the workspace from
that scope and rejects any task capability issued to a different session.

- The workspace picker lists only the authenticated owner's workspaces. Binding
  creates a workspace when no ID is selected. Binding a new session never starts
  compute. A committed binding is immutable in this iteration. The gateway
  establishes it before the new session can run a turn.
- Migrate existing session-owned workspace rows to independent IDs and backfill
  their original session binding. Preserve the current provider identity and
  legacy owner/session tags as explicit locator data for any surviving instance.
  Preserve all archive manifests and object keys byte-for-byte. New provider
  allocations and archive keys may use the independent ID. No transcript updates,
  OSS copies or deletes are required for backfill.
- Quota and task admission are per workspace. One foreground task at a time may
  modify a shared workspace. Start, renew, execute and end must verify the
  originating session as well as its lease token. Explicit pause, save and
  release must wait for all workspace tasks to drain.
- Ending a session closes that binding's admission. A shared workspace remains
  reusable and follows its normal idle/retention policy. Ending the sole session
  of a legacy or new private workspace may retain the current archive-and-release
  behavior, provided checking other bindings and reserving release is atomic.
  A concurrent bind must never attach to a workspace being retired by that
  operation. Ending one session never ends any sibling session.
- Local acceptance requires two sessions for one owner to read the same marker.
  It also covers a foreign owner's denied selection, preserving an old session's
  existing archive pointer, rejecting a lease replay by the sibling session and
  ending one session while the other holds an active task. Record the workspace,
  generation and actual archive evidence separately.


Use fake clocks and provider/storage seams to verify: idle pause makes no OSS upload/Snapshot; same-instance resume does not restore OSS; retention expiry wakes once, commits archive, then destroys; replacement restores committed files. Cover task/pause races, model waits, archive failure, restart reconciliation, quota reservation, policy conflicts, owner/admin authorization, provider expiry, end-session cleanup, and desktop/mobile layouts. Paid acceptance requires separate approval for a bounded write/pause/resume/archive/destroy/recreate/read test with resource cleanup. No paid test is authorized by this document update.

## Open questions

- Verify pinned Go SDK pause/resume/renew and read-only status semantics, actual Team/template capabilities, and provider retention/lease bounds before implementation.
- Benchmark export/restore to validate archive timeout and expiry safety margins.
- Finalize task-heartbeat and atomic metadata contracts before consumer releases.

## Provider references

- [Pause and resume](https://help.aliyun.com/zh/agent-sandbox/pause-and-resume)
- [Independent snapshots](https://help.aliyun.com/zh/agent-sandbox/snapshots)
- [Sandbox billing and retention](https://help.aliyun.com/zh/agent-sandbox/product-overview/billing-overview)
- [OSS storage billing](https://help.aliyun.com/zh/oss/storage-fees)

References informed the design discussion; account-specific capabilities and billing have not been verified. Prices and provider maxima must not become unvalidated hard-coded application defaults.
