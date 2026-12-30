# Decision Log

## D001: Schedule sandbox controls after the local pilot

Status: Accepted

Date: 2026-12-28

### Context

The user requested publishing today's progress and adding sandbox-tab work to the development plan before ending development for the day.

### Decision

Record the next iteration now; do not implement the tab or expand cloud resources today. The detailed interaction and API design remains proposed.

### Consequences

Today's verified local pilot remains distinct from the planned console and from production readiness.

### Related work

- [Alibaba sandbox pilot](../0008-aliyun-sandbox/README.md)
- [Technical design](design.md)

## D002: Deep sleep for short absences, OSS before final destruction

Status: Accepted

Date: 2026-12-28

### Context

The user accepted a revised lifecycle after comparing provider deep-sleep/snapshot costs with OSS. The previous draft's no-pause scope no longer describes the target requirement.

### Decision

Execute on local disk. After a configurable idle threshold (initially 60 seconds), deep-pause without an automatic OSS upload or independent Snapshot. Resume the original instance on returning work. After configurable sleep retention (initially one hour), wake solely to archive files to OSS, commit successfully, then destroy compute. Restore the latest committed archive into replacement instances. Explicit release/end saves before destruction; manual save remains available. Provider shallow sleep is automatic and outside application control.

### Consequences

Short absences avoid repeated uploads but final archival requires a billable wake. Sleeping does not imply OSS-saved. Provider expiry and application failures need bounded recovery. Existing 0008 pilot restrictions remain operational until separately verified rollout; this design does not change running resources.

### Related work

- [Lifecycle design](design.md#execution-and-recovery)
- [0008 pilot D002](../0008-aliyun-sandbox/decisions.md#d002-do-not-renew-or-resume-through-the-sdk-connect-endpoint)

## D003: Administrator-editable sandbox policy

Status: Accepted

Date: 2026-12-28

### Context

The user explicitly requested all lifecycle parameters be adjustable in the backend Sandbox screen.

### Decision

Provide administrator-only, durable revisioned controls for lifecycle, leases/timeouts, archival/recovery, quotas, retention, and maintenance. Validate on the server, audit changes, and expose application scope. Keep credentials and hard safety ceilings outside unrestricted editing. Detailed candidate defaults/bounds remain proposed until implementation validation.

### Consequences

Deliver policy APIs, persistence, history/rollback and safe in-flight behavior, not frontend inputs alone. This request updates documentation; it does not authorize cloud configuration changes or deployment.

### Related work

- [PRD parameter catalog](prd.md#policy-parameters-and-scope)

## D004: Sandbox usage and policy belong to every user

Status: Accepted

Date: 2026-12-29

### Context

The user clarified that the `admin` role exists only while developing the
deployment. Its only difference from an ordinary signed-in account is that it
can manage accounts and add or manage the platform LLM provider. The previous
Sandbox page was administrator-only and listed deployment-wide workspaces,
which duplicated Projects after Projects became the user-facing project
directory. The user also confirmed that ordinary users should be able to see
their own sandbox usage and operate their own policy.

### Decision

- Remove the administrator-only Sandbox screen and the browser-facing global
  sandbox inventory/policy controls. Administrators see and operate their own
  projects and sandboxes exactly like ordinary users.
- Every signed-in user gets an owner-scoped Sandbox page: usage summary,
  current sandboxes, and their own policy. Projects remains the only project
  directory; Sandbox entries link to Projects or Chat instead of repeating a
  workspace inventory.
- User policy is stored per owner. The initially editable subset is sleep when
  idle, idle timeout, and sleep retention. Deployment-wide capacity, provider
  lease, archive timeout, quotas, retention, and safety ceilings remain
  deployment configuration and cannot be changed through a user or admin page.
- Policy revisions are per owner. New revisions apply to newly allocated
  sandboxes; existing sandboxes keep the policy revision they pinned. Bounds
  and locked deployment fields are enforced by the service, not just the UI.
- The existing privileged manager policy RPCs carry an actor/owner and are
  reused with the authenticated owner identity. No new wire field is required
  for the first owner-scoped iteration; any contract wording change must still
  be reviewed in `protos` before it is described as released.

### Consequences

The manager must resolve and persist policy per owner while reading deployment
defaults from manager configuration. The gateway must expose owner-scoped
policy routes and remove `/api/admin/sandboxes` and
`/api/admin/workspace-policy`. The Sandbox UI must be rewritten around the
signed-in user's own data. Existing administrator policy rows act as the
deployment default until deployment configuration takes over; they are no
longer edited from the browser.

This supersedes D003's administrator-only policy screen and the
administrator Sandbox screen described in the PRD.

### Related work

- [User-scoped Sandbox requirements](prd.md#sandbox-page-for-every-user)
- [Policy and usage design](design.md#policy-application)
- [Roles in the web console](../../../AGENTS.md#roles-in-the-web-console)

## D005: Owner-scoped sandbox usage API

Status: Accepted

Date: 2026-12-29

### Context

D004 made Sandbox owner-scoped, but the page and CLI still assembled usage by
loading the caller's sessions and then requesting each session's workspace.
That was N+1, the web page only covered its loaded chat page, and the CLI
walked every session. The user asked for a dedicated owner-scoped usage API
and a real non-administrator account for local verification.

### Decision

- Add the additive `ListOwnedSandboxes` RPC to `sandbox.v3`, returning
  owner-facing sandbox rows with workspace state and linked session bindings.
  The owner projection excludes provider IDs and deployment-wide inventory
  metadata. The gateway enriches chat/project titles and computes usage counts.
- Add `OwnedSandbox`, `OwnedSandboxUsage`, and `SandboxUsageCounts`; release
  the contract as `protos` `v0.14.0`. Clarify in the same release that the
  actor-bearing policy RPCs serve owner policy while the revision, rollback,
  and deployment-inventory RPCs remain operator-only.
- Expose `GET /api/sandboxes/usage` for signed-in owners. The gateway derives
  the owner from authentication, aggregates manager pages, enriches titles
  best-effort from the owner's sessions, and returns counts. The page and CLI
  consume this endpoint and no longer fan out over sessions.
- Keep `/api/sandboxes/policy` as the separate owner policy endpoint. Projects
  remains the only project directory. Owner usage requires shared workspace
  identity (`SANDBOX_WORKSPACE_SHARING=1`); without it the gateway reports
  usage unavailable while policy reads remain available.
- Create a local non-administrator member account for browser/CLI acceptance.
  Its credentials are kept in the unversioned local `AGENTS.local.md`, never
  in a Git-tracked file.

### Consequences

The web Sandbox page can show complete owner usage without paginating chats,
and the CLI needs one usage request instead of walking sessions. Consumers
must pin proto `v0.14.0`. A deployment without shared workspace identity gets
an unavailable-usage response rather than an incomplete session-derived list.

### Related work

- [Owner-scoped Sandbox requirements](prd.md#sandbox-page-for-every-user)
- [Usage contract design](design.md#data-model-and-contracts)
- [Delivery verification](delivery.md)

## D006: Sandbox Internet default and first-tool start feedback

Status: Accepted

Date: 2026-12-29

### Context

The local Alibaba adapter requested Internet access off on every sandbox
creation, so a chat could not clone a public GitHub repository. The user asked
for outbound Internet access to be on by default and configurable in the
deployment, and for the first task that starts the sandbox to show an explicit
"Starting sandbox" animation instead of a generic spinner.

### Decision

- `sandbox-manager` treats an unset `ALI_SANDBOX_INTERNET_ACCESS` as enabled and
  applies it to both disposable and durable Alibaba creation. The value must
  parse as a Go boolean; an invalid value fails startup. It remains deployment
  configuration rather than a user or browser-administrator policy field.
- The chat frontend marks the first tool call in a session with no prior tool
  history as the sandbox boot signal and shows a dedicated non-spinning
  "Starting sandbox" animation until the first tool result. This uses the
  existing tool event stream, so no wire-contract change is required.

### Consequences

New sandboxes have outbound Internet access by default; deployments that need
the old isolation set `ALI_SANDBOX_INTERNET_ACCESS=0`. The start indicator is a
client-side presentation heuristic: later tool calls, including a wake of a
sleeping workspace in a session that already used tools, keep the normal running
state. A future manager lifecycle event can replace the heuristic if exact
wake/restore feedback is needed.

### Related work

- [Alibaba sandbox requirements](../0008-aliyun-sandbox/README.md)
- [Product behavior](prd.md#product-behavior)
- [Deployment configuration](design.md#policy-application)
- [Delivery verification](delivery.md)

## D007: Chat workspace layout, project grouping, and display names

Status: Accepted

Date: 2026-12-29

### Context

The user asked for a ChatGPT-style chat list that groups conversations by
project, then asked that every project start collapsed and that single-chat
projects remain under Projects rather than being filtered out. The same work
needed a less awkward project/chat row ratio, independent naming for projects
and chats, and a resizable divider between the chat list and the conversation.

Grouping was initially unstable because `/api/sessions` does not carry a
workspace ID. The owner usage projection supplied the mapping, but reading the
manager's workspace states serially made `/api/sandboxes/usage` take about five
seconds; the sidebar could show a flat list until then, or forever if the
request failed.

### Decision

- On chat routes the app navigation collapses to an icon rail; the open session
  title moves to the top header. The chat-list divider supports pointer drag,
  keyboard adjustment, and double-click reset, with its width stored per
  browser.
- The chat list groups project-bound chats under Projects and ungrouped chats
  under Recents. Every project is included, including single-chat projects.
  Projects start collapsed and toggle in place; an active search expands
  matching groups so filters remain useful.
- Project membership comes from the owner usage projection and is cached per
  owner in browser storage. While loading the sidebar shows a skeleton rather
  than briefly rendering the flat fallback; one retry is attempted. The flat
  list is retained only when shared workspace identity or a usable mapping is
  unavailable. `sandbox-manager` loads owned workspace state with a bounded
  concurrent worker pool, preserving directory order and propagating errors.
- Project display names are independent owner-scoped overrides in the
  gateway-owned, RLS-locked `workspace_titles` table (migration
  `20261229233500_workspace_titles.sql`), exposed by owner-scoped
  `PATCH /api/workspaces/:id/title` with a 120-rune cap and ownership check.
  `GET /api/workspaces` and `GET /api/sandboxes/usage` apply the override after
  their derived fallback. Chat titles remain session-manager data; renaming a
  project never changes its chats. Both names are editable in Chat and on the
  Projects page.

### Consequences

The workspace manager remains authoritative for workspace identity; the
gateway stores only display-name overrides. Browser clients and CLI usage
readers see custom names through the gateway. A deployment that has not
applied the migration keeps derived titles and project rename returns an
unavailable response. Grouping still requires shared workspace identity;
other deployments retain the flat chat list. Browser caches keep a stale name
until the next successful refresh.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Workspace display-name design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)

## D008: Chat execution steps, session context, and turn status

Status: Accepted

Date: 2026-12-29

### Context

Each tool call/result was rendered as a separate expandable row, token counts
were printed inside assistant messages, and interrupted turns carried another
inline line. System prompt and config turns were deliberately hidden from chat
content but had no viewing entry, so users could not inspect the session's
agent, model, project, or system prompt from the chat.

### Decision

- Consecutive tool messages in a turn fold into one **Execution steps** group
  with two disclosure levels. The outer control starts collapsed and reveals
  the step rows; its summary shows the step count and
  running/failed/incomplete/completed status. Each row lists the tool, its
  one-line argument summary, and its state, and expands independently to show
  full arguments (including full written file content) and output. Expanded
  detail areas have bounded heights so a long tool run does not consume the
  whole conversation view. The first-step sandbox boot presentation remains
  unchanged.
- Existing chats expose a read-only **Context** dialog from the composer
  footer. It shows the chat title/ID/status, active agent, durable session
  model, provider type and custom endpoint when present, tool whitelist,
  linked project name/ID, created/last-active timestamps, and the current
  agent template's system prompt. Missing templates and in-flight data show
  explicit loading/unavailable states. Credentials are never shown: agent
  reads omit API keys and owner transcript reads already redact config keys.
- A composer-adjacent turn status line reports response generation, starting
  sandbox, running tool-step count, tool progress, interrupted turns that were
  not saved, and the last turn's input/output token summary. Inline token and
  partial lines are removed from assistant bubbles; error details remain in
  the message. System prompt and config turns remain hidden from transcript
  content.
- Transcript folding, tool-step presentation, and turn status derivation are
  pure client helpers with unit tests, with no wire-contract change.

### Consequences

Token usage is visible for the latest completed turn only; earlier turns no
longer print inline counts. The Context dialog's system prompt comes from the
active agent template, which may differ from a historically recorded prompt
because template edits use reference semantics on resume; the dialog labels
it as the current template. A deleted template leaves its chat's prompt
unavailable while the durable session identity and model still display.
The collapsed group can show a Completed state, but not an elapsed duration:
session-manager assigns one append-time timestamp to every message in a turn,
so the stored transcript has no reliable turn start. Showing "Completed in …"
needs runtime/session-manager timing to be persisted per turn.

D009 adds real per-turn and per-tool timing and the Trajectory view; the timing
limitation described here is superseded, while the second-level disclosure and
turn-status decisions remain in effect.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Transcript and context design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)

## D009: Real chat timing, trajectory, and recorded session context

Status: Accepted

Date: 2026-12-29

### Context

D008 could show execution steps and a Context dialog, but the transcript had
only append-time timestamps, so a turn's duration could not be measured. The
Context dialog showed the active agent template's current prompt, which can
differ from the prompt recorded when a session started, and there was no view
of the session's full turn history. The user asked for real timing/trajectory
data and for the context actually injected into a session (system prompt and
similar records) to be visible.

### Decision

- Preserve real event times without a protocol change. The existing
  `TurnMessage.created_at` field is passed from agent-runtime to
  session-manager. The runtime stamps a completed turn's system, config, and
  user records with the request start and the assistant record with turn
  completion; tool call/result records keep their execution-start and
  completion times. session-manager writes a valid RFC 3339 value to
  `agent_messages.created_at`; absent or malformed values keep the database
  default so older callers and bad input do not fail an append.
- The chat timeline carries these timestamps from both live events and durable
  transcripts. It computes a completed turn's duration from the user request
  to the assistant completion (or the last tool event when there is no
  assistant record), and a tool step's duration from its call to its result.
  Durations require distinct valid timestamps: legacy transcripts and
  interrupted turns show no fabricated duration. The composer shows
  "Completed in …" using the same whole-second, minimum-one-second format as
  the DeepSeek Harness trace; expanded tool rows show their measured duration.
- The execution-steps header is summarized from ranked tool categories, for
  example "Ran 2 commands" or "Ran 2 commands and updated 1 file", retaining
  the failed-step marker. This is a presentation-only derivation from the
  persisted tool records.
- The Context dialog loads the complete transcript when opened and shows the
  system prompt(s) and frozen model configuration actually recorded there.
  When a later system record exists it is marked as the update that replaced
  the earlier prompt, and the dialog notes when the current template prompt
  differs from the last recorded one. It falls back to a labeled current
  template prompt only when no prompt was recorded. The config record's API
  key is never displayed, and the client parser also drops it defensively.
  The dialog reads a forward-compatible transcript role for additional
  context/instruction records and explicitly states when no workspace
  instruction files such as AGENTS.md are recorded.
- The session header carries Chat and Trajectory tabs, with the active view in
  the URL (`?view=trajectory`; Chat is the default) so refresh and shared links
  preserve it. The read-only Trajectory tab loads the complete transcript on
  activation and lists every recorded turn with its user prompt, assistant
  reply, tool steps, completion duration when measurable, and token usage.
  In-flight turns are not persisted and appear only after they are saved and
  the view is refreshed. The composer remains available, sending from Trajectory
  returns to Chat, and the chat panel stays mounted while hidden; returning to
  Chat follows the latest turn. The live chat and the trajectory use the same
  timing helpers so their numbers agree.
- No wire-contract or database migration is added. At D009 PolyAgent did not
  yet inject workspace instruction files such as AGENTS.md; this decision
  displayed what the runtime actually recorded and left that injection to
  D010 rather than presenting template text as if it had been injected.

### Consequences

Older sessions keep their append-time collapse: all messages of a legacy turn
share one timestamp, so they show no duration but remain readable. The live
console starts its turn clock when the Chat request begins (after any session
creation), matching the runtime's recorded start. The Trajectory view is a
read-only rendering of the durable transcript and does not include an
in-flight turn; the active view is a browser URL state, not durable session
data. Workspace instruction files were still absent from the runtime at D009;
D010 adds the injection.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Transcript and context design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)

## D010: Inject workspace instructions and show real tool definitions

Status: Accepted

Date: 2026-12-29

### Context

D009 made the Context dialog truthful: it showed the system prompt and model
configuration actually recorded in a session and stated that no workspace
instruction files such as AGENTS.md were recorded. Users asked for the context
actually injected into a session to be visible, including workspace
instructions, rather than a disclaimer. The tool value was also only the
template's whitelist (or "All built-in tools"), not the tool definitions the
model receives.

### Decision

- agent-runtime reads the sandbox workspace's root `/workspace/AGENTS.md` (the
  relative path `AGENTS.md`) and injects its content into the model request as
  a delimited instructions block, outside the agent template's system prompt.
  The read is performed inside the same workspace task lease that owns the
  chat turn, through the managed `ExecuteWorkspaceTool(read)` RPC; the first
  turn may therefore wake the workspace to make this read. A deployment
  without a workspace read capability does not attempt the read and records no
  instruction context, so the Context view still reports that none was
  recorded.
- The instruction read is bounded (UTF-8 byte cap with explicit truncation)
  and re-probed at the start of each turn after the workspace has run so edits
  made by tools take effect; a content digest comparison keeps unchanged
  instructions out of the transcript. Read failures are reported as context
  state (missing, unavailable, truncated) and never fabricate instructions or
  fail the chat turn. The injected block is escaped so file content cannot
  close its marker.
- The runtime records the injected instruction state in the turn's transcript
  as a `role: "instructions"` content record, including path, content, digest,
  status, and byte limit, so the Context dialog can show the actual
  instruction block and its source. Unchanged content is not re-recorded.
- The Context dialog continues to show the recorded system prompt and model
  configuration, and now shows the workspace instruction block when one was
  recorded. It shows an explicit "no workspace instruction file recorded"
  state only when the runtime recorded none or the workspace was unavailable.
- The Context dialog also shows the model-facing tool definitions actually
  available to the session: name, description, and parameter schema where
  available, not just the agent template's tool name whitelist.

### Consequences

The first turn after a workspace is released can incur sandbox allocation /
resume latency before the model request, because instruction loading uses the
same lease that eventually runs tools. A workspace without `AGENTS.md` pays
one bounded read probe per turn and records a missing state rather than
implying instructions were injected. Large files are capped and visibly
marked truncated. Existing transcripts without instruction records remain
valid; the Context dialog's explicit none-recorded state applies, and
otherwise the D009 layout still applies.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Transcript and context design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)

## D011: Per-turn injected context in Chat and Trajectory

Status: Accepted

Date: 2026-12-29

### Context

D008-D010 exposed the recorded context in a separate read-only **Session
context** dialog while the chat only showed the answer and `Completed in …`.
The user compared this with the harness trace, where `Completed in …` opens a
process with context injection rows, and asked why the separate dialog was
needed. The chat is the place where users expect to see what was injected.

### Decision

- Remove the **Context** button and the Session context dialog. Agent and
  project metadata remain in the composer chips.
- Map each user turn to the context records written for that turn (records
  between the previous user and the current user). Unchanged system prompt,
  model config, tool definitions, and instructions are not repeated on later
  turns. The config API key is never exposed. This follows the harness source:
  `Context injection` rows are actual injected context messages (for example
  workspace instructions), while system prompt, tool declarations, and model
  configuration are separate base context.
- Chat shows a `Completed in …` process disclosure for each completed turn; the
  latest turn opens expanded by default and older turns start collapsed.
  Expanding shows the newly recorded base context (system prompt, tool
  definitions, model configuration) and a **Context injection** subsection for
  actual injected context entries (for example `AGENTS.md` content). Missing
  or unavailable reads are not shown as injected. A turn with no new records
  renders just the completed line. Turns with recorded context but no
  measurable duration use a `Turn process` header. Only recorded context is
  shown; the template prompt is no longer used as a fallback.
- Consecutive tool calls remain a separate Execution steps group; turn
  completion duration moves to the turn process header. Legacy tool groups
  without measurable duration keep the old `Completed` fallback when all steps
  succeeded.
- The read-only Trajectory view shows the same injected-context disclosure for
  each recorded turn.
- Live turns attach the persisted per-turn records after `done` with a short
  transcript retry (AppendTurn is fire-and-forget); if the turn's context
  records are outside the window, one full transcript read is used. A
  truncated transcript window backfills per-turn records without changing the
  loaded message window.

### Consequences

Injected context is now visible on the turn where it was newly recorded; the
dialog and its metadata-only rows are gone, so chat ID, project ID, created and
last active timestamps are no longer displayed in the chat. Users can still see
the agent and project in the composer chips and the model/endpoint in the
first/changed model config row. Opening a long session may trigger one extra
full transcript read for per-turn records while the message window stays paged.
Reasoning/Think and streamed context-injection events remain unimplemented; no
fabricated analysis rows are shown.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Transcript and context design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)

## D012: Per-chat Read Only and Project Write permission presets

Status: Accepted

Date: 2026-12-30

### Context

The user compared the Chat composer with the DeepSeek Harness permission
selector and asked for **Read Only** and **Project Write** presets. PolyAgent
previously had only an agent-template tool whitelist, which applied to every
chat that used the template. It had no per-session access setting and no
sandbox-side enforcement of a read-only intent.

### Decision

- Store a per-session `permission_mode` in session-manager with the values
  `read-only` and `workspace-write`. Existing sessions receive the
  `workspace-write` default through migration
  `20261230010000_session_permission_mode.sql`. Add `SetPermission` to the
  session contract and `SetSessionPermission` to the runtime contract.
- The composer shows **Read Only** and **Project Write**. New chats choose the
  mode before creation; active chats can switch it. The switch is disabled
  during a turn and after the chat ends. The frontend reads an older session's
  record with `GET /api/sessions/:id` when the loaded session page does not
  contain it, so a deep link does not show a misleading default.
- Read Only exposes only inspection tools: the runtime removes write, edit,
  and bash from the template-allowed tools. Bash is disabled entirely rather
  than classifying commands because the workspace execution path has no
  read-only process mount. Project Write preserves the existing read, write,
  edit, and bash behavior. The runtime injects the active mode as a
  request-time `fileAccess` system section so the model knows when tools are
  unavailable or restored.
- Enforcement is layered. The runtime recomputes the model-facing tool set on
  every live switch, and sandbox-manager rejects write, edit, and bash tool
  requests that carry `permission_mode=read-only` before touching the
  sandbox. A failed switch surfaces in the composer rather than silently
  changing state.
- The gateway applies a switch to the live runtime before persisting the
  durable value; if persistence fails it attempts to restore the previous live
  value. A turn in progress refuses the switch, and an ended session refuses
  it. Resume reads the durable value back and passes it to the runtime; legacy
  empty values mean `workspace-write`.
- The permission contract is additive in proto `v0.15.1`. The session list and
  single-session response include `permission_mode`; `PATCH
  /api/sessions/:id/permission` switches it. No separate transcript context
  record is written; the mode is session metadata, and the resulting
  tool-definition record plus the composer chip show its effect.
- `managed-agents-cli` mirrors the create/list/info/switch surface:
  `sessions create --permission`, the `PERMISSION` column in `sessions list`,
  `sessions info <id>`, `sessions permission <id> <mode>`, and `chat
  --permission` when it creates a session. The mode is validated client-side
  as well as by the API; `--permission` with `--session` is rejected.

### Consequences

Read Only is intentionally more restrictive than DSH's read-only sandbox
because it disables shell commands rather than exposing a command classifier.
A user can switch to Project Write when commands are needed. Existing chats
keep their behavior and appear as Project Write. A model-facing tool change is
not only UI state: the runtime tool list and the sandbox manager both enforce
it, and an in-progress turn cannot have its tools changed mid-call. Users with
the feature disabled or with legacy clients keep the previous behavior through
the `workspace-write` default. The runtime, backend, session-manager, and
sandbox contracts must be upgraded together; the migration must be applied
before the new services start.

### Related work

- [Chat workspace requirements](prd.md#chat-workspace-presentation)
- [Transcript and context design](design.md#problem-and-goals)
- [Delivery verification](delivery.md)
