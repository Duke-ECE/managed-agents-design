# Requirements

Each requirement has one directory containing its overview, design, decisions,
and delivery record. A requirement can span any number of code repositories.

| ID | Requirement | Status |
| --- | --- | --- |
| 0001 | [Durable Context Compaction](0001-durable-context-compaction/README.md) | Draft |
| 0004 | [Mobile console parity](0004-mobile-console-parity/README.md) | Implementing |
| 0005 | [CubeSandbox integration](0005-cubesandbox-integration/README.md) | Implementing |
| 0007 | [Email signup verification](0007-email-signup-verification/README.md) | Deferred |
| 0008 | [Alibaba Cloud sandbox adapter](0008-aliyun-sandbox/README.md) | Implementing |
| 0009 | [PolyAgent sandbox console](0009-sandbox-console/README.md) | Implementing |
| 0010 | [Platform title-generation LLM provider](0010-title-llm-provider/README.md) | Completed |
| 0011 | [Upload files and folders into a project](0011-workspace-file-uploads/README.md) | Implementing |

To start a requirement, copy the complete root-level [template/](../template/README.md)
directory to `requirements/NNNN-descriptive-slug/`, fill in the documents, and add an index row.
The template is a complete requirement directory, not an actual requirement.

Status values: Draft, Accepted, Implementing, Completed, Deferred, Cancelled.
Keep requirement paths stable after completion. Add assets only when needed.

For a quick lookup of bugs, regressions, and small follow-ups, use the
[issues queue](../issues/README.md). Formal design and delivery work belongs
under `requirements/`; link an issue to its requirement when the two overlap.
