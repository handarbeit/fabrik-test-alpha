# Feature Specification: Cross-repo decomposition e2e scenario (beta greeting function, alpha caller)

**Feature Branch**: `fabrik/issue-12217`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-beta because the work requires changes in both repos in strict order.

## What needs to change

### In handarbeit/fabrik-test-beta (the beta repo)
- Add an exported function HelloE2E202612160601123138() string to pkg/greeting/greeting.go returning the literal string \"e2e-cross-repo-spawn-20261216-060112-3138\".
- Add a test for it in pkg/greeting/greeting_test.go.

### In handarbeit/fabrik-test-alpha (this repo)
- Update main.go to call greeting.HelloE2E202612160601123138() (in addition to whatever it already does) and print the result.
- Run go mod tidy if needed.

## Constraint

Beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo.

This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token)."

## Background

This issue is an end-to-end regression scenario for Fabrik's cross-repo decomposition. A single piece of work needs changes in two repositories with a strict ordering dependency: the alpha repo (this one) cannot call a function that does not yet exist in the beta repo. The pipeline is therefore expected to split the work, creating a child issue in the beta repo for the beta-side change, and to have that change land before the alpha-side change.

The scenario guards two earlier fixes:

- **#803** — on-demand initialisation of a spawn-target repository (the beta repo must be usable as a spawn target without prior manual set-up).
- **#1308** — per-run-unique fixture tokens. The function name and string literal in this issue embed a token unique to this test run. The scenario's final assertion checks that exactly this text appears in the beta repo, so the names and values must be used exactly as given, never substituted or regenerated.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Beta repo gains the greeting function (Priority: P1)

The beta repo exposes a new exported greeting function that returns the run-unique string, with a test proving it.

**Why this priority**: This is the prerequisite. Alpha's change cannot compile or land without it, and the scenario's final assertion inspects the beta repo for this exact text.

**Independent Test**: In the beta repo alone, build and run its tests; the new test passes and the function returns the exact literal.

**Acceptance Scenarios**:

1. **Given** the beta repo's greeting package, **When** `HelloE2E202612160601123138()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-060112-3138`.
2. **Given** the beta repo's greeting test file, **When** the beta test suite runs, **Then** a test covering this function exists and passes.
3. **Given** the work is decomposed, **When** the pipeline processes this issue, **Then** the beta-side change is carried by a sub-issue created in the beta repo, not by an edit made directly from the alpha issue.

---

### User Story 2 - Alpha repo calls the beta function and prints the result (Priority: P2)

The alpha repo's main program calls the new beta greeting function, in addition to its existing behaviour, and prints the returned value.

**Why this priority**: It completes the end-to-end flow, but it depends on User Story 1 landing first.

**Independent Test**: With the beta change available, build and run the alpha program; its output includes `e2e-cross-repo-spawn-20261216-060112-3138` and its previous output/behaviour is unchanged.

**Acceptance Scenarios**:

1. **Given** the beta function is available to alpha, **When** the alpha program runs, **Then** it prints the string `e2e-cross-repo-spawn-20261216-060112-3138` in addition to its prior output.
2. **Given** alpha's dependency metadata may be out of date after the new import, **When** the change is finished, **Then** the module metadata is tidy (a tidy step is run if needed) and the project builds.

---

### User Story 3 - Ordering is enforced between the two repos (Priority: P1)

The alpha change does not land before the beta change.

**Why this priority**: Landing in the wrong order would leave alpha referencing a non-existent function; verifying ordering is the point of the scenario.

**Independent Test**: Observe that the alpha work is blocked on the beta sub-issue and that the beta change is merged before the alpha change is merged.

**Acceptance Scenarios**:

1. **Given** the beta sub-issue is not yet complete, **When** the alpha issue would otherwise proceed to implement the alpha change, **Then** it waits on the beta sub-issue.
2. **Given** the beta sub-issue has landed, **When** the alpha issue proceeds, **Then** its change builds against the new beta function.

---

### Edge Cases

- The beta repo has not previously been used as a spawn target (the #803 case): the sub-issue must still be created and worked successfully.
- A previous run of this scenario left similar fixtures behind: the per-run-unique token ensures this run's name and literal are distinguishable, and they must be used verbatim.
- The function name or literal must not be altered (case, digits, hyphens) — the final assertion matches on exact text.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The beta repo (`handarbeit/fabrik-test-beta`) MUST expose an exported function named exactly `HelloE2E202612160601123138` in its greeting package, taking no arguments and returning a string.
- **FR-002**: `HelloE2E202612160601123138()` MUST return exactly the string `e2e-cross-repo-spawn-20261216-060112-3138`.
- **FR-003**: The beta repo MUST include a test for `HelloE2E202612160601123138` in the greeting package's test file, and the test MUST pass.
- **FR-004**: The alpha repo's main program MUST call `greeting.HelloE2E202612160601123138()` and print the returned value, while preserving its existing behaviour.
- **FR-005**: The alpha repo's module metadata MUST be tidied if needed so the project builds with the new dependency.
- **FR-006**: The beta-side work MUST be decomposed into a sub-issue created in the beta repo, spawned from this issue's planning, rather than made directly in the alpha repo's change.
- **FR-007**: The beta-side change MUST land before the alpha-side change.
- **FR-008**: The function name and string literal MUST be used exactly as given in this spec; no alternative names or values may be introduced.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the run, the beta repo's default branch contains the text `HelloE2E202612160601123138` and `e2e-cross-repo-spawn-20261216-060112-3138` (the scenario's final assertion).
- **SC-002**: The beta repo's test suite passes with the new test included.
- **SC-003**: Running the alpha program prints `e2e-cross-repo-spawn-20261216-060112-3138` and the alpha project builds and its tests pass.
- **SC-004**: A sub-issue for the beta repo exists as a child of this issue, and it was merged before the alpha change was merged.

## Assumptions

- The beta repo already has a greeting package and test file in which the new function and test can be added, and the alpha repo already has a main program and a dependency on the beta repo's module.
- "In addition to whatever it already does" means alpha's existing output is retained and the new value is printed as an additional output.
- The exact placement and form of the print (for example, its own line) is left to implementation, provided the literal appears in the program output.
- The beta repo is reachable by the pipeline as a spawn target, per the #803 behaviour under test.

## Out of Scope

- Any changes to Fabrik engine behaviour; this is a test scenario, not a feature.
- Additional functions, packages, or behaviour in either repo beyond those listed.
- Cleanup or reuse of fixtures from previous scenario runs.

## Source References

- Fabrik issue #803 — on-demand spawn-target repo initialisation
- Fabrik issue #1308 — per-run-unique fixture token
