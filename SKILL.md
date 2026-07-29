---
name: ftl
description: Fix-Test-Loop workflow for reliable code changes. Diagnose and fix the root cause, test the change together with its surrounding process using relevant unit and integration checks, then repeat until the full flow works. Use for bug fixes, regressions, failing tests, integration problems, or whenever the user invokes FTL or asks to make sure everything works together.
---

# FTL — Fix, Test, Loop

Do not stop when the edited function works in isolation. A change is done only when the behavior and its surrounding flow work together.

## 1. Fix the problem

1. Establish the expected behavior and reproduce the failure when possible.
2. Trace the relevant flow end to end: entry point, callers, changed component, downstream dependencies, side effects, error paths, and user-visible result.
3. Find the root cause. Do not patch only the reported symptom when a shared-path fix addresses every caller.
4. Make the smallest safe change that follows the repository's existing architecture, naming, style, security rules, and test conventions. Avoid unrelated refactors and new dependencies.
5. Add or update a regression test that fails for the original problem and passes with the fix.

## 2. Test the solution and surrounding flow

Run checks in widening rings, using the project's existing commands and frameworks:

1. **Focused check:** reproduce the original scenario and run the closest targeted test.
2. **Unit tests:** verify the changed logic, including meaningful success, boundary, and error behavior.
3. **Integration tests:** exercise the real interaction across affected modules or boundaries. Do not label a fully mocked unit test as integration coverage.
4. **Surrounding-flow tests:** verify relevant upstream callers, downstream effects, contracts, persistence, events, APIs, UI, or jobs so the overall process still works.
5. **Project checks:** run the smallest relevant combination of the broader test suite, typecheck, lint, and build.

Unit and integration coverage are both expected for cross-boundary behavior. If a layer is genuinely inapplicable or unavailable, state why and run the strongest available substitute. Never claim a check passed unless it was run successfully.

## 3. Loop until green

When any check fails:

1. Read the failure and determine whether it exposes the same root cause, a regression, an incorrect assumption, or a test-environment issue.
2. Fix the cause, not the assertion message. Do not weaken valid tests merely to make them pass.
3. Rerun the failed check first, then repeat the widening test rings affected by the new change.
4. Continue until all relevant checks pass together. If blocked, stop and report the exact blocker and unverified behavior instead of declaring success.

## Completion gate

Finish only when:

- The original failure is resolved and covered by a regression test.
- Relevant unit and integration tests pass.
- The surrounding end-to-end process behaves correctly, including important error paths.
- Applicable type, lint, build, security, and repository-standard checks pass.
- No relevant failure was ignored, skipped without explanation, or hidden by unrelated test changes.
- The final report lists changed files, commands run, outcomes, and any remaining risk or untested boundary.

Never run destructive, production, migration, billing, authentication, or sensitive-data tests without confirming the environment and obtaining required approval.
