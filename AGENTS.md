# Agent Instructions

Follow [Duke-ECE engineering standards](https://github.com/Duke-ECE/standards/blob/main/AGENTS.md).

The user-facing product name is **PolyAgent**. Use it in UI text, page titles, documentation, CLI help, and other copy shown to users. Established technical identifiers remain `managed-agents`, including repository and module names, npm packages and exports, CLI commands, environment variables, storage keys, OAuth callbacks, URLs, Kubernetes resources, and container images. Change those only through a separate compatibility or deployment migration. PolyAgent is a personal project deployed on Duke servers.

- Write all documentation, examples, and comments in English.
- This repository is Markdown-only design documentation. Commit design and
  issue text directly to `main`; do not create a separate docs branch for
  text-only changes.
- For a bug report, regression, or small actionable follow-up, search and
  update `issues/open/` first. Create a lightweight issue from
  `issues/template.md` when it is new, and follow
  `issues/README.md` for the lifecycle. When work starts, set its status to
  `In Progress` and record the affected repositories and verification. After
  verification, set `Resolved`, record the commits and tests, and move the
  file to `issues/resolved/` with its index updated.
- Use `issues/` for lightweight problems and follow-ups; use
  `requirements/NNNN-descriptive-slug/` for formal cross-repository design,
  contracts, accepted decisions, and delivery records. If an issue turns
  into that kind of work, link the requirement from the issue.
- Use one directory per requirement under requirements/, regardless of the number of affected repositories.
- Copy the root-level template/ directory in full to requirements/NNNN-descriptive-slug/.
- Each requirement contains README.md, design.md, decisions.md, and delivery.md. Add files only when needed.
- Update requirements/README.md when adding a requirement.
- Use Draft, Accepted, Implementing, Completed, Deferred, or Cancelled for requirement status.
- Keep agreed decisions distinct from unresolved details; individual accepted decisions do not imply full design approval.
- Append decisions to the requirement's decisions.md with local IDs such as D001.
- To replace an accepted decision, append a new entry and mark the old one Superseded with links. Proposed entries and editorial corrections may be revised.
- Cross-requirement decisions remain in their originating directory; link to them instead of duplicating them.
- architecture/ describes verified implemented behavior; proposals belong under requirements/.
- Authoritative proto files, SQL migrations, and implementation code remain in their owning repositories.
- Link affected repositories, PRs, release tags, verification, and rollout/rollback evidence from delivery.md.
- Do not invent test results or mark work complete without evidence.
- Preserve completed requirement paths; update the index instead of relocating completed work.
- Check relative links, whitespace, and secrets before publishing. No build is required.
