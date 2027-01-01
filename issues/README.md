# Issues

This directory is the lightweight queue for bug reports, regressions, and
small actionable follow-ups in PolyAgent. Issues are cross-repository when
needed, but they are not formal requirements: use a directory under
[`requirements/`](../requirements/README.md) when the work needs a full
design, decision log, or delivery record.

## Workflow

1. Search `open/` first. Update an existing issue rather than creating a
   duplicate.
2. For a new issue, copy [`template.md`](template.md) to
   `open/ISS-NNNN-short-slug.md`, give it the next unused sequence number, and
   add a row to the index below.
3. Set `Status: In Progress` and add an owner when implementation starts.
4. Record the affected repository, the code or test entry points, and the
   verification needed in the issue. If the work becomes a cross-repository
   design, create a requirement and link it from both sides.
5. After the fix is verified, set `Status: Resolved`, record the verification
   and commit references, move the file to `resolved/`, and update the
   resolved index. Keep resolved issues as history; do not delete them. If a
   resolved problem returns, create a new open issue and link the old one.

Issue status values are `Open`, `In Progress`, `Blocked`, and `Resolved`.
Requirements keep their separate `Draft`, `Accepted`, `Implementing`,
`Completed`, `Deferred`, and `Cancelled` status values.

## Open issues

| Issue | Priority | Status | Summary |
| --- | --- | --- | --- |
| [ISS-0001](open/ISS-0001-sandbox-release-stuck.md) | P0 | Open | Recover workspaces after a failed sleep-time release |

## Resolved issues

See the [resolved issues index](resolved/README.md).

## When to use a requirement instead

Create a requirement in `../requirements/NNNN-descriptive-slug/` when the
work changes a cross-repository contract or schema, affects product
behavior or security/rollout decisions, needs an accepted design, or needs
multiple implementation and verification phases. Small bugs and regressions
can be fixed directly from an issue without creating a requirement.
