# 0009: PolyAgent sandbox console

Status: Implementing (user-scoped Sandbox usage and policy, D004)

Created: 2026-12-28

## Goal

Add a PolyAgent Sandbox tab so users can see and control their session's isolated execution environment without exposing provider credentials.

## Scope

The user accepted manager-controlled idle deep sleep, same-instance resume, and OSS archival before final destruction. D004 replaces the administrator-only Sandbox screen: every signed-in user sees and operates their own sandbox usage and policy, while the admin role is limited to account management and platform LLM provider management. Deployment-wide capacity, provider leases, archive timeouts, quotas and user-policy bounds are deployment configuration. Implement local workspace execution, file restore/export, owner controls, and owner-scoped usage/policy on top of the [Alibaba local pilot](../0008-aliyun-sandbox/README.md). Development has started with timing policy validation and a side-effect-free lifecycle planner. The scheduler, persistence, OSS pipeline, contracts and UI remain pending; existing pilot settings remain unchanged until verified rollout.

Excluded: direct OSS workspace mounting, independent provider snapshots, application management of provider-automatic shallow sleep, multi-writer workspaces, and production rollout. Detailed contracts and proposed parameter bounds still require review.

## Documents

- [Design](design.md)
- [Product requirements and parameter catalog](prd.md)
- [Delivery](delivery.md)
- [Decisions](decisions.md)

## Affected repositories

- managed-agents-frontend: Sandbox tab and responsive interaction states.
- managed-agents-backend: authenticated owner-scoped HTTP operations.
- managed-agents-cli: owner-scoped sandbox list and policy commands; no administrator sandbox inventory/policy commands.
- sandbox-manager: authoritative lifecycle and provider state.
- protos: additive contracts if existing APIs cannot support the UI.
- agent-runtime: consistent behavior when a sandbox is released or expires.
- managed-agents-docs and polyagent-deploy: operating guidance and opt-in configuration.
