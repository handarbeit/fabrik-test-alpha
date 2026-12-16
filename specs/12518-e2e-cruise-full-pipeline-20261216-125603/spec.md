# Feature Specification: e2e cruise full pipeline (20261216-125603)

**Feature Branch**: `fabrik/issue-12518`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end verification of the fabrik:cruise pipeline contract (#898). Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- cruise-pipeline-20261216-125603 -->`. That is the entire change. One file, one line. Plan should NOT decompose. Single repo only. This issue verifies that cruise auto-advances through all stages to Validate-complete without merging the PR, and that the issue closes correctly after a human merges the PR."

## Background

This issue is a live end-to-end probe of the `fabrik:cruise` contract (#898). With `fabrik:cruise` set, an item should advance through every stage automatically up to Validate-complete, but the engine must not merge the PR itself. A human merges the PR, and only after that merge should the issue close. The code change is deliberately trivial: one marker line appended to a tracked file. That keeps any failure attributable to pipeline behavior rather than to the change itself.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended (Priority: P1)

A maintainer running the cruise e2e check needs a single, unique marker line added to the cruise marker file, so the PR has a real, minimal diff to carry through the pipeline.

**Why this priority**: It is the only deliverable. Without the diff there is no PR for the pipeline to carry.

**Independent Test**: Inspect the PR diff. It touches only `e2e/markers/cruise-full-pipeline.md` and adds exactly one line, `<!-- cruise-pipeline-20261216-125603 -->`, at the end of the file.

**Acceptance Scenarios**:

1. **Given** the marker file exists, **When** the change is applied, **Then** its last line is `<!-- cruise-pipeline-20261216-125603 -->` and all earlier content is unchanged.
2. **Given** the marker file does not exist, **When** the change is applied, **Then** the file is created containing that line.

---

### User Story 2 - Cruise advances through all stages without merging (Priority: P1)

An operator wants confirmation that a `fabrik:cruise` item auto-advances through all stages to Validate-complete, and that the engine leaves the PR unmerged.

**Why this priority**: This is the contract the issue exists to verify.

**Independent Test**: Observe the item progress through the stages with no human approval. At Validate-complete the linked PR is still open and unmerged.

**Acceptance Scenarios**:

1. **Given** the item carries `fabrik:cruise`, **When** each stage completes, **Then** the item advances to the next stage without human approval.
2. **Given** Validate has completed, **When** the engine evaluates the item, **Then** the PR is not merged and the item is not moved to Done.

---

### User Story 3 - Issue closes after human merge (Priority: P2)

After a human merges the PR, the issue should close and reach Done correctly.

**Why this priority**: It confirms the post-merge half of the cruise contract.

**Independent Test**: Merge the PR by hand and observe that the issue closes and moves to Done.

**Acceptance Scenarios**:

1. **Given** the item is at Validate-complete with an open PR, **When** a human merges the PR, **Then** the issue closes and reaches Done.

---

### Edge Cases

- The marker file does not exist yet: it is created with the single line.
- The marker file lacks a trailing newline: the new line must still start on its own line, not be joined to the previous one.
- Planning must not split this trivial change into child issues.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly one line, `<!-- cruise-pipeline-20261216-125603 -->`, at the end of `e2e/markers/cruise-full-pipeline.md`.
- **FR-002**: If `e2e/markers/cruise-full-pipeline.md` does not exist, it MUST be created containing that line.
- **FR-003**: The implementation MUST NOT modify any file other than the marker file (the engine-generated spec file under `specs/` is excluded), or any existing line of the marker file.
- **FR-004**: The work MUST be delivered as a single PR in this repository, with no spawned child issues.
- **FR-005**: With `fabrik:cruise` present, the item MUST auto-advance through all stages to Validate-complete without human approval.
- **FR-006**: The engine MUST NOT merge the PR, and MUST NOT advance the item to Done, at Validate-complete.
- **FR-007**: After a human merges the PR, the issue MUST close correctly.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The implementation diff is exactly one added line in exactly one file (the engine-generated spec file under `specs/` is excluded).
- **SC-002**: The item reaches Validate-complete with zero human approvals between stages.
- **SC-003**: At Validate-complete the PR is open and unmerged.
- **SC-004**: After the human merge, the issue is closed and in Done.

## Assumptions

- The marker timestamp `20261216-125603` is unique to this run and is used as given.
- The marker file's existing content is a list of similar HTML comment lines, so appending is safe.
- Repo-level CI and review settings are unchanged by this issue.

## Out of Scope *(optional)*

- Any change beyond the single marker line.
- Changes to cruise engine behavior itself; this issue only verifies it.
- Decomposing the work into child issues.
- Merging the PR as part of the pipeline; a human does that.
