# Decision Log

## D001: Use Supabase email OTP for signup verification

Status: Superseded by D002

Date: 2026-11-21

### Context

The user requested email registration with a six-digit code. Supabase Auth already owns identities and sessions.

### Decision

Use Supabase password signup and the built-in email OTP verification. Keep the platform LLM whitelist independent from account creation.

### Consequences

The hosted confirmation email template and email delivery must be configured before rollout. PolyAgent does not handle raw codes.

### Related work

See [design.md](design.md).

## D002: Defer email signup and keep GitHub first sign-in

Status: Superseded by D003

Date: 2026-11-21

### Context

Public email verification needs a configured sending provider and verified sender domain. The hosted project has email auto-confirm enabled and no verified public delivery path.

### Decision

Remove email signup and email/password sign-in from the web console. Keep overall signup enabled so a first-time GitHub sign-in can create an account. Disable new email signups at the provider level. Preserve existing email/password identities for the CLI and mobile app until those clients have a separate migration plan.

### Consequences

The web console offers only GitHub. Existing email/password users can still sign in through legacy clients until the hosted Email provider is disabled in a separate change. The prepared email template remains available for a future rollout but is not applied.

### Related work

Supersedes D001.

## D003: Keep email sign-in and add Google OAuth

Status: Signup policy superseded by D004

Date: 2026-11-21

### Context

Existing email/password accounts still need web access. The user wants the email signup control hidden and a Google account sign-in option alongside GitHub.

### Decision

Keep email/password sign-in for existing users and omit email signup from the web UI. Add Google OAuth with the same post-login deep-link restore used by GitHub. Keep global signup enabled for first-time OAuth users. The Google provider must be configured in hosted Supabase before the button can work; provider-level email signup restriction remains a separate hosted configuration step.

### Consequences

Hiding the signup control alone does not block direct Auth API signup requests. The hosted email signup setting must be applied and verified separately. Existing email/password users retain web access.

### Related work

Supersedes D002.

## D004: Hide the web signup entry point

Status: Accepted

Hide the email registration button until web signup returns. This decision requires only a frontend change.
