---
name: commit-and-changelog
description: >-
  Craft clean Conventional Commits, PR descriptions, or Keep a Changelog release
  notes from git diffs and commit history. Use when asked to commit changes,
  write a commit message, draft a PR body, or update CHANGELOG.md.
---

# Commit and Changelog

Turn raw git diffs into clean, atomic commits and human-readable release notes—without accidentally committing secrets, debug leftovers, or unrelated edits.

## Steps

1. **Inspect the working tree and diff.**
   - Run `git status --short`, `git diff --staged`, and `git diff` (or `git log <base>..HEAD` for PRs/changelogs).
   - Check the repo's recent commit style (`git log -n 10 --oneline`) so scope names and conventions match existing history.
   - **Done when:** you know every changed file and whether staged and unstaged changes belong together.

2. **Run the pre-commit hygiene check.**
   - Scan the diff for:
     - Hardcoded API keys, tokens, `.env` files, or private keys.
     - Leftover `console.log`, `print()`, `debugger`, or commented-out blocks.
     - Unrelated formatting noise or unintended lockfile/build-artifact changes.
   - If any hygiene issue appears, flag the exact file and line to the user before committing.
   - **Done when:** the diff is clean or the user has explicitly acknowledged any flagged items.

3. **Group into logical units (when committing).**
   - If the working tree mixes unrelated concerns (e.g., a bug fix plus a docs update or refactor), propose splitting into separate atomic commits rather than one catch-all commit.
   - **Done when:** each commit represents one coherent change that leaves the repo buildable.

4. **Write the output in the requested format.**
   - **Commit message (Conventional Commits):**
     - Header: `<type>(<optional-scope>): <imperative summary>` (≤ 72 chars, lowercase, no trailing period).
     - Allowed types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`. Add `!` after type/scope for breaking changes and include a `BREAKING CHANGE:` footer.
     - Body (only when the *why* is not obvious from the header): 1–3 concise bullets explaining motivation and impact.
   - **PR description:**
     - **Summary:** 2–3 bullets on what changed and why.
     - **Verification:** exact commands/tests run and results.
     - **Notes / Risks:** breaking changes, migrations, or follow-ups (omit if none).
   - **Changelog entry (Keep a Changelog):**
     - Group user-facing changes under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.
     - Rewrite internal commits into user-facing impact; omit internal `chore`/`test` noise unless it affects users.
   - **Done when:** every claim in the message, PR, or changelog is directly backed by the inspected diff.

5. **Execute only what was asked.**
   - Only run `git commit` or edit `CHANGELOG.md` when the user asked to perform the action (otherwise present the drafted text).
   - Never run `git push`, `--amend` on pushed commits, or `--no-verify` unless explicitly requested.
   - **Done when:** `git status` confirms the intended state.
