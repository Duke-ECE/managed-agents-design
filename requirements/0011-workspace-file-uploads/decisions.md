# Decision log

## D001: Import attachments as project files

Status: Accepted

Files live with the selected project and use the existing workspace save,
release, and restore flow. A chat retains structured references to files
attached to a turn. The agent receives sandbox paths and uses its file
tools to inspect bytes.

## D002: Stage uploads before allocating compute

Status: Accepted

Stream uploaded bytes through the authenticated gateway into private OSS
staging. Bind the batch to a session and project on Send. Import under the
manager's workspace lease before starting the model turn. This keeps
draft uploads and status checks outside the sandbox's paid runtime.

## D003: Preserve folder hierarchy within an isolated directory

Status: Accepted

Import each batch into its own no-overwrite directory. Preserve validated
relative paths for real files. Keep archive extraction and empty-directory
support out of the first release.

## D004: Manager-hosted staging service behind the gateway

Status: Accepted

Date: 2026-12-30

### Context

The original proposal had the gateway own a durable staging store and an
internal sandbox-manager RPC for import. The first implementation needed the
workspace lease and provider write path to remain in sandbox-manager and
needed a simple, testable transfer path without adding a new database table.

### Decision

The sandbox-manager runs a private HTTP staging service (port 50054) for the
first release. The authenticated gateway proxies `/api/uploads*` to it using a
dedicated `WORKSPACE_UPLOAD_TOKEN` and the authenticated owner header. Staging
metadata is stored under `WORKSPACE_UPLOAD_STATE_DIR`; blob bytes use the
existing OSS bucket under the workspace prefix's `incoming/` area. Import is
`POST /internal/uploads/:batch/import`. The browser never receives the token,
owner header, OSS credentials, or file bytes from the gateway.

### Consequences

The manager remains the owner of import, lease, and workspace lifecycle. The
gateway still owns browser authentication and chat orchestration. Batch
metadata is local to one manager volume, so this first release requires a
single manager replica; moving to shared metadata is a prerequisite for
multi-replica deployment. Moving the internal import path to gRPC remains a
future option.

### Related work

- [Storage and execution](design.md#storage-and-execution)
- [Known limitations](design.md#known-limitations)

## D005: Size limits follow the workspace archive

Status: Accepted

Date: 2026-12-30

### Context

The proposal listed 20 MiB per file. The current workspace archive's
`MaxFileBytes` is 1 MiB (100 MiB total, 10,000 files), so a larger imported
file could be accepted at staging and then fail the project's normal save or
restore path.

### Decision

Use 1 MiB per file, 100 MiB per batch, 200 files, and a 24-hour staging TTL.
Also enforce five unfinished batches and 100 retained batches / 500 MiB per
owner, and check the resulting workspace file count and size at import.

### Consequences

The feature works with the current archive format without silently losing
files during save/release. Raising the per-file limit requires an archive
limit change and a corresponding update to the upload limit and UI copy.

### Related work

- [Limits and validation](design.md#limits-and-validation)

## D006: Structured attachment metadata in the chat contract

Status: Accepted

Date: 2026-12-30

### Context

An intermediate implementation carried attachment paths inside the chat
content JSON behind a hidden gRPC metadata flag. That made old runtimes visible
as chat text and required every consumer to understand an undocumented
envelope.

### Decision

Add `runtime.v1.ProjectAttachment {name, path, size}` and
`ChatRequest.attachments` in protos `v0.17.0` (additive). The gateway imports
the staged batch before opening the SSE stream and sends the metadata as a
typed request field. The runtime appends JSON file references to the model
prompt and records the metadata on the user transcript payload; the message
text remains separate for title generation and display. The web UI renders
file chips in Chat and Trajectory and preserves older transcripts without
attachment data.

### Consequences

Clients that do not upload files are unaffected and may omit the field.
A gateway deployed before its runtime can send the new field only when the
upload flag is enabled; enable uploads after both services are updated. The
attachment list is bounded by the batch limits and is never used for
authorization; the gateway re-checks the owner, session, and permission.

### Related work

- [Implemented contracts](design.md#implemented-contracts)
- Protos `v0.17.0` (`4a923bc`)
