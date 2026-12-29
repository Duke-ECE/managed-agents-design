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

- [PRD parameter catalog](prd.md#administrator-policy-parameters)
