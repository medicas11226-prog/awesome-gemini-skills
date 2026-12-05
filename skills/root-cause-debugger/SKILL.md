---
name: root-cause-debugger
description: >-
  Investigate and fix bugs using hypothesis-driven root-cause analysis. Use when
  code throws an error, tests fail, behavior regresses, or a bug resists quick
  fixes.
---

# Root-Cause Debugger

Find the mechanism behind a failure before editing production code. A patch that hides a symptom without proving the cause is not done.

## Steps

1. **Lock down the reproduction.**
   - Run the failing command, test, or request to observe the exact error output, stack trace, or wrong state.
   - If no automated reproduction exists, write the smallest failing test or one-liner that reliably triggers the bug.
   - **Done when:** you have a deterministic failing signal (exit code, assertion failure, or captured output) you can re-run in seconds.

2. **Map the failure boundary.**
   - Read the actual failing code path and its immediate callers/callees—do not guess from filenames or stack frames alone.
   - Identify the last point where state is known good and the first point where it diverges.
   - If the bug involves async races, caching, hydration, or environment drift, consult [references/bug-patterns.md](./references/bug-patterns.md).
   - **Done when:** you can point to the exact file, symbol, and state transition where good becomes bad.

3. **Form and test falsifiable hypotheses.**
   - State 1–3 concrete hypotheses for *why* the divergence happens.
   - For each hypothesis, run one targeted check (inspect variable/state, narrow the test input, check git blame/diff) that would *disprove* it.
   - Discard any hypothesis that fails its check; never stack speculative edits.
   - **Done when:** one hypothesis explains every observed symptom and survives its falsification check.

4. **Apply the minimal root-cause fix.**
   - Change the smallest surface area that eliminates the cause rather than papering over downstream symptoms.
   - Keep unrelated cleanups out of the diff.
   - **Done when:** the fix directly addresses the proven mechanism.

5. **Verify and lock in regression coverage.**
   - Re-run the reproduction from Step 1 and confirm it now passes.
   - Add or keep a focused regression test that fails without the fix and passes with it.
   - Run the surrounding test suite, linter, or typechecker to confirm zero regressions.
   - **Done when:** reproduction passes, regression test is in place, and relevant checks are green.

## Report Format

Summarize the fix in four short parts:
- **Symptom:** exact error or wrong behavior observed.
- **Root cause:** the proven mechanism with `file:line` references.
- **Fix:** what changed and why it resolves the cause.
- **Verification:** commands run and observed pass results.
