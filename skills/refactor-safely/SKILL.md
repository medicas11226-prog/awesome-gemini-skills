---
name: refactor-safely
description: >-
  Perform behavior-preserving refactoring in small, verified steps without
  breaking callers. Use when asked to clean up, simplify, extract modules,
  rename symbols, or pay down technical debt in existing code.
---

# Refactor Safely

Change structure without changing observable behavior. Never combine a structural refactor with a feature change or bug fix in the same unverified sweep.

## Steps

1. **Define the refactor boundary and goal.**
   - State the concrete structural smell being fixed (e.g., duplicated logic across 3 routes, 400-line function mixing I/O and domain rules, cyclic import) and the target shape.
   - Explicitly list what behavior must remain unchanged (public APIs, return shapes, error types, side effects).
   - **Done when:** the scope is bounded and you know which files are in and out of scope.

2. **Map the blast radius.**
   - Search the entire repository for every reference, import, re-export, test, and dynamic string reference to the symbols being changed.
   - **Done when:** every caller and consumer is accounted for.

3. **Establish a green safety net before editing.**
   - Run existing tests, typechecks, and linters to establish a baseline.
   - If the target code lacks test coverage, write focused **characterization tests** that lock in its current inputs, outputs, and edge-case behaviors first.
   - **Done when:** the baseline checks pass and the refactored behavior is protected by tests.

4. **Execute in small, reversible steps.**
   - Make one structural move at a time (e.g., extract helper → switch callers → delete dead code), keeping the codebase compiling and tests green after each step.
   - Prefer mechanical, low-risk moves over rewriting a module from scratch.
   - If a step unexpectedly breaks tests, pause and determine whether a hidden invariant was violated before proceeding.
   - **Done when:** the target structure is reached and no dead code, unused imports, or half-migrated helpers remain.

5. **Verify behavior preservation.**
   - Re-run the full relevant test suite, typechecker, and linter.
   - Inspect `git diff --stat` and `git diff` to confirm zero unintended behavior changes or formatting churn outside scope.
   - **Done when:** all checks pass and the diff is strictly structural.
