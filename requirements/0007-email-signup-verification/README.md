# 0007: Email signup verification

Status: Deferred

Created: 2026-11-21

## Goal

Record a future option to let a new user create a PolyAgent account with an email address and password, then confirm ownership with a six-digit email code before receiving a session. The web console currently keeps email/password sign-in for existing users, GitHub sign-in, and Google sign-in.

## Scope

Future web signup, code verification and resend. The current change omits email signup in the web UI, adds Google OAuth, and keeps platform LLM membership rules.

## Documents

- [Design](design.md)
- [Decisions](decisions.md)
- [Delivery](delivery.md)

## Affected repositories

- `managed-agents-frontend`: existing email/password and GitHub sign-in, plus deployed Google OAuth; signup UI deferred.
- `managed-agents-backend`: Supabase Auth configuration and retained confirmation template (no Go API changes).
- `managed-agents-docs`: current login policy and future email flow.
