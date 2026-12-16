# Feature Specification: e2e base-branch pipeline marker (20261216-132615)

**Feature Branch**: `fabrik/issue-12536`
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
<!-- base-branch-pipeline-20261216-132615 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-132615 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue is a live end-to-end regression test of the `base:<branch>` pipeline. An item labelled with a non-default base branch must still flow through every stage and keep its issue↔PR linkage and review-gate data. This is regression coverage for handarbeit/fabrik#1046, validating the fixes in #1047 (issue↔PR linkage) and #1050 (review-gate data feed). The code change is deliberately trivial so that the pipeline mechanics are what is under test, not the change itself.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

An operator runs the e2e suite. The issue carries `base:e2e-base-branch-20261216-132615`. The pipeline produces a PR whose base is that branch and which adds one marker line to `e2e/markers/base-branch-pipeline.md`.

**Why this priority**: It is the whole change, and it is what exercises the base-branch pipeline.

**Independent Test**: Inspect the resulting PR. Its base branch is `e2e-base-branch-20261216-132615`, and its diff is exactly one added line in `e2e/markers/base-branch-pipeline.md`.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/base-branch-pipeline.md` does not exist on the base branch, **When** the change is implemented, **Then** the file is created containing the marker line `<!-- base-branch-pipeline-20261216-132615 -->`.
2. **Given** the file already exists, **When** the change is implemented, **Then** the marker line is appended as the last line and existing content is unchanged.
3. **Given** the PR is opened, **When** its base is inspected, **Then** it targets `e2e-base-branch-20261216-132615`, not the repository's original default branch.

---

### User Story 2 - Pipeline linkage and review gate work for a non-default base (Priority: P2)

The PR is linked to this issue even though its base is not the repository default, and the review gate receives its data correctly.

**Why this priority**: This is what #1047 and #1050 fixed and what this test guards against regressing.

**Independent Test**: Observe the pipeline run. The engine discovers the PR for this issue and the review gate evaluates it without a broken-linkage pause.

**Acceptance Scenarios**:

1. **Given** the PR body carries `Closes #12536`, **When** the pipeline advances, **Then** the engine finds the PR for this issue.
2. **Given** the PR is open on the non-default base, **When** the review stage runs, **Then** the review gate reads the PR's review data and does not pause for broken linkage.

---

### Edge Cases

- The marker file already exists with no trailing newline: the marker must still land on its own line at the end.
- The marker line is already present (a re-run): it must not be duplicated.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly one line, `<!-- base-branch-pipeline-20261216-132615 -->`, to the end of `e2e/markers/base-branch-pipeline.md`.
- **FR-002**: If `e2e/markers/base-branch-pipeline.md` does not exist, the change MUST create it with that single line as its content.
- **FR-003**: The change MUST touch only that one file and add only that one line.
- **FR-004**: The work MUST target base branch `e2e-base-branch-20261216-132615`, and the PR MUST be opened against it.
- **FR-005**: The PR body MUST include `Closes #12536` so the pipeline can link the PR to this issue.
- **FR-006**: The work MUST NOT add or remove any labels, including the `base:` label.
- **FR-007**: The Plan stage MUST NOT decompose this issue into child issues.

### Key Entities

- **Marker file**: `e2e/markers/base-branch-pipeline.md`, a plain-text file whose lines are HTML comments recording e2e runs.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one changed file and exactly one added line, with no deletions.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-132615`.
- **SC-003**: The pipeline completes every stage for this issue without a manual intervention caused by linkage or review-gate data problems.

## Assumptions

- The repository's default base branch for this run is `e2e-base-branch-20261216-132615`, matching the `base:` label.
- Other files in `e2e/markers/` are markers from earlier runs and are unrelated to this change.
- A trailing newline after the marker line is acceptable.

## Out of Scope

- Any change besides the one marker line.
- Child-issue spawning or task decomposition.
- Label changes.
- Changes to the pipeline or engine itself.
