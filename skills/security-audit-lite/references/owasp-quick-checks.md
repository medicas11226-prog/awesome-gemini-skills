# OWASP Quick Checks Reference

Focus on concrete exploit paths across these high-frequency vulnerability classes.

## 1. Broken Access Control & IDOR
- Does every route/action verify **both** authentication (who are you?) and authorization (do you own or have permission for this specific `id` / `tenantId`)?
- Can a user tamper with `userId`, `role`, `isAdmin`, or `price` in the request body (mass assignment)?
- Are webhook endpoints verifying cryptographic signatures (HMAC) using constant-time comparison?

## 2. Injection
- **SQL / NoSQL:** String interpolation or concatenation into raw queries (`$queryRawUnsafe`, `SELECT ... ${id}`), or unvalidated query operators (`$ne`, `$gt`) passed straight from `req.body`.
- **Command injection:** Passing untrusted input to `exec`, `spawn` with `shell: true`, or Python `subprocess(..., shell=True)`.
- **XSS:** `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, or unvalidated `javascript:` URLs in `href`/`src`.
- **Path traversal:** Joining user filenames with `path.join` without verifying the resolved path stays inside the intended base directory.

## 3. SSRF & Open Redirects
- Fetching user-supplied URLs on the server (link previews, webhooks, image proxies) without blocking private/loopback/metadata IP ranges (`127.0.0.1`, `169.254.169.254`, `::1`, `10.0.0.0/8`).
- Redirecting to user-supplied `next` / `redirectTo` query params without enforcing a relative path or allowlisted origin.

## 4. Cryptography, Auth & Sessions
- Passwords hashed with fast hashes (`MD5`, `SHA-256`) instead of `bcrypt`, `scrypt`, or `argon2`.
- Predictable tokens (`Math.random()`) instead of `crypto.randomBytes` / `secrets.token_urlsafe`.
- Cookies missing `HttpOnly`, `Secure`, or `SameSite` flags; overly broad CORS (`Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`).

## 5. Denial of Service & Resource Exhaustion
- Missing payload size limits, pagination caps, or rate limits on auth, upload, and expensive AI/compute endpoints.
- Catastrophic regex backtracking (ReDoS) on untrusted input.
