# 0008: Alibaba Cloud sandbox adapter

Status: Implementing

Created: 2026-12-28

## Goal

Use Alibaba Cloud Agent Sandbox Express as PolyAgent's isolated tool execution
provider while keeping the agent loop in the existing runtime.

## Scope

Implement a provider adapter behind sandbox.v3, with bounded sessions and TTL,
offline tests, and explicit opt-in deployment. The user subsequently authorized
bounded paid cloud smoke testing (D004); production rollout, persistent volumes,
and Kubernetes provisioning remain out of scope.

## Documents

- [Design](design.md)
- [Delivery](delivery.md)
- [Decisions](decisions.md)

## Affected repositories

- [sandbox-manager](https://github.com/Duke-ECE/sandbox-manager): provider and startup.
- polyagent-deploy (private): future opt-in local deployment configuration.
- agent-runtime and gateway: authenticated integration before activation.
- managed-agents-docs: service guide before rollout.
