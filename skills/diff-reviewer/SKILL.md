---
name: diff-reviewer
description: >-
  Perform a high-signal code review on staged changes, a branch diff, or a pull
  request. Use when asked to review code, check a diff before merging, or audit
  a PR for bugs and regressions.
---

# Diff Reviewer

Review code changes like a senior maintainer: surface real bugs, broken contracts, and hidden risks first, and skip style noise a linter should handle.

## Steps

1. **Collect the exact diff and context.**
   - Inspect the target diff (`git diff --staged`, `git diff main...HEAD`, or the specified files/PR).
   - Identify the stated goal of the change from the user prompt, commit messages, or PR description.
   - **Done when:** every modified and added file in scope has been read.

2. **Verify surrounding callers and contracts.**
   - Do not review hunks in isolation. For every changed function signature, data shape, API route, or exported symbol, inspect its callers, types, and tests in the repo.
   - Check for silent contract breaks: renamed fields, changed nullability, altered error codes, or missing migrations.
   - **Done when:** every interface change has been cross-checked against its consumers.

3. **Audit against high-impact failure modes.**
   - Evaluate the diff for correctness, edge cases, concurrency, security, performance, and test gaps.
   - For specialized checks (DB migrations, auth boundaries, React/API pitfalls), consult [references/review-checklist.md](./references/review-checklist.md).
   - **Done when:** every changed file has been checked for blockers and edge cases.

4. **Filter and rank findings.**
   - Drop personal style preferences, speculative refactors, and issues already enforced by project formatters/linters.
   - Classify each surviving finding by severity:
     - **Blocker:** bug, data loss, security flaw, broken contract, or crash in production.
     - **Important:** edge-case failure, missing critical test, performance regression, or maintainability trap.
     - **Nit:** optional, low-effort polish (keep to at most 3 items).
   - **Done when:** every finding cites an exact `file:line`, explains the concrete failure scenario, and proposes a specific fix.

## Output Format

1. **Verdict:** `Approve`, `Approve with suggestions`, or `Request changes` + 1-sentence summary.
2. **Findings** grouped by `Blockers`, `Important`, and `Nits`. Each item uses:
   - `path/to/file.ext:line` — **Short title**
   - **Why it matters:** concrete failure mode or risk.
   - **Suggested fix:** minimal code snippet or exact change.
3. **Missing verification:** any tests or manual checks that should be run before merge.

If there are no blockers or important findings, say so directly—never invent issues to look thorough.
