# Feature Specification: e2e cruise full pipeline (20261216-094132)

**Feature Branch**: `fabrik/issue-12414`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the fabrik:cruise pipeline contract (#898).

## Trivial change

Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- cruise-pipeline-20261216-094132 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only. This issue verifies that cruise auto-advances through all
stages to Validate-complete without merging the PR, and that the issue closes
correctly after a human merges the PR."

## Background

This issue exists to exercise the `fabrik:cruise` label end to end (see #898). Cruise is meant to auto-advance an item through every pipeline stage up to Validate-complete, without auto-merging the linked PR. The issue should then close correctly once a human merges the PR. The code change is deliberately trivial, so that any failure points at the pipeline contract and not at the change.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is added to the cruise marker file (Priority: P1)

A maintainer running the e2e check needs a minimal, unambiguous change that produces a real PR. The change is one HTML comment line appended to the end of `e2e/markers/cruise-full-pipeline.md`.

**Why this priority**: The change is what produces the PR that the pipeline contract is verified against. Without it there is nothing to advance or merge.

**Independent Test**: Inspect the PR diff. It touches only `e2e/markers/cruise-full-pipeline.md`, and the last line of the file is `<!-- cruise-pipeline-20261216-094132 -->`.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/cruise-full-pipeline.md` exists, **When** the change is applied, **Then** the line `<!-- cruise-pipeline-20261216-094132 -->` is appended at the very end of the file and existing content is unchanged.
2. **Given** `e2e/markers/cruise-full-pipeline.md` does not exist, **When** the change is applied, **Then** the file is created and contains the line `<!-- cruise-pipeline-20261216-094132 -->`.

---

### User Story 2 - Cruise advances through all stages without merging (Priority: P1)

With `fabrik:cruise` on the issue, the item auto-advances through every stage to Validate-complete. The PR is not merged automatically.

**Why this priority**: This is the cruise contract the issue is meant to verify.

**Independent Test**: Observe the issue moving through Specify, Research, Plan, Implement, Review and Validate with no human approval between stages. At Validate-complete the linked PR is still open and unmerged.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the item advances to the next stage without human intervention.
2. **Given** Validate has completed, **When** the pipeline settles, **Then** the linked PR remains open, is not auto-merged, and the issue is not advanced to Done.

---

### User Story 3 - Issue closes after a human merges the PR (Priority: P2)

After the pipeline stops at Validate-complete, a human merges the PR and the issue closes correctly.

**Why this priority**: It completes the contract, but it depends on Stories 1 and 2.

**Independent Test**: Merge the PR by hand and confirm the issue ends closed, at Done.

**Acceptance Scenarios**:

1. **Given** the PR is open at Validate-complete, **When** a human merges it, **Then** the issue is closed and reaches Done.

---

### Edge Cases

- The marker file does not exist yet: it is created with just the marker line.
- The marker file exists but does not end with a newline: the marker line must still end up on its own line at the end of the file.
- The marker line is already present: it is not duplicated.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly the line `<!-- cruise-pipeline-20261216-094132 -->` at the very end of `e2e/markers/cruise-full-pipeline.md`.
- **FR-002**: If `e2e/markers/cruise-full-pipeline.md` does not exist, the change MUST create it before appending the line.
- **FR-003**: The change MUST modify only `e2e/markers/cruise-full-pipeline.md`, with no other files in the product change (the engine's own spec file is not part of it).
- **FR-004**: The work MUST NOT be decomposed into child issues or sub-tasks.
- **FR-005**: With `fabrik:cruise` present, the item MUST auto-advance through all stages to Validate-complete.
- **FR-006**: The linked PR MUST NOT be merged automatically at Validate-complete, and the issue MUST NOT advance to Done until a human merges the PR.
- **FR-007**: After a human merges the PR, the issue MUST close correctly.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The merged diff changes exactly one file and adds exactly one line, `<!-- cruise-pipeline-20261216-094132 -->`, as the last line of that file.
- **SC-002**: The issue reaches Validate-complete with no human action between stages.
- **SC-003**: At Validate-complete the PR is open and unmerged.
- **SC-004**: After a human merges the PR, the issue is closed.

## Assumptions

- The issue touches a single repository only (this repository).
- `e2e/markers/` is the established location for e2e marker files, so no new directory convention is introduced.
- The timestamp `20261216-094132` is a unique run identifier. The marker line is used as written, with no reformatting.

## Out of Scope

- Any change to engine, pipeline or cruise behavior itself.
- Multi-repo or cross-repo scenarios.
- Decomposing the work into child issues.
- Auto-merging the PR.
