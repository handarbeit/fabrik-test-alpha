# Feature Specification: e2e cross-repo spawn

**Feature Branch**: `fabrik/issue-12386`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-beta because the work requires changes in both repos in strict order. In handarbeit/fabrik-test-beta: add an exported function HelloE2E202612160904221248() string to pkg/greeting/greeting.go returning the literal string \"e2e-cross-repo-spawn-20261216-090422-1248\", and add a test for it in pkg/greeting/greeting_test.go. In handarbeit/fabrik-test-alpha (this repo): update main.go to call greeting.HelloE2E202612160904221248() (in addition to whatever it already does) and print the result; run go mod tidy if needed. Constraint: beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo. This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token)."

## Background

This issue is a live end-to-end regression scenario for cross-repo decomposition. It exercises two earlier fixes:

- **#803**: on-demand initialisation of a spawn-target repo.
- **#1308**: a per-run-unique fixture token, so each run's final assertion can tell its own output from any other run's.

The work spans two repositories with a strict ordering dependency. The alpha repo (this one) cannot import a greeting function that does not yet exist in the beta repo. So the Plan stage is expected to decompose the work by spawning a child issue in `handarbeit/fabrik-test-beta` for the beta half. The alpha half then follows once beta has landed.

The function name and string literal contain a per-run-unique token. They must be used exactly as written, because the scenario's final assertion checks that this exact text landed in the beta repo.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Beta repo exposes the unique greeting function (Priority: P1)

The beta repo gains an exported greeting function returning the run-unique literal, with a test. This is the prerequisite that the alpha change depends on, and it is delivered through a child issue spawned in the beta repo.

**Why this priority**: Alpha cannot compile against a function that does not exist, and the scenario's final assertion inspects the beta repo for this exact text.

**Independent Test**: In the beta repo, run the greeting package's tests. The new test passes, and the function returns exactly `e2e-cross-repo-spawn-20261216-090422-1248`.

**Acceptance Scenarios**:

1. **Given** the beta repo's greeting package, **When** `HelloE2E202612160904221248()` is called, **Then** it returns `e2e-cross-repo-spawn-20261216-090422-1248`.
2. **Given** the beta repo's greeting test file, **When** the tests run, **Then** a test covering this function exists and passes.
3. **Given** this issue reaches Plan, **When** Plan decomposes the work, **Then** it emits a `FABRIK_SPAWN_CHILD_BEGIN` block targeting the beta repo, and a child issue is created there.

---

### User Story 2 - Alpha repo calls and prints the beta greeting (Priority: P2)

After beta has landed, the alpha repo's entry point calls `greeting.HelloE2E202612160904221248()` in addition to its existing behaviour and prints the result.

**Why this priority**: It is the consumer side of the cross-repo dependency and can only be completed once the beta change is available.

**Independent Test**: Build and run the alpha program. Its output includes `e2e-cross-repo-spawn-20261216-090422-1248`, and its existing output is still produced.

**Acceptance Scenarios**:

1. **Given** the beta change has landed, **When** the alpha program runs, **Then** it prints `e2e-cross-repo-spawn-20261216-090422-1248` alongside its pre-existing output.
2. **Given** the alpha change, **When** the module is built, **Then** it compiles, with `go mod tidy` run if the module files need it.

---

### Edge Cases

- If the alpha work were attempted before the beta change landed, the build would fail on the missing function. The ordering constraint must prevent this.
- The function name and literal must not be altered, abbreviated, or replaced with a freshly generated token, since the final assertion matches the exact text.
- The alpha entry point's existing behaviour must be preserved, not replaced.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The beta repo (`handarbeit/fabrik-test-beta`) MUST export a function `HelloE2E202612160904221248() string` in `pkg/greeting/greeting.go`.
- **FR-002**: That function MUST return exactly the string `e2e-cross-repo-spawn-20261216-090422-1248`.
- **FR-003**: The beta repo MUST include a test for that function in `pkg/greeting/greeting_test.go`.
- **FR-004**: The alpha repo's `main.go` MUST call `greeting.HelloE2E202612160904221248()` in addition to its existing behaviour and print the result.
- **FR-005**: `go mod tidy` MUST be run in the alpha repo if needed, so the module builds cleanly.
- **FR-006**: The beta change MUST land before the alpha change, because alpha depends on the beta function.
- **FR-007**: The Plan stage MUST emit a `FABRIK_SPAWN_CHILD_BEGIN` block targeting the beta repo to decompose the work.
- **FR-008**: The function name and string literal MUST be used verbatim as given in this spec, with no substitution of a different name or token.

### Key Entities *(if applicable)*

- **Parent issue (alpha)**: This issue, which owns the alpha-side change and drives the decomposition.
- **Child issue (beta)**: The spawned sub-issue in `handarbeit/fabrik-test-beta`, which owns the beta-side change.
- **Run-unique token**: The identifier baked into the function name and literal, which the scenario's final assertion matches.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A child issue targeting `handarbeit/fabrik-test-beta` is created from this issue's Plan output.
- **SC-002**: After the run, the beta repo contains the exact function name `HelloE2E202612160904221248` and the exact literal `e2e-cross-repo-spawn-20261216-090422-1248`.
- **SC-003**: The beta repo's greeting tests pass, including the new test.
- **SC-004**: The alpha program builds and its output includes the literal `e2e-cross-repo-spawn-20261216-090422-1248`.
- **SC-005**: The beta change is merged before the alpha change.

## Assumptions

- The `pkg/greeting` package already exists in the beta repo, and alpha already imports it, or can import it, as `greeting`.
- The `fabrik:yolo` label on this issue means the pipeline auto-advances. The Specify output is therefore not held for human approval.
- "Run `go mod tidy` if needed" means only when the module files would otherwise be out of date.

## Out of Scope *(optional)*

- Any change to the beta or alpha repos beyond the function, its test, and the alpha call and print.
- Changes to Fabrik engine behaviour. This issue only exercises the existing spawn mechanism.
- Alternative token or function naming schemes.

## Source References *(optional)*

- #803 — on-demand spawn-target repo init
- #1308 — per-run-unique fixture token
