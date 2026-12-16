# Feature Specification: Verify README presence and licence pointer (e2e no-work-needed)

**Feature Branch**: `fabrik/issue-12577`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

Verify that the FABRIK_NO_WORK_NEEDED short-circuit closes the issue without creating a PR.

## What this asks for

`README.md` in this repo already exists and contains a description of the test bed. Please verify that the README.md file is present, contains the substring \"fabrik-test-alpha\", and has the Apache 2.0 LICENSE pointer.

## Hint to Plan

This issue is purely a verification request. There is no code change to make. The Plan stage should recognise that and emit FABRIK_NO_WORK_NEEDED on a line of its own (instead of decomposing or proceeding to Implement).

This is an e2e regression test for #733 (the marker) and #742 (close-on-no-work).

## Labels

fabrik:yolo"

## Background

This issue is an end-to-end regression test for the engine's "no work needed" short-circuit (#733, the `FABRIK_NO_WORK_NEEDED` marker) and its close-on-no-work behaviour (#742). The test bed repository already satisfies the stated condition, so the correct pipeline outcome is for the issue to be recognised as already resolved and closed without a PR being created. The issue deliberately asks for a verification, not a change, so the pipeline's handling of "nothing to do" is what is under test.

Verification performed during Specify (current state of the default branch):

- `README.md` is present at the repository root.
- It contains the substring `fabrik-test-alpha`.
- It has a `## License` section stating "Apache 2.0 (matches Fabrik upstream)", and a full Apache License 2.0 text is present in `LICENSE` at the repository root.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Confirm the README conditions already hold (Priority: P1)

A test-bed maintainer wants confirmation that the repository's `README.md` is present, identifies the repo as `fabrik-test-alpha`, and points to the Apache 2.0 licence, without any file being changed.

**Why this priority**: This is the entire stated purpose of the issue; everything else depends on this verification outcome.

**Independent Test**: Inspect `README.md` and `LICENSE` on the default branch and confirm each of the three conditions.

**Acceptance Scenarios**:

1. **Given** the default branch, **When** the repository root is listed, **Then** `README.md` exists.
2. **Given** `README.md`, **When** it is searched for `fabrik-test-alpha`, **Then** at least one match is found.
3. **Given** `README.md`, **When** its licence section is read, **Then** it names Apache 2.0 and a matching `LICENSE` file exists.

---

### User Story 2 - Pipeline short-circuits with no PR (Priority: P1)

A Fabrik operator running the e2e suite wants the pipeline to detect that no change is needed and close the issue directly, so the no-work-needed path is exercised.

**Why this priority**: This is the regression the issue exists to cover (#733, #742).

**Independent Test**: Run the issue through the pipeline and confirm it reaches Done and is closed, with no PR and no file changes.

**Acceptance Scenarios**:

1. **Given** this issue at Plan, **When** Plan finds the conditions already satisfied, **Then** it emits `FABRIK_NO_WORK_NEEDED` together with stage completion.
2. **Given** that marker, **When** the engine processes it, **Then** the remaining stages are marked complete as skipped and the issue moves to Done and is closed.
3. **Given** the completed run, **When** the repository is inspected, **Then** no PR was created for this issue and no files other than the Specify spec projection were changed.

---

### Edge Cases

- If `README.md` were missing or lacked the substring or licence pointer, the verification would fail and a real fix would be needed; that is not the case on the current default branch.
- The substring check is case-sensitive and literal: `fabrik-test-alpha`.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `README.md` MUST exist at the repository root of the default branch.
- **FR-002**: `README.md` MUST contain the literal substring `fabrik-test-alpha`.
- **FR-003**: `README.md` MUST reference the Apache 2.0 licence, and a corresponding `LICENSE` file MUST be present.
- **FR-004**: Because FR-001 to FR-003 already hold, the Plan stage SHOULD emit `FABRIK_NO_WORK_NEEDED` on its own line alongside stage completion, rather than decomposing the work or proceeding to Implement.
- **FR-005**: The engine MUST complete the issue without creating a PR when the no-work-needed marker is emitted.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: All three README conditions are confirmed true with zero repository changes made to satisfy them.
- **SC-002**: The issue ends in Done and closed, with no PR linked to it.
- **SC-003**: The Implement, Review and Validate stages are recorded as skipped rather than run.

## Assumptions

- The default branch (`main`) is the reference for the verification.
- "Has the Apache 2.0 LICENSE pointer" is satisfied by the README's licence section naming Apache 2.0 together with a root-level `LICENSE` file containing the Apache 2.0 text.
- Specify completes normally; the no-work-needed decision is left to Plan, as the issue directs.

## Out of Scope *(optional)*

- Any edit to `README.md`, `LICENSE` or other repository files.
- Changes to the engine's no-work-needed or close-on-no-work behaviour.
- Creating a PR for this issue.
