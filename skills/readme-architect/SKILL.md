---
name: readme-architect
description: >-
  Write or overhaul a GitHub README.md grounded in the actual codebase. Use when
  creating a new README, improving project documentation for open-source
  adoption, or auditing an outdated README against current code.
---

# README Architect

Write a README that gets a developer from landing on the repo to a working result in under two minutes—with every command, flag, and file path verified against the real codebase.

## Steps

1. **Read the project's ground truth before writing a word.**
   - Inspect the repo root, manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`), entry points, CLI flags, env templates (`.env.example`), and license.
   - If a `README.md` already exists, compare every command, env var, and link against the current codebase to list what is stale or broken.
   - **Done when:** you know the real install command, run command, prerequisites, and public interface from source files—never guess or invent flags.

2. **Define the hero and reader path.**
   - Draft a crisp 1-sentence value proposition: *what it does*, *who it is for*, and *why it is better/faster than the default alternative*.
   - Choose the right structure from [references/readme-template.md](./references/readme-template.md) based on project type (CLI tool, library/SDK, web app, or skill/template pack).
   - **Done when:** the first screen answers "What is this?" and "How do I run it?" without scrolling past walls of badges or prose.

3. **Draft high-signal sections.**
   - **Quickstart:** copy-pasteable install + minimal working example that succeeds on a fresh machine.
   - **Features / Usage:** concrete examples with expected output rather than vague marketing adjectives.
   - **Configuration:** table of required vs. optional env vars or options (with defaults), sourced directly from code.
   - **Troubleshooting / FAQ (only if real gotchas exist):** common setup pitfalls observed in the repo.
   - **Done when:** every code block, file link, and config key matches the repository verbatim.

4. **Verify accuracy and scannability.**
   - Check that all relative links point to existing files.
   - Cut filler phrases ("blazingly fast", "revolutionary", "seamless") and replace them with concrete facts (supported runtimes, exact outputs, zero-dependency, etc.).
   - **Done when:** the README is concise, scannable in 30 seconds, and 100% consistent with the codebase.
