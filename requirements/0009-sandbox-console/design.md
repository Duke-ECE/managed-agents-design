# Technical Design

Status: Proposed implementation; lifecycle direction accepted in D002

## Problem and goals

Separate durable conversations, workspace files, and temporary compute. Use deep sleep for short absences and OSS for long-term file retention. Assume normal provider reliability; still handle API errors, manager restarts, and documented retention expiry. The current pilot has no OSS archival, pause/resume, or rolling renewal; this document describes target behavior, not a deployed capability.

## Decisions and alternatives

Use a session Sandbox panel, an owner-scoped Sandbox usage/policy page, and
Projects as the single project directory. Do not add an administrator Sandbox
screen: administrators only manage accounts/platform LLM access and platform
LLM providers. Execute on local `/workspace`, not an OSS mount. Normal idle
pause does not upload OSS or create an independent Snapshot. Provider shallow
sleep is automatic infrastructure behavior, not an application-managed
transition. See the [PRD](prd.md) for page behavior, editable policy fields and
acceptance criteria.

The Sandbox page reads the signed-in owner's lifecycle metadata, usage and
policy. Its project names and chat references navigate to Projects or Chat;
it must not render a second "all workspaces" directory. The authoritative
project list remains the Projects page.

The CLI mirrors the same owner-scoped surface: `sandbox list` consumes the
owner usage endpoint, `sandbox policy` uses the owner policy endpoint, and no
deployment-wide sandbox inventory or policy command remains. The TypeScript
SDK is unchanged because it exposes session operations only.

The chat view presents the first tool call of a session as a sandbox start:
it shows a dedicated "Starting sandbox" animation in the assistant status and
tool row until the first tool result arrives, rather than the generic thinking
spinner. This is a presentation signal derived from the existing tool stream;
the manager remains authoritative for lifecycle phases.

Chat groups project-bound conversations under Projects using the owner sandbox
usage projection, keeping single-chat projects and placing ungrouped chats
under Recents. Projects start collapsed and search expands matching groups.
The browser caches the owner mapping to avoid a flat/grouped flash and shows a
loading skeleton until a mapping or cached copy is available; deployments
without shared workspace identity keep the flat list. Project display names
are gateway-owned, owner-scoped overrides in `workspace_titles`; workspace
identity remains in the manager, and session titles remain session-manager
data. `GET /api/workspaces` and `/api/sandboxes/usage` apply the override after
their derived fallback; `PATCH /api/workspaces/:id/title` validates ownership.
The chat-list divider supports pointer drag, keyboard adjustment, and
double-click reset with a browser-persisted width. Chat rows keep their
relative activity time in the hover tooltip, and each project row offers a
new-chat action that preselects that project. A chat row's hover actions keep
rename visible and put end/delete in a three-dot menu with outside-click and
Escape dismissal, returning focus to the trigger.

Per-chat file-access presets are durable session metadata. A chat starts with
**Project Write** by default and may instead be created as **Read Only**; an
active chat can switch either way from the composer. Read Only keeps only the
runtime's inspection tool (and any read-only tools allowed by the agent
template); write, edit, and bash are not exposed. Bash is disabled rather than
classified command-by-command because the current workspace execution path
has no read-only process mount. Project Write keeps the existing tool
behavior. The runtime also injects the active mode as a request-time
`fileAccess` system section so a model cannot mistake a missing tool for an
accident. Switching is refused while a turn is running or the chat has ended.
The CLI mirrors the surface with `sessions create --permission`,
`sessions list`/`sessions info`, `sessions permission <id> <mode>`, and
`chat --permission` for implicit session creation; `--permission` is rejected
with an existing `--session`.

Each completed turn shows a `Completed in …` process disclosure above its tool
steps and answer; the latest turn opens expanded by default, while a turn with
no new context records renders just the completed line. Expanding it lists
only context newly recorded for that turn: system prompt, frozen model
configuration (API key never shown), tool definitions with parameter schema,
and context entries appear when first recorded or changed and are not repeated
on later turns. Actual injected context entries (for example a root
`AGENTS.md`) are grouped under `Context injection`; missing or unavailable
reads are not shown as injected. Only recorded context is shown; there is no
template-prompt fallback. Consecutive tool calls fold into an Execution steps group with two
disclosure levels: the outer control reveals the step rows, which list tool
names, argument summaries, and state, and each row expands independently for
full arguments (including written file content) and output. Its header
summarizes ranked tool categories, and each tool row shows its measured
call-to-result time. Completed duration appears on the turn process header when
measurable; legacy turns without measurable duration keep a `Completed` fallback
on an all-successful tool group. Existing sessions show Chat and Trajectory
tabs in the session header; the active view is encoded in the URL
(`?view=trajectory`, default Chat) so refresh and shared links preserve it. The
read-only Trajectory tab lists every recorded turn with its per-turn context
records, completion duration, tool steps, and token usage, re-fetches on activation, and
exposes a Refresh action for a newly saved turn. The composer remains available,
sending from Trajectory returns to Chat, and the chat panel stays mounted while
hidden; returning to Chat follows the latest turn. Selecting another chat from
the sidebar while Trajectory is active opens that chat's Trajectory view as
well. A composer-adjacent turn status carries generation, sandbox start, tool
progress, interruption, and the last turn's token summary; assistant bubbles no
longer carry token lines. The transcript still hides system and config turns
from chat message text; their injected context is surfaced in the turn process
and Trajectory instead. Within each Trajectory turn, the user prompt is labeled
**You** and right-aligned in the same accent bubble used by Chat, while the
assistant reply is labeled **Assistant** and left-aligned in a neutral bubble.
Console dropdowns use one shared portal popup with the app's neutral surface,
border, and shadow; the checked row uses a neutral fill and a check mark
rather than the native blue highlight, so table and card containers do not
clip the menu. Menus near the composer open upward.

agent-runtime stamps each turn's system, config, and user records with the
request start and its assistant record with completion; tool records carry
their execution-start and completion times. session-manager preserves valid
caller timestamps and keeps its column default when a caller omits or
malforms one. The web console only shows durations when two distinct valid
timestamps bracket the interval, so older transcripts without timing remain
readable without a fabricated duration. The runtime injects the sandbox
workspace's root `AGENTS.md` into each model request as an escaped
instructions block under a marker, using the same workspace task lease that
owns the turn; the first turn may therefore wake the workspace to read the
file. The instruction block is bounded in size and re-probed at the start of each
turn after the workspace has run, so edits made by tools take effect; content
is compared with the last recorded digest so unchanged instructions are not
re-written to the transcript. File read errors are reported as context state
rather than silently fabricating instructions. The turn process and Trajectory
read the persisted instruction record and show its state.
Per-turn context records are derived from transcript records that precede each
user message; unchanged records from earlier turns are not repeated. This
matches the harness model: context-injection rows are the messages actually
injected into model history, while the system prompt, tool declarations, and
model configuration are separate base context. A live completed turn fetches
the latest transcript briefly (retrying while the fire-and-log AppendTurn is in
flight) and attaches the records written for its user message; a truncated
transcript window backfills per-turn records from one full read without
changing the message window. A turn with no recorded context changes shows no
context-injection rows. Reasoning/Think events are not yet recorded and are not
fabricated.
`sandbox-manager` reads owned workspace state with a bounded concurrent worker
pool while preserving directory order and error propagation so grouping and
usage remain usable for owners with many workspaces.

## Data model and contracts

Sandbox-manager owns lifecycle, workspace export/import, operation serialization, quotas, and reconciliation. The gateway checks session ownership and the authenticated owner for sandbox usage/policy operations. Runtime reports task start/end through bounded heartbeat leases, including model waits. Session-manager remains authoritative for session state and history. Browser cloud IDs are not authorization; no provider/storage credentials reach the frontend or sandbox workspace.

The owner usage contract is additive `sandbox.v3.ListOwnedSandboxes`: the
gateway passes the authenticated owner, the manager returns only that owner's
workspace rows and linked session bindings, and the projection excludes
provider IDs and deployment-wide inventory metadata. The gateway enriches
chat/project titles best-effort from the owner's session list, computes usage
counts, and exposes `GET /api/sandboxes/usage`. The web page and CLI consume
that endpoint instead of fanning out over sessions. Owner usage requires
shared workspace identity; a deployment without it reports usage unavailable.
Successfully stored project display-name overrides take precedence over the
derived session-derived title in the workspace list and usage projection.

The permission contract is additive in proto `v0.15.1`. `session.v1` stores
`permission_mode` on the durable session and adds `SetPermission`;
`runtime.v1` carries it on `CreateSession` and adds `SetSessionPermission`;
`sandbox.v3` carries it on workspace and legacy tool requests. The runtime
filters the model-facing tool set and rebuilds it on a live switch. The sandbox
manager independently rejects mutating tool requests carrying `read-only`.
The gateway applies a switch to the live runtime before persisting it and
restores the previous live value if persistence fails; an ended session
refuses the switch. Existing sessions receive the `workspace-write` default.

Persist workspace ownership/latest archive, instance provider ID/generation/state/deadlines, task leases, asynchronous operations, policy revisions, and audit history. Sandbox-manager owns timestamped migrations, PostgREST adapters and memory fakes. Enable RLS with no browser policies. Atomic database operations enforce leases, uniqueness, quota reservations and fencing; process-local locks alone are insufficient.

Inspect existing RPCs first; release missing additive contracts through protos before consumers. Owner usage is additive in proto `v0.14.0`; the actor-bearing policy RPCs are documented as owner-scoped while revision, rollback, and deployment-inventory RPCs remain operator-only. Browser-facing HTTP capabilities are owner-scoped sandbox usage, sandbox policy get/update, and the existing session status/pause/resume/save/release. Lifecycle writes return operation IDs and require idempotency keys plus expected instance generation. Policy writes require an expected revision and reject stale edits.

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

Deployment configuration owns global policy: deployment capacity, provider
lease, archive timeout, quotas, retention, safety ceilings, and the defaults and
bounds offered to user policy. These settings are not exposed as a Sandbox
policy editor in the web console, and the administrator role grants no
additional Sandbox policy control.

User policy is per owner, durable and revisioned. Users may edit only the
[catalog](prd.md#policy-parameters-and-scope) fields explicitly assigned to the
user subset; the service takes every other field from deployment configuration.
No arbitrary cloud endpoint/key editor is exposed.

Deployment configuration also owns provider create-time settings, including
outbound Internet access for new sandboxes. Internet access defaults to enabled
and `ALI_SANDBOX_INTERNET_ACCESS=0` disables it; this is not a user or browser
administrator policy field.

Policy revisions are per owner. New revisions apply to new sandboxes by
default; existing sandboxes keep the revision they pinned. In-flight operations
pin a revision. Do not shorten thresholds retroactively into immediate
destruction or prune archives merely on policy save. Stale writes conflict;
invalid updates fail atomically. Missing valid policy blocks new allocations,
not cleanup.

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


Use fake clocks and provider/storage seams to verify: idle pause makes no OSS upload/Snapshot; same-instance resume does not restore OSS; retention expiry wakes once, commits archive, then destroys; replacement restores committed files. Cover task/pause races, model waits, archive failure, restart reconciliation, quota reservation, policy conflicts, owner isolation, the administrator's limited scope (accounts/platform LLM provider only), provider expiry, end-session cleanup, and desktop/mobile layouts. Paid acceptance requires separate approval for a bounded write/pause/resume/archive/destroy/recreate/read test with resource cleanup. No paid test is authorized by this document update.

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
