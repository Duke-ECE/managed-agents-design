# 0010: Platform title-generation LLM provider

Status: Completed

Created: 2026-12-30

## Goal

Let an administrator configure, replace, or remove an optional platform LLM
provider used only for automatic chat titles, without changing a chat's own
model, credentials, transcript, or frozen session configuration.

## Scope

Included: a `purpose` column on `llm_providers` (existing rows remain chat
providers), a title-provider row that cannot become the chat default, an
admin-only read/save/remove API, an Admin → LLM Access form with a write-only
API key, backend resolution for new and resumed sessions, runtime `title_llm`
handling, and the additive `runtime.v1.CreateSessionRequest.title_llm`
contract in protos `v0.16.0`.

Excluded: deterministic title fallback, user-rename pinning, retitling or
title refresh, project naming, a general UI for the platform chat provider,
and changing the chat model's existing behavior. When configured, the title
provider is used for every automatic chat title, including chats with their own
model; whether to restrict it to platform-LLM members remains a product
question recorded in the design.

## Documents

- [Design](design.md)
- [Delivery](delivery.md)
- [Decisions](decisions.md)

## Affected repositories

- [protos](https://github.com/Duke-ECE/protos): additive `title_llm` field on
  `runtime.v1.CreateSessionRequest` (`v0.16.0`).
- [managed-agents-backend](https://github.com/Duke-ECE/managed-agents-backend):
  `purpose` migration, provider slice, admin API, and title-provider resolution
  for session creation and resume.
- [agent-runtime](https://github.com/Duke-ECE/agent-runtime): use `title_llm`
  only for automatic titles, retaining the session-model fallback.
- [managed-agents-frontend](https://github.com/Duke-ECE/managed-agents-frontend):
  Admin → LLM Access title-provider form.
- managed-agents-docs: service, architecture, deployment, and changelog
  documentation.
