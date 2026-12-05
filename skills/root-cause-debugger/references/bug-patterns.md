# Tricky Bug Patterns Reference

Consult this reference when a bug is intermittent, environment-dependent, or disappears under a debugger.

## 1. Async & Concurrency
- **Race conditions:** Two async calls mutate shared state and resolve out of order. Check for missing `AbortController`, request sequence IDs, or optimistic updates without rollback.
- **Unawaited promises:** Fire-and-forget async calls inside loops, hooks, or shutdown handlers silently drop errors or finish after teardown.
- **Stale closures:** Event handlers, timers, or React effects capture an outdated variable reference. Check dependency arrays and ref usage.

## 2. Caching & State
- **Mutation of shared objects:** Shallow copies (`{ ...obj }`, `Array.slice()`) share nested references; mutating nested fields corrupts unrelated state or memoized caches.
- **Key collisions:** Cache keys missing tenant ID, locale, auth scope, or query params return another caller's data.
- **Hydration mismatch (SSR/CSR):** Server renders differ from initial client render due to `Date.now()`, `Math.random()`, `window` checks, or timezone differences.

## 3. Environment & Boundaries
- **Timezone / DST bugs:** Mixing local time and UTC, or adding `86400000ms` instead of calendar days.
- **Path & encoding drift:** Hardcoded `/` vs `\` on Windows, case-sensitive Linux vs case-insensitive macOS/Windows filenames, or CRLF vs LF line endings.
- **Dependency / lockfile mismatch:** Works locally because a transitive package or global CLI differs from CI. Compare lockfile, runtime version, and env vars first.

## 4. Narrowing Strategy
- **Binary search with `git bisect`:** When a regression appeared between a known-good commit and `HEAD`, bisect with the reproduction script from Step 1.
- **Input minimization:** Cut the failing payload or test fixture in half until removing any remaining field makes the bug vanish.
