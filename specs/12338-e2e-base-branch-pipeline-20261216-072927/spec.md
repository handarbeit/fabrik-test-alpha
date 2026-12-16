# Feature Specification: e2e base-branch pipeline (20261216-072927)

**Feature Branch**: `fabrik/issue-12338`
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
<!-- base-branch-pipeline-20261216-072927 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-072927 (already set via
the base:<branch> label applied at filing — do not add or remove labels).
"

## Background

This issue is a live end-to-end exercise of the pipeline's handling of items that carry a `base:<branch>` label, so the work targets a branch other than the repository's default. It is regression coverage for handarbeit/fabrik#1046. It checks that two earlier fixes still hold when a real item goes through every stage:

- #1047: the issue-to-PR linkage works for a PR that targets a non-default base branch.
- #1050: review-gate data reaches the engine for such a PR.

The code change is deliberately trivial, so any failure in the run can be attributed to the base-branch pipeline behaviour and not to the content of the change. The `base:e2e-base-branch-20261216-072927` label was applied when the issue was filed, and the work is meant to target that branch.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended on the non-default base branch (Priority: P1)

An operator running the base-branch e2e check wants the pipeline to carry a one-line change from issue to merged PR against the non-default base branch, so they can confirm the base-branch contract still holds end to end.

**Why this priority**: This is the whole change, and the only observable artifact of the e2e run.

**Independent Test**: After the pipeline finishes, read `e2e/markers/base-branch-pipeline.md` on the target base branch. Its last line is the marker comment and the rest of the file is unchanged.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/base-branch-pipeline.md` already exists, **When** the change is made, **Then** the line `<!-- base-branch-pipeline-20261216-072927 -->` is appended at the very end and no existing content is altered.
2. **Given** the file does not exist, **When** the change is made, **Then** the file is created and contains the marker line.
3. **Given** the issue carries the `base:e2e-base-branch-20261216-072927` label, **When** the PR is opened, **Then** it targets `e2e-base-branch-20261216-072927` and not the repository's default branch.

---

### Edge Cases

- The file exists but its last line has no trailing newline: the marker must still end up on its own line.
- The marker line is already present, for example on a re-run: it must not be duplicated.
- The target base branch has moved since the issue was filed: the change is still only the one appended line.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change appends exactly one line, `<!-- base-branch-pipeline-20261216-072927 -->`, at the very end of `e2e/markers/base-branch-pipeline.md`.
- **FR-002**: If `e2e/markers/base-branch-pipeline.md` does not exist, it is created and contains the marker line.
- **FR-003**: The change touches no file other than `e2e/markers/base-branch-pipeline.md`, and no other line in it.
- **FR-004**: The work targets the non-default base branch `e2e-base-branch-20261216-072927`, taken from the issue's `base:` label.
- **FR-005**: The issue's labels are neither added nor removed as part of this work.
- **FR-006**: The work is not decomposed into child issues or sub-tasks.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The diff of the resulting PR is one file with one added line and no removals.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-072927`.
- **SC-003**: The PR is linked to issue #12338, so the issue-to-PR linkage works for a non-default base (#1047).
- **SC-004**: After merge, the last line of `e2e/markers/base-branch-pipeline.md` on `e2e-base-branch-20261216-072927` is the marker comment.

## Assumptions

- The path `e2e/markers/base-branch-pipeline.md` is relative to the repository root.
- The marker line sits on its own line, ending in a newline, and the file has no blank-line padding added.
- The `base:` label is already correct and needs no changes.

## Out of Scope *(optional)*

- Any change other than the one appended line.
- Adding, removing or editing labels.
- Changes to the pipeline or engine themselves; this issue only exercises them.
- Decomposing the work into child issues.
- Multi-repo scenarios.
