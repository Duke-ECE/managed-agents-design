# Technical Design

Status: Proposed

## Problem and goals

The local pilot supports chat tool execution but has no dedicated sandbox control UI. Users need authoritative state and a clear way to release resources without confusing a durable chat transcript with a live sandbox.

## Decisions and alternatives

Start with a session-scoped tab, not an account-wide cloud console. Keep the existing on-demand creation behavior until explicit creation semantics are agreed. Show lifecycle, provider, creation/expiry times, and execution results. Display limits rather than an unverified monetary cost estimate.

## Data model and contracts

Sandbox-manager owns resource state; the gateway verifies session ownership before forwarding any operation. Browser-supplied cloud resource IDs are never sufficient authorization. Browser responses must exclude provider keys, service tokens, and internal endpoints. Inspect existing contracts first; any missing RPC is defined and released through protos before consumer updates. Do not invent persisted database fields or UI endpoints as already implemented.

## Execution and recovery

Proposed states: unavailable, not created, creating, running, releasing, released, expired, and error. Refresh with bounded polling, stop polling on navigation, and handle repeated release idempotently. Serialize lifecycle operations with active tool calls. Release must not delete transcripts; define whether the session can create a new sandbox before exposing a recreate button. No silent local-shell fallback. Preserve the pilot's one-instance cap, 300-second lifetime, and 30-second command limit; do not enable automatic renewal.

## Verification

Verify cross-user reads and releases are denied, duplicate clicks cannot create duplicate resources, expiry is visible, failed cleanup is not shown as success, and desktop/mobile layouts handle loading and error states. Mock provider tests by default; any paid smoke test needs a bounded budget and cleanup verification.

## Open questions

- Chat sub-tab versus a navigation-level page linked to the current session?
- Does release end the chat, or disable tools until a new session is created?
- Which existing RPCs can report authoritative status without a new contract?
- Should a read-only workspace file browser follow lifecycle controls in a separate iteration?
