# Feature Specification: e2e cruise full pipeline (20261216-071139)

**Feature Branch**: `fabrik/issue-12324`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end verification of the fabrik:cruise pipeline contract (#898). Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- cruise-pipeline-20261216-071139 -->`. That is the entire change. One file, one line. Plan should NOT decompose. Single repo only. This issue verifies that cruise auto-advances through all stages to Validate-complete without merging the PR, and that the issue closes correctly after a human merges the PR."

## Background

This issue is a live end-to-end test of the `fabrik:cruise` pipeline contract (#898). Under cruise, an item auto-advances through every stage up to Validate-complete, but the PR is not auto-merged and the issue does not advance to Done. A human merges the PR, after which the issue must close correctly.

The code change is deliberately trivial: one marker line appended to one file. That keeps the run's outcome about pipeline behavior and not about the change itself. The timestamped marker also makes each run distinguishable from earlier runs.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is added to the marker file (Priority: P1)

A single HTML comment line carrying this run's identifier is appended to the end of the cruise full-pipeline marker file, producing one small PR.

**Why this priority**: This is the only code change. It gives the pipeline a real, reviewable diff to carry through every stage.

**Independent Test**: Inspect the PR diff. It contains exactly one changed file, and the only change is one added line at the end of that file.

**Acceptance Scenarios**:

1. **Given** the marker file `e2e/markers/cruise-full-pipeline.md` already exists, **When** the change is applied, **Then** its final line is `<!-- cruise-pipeline-20261216-071139 -->` and all earlier content is unchanged.
2. **Given** the marker file does not exist, **When** the change is applied, **Then** the file is created and contains the line `<!-- cruise-pipeline-20261216-071139 -->`.

---

### User Story 2 - Cruise advances through all stages without merging (Priority: P1)

With `fabrik:cruise` on the issue, the pipeline moves through every stage to Validate-complete automatically, and the PR is left open for a human.

**Why this priority**: This is the contract being verified.

**Independent Test**: Watch the issue from Specify through Validate. No human action is needed to advance between stages, and after Validate completes the PR is still open and unmerged and the issue is not in Done.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the engine advances to the next stage with no human approval.
2. **Given** Validate has completed, **When** the engine would otherwise land the change, **Then** it does not merge the PR and does not move the issue to Done.

---

### User Story 3 - Issue closes after a human merges the PR (Priority: P1)

After Validate-complete, a human merges the PR and the issue is closed and finished correctly.

**Why this priority**: This is the second half of the contract, covering the hand-off back to the engine after a human merge.

**Independent Test**: Merge the PR by hand. The issue closes and reaches Done with no stuck or orphaned engine labels.

**Acceptance Scenarios**:

1. **Given** Validate is complete and the PR is open, **When** a human merges the PR, **Then** the issue is closed and moved to Done.

---

### Edge Cases

- The marker file already ends without a trailing newline. The appended line must still land on its own line and must not be concatenated onto the previous content.
- The marker file contains markers from earlier runs. Those are preserved and only the new line is added.
- Plan must not split this into child issues. The work is a single line in a single file.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly one line, `<!-- cruise-pipeline-20261216-071139 -->`, at the very end of `e2e/markers/cruise-full-pipeline.md`.
- **FR-002**: If `e2e/markers/cruise-full-pipeline.md` does not exist, it MUST be created containing that line.
- **FR-003**: The change MUST NOT modify any other line of that file or any other file.
- **FR-004**: The work MUST remain a single issue and a single PR, with no decomposition into child issues.
- **FR-005**: The issue MUST auto-advance through all stages to Validate-complete under `fabrik:cruise` with no human approval between stages.
- **FR-006**: The PR MUST NOT be auto-merged, and the issue MUST NOT be moved to Done, when Validate completes.
- **FR-007**: After a human merges the PR, the issue MUST be closed and reach Done.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly 1 changed file and exactly 1 added line (or 1 added file with that single line, if the file was newly created).
- **SC-002**: The issue reaches Validate-complete with zero manual stage approvals.
- **SC-003**: At Validate-complete the PR is open and unmerged, and the issue is not in Done.
- **SC-004**: After the human merge, the issue is closed and in Done, with no engine pause or in-progress labels left behind.

## Assumptions

- The marker line text is taken exactly as given, including this run's timestamp `20261216-071139`.
- "Very end of the file" means the last line of the file, preceded by a newline separator if the existing last line lacks one.
- The marker file is either absent or a plain Markdown file whose existing content is irrelevant to this run.
- Only the Specify, Research, Plan, Implement, Review and Validate stages are exercised. Merging is done by a human outside the pipeline.

## Out of Scope *(optional)*

- Any change to engine behavior, pipeline configuration or stage definitions.
- Changes to any file other than the single marker file.
- Multi-repo behavior, child-issue spawning or merge-train behavior.
- Cleanup or de-duplication of markers left by earlier runs.
- Auto-merging the PR (explicitly not expected under cruise).

## Source References *(optional)*

- #898 — the `fabrik:cruise` pipeline contract this run verifies
