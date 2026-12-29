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
