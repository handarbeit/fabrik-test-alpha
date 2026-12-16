# Feature Specification: e2e cross-repo spawn

**Feature Branch**: `fabrik/issue-12510`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-beta because the work requires changes in both repos in strict order.

## What needs to change

### In handarbeit/fabrik-test-beta (the beta repo)
- Add an exported function HelloE2E202612161250224888() string to pkg/greeting/greeting.go returning the literal string \"e2e-cross-repo-spawn-20261216-125022-4888\".
- Add a test for it in pkg/greeting/greeting_test.go.

### In handarbeit/fabrik-test-alpha (this repo)
- Update main.go to call greeting.HelloE2E202612161250224888() (in addition to whatever it already does) and print the result.
- Run go mod tidy if needed.

## Constraint

Beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo.

This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token)."

## Background

This issue is an end-to-end regression scenario for cross-repo decomposition. It verifies two behaviors:

- **#803**: the spawn target repo is initialized on demand.
- **#1308**: a per-run-unique fixture token is used, so the final assertion can tell this run's output from any other run's.

The feature needs coordinated changes in two repositories with a strict ordering dependency. The beta repo (`handarbeit/fabrik-test-beta`) must gain a new greeting function first. The alpha repo (`handarbeit/fabrik-test-alpha`, this repo) then consumes it. Alpha cannot compile against a function that does not yet exist, so the work cannot be done in one repo alone.

The function name and string literal are fixed by the scenario. A per-run-unique token is already embedded in both. The scenario's final assertion checks that this exact text landed in the beta repo, so the values must be used verbatim.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Beta repo exposes the new greeting function (Priority: P1)

The beta repo gains an exported greeting function that returns the run-unique string. It also gains a test covering it. This is delivered as a separate spawned sub-issue targeting the beta repo, and it must land before the alpha change.

**Why this priority**: Alpha depends on it. Without it, nothing else can build, and the final assertion checks this repo's content.

**Independent Test**: In the beta repo, run the package tests for the greeting package. The new test passes and asserts the exact returned literal.

**Acceptance Scenarios**:

1. **Given** the beta repo's greeting package, **When** `HelloE2E202612161250224888()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-125022-4888`.
2. **Given** the beta repo's greeting test file, **When** the greeting tests run, **Then** a test for the new function exists and passes.

---

### User Story 2 - Alpha repo consumes and prints the beta function (Priority: P2)

Alpha's `main.go` calls the new beta function in addition to its existing behavior and prints the result.

**Why this priority**: It completes the cross-repo flow, but it can only be built after User Story 1 has landed.

**Independent Test**: With the beta change available, build and run alpha. Its output includes the run-unique string, and its existing output is unchanged.

**Acceptance Scenarios**:

1. **Given** the beta function exists and is resolvable, **When** alpha is built and run, **Then** the output includes `e2e-cross-repo-spawn-20261216-125022-4888`.
2. **Given** alpha's pre-existing behavior, **When** the change is applied, **Then** that behavior still occurs, because the new call is additive.

---

### User Story 3 - Decomposition happens through a spawned sub-issue (Priority: P1)

The pipeline decomposes the work by spawning a sub-issue in the beta repo, rather than making both changes from this issue.

**Why this priority**: Verifying cross-repo spawn is the purpose of the scenario.

**Independent Test**: After Plan, a sub-issue exists in `handarbeit/fabrik-test-beta` describing the beta change. It is ordered so that it completes before this issue's implementation.

**Acceptance Scenarios**:

1. **Given** the work spans two repos in strict order, **When** Plan runs, **Then** it emits a `FABRIK_SPAWN_CHILD_BEGIN` block targeting the beta repo.
2. **Given** the spawn target repo has not been initialized on demand, **When** the child is spawned, **Then** the repo is initialized as needed (#803).
3. **Given** the scenario finishes, **When** the final assertion runs, **Then** it finds the exact function name and string literal in the beta repo (#1308).

---

### Edge Cases

- The function name and literal must be used exactly as given. An invented or altered token makes the final assertion fail.
- Alpha must not be merged ahead of beta. If it were, alpha would reference a nonexistent function and fail to build.
- If dependency metadata in alpha needs updating to resolve the new beta function, it is tidied. If it needs no update, no change is made.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The beta repo (`handarbeit/fabrik-test-beta`) MUST export a function `HelloE2E202612161250224888() string` in `pkg/greeting/greeting.go`.
- **FR-002**: `HelloE2E202612161250224888()` MUST return exactly the literal `e2e-cross-repo-spawn-20261216-125022-4888`.
- **FR-003**: The beta repo MUST include a test for `HelloE2E202612161250224888` in `pkg/greeting/greeting_test.go`.
- **FR-004**: Alpha's `main.go` (this repo) MUST call `greeting.HelloE2E202612161250224888()` and print the result, in addition to its existing behavior.
- **FR-005**: Dependency metadata in alpha MUST be tidied (`go mod tidy`) if the change requires it.
- **FR-006**: The beta change MUST land before the alpha change.
- **FR-007**: The beta work MUST be decomposed into a spawned sub-issue targeting the beta repo, via a `FABRIK_SPAWN_CHILD_BEGIN` block emitted by Plan.
- **FR-008**: The exact function name and string literal given in this spec MUST be used verbatim. No substitute token may be invented.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the scenario completes, the beta repo contains `HelloE2E202612161250224888` and the literal `e2e-cross-repo-spawn-20261216-125022-4888` exactly as specified.
- **SC-002**: The beta greeting tests pass, including the new test.
- **SC-003**: Alpha builds and, when run, prints the run-unique string while preserving its prior output.
- **SC-004**: A sub-issue was spawned in the beta repo, and the beta change landed before the alpha change.

## Assumptions

- The beta repo already has a `pkg/greeting` package with `greeting.go` and `greeting_test.go`. If it does not, the spawn-target initialization (#803) is part of what is being verified.
- Alpha's `main.go` already imports the beta greeting package, or can import it once the function exists.
- The string token embedded in the names is a per-run timestamp and suffix, already fixed for this run.

## Out of Scope *(optional)*

- Any change to greeting behavior beyond the single new function.
- Changes to other files or packages in either repo.
- Any change to Fabrik engine behavior. This issue exercises existing spawn behavior and does not alter it.
