# Product Requirements: Sandbox Lifecycle, Usage, and User Policy

Status: Lifecycle and user-scoped usage/policy direction accepted (D004); detailed defaults and bounds proposed

## Product behavior

Users resume a recent task in its original deep-sleeping environment. After longer inactivity, the manager wakes that environment to archive files to OSS and destroys compute only after a successful commit. A replacement restores files, not processes or memory. Normal pause performs no OSS upload and creates no independent Snapshot. Provider-automatic shallow sleep is outside application policy.

When the first tool call in a chat starts a sandbox, the chat shows an explicit "Starting sandbox" state with a dedicated animation until the tool result arrives. Other waiting periods use the normal thinking state; later tool calls use the normal running state.

## Chat workspace presentation

Chat is the primary workspace where project identity and sandbox state appear.
The app navigation collapses to an icon rail on chat routes, the session title
lives in the top header, and the chat list has a resizable divider whose width
persists in the browser. The list groups project-bound chats under Projects and
ungrouped chats under Recents. Projects start collapsed, every project is
listed (including single-chat projects), and search expands matching groups.
Group membership comes from the owner sandbox-usage projection and shared
workspace identity; the UI does not infer it from titles or IDs, and leaves the
list flat when that projection is unavailable.

Project and chat display names are editable independently. A project's display
name is owner-scoped and never changes its workspace identity or its chats.
Chat rows hide their relative activity time until hovered, and each project row
offers starting a new chat in that project with the project preselected. A chat
row keeps rename on hover and puts end/delete behind a three-dot menu; delete
still requires confirmation.
The composer also provides a per-session file-access preset: **Read Only** or
**Project Write**. Project Write is the default and keeps the existing file and
command tools. Read Only makes the chat inspection-only: file edits and shell
commands are unavailable. A new chat chooses the preset before its first
message; an active chat can switch it from the composer, and the value survives
reload. Switching is disabled during a turn and after the chat ends. The
durable session record stores the preset and the runtime applies it to the
model-facing tools and request context.
Each completed turn shows a "Completed in …" process disclosure in Chat; the
latest turn opens expanded. Expanding it shows only context newly recorded for
that turn: the system prompt, frozen model configuration (API keys are never
shown), model-facing tool definitions (names, descriptions, parameter
schemas), and context entries appear when first recorded or changed and are
not repeated on later turns. Actual injected context entries (for example a
root `AGENTS.md`) are grouped under **Context injection**; missing or
unavailable reads are not shown as injected. Only recorded context is shown;
there is no template-prompt fallback. When the sandbox workspace has a root
`AGENTS.md` the runtime injects it and the entry shows its content and
truncated state rather than implying an absent file was injected.
Consecutive tool calls are presented as expandable execution steps with two
disclosure levels (the group lists the steps; each step expands to arguments
and output), summarized by ranked tool categories such as "Ran 2 commands and
updated 1 file", and tool state is distinct from model text. The completed
turn's process header shows the measured "Completed in …" duration; each tool
step shows its measured call-to-result time. Existing sessions show Chat and
Trajectory tabs in the session header; the read-only Trajectory view lists
every recorded turn with its per-turn context records, completion duration,
tool steps, and token usage. The user prompt is labeled **You** in a
right-aligned bubble and the assistant reply is labeled **Assistant** in a
left-aligned bubble, so the two roles remain distinct even when there are no
tool steps between them. Console dropdowns, including the header theme menu,
Sessions time range, composer Agent and Permission controls, project picker,
and LLM Access role pickers, share one neutral popup presentation with a
check-marked selected row instead of a native blue highlight; portal rendering
keeps them unclipped inside tables and cards, and menus near the composer open
upward. The composer remains available and sending from
Trajectory returns to Chat. A compact composer-adjacent turn status covers
response generation, sandbox start, tool progress, interrupted turns, and the
last turn's token usage; token counts are not repeated inline in assistant
messages.

## Session Sandbox tab

Show authoritative state, task/operation, last activity, idle/sleep/lease deadlines, effective policy revision, workspace size, and last successful OSS save. Distinguish sleeping from saved and file recovery from process recovery. Show limits and measured usage without claiming a guaranteed monetary cost.

Owner actions: pause, resume, save now, release compute. End conversation prevents future work and schedules save/release. Workspace deletion is a separate confirmed action. Disable conflicting buttons and show actionable errors without provider secrets or response bodies. Bound polling and stop it when the page is inactive.

## Sandbox page for every user

Every signed-in user, including administrators, gets the same Sandbox page scoped to their own sandboxes. The administrator role is not a superuser: it only adds account management and platform LLM provider management. Administrators must see and operate their own Projects, chats, and sandboxes exactly like ordinary users. Usage comes from the owner-scoped `/api/sandboxes/usage` API; totals must not be derived from a paginated chat page. The usage projection requires shared workspace identity; when that mode is disabled the page reports usage unavailable while policy reads remain available.

The page shows the signed-in user's sandbox usage: current sandbox count and lifecycle state, active tasks, file save state and last successful OSS save, idle/sleep/lease deadlines, effective policy revision, and measured limits. It lists only the user's current sandboxes; the project name and chat links navigate to Projects or Chat. Projects remains the single project directory, so Sandbox must not repeat the "all workspaces" inventory.

The user can edit their own policy within deployment-configured bounds. The user-editable subset is sleep when idle, idle time before sleep, and sleep time before save and release. Deployment-wide capacity, provider leases, archive timeouts, quotas, retention, and safety ceilings are deployment configuration, not user or administrator page controls. Users can see their effective limits but cannot raise them through direct API calls.

## Deployment configuration and administrator scope

Deployment-wide settings (instance capacity, provider leases, archive timeouts, provider safety ceilings, user-policy defaults/bounds, retention, and new-sandbox outbound Internet access) are changed through deployment configuration. They are not exposed as a Sandbox policy editor in the web console. Administrators only manage accounts/platform LLM access and platform LLM providers. The browser-facing administrator API must not expose sandbox fleet inventory or global sandbox policy editing.

Policy writes are per user, validated server-side, recorded with actor/timestamp/revision, and reject stale edits. Service/storage keys and arbitrary cloud endpoints are never returned or editable. Global deployment limits remain authoritative even when an administrator is also editing their own user policy.

## Policy parameters and scope

The parameter catalog below is the target policy catalog. The current user-editable subset is `idle_pause_enabled`, `idle_timeout_seconds`, and `sleep_retention_seconds`; all other listed fields are deployment/operator configuration and must not be exposed as user or administrator page controls. Every user-editable value requires server-side validation against deployment-configured bounds; it must not be bypassable through direct API calls. The 60-second idle and one-hour sleep values are agreed starting points. Other defaults and bounds are proposed for implementation validation, not authorization to allocate resources. Server validation must also enforce verified provider limits and operator safety caps.

| Field | Proposed initial value | Validation / effect |
| --- | --- | --- |
| `idle_pause_enabled` | true | Disabling warns about idle compute billing; run ceiling stays enforced |
| `idle_timeout_seconds` | 60 | Positive; active/queued tasks and transfers prevent idle |
| `sleep_retention_seconds` | 3600 | Positive; must leave safety margin before provider retention expiry |
| `provider_lease_seconds` | 300 | Renewable lease, not total lifetime; within provider bounds |
| `renew_before_expiry_seconds` | 60 | Positive, below lease duration, with retry headroom |
| `max_continuous_run_seconds` | 3600 | Finite; admission/renewal reserve cleanup time within this ceiling |
| `command_timeout_seconds` | 30 | Positive; cannot exceed remaining execution budget |
| `task_heartbeat_seconds` | 15 | Runtime heartbeat, not browser activity |
| `task_lease_timeout_seconds` | 60 | Greater than heartbeat interval; expiry reconciles, never blindly replays work |
| `archive_timeout_seconds` | 120 | Fits reserved run/lease budget; benchmark before adoption |
| `archive_max_attempts` | 3 | Finite total attempts including initial attempt |
| `archive_retry_backoff_seconds` | 5 | Positive; retry duration must fit recovery window |
| `archive_recovery_window_seconds` | 1800 | Finite original deadline, not reset by retries; below provider retention |
| `provider_expiry_margin_seconds` | 600 | Covers wake/export/retry/cleanup and scheduling delay |
| `max_active_instances` | 1 | Counts user execution and archival wakes; within deployment quota |
| `max_allocated_instances` | 0 (unlimited) | Optional deployment-wide limit on creating, running, and sleeping allocations. Enforced on new allocations. |
| `max_sleeping_instances` | 1 | Separate quota for billable sleeping resources |
| `archive_reserved_active_slots` | 1 | At most active cap; scheduling priority, not prewarmed resources |
| `max_workspace_bytes` | 104857600 (100 MiB) | Export/import hard bound; fail visibly rather than truncate |
| `max_file_bytes` | 1048576 (1 MiB) | At most workspace cap; larger transport remains unverified |
| `max_workspace_files` | 10000 | Positive finite bound |
| `archive_exclude_patterns` | dependency caches and temporary outputs | Restricted relative patterns with omission preview; no shell expressions |
| `archive_versions_to_keep` | 2 | At least one committed version; protect last good version during uploads |
| `workspace_auto_delete_enabled` | false | Explicit destructive opt-in, impact preview and confirmation |
| `workspace_retention_days` | 30; inactive while deletion disabled | Only inactive eligible workspaces; never delete solely because policy was saved |
| `incomplete_upload_retention_hours` | 24 | Never collect uploads covered by a valid operation lease |
| `reconcile_interval_seconds` | 30 | Bounded control-plane polling; no incidental resume |
| `ui_poll_interval_seconds` | 5 | Bounded, with error backoff and inactive-page suspension |

With one active slot, allow user tasks while no archive is due; prioritize due archival over new user admissions. Reservation is work-conserving, not a permanently empty slot. Validate that queueing and retries fit before provider expiry; reject infeasible quota/deadline combinations. A hard run ceiling initiates bounded quiesce/archive rather than silently renewing forever.

Workspace path, credential references, provider-automatic shallow sleep, and hard provider maxima are architecture/security constraints, not unrestricted policy knobs. A storage profile may be selected from an administrator-authorized allowlist; provisioning credentials, buckets or endpoints remains deployment configuration. No OSS resource is created by this PRD. Automatic workspace deletion is off by default; retention/version settings must explain storage cost and deletion consequences.

## Acceptance criteria

- Users can view their own sandbox usage and edit their own allowed policy fields; administrators have no additional Sandbox, policy, or fleet controls.
- Project-bound chats appear under Projects (including single-chat projects)
  with Projects collapsed by default and search expanding matches; ungrouped
  chats appear under Recents, and the chat-list divider width persists.
- Project and chat names can be edited independently, with project names stored
  owner-scoped; each completed turn's process and Trajectory show the recorded
  system prompt, model config, workspace instruction state, and tool
  definitions without credentials, with no separate Context dialog.
- The composer can select Read Only or Project Write for a chat; Read Only
  exposes inspection only, Project Write keeps file and command tools, the
  choice persists on the session, and only active chats can switch it.
- The CLI can create a session with a permission preset, list and inspect the
  stored preset, switch an active session, and choose the preset when `chat`
  creates a session; it rejects switching when a turn is running or the
  session has ended.
- Consecutive tool calls appear as a two-level Execution steps group whose
  outer control lists the steps and whose rows expand independently to
  arguments and output with status; turn status and token usage live in the
  composer-adjacent status line rather than inline in messages.
- Owner usage totals and current sandboxes come from the owner-scoped usage API without per-session workspace fan-out.
- New sandboxes allow outbound Internet access by default; deployment configuration can disable it without adding a user or administrator policy control.
- The first tool call that starts a sandbox shows a dedicated "Starting sandbox" animation until its tool result arrives.
- Direct API calls cannot bypass owner isolation, validation, or deployment/provider caps; account and platform-LLM-provider routes remain admin-only.
- The Sandbox page does not duplicate the Projects directory and its project entries navigate to Projects or Chat.
- Idle pause creates neither an OSS archive nor an independent Snapshot; active model/tool tasks prevent it.
- Same-instance resume preserves current state; replacement provisioning restores only committed OSS files.
- Sleep expiry schedules quota-accounted archival wake, successful archive commit, then provider destruction.
- Failed archival remains visible, retry-bounded and tracked across restarts; no false successful release.
- Policy revisions conflict safely and existing/in-flight work obeys the documented application scope.
- Desktop/mobile views show both sandbox lifecycle and separate file-save state.

## Non-goals

Direct OSS workspace mounting, independent Snapshot management, an administrator-only fleet/policy console, arbitrary cloud administration, automatic production deployment, and hard currency caps derived from delayed billing. Runtime implementation and paid acceptance are separate gates.
