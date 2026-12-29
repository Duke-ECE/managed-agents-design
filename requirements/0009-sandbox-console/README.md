# 0009: PolyAgent sandbox console

Status: Implementing

Created: 2026-12-28

## Goal

Add a PolyAgent Sandbox tab so users can see and control their session's isolated execution environment without exposing provider credentials.

## Scope

The user accepted manager-controlled idle deep sleep, same-instance resume, and OSS archival before final destruction. All lifecycle tuning parameters must be editable in the backend Sandbox administration screen. Implement local workspace execution, file restore/export, owner controls, and administrator policy management on top of the [Alibaba local pilot](../0008-aliyun-sandbox/README.md). Development has started with timing policy validation and a side-effect-free lifecycle planner. The scheduler, persistence, OSS pipeline, contracts and UI remain pending; existing pilot settings remain unchanged until verified rollout.

Excluded: direct OSS workspace mounting, independent provider snapshots, application management of provider-automatic shallow sleep, multi-writer workspaces, and production rollout. Detailed contracts and proposed parameter bounds still require review.

## Documents

- [Design](design.md)
- [Product requirements and parameter catalog](prd.md)
- [Delivery](delivery.md)
- [Decisions](decisions.md)

## Affected repositories

- managed-agents-frontend: Sandbox tab and responsive interaction states.
- managed-agents-backend: authenticated owner-scoped HTTP operations.
- sandbox-manager: authoritative lifecycle and provider state.
- protos: additive contracts if existing APIs cannot support the UI.
- agent-runtime: consistent behavior when a sandbox is released or expires.
- managed-agents-docs and polyagent-deploy: operating guidance and opt-in configuration.
