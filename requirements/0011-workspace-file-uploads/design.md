# Technical design

Status: Implementing (first-release composer, staging, import, and attachment contract implemented)

## Composer behavior

The upload UI is behind `VITE_WORKSPACE_UPLOADS=1` and shared workspaces
(`VITE_WORKSPACE_LIFECYCLE=1` and `VITE_WORKSPACE_SHARING=1`). A `+` button
sits on the left of the composer toolbar, beside the Agent, Project, and
Permission controls. Its menu contains **Upload files** and **Upload folder**.
The queue above the message input shows the selected root folder when present,
file count, total size, per-file state and upload percentage, plus remove,
remove-all, and retry-failed controls.

Use separate native file inputs for multiple files and folder selection.
Use `webkitdirectory` and the returned relative paths for folder uploads.
Preserve the selected root folder and nested file paths. [MDN directory picker reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/webkitdirectory)

Selecting or uploading files does not create a workspace or start a sandbox.
On Send, the gateway binds the upload to the session's selected project and
imports it before the model turn starts. A shared project exposes the imported
files to its other sessions. The UI labels the destination as a project rather
than a private chat attachment.

On Read Only or ended chats, the button is disabled with an explanation and
the server enforces the same rule. A user may stage files in a new Project
Write draft and remove them before sending. A textless turn with ready files
uses `List the uploaded project files.` as its prompt. If the pre-stream import
fails, the server returns an error before the SSE stream opens, the optimistic
turn is dropped, and the composer keeps the draft and staged files for retry.
Adding more files to an unfinished selection cancels the unbound batch and
recreates it with the combined manifest; retrying a failed transfer reuses the
same batch and item unless the batch is gone or bound.

## Storage and execution

```mermaid
flowchart LR
    A[Select files or a folder] --> B[Authenticated gateway]
    B --> C[Private staging service and OSS incoming prefix]
    C --> D[Send chat]
    D --> E[Bind upload to session and project]
    E --> F[Sandbox manager imports into workspace]
    F --> G[Runtime receives structured attachment metadata and starts the turn]
    F --> H[Existing save and release archives the project]
```

The gateway authenticates the browser JWT and proxies `POST/GET/PUT/DELETE
/api/uploads*` to the sandbox-manager's internal staging HTTP service on its
private network. The manager service authenticates the gateway's dedicated
`WORKSPACE_UPLOAD_TOKEN` and owner header; those credentials never reach the
browser. The backend therefore owns upload authorization and chat
orchestration, while the sandbox-manager owns staging storage and import. This
first release keeps per-owner batch metadata as files under
`WORKSPACE_UPLOAD_STATE_DIR` (a persistent volume in local Compose); it
requires one sandbox-manager replica. Moving staging metadata to shared
storage is required before running multiple manager replicas.

Use the existing private OSS bucket with a dedicated `incoming/` prefix
(`<workspace-prefix>incoming/<owner>/<batch>/<item>`), separate from committed
workspace archives. Bytes stream through the gateway and manager with
1 MiB per-file request bounds. Per-file uploads are independent so an
interrupted transfer retries without resending the folder. Staging metadata is
swept hourly; an unsent batch can be deleted, while a batch bound to a session
cannot be cancelled and expires naturally.

Import into `/workspace/uploads/<batch-id>/`, preserving relative paths.
The manager acquires the workspace task lease through the existing controller
(`Begin`/`Execute`/`End`), restores a saved project when needed, and stages
bytes under a private temporary directory on the same filesystem. It verifies
the complete manifest (path, size, SHA-256), then publishes the directory with
Linux `renameat2(RENAME_NOREPLACE)`. A retry that finds the target directory
already matching the manifest treats it as the completed import rather than
overwriting it. All paths and sizes are validated again at import; absolute
paths, parent traversal, duplicate canonical paths, links, `.git`, and unsafe
names are rejected. The provider's sandbox writer is used only beneath the
trusted workspace root. A successful import runs inside the workspace
controller, so the existing dirty/archive flow saves and restores the files.
An import failure leaves no partially published batch directory and returns a
retryable error.

An imported batch marks the workspace dirty. **Imported** means the agent can
access the files. **Saved** means the existing workspace archive completed.
Keep staging bytes for retries until the archive commits or until the staging
TTL expires. Staging bytes currently remain until the 24-hour TTL expires; an
archive commit does not eagerly remove them. Use the existing archive flow on
explicit save/release or scheduled archive. Polling upload status does not
extend sandbox lifetime.

## Implemented contracts

| Interface | Purpose |
| --- | --- |
| `POST /api/uploads` | Create an owner-scoped batch from `{files:[{path,size}]}`. Return opaque batch and item IDs with uploaded state. |
| `PUT /api/uploads/:id/files/:fileID` | Stream one file (1 MiB maximum) and verify actual size and SHA-256 before marking it staged. |
| `GET /api/uploads/:id` | Return file-level progress and expiry state. |
| `DELETE /api/uploads/:id` | Remove an unbound batch and its staged objects; a bound batch returns `409`. |
| Chat submission | Accept optional `upload_batch_id`. Resolve owner, session, current permission, and project on the server, import before opening the stream, then pass structured attachments. |
| Internal manager import | `POST /internal/uploads/:batch/import` with the owner header and dedicated gateway token; imports under the workspace lease. |
| Runtime and transcript contract | `runtime.v1.ProjectAttachment {name, path, size}` in `ChatRequest.attachments` (protos `v0.17.0`); transcript user payload stores the same structured list. |

The model receives the resolved sandbox paths and file metadata as JSON file references;
it can read content using the configured tools. The gateway keeps file bytes,
temporary OSS references, and credential material out of the chat payload.
The user's message text remains its own field, so title generation, search,
and legacy clients never see attachment internals as chat text. Existing
requests and transcripts without attachments render unchanged.

Use owner identity from authentication. A client's project ID, file path,
permission, and upload status never grant access. Bind a staged batch to
one session and project with a conditional state change. Repeated import of
the same batch resolves to the same files. Keep the current chat retry
semantics and avoid automatically resending a model turn when its outcome is
uncertain. An attachment import failure before the SSE stream is treated as
not-a-turn by the browser (the draft is preserved); an SSE or post-turn
failure keeps the existing chat retry semantics.

## Limits and validation

Release limits are 1 MiB per file (matching the current workspace archive's
`MaxFileBytes`), 100 MiB per batch, 200 files, a 24-hour TTL, five unfinished
batches per owner, and 100 retained batches / 500 MiB per owner. Import also
rejects a batch when the resulting workspace would exceed 10,000 files or
100 MiB. The 20 MiB-per-file proposal was reduced because the archive flow
cannot persist a larger file; a future archive limit increase must update this
limit with the archive change.

Normalize and validate relative paths at the gateway and again at the
manager/importer. Reject absolute paths, parent traversal, duplicate canonical
paths, links, special entries, empty or unsafe names, `.git`, and files that
conflict with a directory path. Give each batch its own directory and treat
content as bytes. An uploaded archive is a file in the first release. The
upload flow does not extract archives or execute uploaded content. Avoid file
contents and credentials in logs.

## Verification

1. Upload several files and a folder with nested files. Verify names and
   contents through the agent's tools in a new and an existing project.
2. Confirm selection, staged transfer, cancellation, and status polling do
   not start a sandbox. Confirm Send uses the correct project.
3. With two sessions sharing a project, import from one and read the files
   from the other. Save, release, recreate, and verify the archived bytes.
4. Test missing files, retry after a broken transfer, duplicate Send, a
   concurrent save, restart during import, quota exhaustion, and a rejected
   stale lease. No partial directory may become visible to the agent.
5. Test foreign batch IDs, Read Only and ended sessions, traversal,
   conflicting normalized paths, and sizes beyond each limit.
6. Check the keyboard-accessible menu, phone-width layout, multipart
   failures, removal before Send, and older chat history rendering.

Automated tests cover the manager staging/import lease and shared-project
save/restore path, foreign-owner access, path traversal, incomplete uploads,
and backend authorization/import/structured attachments. Local browser and
stack verification is recorded in [delivery.md](delivery.md).

## Known limitations

- Staging metadata is on one sandbox-manager's local volume; multi-replica
  deployment needs shared metadata and consistent batch lookup.
- The 1 MiB per-file limit is tied to the workspace archive limit.
- Adding or removing files in an unfinished selection re-uploads the remaining
  files because a manifest cannot be extended in place.
- Concurrent save/restart/quota/stale-lease acceptance and a bounded Alibaba
  upload/import smoke test remain to be recorded before a production rollout.
- Native model attachments, file preview, archive extraction, CLI/SDK upload
  parity, and project-level file management are out of the first release.