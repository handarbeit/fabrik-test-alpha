# Feature Specification: E2E smoke full-pipeline (20261216-060216)

**Feature Branch**: `fabrik/issue-12242`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR.

## Trivial change

Append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- smoke-full-pipeline-20261216-060216 -->
```

That's the entire change. One file, one line.

## Scope

Single repo only — no cross-repo work. The Plan stage should NOT decompose.

## Labels

fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline. Its purpose is to confirm that a single-repo issue can move through every stage (Specify, Research, Plan, Implement, Review, Validate) and end in a merged PR and a Done issue. The change itself is intentionally trivial so that any failure points at the pipeline rather than at the work. The `fabrik:yolo` label is applied so the pipeline advances without human approval between stages and merges automatically at the end of Validate.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended and merged via the full pipeline (Priority: P1)

An operator running the smoke test files this issue. Fabrik takes it through every stage unattended. The result is a merged PR that adds one marker line to the end of the smoke-test marker file.

**Why this priority**: This is the only story. It is the whole purpose of the smoke test.

**Independent Test**: After the pipeline finishes, inspect the marker file on the default branch and confirm its last line is the marker comment. Confirm the issue is closed and sits in Done.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/smoke-full-pipeline.md` exists, **When** the change is merged, **Then** the file's last line is `<!-- smoke-full-pipeline-20261216-060216 -->` and all previous content is unchanged.
2. **Given** `e2e/markers/smoke-full-pipeline.md` does not exist, **When** the change is merged, **Then** the file exists and contains the marker line.
3. **Given** the issue carries `fabrik:yolo`, **When** each stage completes, **Then** the issue advances to the next stage without a human action and ends in Done with its PR merged.

---

### Edge Cases

- The file already ends without a trailing newline: the marker must still land on its own line, not be joined to the previous last line.
- The marker line is already present from an earlier run: the same unique timestamped marker is not duplicated.
- The Plan stage must not split this into child issues, since the work is one file and one line.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly one line, `<!-- smoke-full-pipeline-20261216-060216 -->`, as the last line of `e2e/markers/smoke-full-pipeline.md`.
- **FR-002**: If `e2e/markers/smoke-full-pipeline.md` does not exist, the change MUST create it, containing the marker line.
- **FR-003**: Existing content of the file MUST NOT be modified or removed.
- **FR-004**: The change MUST touch only that one file, and only the repository this issue belongs to.
- **FR-005**: The work MUST be delivered as a single PR, with no child issues spawned.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The default branch contains `e2e/markers/smoke-full-pipeline.md` whose last line is the marker comment exactly once.
- **SC-002**: The PR diff contains one file changed and at most one line added, plus any needed trailing-newline fix and any file-creation header lines.
- **SC-003**: The issue ends closed in the Done column with its PR merged, with no human intervention between stages.

## Assumptions

- The line is plain text and the file extension is `.md`; the marker is an HTML comment, so it does not affect the rendered content.
- If the file is created, it contains only the marker line, with no extra heading or content.
- The `fabrik:yolo` label supplies the automation, so no approval is needed at this stage.

## Out of Scope *(optional)*

- Any change to a file other than `e2e/markers/smoke-full-pipeline.md`.
- Cross-repo work and decomposition into child issues.
- Changes to Fabrik engine behavior or pipeline configuration.
