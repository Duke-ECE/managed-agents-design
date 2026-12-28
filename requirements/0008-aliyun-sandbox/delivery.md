# Delivery Plan

Status: Local browser-to-Alibaba pilot verified under explicit CI exception; release and production rollout pending

## Work by repository

1. sandbox-manager: Alibaba adapter, standalone startup, mandatory v3 auth,
   local HTTP/TCP tests and README implemented.
2. Runtime/gateway: sandbox-only bearer metadata implemented and locally tested;
   existing tokenless Cube behavior preserved. No unauthenticated retry.
3. Deployment/docs: explicit opt-in Compose override, fixture-only tests, CI
   validation and un-deployed pilot documentation implemented. Not published.

## Pull requests and versions

Local sandbox-manager worktree: `sandbox-manager-aliyun`, branch
`feat/aliyun-sandbox`, based on `e8205cc`. No release or PR yet.

Additional local worktrees:

- `agent-runtime-aliyun`, `feat/aliyun-sandbox-auth`, based on the deployment's
  locked runtime `d33ff0ae59afcb5c04866fa91a2b1cde56cb170d`.
- `managed-agents-backend-aliyun`, `feat/aliyun-sandbox-auth`, based on locked
  backend `26e5600a6bfb17676321838f592e2fa8a92166d7`.
- `managed-agents-docs-aliyun`, `docs/aliyun-sandbox-pilot`, based on `df93040`.
- Existing private `polyagent-deploy` checkout: configuration-only changes;
  `sources.lock.json` and default `compose.yaml` unchanged.

## Verification

2026-12-28, Go 1.25.7:

- `GOTOOLCHAIN=local go test ./...`: passed.
- `GOTOOLCHAIN=local go vet ./...`: passed.
- `GOTOOLCHAIN=local go build -buildvcs=false ./...`: passed.
- `GOTOOLCHAIN=local go test -race ./internal/infrastructure/aliyun ./internal/sessioncube ./internal/transport/grpc ./test`: passed.
- `./scripts/check.sh` and `git diff --check`: passed.
- The normal `go build ./...` fails while obtaining VCS status: `go build -x`
  invokes Git from `/home/lea/prj` rather than this worktree. Disabling build
  stamping verifies compilation without modifying global Git configuration.
- Red/green evidence: missing adapter/assembly/auth symbols failed before
  implementation; command timeout initially failed `killed=false`; uncertain
  create initially issued two requests instead of one. Both behavioral tests
  pass after implementation.
- Provider tests cover creation options, no renewal requests, initialization
  cleanup, nonzero command results, binary files, bounded reads, owner filtering,
  restart fail-closed behavior, timeout cleanup and sanitized errors.
- TCP integration covers authenticated Ensure/Write/Edit/Read/Close, one-session
  quota, traversal rejection and oversized writes. Unary and streaming RPCs
  reject missing/wrong internal tokens.
- Original sandbox-manager checkout remained clean. No cloud credentials were
  loaded and no real Alibaba resource requests were made.

Second-phase verification (2026-12-28):

- Runtime: TypeScript build passed; all 81 tests passed. The explicit
  `node --test --test-force-exit --test-timeout=20000 'dist/test/*.test.js'` rerun
  exited successfully. The original `npm test` log also reports 81 passes;
  the enclosing shell exited 1 because the subsequent zero-match `rg npmmirror`
  check returned 1, not because tests failed. No lockfile mirror entries found.
- Runtime new tests initially failed on missing token config/constructor support;
  now ensure, execute and close authenticate against a local gRPC boundary.
  Wrong tokens are denied without tool execution or fallback.
- Backend: `GOTOOLCHAIN=local go test ./...`, `go vet ./...`,
  `go build -buildvcs=false ./...`, `./scripts/check.sh` passed.
  `go test -race ./cmd/server ./test` passed. New TCP tests verify correct/wrong
  tokens, legacy no-token behavior and removal of inherited caller authorization.
- Deploy: all 7 Python tests passed with Windows Docker CLI via
  `POLYAGENT_DOCKER`; CLI only executed `compose config`. The opt-in configuration
  test failed before the override existed, then passed. Tests verify default-off
  behavior even with a configured key, secret distribution, no manager port or
  host mounts, separate image requirements, health dependencies and fail-closed
  missing configuration. No Docker daemon changes.
- Docs: `npm ci --no-audit --no-fund` and `npm run docs:build` passed.
- `git diff --check` passed in changed repositories. Original runtime/backend/docs
  checkouts remain untouched; implementation is in independent worktrees.

## Migration, rollout, and rollback

### Local image verification (2026-12-28)

All three images built successfully from the feature worktrees listed above,
including their uncommitted implementation changes. These are local test
artifacts, not reproducible released source versions. Source-only tar contexts
excluded Git metadata, local dependencies and environment files. Images are
`linux/amd64`; macOS ARM compatibility was not tested.

Common tag: `aliyun-local-20261228-01`.

| Local image | Docker image ID |
| --- | --- |
| `polyagent-local/sandbox-manager` | `sha256:1f01e67ba9c2631de582943ba16ee5098e82552a0c6b903b1207d58fa94d3011` |
| `polyagent-local/runtime` | `sha256:92f2b97f5b76328bc6eaee95bcb4255b9eff7a69d0bb46e0abf7fe1f359f420b` |
| `polyagent-local/backend` | `sha256:aca16f15bfff13d4994c88be7e394026d857343b82114b61ebd17f9b39c57e15` |

Smoke containers used `--network none`, no published ports and no credentials:

- Manager in Alibaba mode exited 1 with the expected missing-key error. This
  verifies fail-closed configuration, not successful cloud-backed startup.
- Runtime started and accepted a TCP connection on port 50052. This is a
  listener check, not an end-to-end model/tool test.
- Backend `/api/health` returned `{"status":"ok"}`. Dependency integration and
  authenticated requests were not exercised by this isolated check.
- All temporary smoke containers were stopped and removed after testing.
- Runtime npm install/prune reported 4 dependency vulnerabilities (3 high,
  1 moderate). Detailed triage/remediation remains a pre-release gate; no
  automatic dependency upgrades were made.

No real Alibaba API calls, sandbox instances, image publication, real environment
file edits or activation of the optional Compose override occurred.

### Authorized live verification and routing correction (2026-12-28)

The user funded the account and authorized real sandbox iteration (D004).
`TestAlibabaLiveLifecycle` uses the actual `alibabaServer` assembly, loopback TCP
gRPC, a generated internal bearer token and only the sandbox key selected from
the local environment file. Other database/model keys are not passed to the test.
Normal runs skip this test; it requires `POLYAGENT_ALI_LIVE_TEST=1` and never
retries creation automatically.

- Attempts 1 and 2 failed during workspace initialization. The instrumented
  second attempt showed create HTTP 201, MakeDir HTTP 400, cleanup HTTP 204,
  then a successful empty owned-instance check. Each run cleaned up before retry.
- Root cause: the fixed shared E2B sandbox gateway was not an appropriate
  Alibaba data-plane route. Added `TestAlibabaDataPlaneUsesInstanceHost` and
  observed failure for all three RPC/command/file host assertions before fixing.
- A transport adapter now validates the sandbox ID and routes data-plane calls
  to `49983-<id>.<region>.sandbox.aliyuncs.com`. It retains fixed regional routing,
  ignores ambient E2B endpoints, keeps the control API key off the data plane,
  and preserves the instance access token. Redirect refusal remains unchanged.
- Attempt 3 passed in 11.96 seconds: unauthenticated RPC denied; instance ready;
  bash returned exactly `polyagent-aliyun-ok`; write/edit/read returned the
  expected file contents; delete HTTP 204; no owned instances remained.
- Three sequential short-lived instances total, never more than one at a time.
  Built-in `base`, `cn-hangzhou`, owner `polyagent-local-smoke`, 300-second TTL,
  10-second requested command timeout. Usage is billable; no invoice amount
  or confirmed Internet policy enforcement is claimed.
- After the fix: full `go test ./...`, `go vet ./...`,
  `go build -buildvcs=false ./...`, `./scripts/check.sh`, and race tests for the
  adapter, server assembly and integration packages passed with Go 1.25.7.
- New local manager image: `polyagent-local/sandbox-manager:aliyun-local-20261228-02`,
  ID `sha256:77b9782ae1ede24c936145dd627ce8d697df953393e34ec2bd2025943b03dd27`,
  `linux/amd64`. Supersedes manager `-01` for future tests; runtime/backend
  `-01` images are unchanged. Live verification used the source assembly, not
  this new container image or browser/chat path.

No existing chat container, database, default Compose, source lock or local
environment file was changed. No commit, push or image publication occurred.
The documentation site build and whitespace checks passed after updating the
live-verification status. All four existing Compose services remained healthy.

No database migration or proto change. Current running Compose remains untouched
and tools disabled. The optional override is removable without modifying the
default deployment. Review/release and build compatible images before selecting
explicit ALI_RUNTIME_IMAGE, ALI_BACKEND_IMAGE and ALI_SANDBOX_IMAGE values.
Do not combine the new override with the old pinned-source build override.
Further cloud tests must remain explicitly authorized and cost-bounded.

## Outcome and deviations

### Local browser activation (2026-12-28, D005)

The user explicitly approved local activation using locally verified images,
without waiting for GitHub CI. This is not production release approval.

- Created ignored `.env.aliyun.local` at mode 0600 for image tags, region,
  template, stable owner `polyagent-local-chat` and a separate generated internal
  token. The existing `.env.local` and its cloud key were not changed.
- Ran all seven deployment tests and `compose config --quiet` successfully.
- Loaded `.env.local` then `.env.aliyun.local` with `compose.yaml` plus
  `compose.aliyun.yaml` and the `aliyun` profile. Recreated runtime/backend with
  their `-01` images; added manager `-02`. Existing web/session containers were
  retained. All five services healthy, manager has no published host port.
- Used an isolated Playwright Chromium browser authenticated as the existing
  staging admin. Generated/verified a login link server-side without email or
  password changes; service-role credentials never entered browser storage.
- First disposable chat `sess-73656dd1f76b4af0` did not call a tool because the
  existing DeepSeek agent's prompt explicitly prohibited tools. Ended that chat
  and changed only that agent's `system_prompt`, preserving model/key/tools.
- New browser chat `sess-d35324ed27321244` emitted SSE `tool_call` with
  `bash` / `{"command":"pwd"}`, followed by `tool_result` with `ok:true` and
  output `/workspace\n`. The UI showed `shell > pwd Succeeded` and the answer.
  No alternative SDK-only path or simulated tool result was used.
- Ended the successful chat through the UI. Read-only cloud list returned
  HTTP 200, zero instances owned by this deployment, and no next page. Exactly
  one cloud instance was needed for this browser verification; the first chat
  performed no tool calls. No unrelated session was ended or purged.
- Reading the ended test's history returned HTTP 200, including `tool_call`
  and `tool_result` roles. Default source lock and Compose remain unchanged.
- Documentation build and whitespace checks passed. The isolated test login
  was revoked with local-session scope and its browser closed; other user
  browser sessions were not signed out.

The local pilot remains enabled for user testing. Start a new chat with the
DeepSeek test agent; end it after testing. The fixed 300-second lifetime is not
renewed, and an expired workspace requires a new chat. Default `make up` is a
tools-off rollback, not a pilot restart. Use both environment files for pilot
restart/stop commands; detailed instructions are in the private deploy README.

The manager lifecycle and one authenticated browser command are verified.
At the time of local activation, no source commit, push, image publication, or production rollout was performed.
The local images are not reviewed releases. No durable restart recovery or shutdown cloud drain
is claimed; instance TTL is the fallback. The SDK dependency is justified by
Alibaba's documented E2B support (include this justification in a future commit).

## End-of-day source publication (2026-12-28)

The user subsequently authorized committing and pushing today's work. Feature
branches and review PRs preserve the boundary against main-triggered production
deployment. No PR is merged and no registry image is published by this step.

| Repository | Commit | Review |
| --- | --- | --- |
| sandbox-manager | `487830f` | [PR 7](https://github.com/Duke-ECE/sandbox-manager/pull/7) |
| agent-runtime | `112e239` | [PR 8](https://github.com/Duke-ECE/agent-runtime/pull/8) |
| managed-agents-backend | `806b823` | [PR 8](https://github.com/Duke-ECE/managed-agents-backend/pull/8) |
| polyagent-deploy (private) | `3a55be1` | [PR 1](https://github.com/L-Rocket/polyagent-deploy/pull/1) |
| managed-agents-docs | `b627880` | [PR 13](https://github.com/Duke-ECE/managed-agents-docs/pull/13) |

Pre-push checks: both Go services passed test/vet/repository checks; runtime
build and standard `npm test` passed all 81 tests (approximately 31 seconds,
including retained timer delay). A separately bounded test run also passed 81.
Compose configuration tests passed all seven with Windows Docker access;
VitePress build passed. Restricted execution initially blocked local socket
tests; rerunning with loopback/Windows interoperability permissions passed.
Configured secret values were compared against staged source without printing
them; no match was found. Real `.env.local` and `.env.aliyun.local` remain ignored.

GitHub CI is separate from local verification; inspect linked PR checks before
merge. Existing runtime dependency advisories still need review before release.
Next iteration: [0009 PolyAgent sandbox console](../0009-sandbox-console/README.md).
No additional cloud instance was created during this publication step. Local
containers are left unchanged; the last cloud verification found zero owned
instances after cleanup, not a guarantee about future user-created sessions.
