# Code Review Checklist Reference

Use these targeted checks when the diff touches the corresponding area.

## Correctness & Edge Cases
- Empty collections, `null` / `undefined`, `0`, empty strings, and very large inputs.
- Off-by-one bounds in pagination, slices, loops, and date ranges.
- Partial failures: if step 2 of 3 fails, is state left half-written or orphaned?
- Error handling: are errors swallowed silently, logged without context, or leaking internal stack traces to users?

## API & Data Contracts
- Backward compatibility for existing clients (removed/renamed JSON fields, changed status codes, stricter validation).
- Idempotency on retries for mutating endpoints, webhooks, and background jobs.
- Database migrations: are `NOT NULL` columns added without defaults, locks held on large tables, or destructive drops shipped before code stops reading the column?

## Concurrency & Performance
- N+1 queries inside loops or unbounded `Promise.all` over user-controlled arrays.
- Missing timeouts, pagination limits, or resource cleanup (`close()`, `unsubscribe()`, `clearTimeout()`).
- Check-then-act races without transactions, unique constraints, or optimistic locking.

## Security Boundaries
- Authentication AND authorization (object-level ownership / IDOR) checked on every new endpoint or server action.
- User-controlled strings interpolated into SQL, shell commands, HTML, regexes, or file paths.
- Sensitive data (tokens, passwords, PII) excluded from logs, error messages, and client bundles.

## Tests
- Do tests assert real behavior rather than mocking the unit under test?
- Is the bug fix or new branch covered by at least one test that would fail if the change were reverted?
