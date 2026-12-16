# Feature Specification: e2e smoke full-pipeline (20261216-082434)

**Feature Branch**: `fabrik/issue-12354`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR. Trivial change: Append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- smoke-full-pipeline-20261216-082434 -->`. That's the entire change. One file, one line. Scope: Single repo only — no cross-repo work. The Plan stage should NOT decompose. Labels: fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline in a single repository. Its purpose is to confirm that an issue can move through every stage (Specify, Research, Plan, Implement, Review, Validate) to Done, ending in a merged PR. The code change is deliberately trivial so that any failure points at the pipeline and not at the work itself. The `fabrik:yolo` label is set, so each stage advances automatically and the PR is auto-merged once Validate completes.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line appended via the full pipeline (Priority: P1)

An operator files this issue and the pipeline carries it from Specify to Done. The result is a merged PR whose only change is one marker line at the end of `e2e/markers/smoke-full-pipeline.md`.

**Why this priority**: This is the only story. It is the entire purpose of the smoke test.

**Independent Test**: After the pipeline finishes, check the default branch. `e2e/markers/smoke-full-pipeline.md` must exist and its last line must be `<!-- smoke-full-pipeline-20261216-082434 -->`. The issue must be closed and on Done, and the PR merged.

**Acceptance Scenarios**:

1. **Given** the marker file already exists, **When** the pipeline completes, **Then** the file's existing content is unchanged and the marker line is added after it as the last line.
2. **Given** the marker file does not exist, **When** the pipeline completes, **Then** the file exists and contains the marker line.
3. **Given** the issue carries `fabrik:yolo`, **When** each stage completes, **Then** the issue advances to the next stage without human input and the PR is merged after Validate.
4. **Given** the work is a single-repo change, **When** the Plan stage runs, **Then** it produces no child issues.

---

### Edge Cases

- The marker file is missing: it is created, containing only the marker line.
- The marker line is already present, for example after a retry: it is not appended a second time.
- The existing file does not end with a trailing newline: the marker still goes on its own line.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The default branch contains the file `e2e/markers/smoke-full-pipeline.md` after the change merges, created if it did not already exist.
- **FR-002**: The final line of that file is exactly `<!-- smoke-full-pipeline-20261216-082434 -->`, on its own line.
- **FR-003**: The change touches only that one file and adds only that one line, and any existing content is preserved.
- **FR-004**: The change is made and merged within this single repository, with no cross-repo work.
- **FR-005**: The Plan stage does not decompose the work into child issues.
- **FR-006**: The issue reaches Done with a merged PR.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The merged PR's diff is exactly one added line in one file.
- **SC-002**: The last line of `e2e/markers/smoke-full-pipeline.md` on the default branch equals the marker string exactly.
- **SC-003**: The issue ends on Done and closed, with its PR merged, and no human intervention was needed after the issue was filed.
- **SC-004**: No child issues were spawned.

## Assumptions

- The marker line is a single HTML comment, so it is invisible when the Markdown is rendered.
- Adding the line again when it is already present is not wanted, so the change is idempotent.
- No existing tests or tooling depend on the content of `e2e/markers/smoke-full-pipeline.md`.

## Out of Scope

- Any change other than the single marker line.
- Cross-repo work, or decomposition into child issues.
- Changes to Fabrik's own engine, stages or configuration.
