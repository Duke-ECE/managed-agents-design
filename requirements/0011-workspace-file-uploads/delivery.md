# Delivery plan

Status: Implementing (first-release browser, staging, import, and attachment flow implemented and locally verified)

## Work by repository

- **protos** commit `4a923bc`, tag `v0.17.0`: additive
  `runtime.v1.ProjectAttachment {name, path, size}` and
  `ChatRequest.attachments`. `buf lint`, `buf generate`, and `go test ./...`
  passed; the tag is published on origin.
- **managed-agents-backend** commit `10d16d4`: owner-authenticated
  `/api/uploads*` proxy to the manager's private staging service, optional
  `upload_batch_id` on chat submission, active `workspace-write` enforcement,
  import before the SSE stream opens, and structured `ChatRequest.attachments`
  in protos `v0.17.0`. Added upload proxy/auth/conflict/attachment tests.
- **agent-runtime** commit `06a5c50`: consumes structured attachments, passes
  resolved file references to the model without changing the chat text,
  persists `{name,path,size}` on the user transcript record, and restores
  structured or legacy attachment data during hydration. Tests cover live
  attachments, transcript persistence, and normalization.
- **sandbox-manager** commit `d1150e6`: private `:50054` staging service with
  a dedicated gateway token and owner header, local metadata volume, OSS
  `incoming/` prefix, owner quotas, hourly expiry, and lease-fenced import
  with digest/size verification and no-overwrite publication. Added the
  manager integration test and the image's upload-state directory.
- **managed-agents-frontend** commit `40ea1e1`: gated composer upload menu,
  multi-file/folder selection, per-file progress, remove/remove-all/retry,
  permission-aware disabling, import-error draft retention, `upload_batch_id`
  send, and attachment chips in Chat and Trajectory (including history).
- **managed-agents-docs** commit `5208ff8`: service, architecture, deployment,
  operator, and changelog documentation.
- **polyagent-deploy** commit `25018e0`: local Compose upload flags, token,
  URL, state volume, and web build flag.
- **managed-agents-design**: this requirement, design/decisions, and delivery
  record.

## Configuration and rollout

Enable uploads only after backend, runtime, and sandbox-manager images include
the `v0.17.0` contract. Required configuration:

- `WORKSPACE_UPLOAD_TOKEN` on the sandbox-manager and backend (same secret,
  at least 24 characters).
- `WORKSPACE_UPLOAD_URL` on the backend (local Compose:
  `http://sandbox-manager:50054`).
- `WORKSPACE_UPLOAD_STATE_DIR` on the sandbox-manager, backed by persistent
  storage (`/var/lib/polyagent/uploads` in local Compose).
- `VITE_WORKSPACE_UPLOADS=1` for the web build, with shared workspaces
  enabled.

When the token/URL are unset, `/api/uploads*` answers `503` and chat without
`upload_batch_id` is unchanged. The upload UI is gated on the web flag. This
release requires one sandbox-manager replica because batch metadata is local;
disabling the flag stops new uploads while imported project files remain under
the existing archive lifecycle. Staged bytes expire from the `incoming/` OSS
prefix by the 24-hour staging TTL. No database migration is required.

## Verification

- **protos**: `buf lint`, `buf generate`, `go test ./...` passed.
- **backend**: `go vet ./...` and `go test ./...` passed, including the new
  `uploads_test.go` coverage for the proxy, owner header, read-only/ended
  rejection, import conflict before chat, default text, and structured
  attachment handoff.
- **agent-runtime**: `npm test` passed (106 tests).
- **sandbox-manager**: `go test ./internal/workspaceupload
  ./internal/sessioncube ./internal/infrastructure/aliyun
  ./internal/infrastructure/memory` and `go build ./...` passed. The manager
  integration test covers staging without sandbox allocation, foreign-owner
  isolation, incomplete uploads, traversal rejection, import, shared-project
  reads, and save/release/recreate.
- **frontend**: `npx tsc -b`, 47 Node tests, and `npm run build` passed.
- **docs**: `npm run docs:build` passed.
- **deployment**: `polyagent-deploy/make verify` passed (106 runtime tests,
  shared SSE fixture through Web/SDK/CLI, backend/session/sandbox suites).
- **Local stack**: web, backend, runtime, and sandbox-manager images were
  rebuilt with the new sources; all containers stayed healthy.
- **Live staging API**: against the local stack, a batch was created, files
  uploaded, a different body for an already-staged item returned `409`, status
  reconciliation showed uploaded files, and deletion returned `204` followed by
  `404`; no sandbox was started for staging. The unbound test batch was removed.
- **Browser UI (real stack)**: at 1440 px and 390 px the upload menu, multi-file
  and nested-folder selection (relative paths preserved), ready/progress state,
  remove-all, retry after a simulated `503`, Read Only disabled state with
  explanation, and no horizontal overflow or console errors were verified.
- **Real chain**: a temporary session was created in the existing project
  `40b7c161-...`; a 12-byte file was staged and sent from the browser, the
  agent read `hello upload` through the sandbox tool path, the user bubble
  showed the file chip, and reloading preserved the text and chip. A follow-up
  bash turn verified `GONE` after removing the imported batch, and the
  temporary session was purged. The imported directory was removed; bound
  staging metadata for the smoke test expires under the normal 24-hour TTL.
- **Preview UI flow**: with the local preview flag, staged files sent with the
  default prompt, composer clearing, Chat/Trajectory chips, reload persistence,
  and a new-chat upload were verified.

## Remaining verification and limitations

- Concurrent save, restart during import, quota exhaustion, duplicate Send,
  and stale-lease acceptance are not yet automated; the manager test covers
  the core lease/import path.
- No bounded production Alibaba/OSS live upload smoke was performed.
- Batch metadata requires a single sandbox-manager replica in this release.
- The per-file limit is 1 MiB because the workspace archive's per-file limit is
  1 MiB; raising it requires changing the archive limits as well.
- Adding/removing files in an unfinished selection re-uploads the remaining
  files because a staged manifest cannot be extended in place.
- CLI/SDK upload parity, file preview, archive extraction, empty folders, and
  project-level file management remain out of scope.
