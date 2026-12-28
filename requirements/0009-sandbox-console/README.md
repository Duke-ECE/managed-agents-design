# 0009: PolyAgent sandbox console

Status: Draft

Created: 2026-12-28

## Goal

Add a PolyAgent Sandbox tab so users can see and control their session's isolated execution environment without exposing provider credentials.

## Scope

Plan status visibility, explicit lifecycle controls, tool results, and bounded cost controls on top of the [Alibaba local pilot](../0008-aliyun-sandbox/README.md). Implementation starts in a subsequent development session. Production rollout, arbitrary cloud administration, pause/resume, and persistent volumes are excluded from the first iteration.

## Documents

- [Design](design.md)
- [Delivery](delivery.md)
- [Decisions](decisions.md)

## Affected repositories

- managed-agents-frontend: Sandbox tab and responsive interaction states.
- managed-agents-backend: authenticated owner-scoped HTTP operations.
- sandbox-manager: authoritative lifecycle and provider state.
- protos: additive contracts if existing APIs cannot support the UI.
- agent-runtime: consistent behavior when a sandbox is released or expires.
- managed-agents-docs and polyagent-deploy: operating guidance and opt-in configuration.
