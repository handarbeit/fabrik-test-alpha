# Feature Specification: e2e cruise full pipeline (20261216-062221)

**Feature Branch**: `fabrik/issue-12280`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the fabrik:cruise pipeline contract (#898).

## Trivial change

Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- cruise-pipeline-20261216-062221 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only. This issue verifies that cruise auto-advances through all
stages to Validate-complete without merging the PR, and that the issue closes
correctly after a human merges the PR."

## Background

This issue is a live end-to-end exercise of the `fabrik:cruise` pipeline contract (#898). Under cruise, an item auto-advances through every stage up to Validate-complete, but the engine does not merge the PR or move the issue to Done. A human merges the PR, and the issue then closes. The change itself is deliberately trivial so that any failure points at pipeline behaviour, not at the work being done. The marker file `e2e/markers/cruise-full-pipeline.md` already exists and holds one HTML-comment line per earlier run. This run adds its own uniquely-timestamped line.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended (Priority: P1)

An e2e operator wants one new, uniquely identifiable line added to the cruise marker file. That gives the pipeline a real, reviewable, mergeable change to carry through every stage.

**Why this priority**: The marker line is the only deliverable. Without it the pipeline has no change to carry, and the verification is meaningless.

**Independent Test**: Inspect the PR diff. It touches only `e2e/markers/cruise-full-pipeline.md` and adds exactly one line.

**Acceptance Scenarios**:

1. **Given** the marker file already exists with prior lines, **When** the change is applied, **Then** the last line of the file is `<!-- cruise-pipeline-20261216-062221 -->` and every earlier line is unchanged.
2. **Given** the change is applied, **When** the PR diff is reviewed, **Then** it contains exactly one added line in exactly one file and no deletions.

---

### User Story 2 - Cruise carries the item to Validate-complete without merging (Priority: P1)

An e2e operator wants to confirm that `fabrik:cruise` advances the issue through every stage to Validate-complete and then stops, leaving the PR unmerged for a human.

**Why this priority**: This is the pipeline contract the run verifies (#898).

**Independent Test**: Watch the item move through the stages after the label is applied. At Validate-complete the PR is still open and the issue is not in Done.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the item advances to the next stage with no human action.
2. **Given** Validate has completed, **When** the engine evaluates the item, **Then** the PR is not auto-merged and the issue is not moved to Done.
3. **Given** the Plan stage runs, **When** it produces its plan, **Then** it does not decompose the work into child issues.

---

### User Story 3 - Issue closes after a human merges (Priority: P2)

An e2e operator wants to confirm that a human merge of the PR closes the issue cleanly.

**Why this priority**: It completes the cruise contract, but only after the main flow in Stories 1 and 2 has succeeded.

**Independent Test**: Merge the PR by hand after Validate-complete. The issue closes and reaches Done with no stuck labels.

**Acceptance Scenarios**:

1. **Given** Validate is complete and the PR is open, **When** a human merges the PR, **Then** the issue closes and moves to Done.

---

### Edge Cases

- The marker file is missing at implementation time: create it, then append the line.
- The file's last line has no trailing newline: the new line must still sit on its own line, not be joined to the previous one.
- The same timestamp line already exists in the file: do not add a duplicate.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The line `<!-- cruise-pipeline-20261216-062221 -->` is appended as the last line of `e2e/markers/cruise-full-pipeline.md`.
- **FR-002**: The file is created first if it does not exist.
- **FR-003**: No other line in the file is modified, reordered or removed.
- **FR-004**: The PR changes only `e2e/markers/cruise-full-pipeline.md`.
- **FR-005**: The Plan stage treats the work as a single task and does not decompose it or spawn child issues.
- **FR-006**: With `fabrik:cruise` present, the item auto-advances through all stages to Validate-complete without merging the PR and without moving the issue to Done.

### Key Entities *(if applicable)*

- **Marker file**: `e2e/markers/cruise-full-pipeline.md`, an append-only list of HTML-comment lines, one per run.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff is exactly one added line in exactly one file.
- **SC-002**: The item reaches Validate-complete with no human intervention between stages.
- **SC-003**: At Validate-complete the PR is open and unmerged, and the issue is not in Done.
- **SC-004**: After a human merges the PR, the issue closes and reaches Done with no stuck labels.

## Assumptions

- The marker file already exists in the repository, so it is appended to rather than created.
- Markdown renders HTML comments invisibly, so the added line has no visible effect.
- The timestamp in the line is the run identifier and is used exactly as given.

## Out of Scope *(optional)*

- Any change to engine behaviour, stage configuration or tests.
- Multi-repo behaviour.
- Decomposition into child issues.
- Auto-merge behaviour (that is the yolo contract, not cruise).

## Source References *(optional)*

- #898 — the `fabrik:cruise` pipeline contract this run verifies.
