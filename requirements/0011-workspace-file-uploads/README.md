# 0011: Upload files and folders into a project

Status: Implementing (first-release browser and gateway flow implemented)

## Goal

Let a signed-in user attach local files or a folder from the chat composer.
The selected project's agent can read the imported files, and the existing
workspace lifecycle saves and restores them alongside other project files.

## Scope

The first release adds a composer menu, multiple-file and folder selection,
upload progress, removal and retry, and bounded import into the selected
project. It supports new chats and existing Project Write chats behind the
`VITE_WORKSPACE_UPLOADS` deployment flag. Folder structure is preserved for
selected files. Native model attachments, inline previews, empty folders,
uploads detached from a chat turn, and CLI parity are follow-ups.

## Documents

- [Design](design.md)
- [Delivery plan](delivery.md)
- [Proposed decisions](decisions.md)
- [Existing sandbox and project requirements](../0009-sandbox-console/README.md)

## Affected repositories

- `managed-agents-frontend` owns the composer queue, progress, removal/retry,
  and attachment display.
- `managed-agents-backend` owns upload authentication and chat submission
  orchestration, and proxies the staging service.
- `sandbox-manager` owns the internal staging service, safe import, and
  project file lifecycle.
- `protos` adds `runtime.v1.ProjectAttachment` and `ChatRequest.attachments`
  in `v0.17.0`; `agent-runtime` carries attachment metadata through chat
  execution and durable history. `session-manager` stores the JSON payload
  unchanged.
- `polyagent-deploy` and `managed-agents-docs` cover local verification,
  flags, and operations.
