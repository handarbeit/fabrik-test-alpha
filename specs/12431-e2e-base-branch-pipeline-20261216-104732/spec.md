# Feature Specification: E2E base-branch pipeline marker (20261216-104732)

**Feature Branch**: `fabrik/issue-12431`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the base:<branch> (non-default base branch)
pipeline contract — regression coverage for handarbeit/fabrik#1046,
validating the #1047 (issue<->PR linkage) and #1050 (review-gate data feed)
fixes.

## Trivial change

Append a single HTML comment line to `e2e/markers/base-branch-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- base-branch-pipeline-20261216-104732 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-104732 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue is an end-to-end regression probe for the `base:<branch>` pipeline contract (handarbeit/fabrik#1046). An issue carrying a `base:<branch>` label must run the whole pipeline against that non-default base branch. The fixes in #1047 (issue↔PR linkage) and #1050 (review-gate data feed) are validated by driving one deliberately trivial change through every stage. The change's content does not matter. What matters is that the resulting PR targets the labelled base branch, is linked to this issue, and feeds the review gate correctly.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

A single marker line is appended to the e2e marker file. The change travels through the pipeline as an ordinary item with a `base:e2e-base-branch-20261216-104732` label.

**Why this priority**: It is the whole change, and the vehicle that exercises the base-branch pipeline contract.

**Independent Test**: After the pipeline completes, the marker file on `e2e-base-branch-20261216-104732` ends with the marker line, and no other file was changed.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/base-branch-pipeline.md` exists, **When** the change is implemented, **Then** its last line is `<!-- base-branch-pipeline-20261216-104732 -->` and all earlier content is unchanged.
2. **Given** the file does not exist, **When** the change is implemented, **Then** the file is created and contains the marker line.
3. **Given** the item carries the `base:e2e-base-branch-20261216-104732` label, **When** the pipeline opens a PR, **Then** the PR targets `e2e-base-branch-20261216-104732`, not the repository's other branches.

---

### Edge Cases

- If the marker line is already present, it is not duplicated. The file ends with exactly one occurrence of it.
- If the existing file lacks a trailing newline, the marker is still placed on its own line.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly one line, `<!-- base-branch-pipeline-20261216-104732 -->`, at the very end of `e2e/markers/base-branch-pipeline.md`.
- **FR-002**: If `e2e/markers/base-branch-pipeline.md` does not exist, the change MUST create it with that line as its content.
- **FR-003**: The change MUST touch only that one file, with no other file added, modified or removed.
- **FR-004**: The work MUST be delivered as a single unit of work. It MUST NOT be decomposed or spawn child issues.
- **FR-005**: The resulting PR MUST target `e2e-base-branch-20261216-104732` and be linked to this issue.
- **FR-006**: The issue's labels MUST NOT be added or removed as part of this work.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one changed file with exactly one added line.
- **SC-002**: The PR's base branch equals `e2e-base-branch-20261216-104732`.
- **SC-003**: The PR is linked to this issue, and the review gate sees the PR's review data.

## Assumptions

- The marker file's format is free-form, so a single HTML comment line is harmless to any consumer.
- The branch `e2e-base-branch-20261216-104732` already exists, since the repository's default base is reported as that branch.

## Out of Scope *(optional)*

- Any change beyond the single marker line.
- Changes to engine behaviour or to the `base:<branch>` logic itself.
- Label changes on this issue.
- Decomposition into child issues.
