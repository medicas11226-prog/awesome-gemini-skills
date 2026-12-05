---
name: security-audit-lite
description: >-
  Run a practical pre-merge security audit on a diff, endpoint, or codebase. Use
  when asked to check code for vulnerabilities, audit auth or API routes, scan
  for leaked secrets, or review security posture before release.
---

# Security Audit Lite

Find concrete, exploitable security flaws in real code—not theoretical checklists. Every finding must trace an actual untrusted input to a sensitive sink or broken trust boundary.

## Steps

1. **Map the attack surface.**
   - Identify entry points in scope: HTTP routes, server actions, webhooks, CLI inputs, file uploads, environment/config loaders, and database queries.
   - Identify trust boundaries: unauthenticated vs. authenticated users, user A vs. user B (multi-tenant/object ownership), and server vs. client bundles.
   - **Done when:** every entry point and trust boundary in scope is listed.

2. **Trace untrusted inputs and sensitive operations.**
   - Check each entry point and changed file against the high-impact vulnerability classes in [references/owasp-quick-checks.md](./references/owasp-quick-checks.md).
   - Verify framework protections before reporting (e.g., parameterized ORM queries, auto-escaping templates, middleware auth guards) so you do not raise false positives.
   - **Done when:** every entry point has been traced from input to sink.

3. **Check secrets and supply-chain exposure.**
   - Scan for committed credentials, tokens, webhook secrets, or `NEXT_PUBLIC_` / `VITE_` env vars leaking server-only secrets to the browser.
   - Check error handlers and loggers for tokens, passwords, or PII leakage.
   - **Done when:** config, env usage, and error paths in scope are checked.

4. **Produce an actionable security report.**
   - Rank findings as `Critical`, `High`, `Medium`, or `Low` based on exploitability and blast radius.
   - For each finding, include:
     - **Location:** exact `file:line`.
     - **Exploit path:** concrete step-by-step scenario showing how an attacker triggers it.
     - **Minimal fix:** exact patch or hardened code snippet.
   - If the user asked to fix the issues, apply the minimal patches and re-run tests to confirm nothing broke.
   - **Done when:** every finding is verified against the real code with zero speculative filler.
