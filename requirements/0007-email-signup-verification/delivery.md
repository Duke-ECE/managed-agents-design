# Delivery Plan

Status: Google sign-in deployed; email signup deferred

## Work by repository

- `managed-agents-frontend`: keep email/password and GitHub sign-in, omit email signup, and add Google OAuth.
- `managed-agents-backend`: prepare a confirmation template when the email signup work resumes.
- `managed-agents-docs`: describe the login choices and deferred email signup.

## Pull requests and versions

Frontend [PR #23](https://github.com/Duke-ECE/managed-agents-frontend/pull/23) merged into `main` as `be04a574aec9b97d2a82d8ad30ff9766c31e1cc0` on 2026-11-21. No version tag. The frontend CI/CD [run](https://github.com/Duke-ECE/managed-agents-frontend/actions/runs/44875553137) built and deployed the corresponding image to Kubernetes. The homepage GitHub repository link shipped in the same PR.

## Verification

Frontend `npm run build` passed using Node 22, both locally and in PR CI. The login page has no email signup control and keeps email/password sign-in. A read-only check of hosted Auth settings on 2026-11-21 returned Google enabled, GitHub enabled, email enabled, and global signup enabled. OAuth authorize requests using local and production return URLs both returned 302 to Google with the expected Supabase callback. The owner confirmed that local Google sign-in works. Deployment CI passed `ci`, `build-push`, and `deploy`; the Kubernetes rollout succeeded. Production `/` and `/login` returned 200, and the served bundle contained both the Google sign-in label and the homepage GitHub repository URL. Hosted email delivery and code exchange are deferred.

## Migration, rollout, and rollback

Google provider setup and local interactive sign-in were completed before the frontend deployment. Leave global signup on for first-time OAuth users. Verify existing email/password sign-in and guest access limits as follow-up checks. Roll back the frontend with `kubectl rollout undo deploy/react-template` through the control plane if production login fails. If email signup is revived, first configure hosted confirmation, SMTP delivery and the template, then test a new address before publishing that UI.

## Outcome and deviations

The email signup flow is deferred. The local template draft was removed. The web console keeps email/password and GitHub sign-in, and Google sign-in is live.
