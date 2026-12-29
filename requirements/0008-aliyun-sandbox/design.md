# Technical Design

Status: Proposed

## Problem and goals

The current v3 implementation depends on CubeSandbox and the binary always
initializes Kubernetes. Alibaba mode must require neither service.

## Decisions and alternatives

Reuse the existing sessioncube.Client and Sandbox ports and sandbox.v3 contract.
Keep the historical package name for compatibility. Use Alibaba's documented
E2B-compatible Go SDK pinned to a version, not a neighboring checkout.

## Data model and contracts

One manager replica and one sandbox per session. Provider metadata identifies
both the deployment owner and session. Untracked owned instances block startup;
the initial pilot intentionally does not reconnect after a process restart.
Credentials stay in sandbox-manager; never forward Supabase or model keys.

## Execution and recovery

Opt-in Alibaba mode. No prewarming, automatic restart, TTL extension, or retries
of create. Default concurrency one and absolute instance lifetime 300 seconds.
Commands capped at 30 seconds. Explicit close destroys the instance. Failed
workspace initialization attempts cleanup with an independent bounded context.
The SDK reconnect endpoint renews/resumes instances, so this adapter caches only
handles it created and uses GET for existence checks. A restart with live owned
instances fails closed until TTL/cleanup. An uncertain create blocks all further
creates in the process. Shutdown uses provider TTL as cleanup fallback, not an
immediate cloud drain. The existing lost-session tombstone behavior remains a single-replica pilot;
durable bindings and multi-replica recovery are out of scope.

Service authentication uses a separate `SANDBOX_SERVICE_TOKEN` sent as
`authorization: Bearer ...` by the runtime and backend's dedicated sandbox
connection. No fallback to Supabase/model/session-manager credentials. Tokenless
clients remain supported for the legacy Cube pilot only; the Alibaba server
requires auth. Local mock tests must not read real credentials.

Deployment uses a separate Compose override plus an explicit `aliyun` profile.
Default Compose and its source lock remain unchanged. The override requires
three explicitly chosen compatible service images; it must not be combined with
the old pinned-source build override. No provider key reaches the runtime,
backend or frontend. No host sandbox port, Docker socket or host mounts.

## Verification

Test provider requests using local HTTP fixtures, lifecycle through gRPC, TTL
bounds, file limits, cleanup, ownership and invalid configuration. Run Go gates.
Live acceptance needs separate approval and a funded account, at most one
short-lived instance, followed by verification that no instance remains.

## Open questions

The authorized 2026-12-28 live smoke verified the built-in `base` template and
SDK command/file execution in `cn-hangzhou`; see delivery evidence. Network
policy enforcement and other templates remain unverified; the local staging
deployment has since verified outbound HTTPS to GitHub with default Internet
access enabled. A local browser pilot was subsequently activated and verified
under the explicit D005 CI exception; release/review and general rollout remain
pending.
