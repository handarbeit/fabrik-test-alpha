# Feature Specification: E2E smoke full-pipeline (20261216-125022)

**Feature Branch**: `fabrik/issue-12511`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR. Trivial change: append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- smoke-full-pipeline-20261216-125022 -->`. That's the entire change. One file, one line. Scope: single repo only — no cross-repo work. The Plan stage should NOT decompose. Labels: fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline. Its purpose is to confirm that a single-repo issue can move through every stage (Specify, Research, Plan, Implement, Review, Validate) and end at Done with its pull request merged. The code change is deliberately trivial so that any failure points to the pipeline itself and not to the change. The `fabrik:yolo` label is applied so the pipeline advances through its stages and merges the PR automatically.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is added and merged through the full pipeline (Priority: P1)

An operator files this issue and applies `fabrik:yolo`. Fabrik takes it through every stage and merges a PR that adds one marker line to the smoke-test marker file.

**Why this priority**: This is the only story. It is the smoke test.

**Independent Test**: After the run, the default branch contains the marker file with the unique marker line as its last line. The issue is closed and sits in Done, and the PR that made the change is merged.

**Acceptance Scenarios**:

1. **Given** the marker file does not exist, **When** the change is implemented, **Then** the file is created and contains the marker line `<!-- smoke-full-pipeline-20261216-125022 -->` as its final line.
2. **Given** the marker file already exists, **When** the change is implemented, **Then** the existing content is preserved and the marker line is appended at the very end.
3. **Given** the issue carries `fabrik:yolo`, **When** each stage completes, **Then** the pipeline advances to the next stage without waiting for human approval, and the PR is merged after Validate.
4. **Given** the issue is a single-repo, single-change task, **When** the Plan stage runs, **Then** it produces one plan and does not decompose the work into child issues.

---

### Edge Cases

- The marker file exists but its last line has no trailing newline: the marker must still land on its own line.
- The marker file exists and already contains this exact marker line (for example on a re-run): the line must not be duplicated.
- The directory holding the marker file does not exist yet: it is created along with the file.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append the line `<!-- smoke-full-pipeline-20261216-125022 -->` at the very end of `e2e/markers/smoke-full-pipeline.md`.
- **FR-002**: If `e2e/markers/smoke-full-pipeline.md` does not exist, the change MUST create it, containing the marker line.
- **FR-003**: The change MUST NOT modify any file other than `e2e/markers/smoke-full-pipeline.md`.
- **FR-004**: The change MUST add exactly one line to that file and MUST NOT alter or remove any existing line.
- **FR-005**: The work MUST be delivered as a single PR in this repository that links the issue, and the PR MUST be merged.
- **FR-006**: The Plan stage MUST NOT decompose the work or spawn child issues.
- **FR-007**: No cross-repo work is performed.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the run, the marker file on the default branch ends with exactly one occurrence of `<!-- smoke-full-pipeline-20261216-125022 -->`.
- **SC-002**: The diff of the merged PR touches exactly one file and adds exactly one line (or, for a newly created file, contains only that line).
- **SC-003**: The issue reaches Done and is closed with its PR merged, with no manual intervention beyond applying `fabrik:yolo`.
- **SC-004**: No child issues are created from this issue.

## Assumptions

- The marker line is a plain Markdown (HTML) comment, so it has no visible effect and is safe to append to a Markdown file.
- The marker text includes the timestamp `20261216-125022` so each smoke run is unique; the issue's exact text is authoritative.
- The default base branch is `main`.
- `fabrik:yolo` is present on the issue, so stages auto-advance and the PR is merged automatically at the end of Validate.

## Out of Scope *(optional)*

- Any change beyond the single marker line.
- Cross-repo changes or spawning child issues.
- Changes to Fabrik's engine, stage configuration, or tests.
- Cleanup of earlier smoke markers.
