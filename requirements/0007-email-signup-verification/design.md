# Technical Design

Status: Deferred

## Problem and goals

The initial proposal added password signup followed by a six-digit email confirmation code. It is deferred while public email delivery is unavailable. The web console keeps existing email/password sign-in and GitHub OAuth, with Google OAuth deployed and the hosted provider enabled. First-time OAuth sign-in may create an account, and the existing `team_members` gate still controls platform LLM access.

## Decisions and alternatives

Use Supabase Auth's `signUp`, `verifyOtp` with `type: 'email'`, and `resend` with `type: 'signup'`. Store no codes in PolyAgent and add no custom auth endpoint. Require email confirmation in Auth configuration. A CAPTCHA is separate from this email ownership check.

## Data model and contracts

No application database or backend API changes. New accounts appear in `auth.users`; the existing `team_members` whitelist still determines platform LLM access. New users default to guest.

The hosted Supabase confirmation email template must include `{{ .Token }}`. The backend workspace contains a draft confirmation template for future use. The template has not been enabled. Hosted templates are configured in the Supabase dashboard or Management API separately from local CLI templates.

## Future execution and recovery

Signup sends the code. The console asks for six digits and exchanges them for a session. A resend action is delayed for 60 seconds in the UI; Supabase applies server-side rate limits. If verification fails, the user can retry or request a new code. A returned session at signup time is treated as a misconfigured project and signed out.

## Future verification

Build the frontend; confirm local Supabase configuration parses; test signup, email delivery, code exchange, and guest role against the hosted project before shipping the frontend.

## Open questions

- Confirm the hosted project's SMTP delivery and email rate limits are suitable for public signup.
