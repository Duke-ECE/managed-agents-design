# Decision Log

## D001: Offline-first, opt-in Alibaba provider

Status: Superseded by [D004](#d004-authorized-bounded-live-verification)

Date: 2026-12-28

### Context

The user requested Alibaba compatibility without significant cloud expense and
has not funded the account. Existing local chat must remain available.

### Decision

Develop against mocked external boundaries only. Do not create cloud instances,
enable the running deployment, or copy credentials into source control.

### Consequences

Passing local tests is not live acceptance. Cloud execution remains unverified.

### Related work

- [Design](design.md)

- [Cube pilot](../0005-cubesandbox-integration/README.md)

## D002: Do not renew or resume through the SDK connect endpoint

Status: Accepted

Date: 2026-12-28

### Context

The pinned SDK's ConnectSandbox sends POST /sandboxes/{id}/connect with a
timeout and can resume an instance. This conflicts with the bounded-cost pilot.

### Decision

Cache created handles and check existence with GET. Reject startup when owned
instances cannot be attached without renewal. Do not claim restart recovery.

### Consequences

Wait for cleanup or expiry before restarting. New test sessions are required
after restart; durable tombstones and recovery remain future work.

### Related work

- [Design](design.md)

## D003: Separate internal token and explicit compatible images

Status: Accepted

Date: 2026-12-28

### Context

The default deployment is already working and its pinned clients do not send
sandbox authentication. A configured provider key must not enable spending.

### Decision

Add an optional sandbox-only internal token to both clients, with no change to
legacy tokenless Cube behavior. Keep the default Compose/source lock untouched.
Require a separate override/profile and three explicit compatible images.

### Consequences

Local code/config validation can complete without cloud resources or replacing
running containers. Image release/build and live acceptance remain separate gates.

### Related work

- [Design](design.md)

## D004: Authorized bounded live verification

Status: Accepted

Date: 2026-12-28

### Context

The user confirmed the account is funded and explicitly requested iteration
until a real sandbox can be started and invoked. This supersedes D001's
offline-only restriction, not its secret-handling or cost constraints.

### Decision

Run a manually opted-in test through the production manager assembly and
authenticated v3 TCP API. Use the built-in `base` template in `cn-hangzhou`, one
instance at a time, 300-second TTL, and immediate cleanup. Do not retry creates
automatically; verify no owned resources remain before another attempt. Existing
chat containers and database remain unchanged. No public release is authorized.

### Consequences

Cloud tests incur usage; no exact currency cost is claimed. The successful
create/bash/write/edit/read/delete test is limited evidence, not a production
rollout or validation of browser integration, network policy or all templates.

### Related work

- [Delivery evidence](delivery.md)

## D005: Explicit local-only CI exception and browser activation

Status: Accepted

Date: 2026-12-28

### Context

The user requested browser tool execution and explicitly agreed to using the
locally tested images without waiting for GitHub CI for this machine only.
This expands D004's no-container-change scope for the local test deployment.

### Decision

Activate the opt-in Compose override locally, retaining the frontend and session
service. Keep separate ignored pilot settings at mode 0600, with no cloud key in
runtime/backend. Validate a disposable chat as the existing staging admin using
the existing DeepSeek agent. Update only its obsolete sandbox-disabled prompt;
do not change its model, key, user password or unrelated sessions.

### Consequences

The local pilot stays enabled for user testing; end verification sessions and
confirm no owned instance remains. This exception does not authorize production
deployment, pushes, releases, or skipping CI for future general rollout.
Default startup still disables tools, so pilot restarts must explicitly include
the override and both local environment files. Dependency advisories remain a
pre-release gate, not silently waived.

### Related work

- [Delivery evidence](delivery.md)
