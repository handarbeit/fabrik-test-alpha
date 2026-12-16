# Feature Specification: e2e base-branch pipeline (20261216-060207)

**Feature Branch**: `fabrik/issue-12240`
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
<!-- base-branch-pipeline-20261216-060207 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-060207 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue is a live end-to-end probe of the `base:<branch>` pipeline contract, in which an issue is worked on and its PR targets a non-default base branch. It serves as regression coverage for handarbeit/fabrik#1046 and validates the fixes in #1047 (issue↔PR linkage for non-default-base PRs) and #1050 (the data feed for the review gate). The code change is deliberately trivial so the result depends on the pipeline's behavior and not on the change itself.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

An operator files this issue with a `base:e2e-base-branch-20261216-060207` label. The pipeline works the issue and opens a PR that targets that base branch. The PR adds one marker line to `e2e/markers/base-branch-pipeline.md`.

**Why this priority**: This is the only deliverable. The pipeline run it exercises is the point of the issue.

**Independent Test**: Inspect the resulting PR. Its base is `e2e-base-branch-20261216-060207`, and its diff touches only `e2e/markers/base-branch-pipeline.md`, adding the marker line.

**Acceptance Scenarios**:

1. **Given** the marker file does not exist on the base branch, **When** the change is made, **Then** the file exists and its last line is `<!-- base-branch-pipeline-20261216-060207 -->`.
2. **Given** the marker file already exists, **When** the change is made, **Then** the marker line is appended at the very end and existing content is unchanged.
3. **Given** the issue carries the `base:e2e-base-branch-20261216-060207` label, **When** the PR is created, **Then** the PR targets that branch and not the repository's other branches.

---

### Edge Cases

- The marker file is absent: it is created, containing the marker line.
- The file exists without a trailing newline: the marker line must still be on its own line.
- The issue's labels must not be added to or removed during the work.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `e2e/markers/base-branch-pipeline.md` ends with the line `<!-- base-branch-pipeline-20261216-060207 -->`, created first if it does not exist.
- **FR-002**: The change consists of exactly one file and one added line.
- **FR-003**: The resulting PR targets the base branch `e2e-base-branch-20261216-060207`.
- **FR-004**: The work is confined to a single repository, and no labels are added to or removed from the issue.
- **FR-005**: The work is not decomposed into child issues.

### Key Entities

- **Marker file**: `e2e/markers/base-branch-pipeline.md`, a Markdown file holding HTML comment marker lines.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one changed file and one added line, equal to the marker line above.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-060207`.
- **SC-003**: The issue is linked to the PR (a `Closes #12240` reference in the PR body), so the pipeline can discover the PR's comments and reviews.

## Assumptions

- The marker file does not currently exist on the base branch (checked on the worktree), so it will be created.
- The base branch `e2e-base-branch-20261216-060207` exists on the remote.
- The issue's existing labels (`fabrik:cruise`, `base:e2e-base-branch-20261216-060207`) stay as filed.

## Out of Scope *(optional)*

- Any change other than the single marker line.
- Changes to engine behavior, tests or documentation.
- Decomposing the work into sub-issues.
