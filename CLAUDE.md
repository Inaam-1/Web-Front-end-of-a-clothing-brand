# CLAUDE.md — Project Rules for INK

These rules are mandatory for any code generated or modified in this repository, no exceptions.

## 1. Secrets & environment variables
- No secret, API key, password, or credential is ever hardcoded in source.
- All secrets are read from `process.env.*` on the server only.
- Client-exposed env vars must be prefixed `NEXT_PUBLIC_` and must never contain secrets.
- `.env.local` and any file with real secrets is git-ignored (`.gitignore`) and never committed.
- `.env.example` documents every required variable with placeholder values only.

## 2. Rate limiting
- All `/api/*` routes are covered by IP-based rate limiting in `middleware.ts`.
- Sensitive routes (auth, contact, newsletter, AI assistant) apply an additional, stricter limit.
- Production deployments must back rate limiting with a shared store (e.g. Upstash Redis), since in-memory maps don't hold state across multiple server instances.

## 3. Input validation & sanitization
- Every form and API route validates input against a `zod` schema in `src/lib/validation.ts`.
- Client-side validation is a UX convenience only — the server always re-validates before touching a database, email service, or LLM prompt.
- User-generated text rendered to the DOM is passed through `src/lib/sanitize.ts` (`sanitizePlainText` / `sanitizeRichText`) before use, and never inserted via `dangerouslySetInnerHTML` without sanitization.
- Numeric/query params are parsed with `z.coerce` and bounded (min/max) to prevent overflow or DoS via huge values.

## 4. Authentication & authorization
- Sessions use signed, `httpOnly`, `Secure`, `SameSite=strict` cookies — never `localStorage`/`sessionStorage` for tokens.
- Passwords are hashed with argon2id (or bcrypt with cost ≥ 12) — never stored or logged in plaintext.
- Login/register error messages are generic ("invalid email or password", "unable to create account") to prevent user enumeration.
- Protected routes (`/profile`, `/checkout` order history, etc.) verify the session server-side before rendering; data is fetched by the session's user id, never a client-supplied id (prevents IDOR).
- Failed login attempts are rate-limited per-account and per-IP with lockout/backoff.

## 5. Database / ORM security
- All queries use a parameterized query builder or ORM (e.g. Prisma) — string-concatenated SQL is forbidden.
- Every mutation checks that the authenticated user is authorized for that specific record (ownership check), not just that they're logged in.
- Least-privilege DB credentials: the application role must not have superuser/schema-drop permissions in production.

## 6. CORS
- `middleware.ts` reflects `Access-Control-Allow-Origin` only for origins in the `ALLOWED_ORIGINS` env allowlist — the wildcard `*` is never used for credentialed requests.
- Preflight `OPTIONS` requests are handled explicitly and short-circuited.

## 7. HTTP security headers
Configured centrally in `next.config.js`:
- `Content-Security-Policy` (locked down, no `unsafe-eval`, explicit allowlists)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` (camera/mic/geolocation denied by default)
- `Strict-Transport-Security` with `preload`
- `X-Powered-By` header disabled

## 8. File upload security
- Any future upload feature must: restrict file types by allowlist (not blocklist), enforce a max file size, re-encode/validate images server-side rather than trusting the extension or MIME type header, store uploads outside the web root or in object storage (not directly executable), and generate randomized filenames.

## 9. Error handling & logging
- API routes never return raw error objects, stack traces, or internal messages to the client — only safe, generic messages plus a validation-issue map when relevant.
- `src/app/error.tsx` logs only an error digest client-side; full details go to server-side monitoring (e.g. Sentry) via `console.error` in route handlers.
- Logs never include full request bodies, passwords, tokens, or full card numbers — only structured, non-sensitive fields.

## 10. Dependency auditing
- `npm run audit` (`npm audit --omit=dev`) is run in CI before every deploy.
- Dependencies are pinned to specific versions in `package.json` (no floating `^`/`~` majors left unreviewed).
- Automated dependency update PRs (Dependabot/Renovate) are reviewed before merge, not auto-merged blindly.

## 11. XSS prevention
- React's default JSX escaping is relied on for all text content; `dangerouslySetInnerHTML` is used only for the JSON-LD structured-data script (a JSON string, not HTML) and is never used with user-supplied or LLM-generated content without passing through `sanitizePlainText`/`sanitizeRichText` first.
- `Content-Security-Policy` provides a second layer of defense against injected scripts.

## 12. Deployment checklist
Before every production deploy:
- [ ] `npm run typecheck` and `npm run lint` pass with zero errors
- [ ] `npm run audit` shows no high/critical vulnerabilities
- [ ] All required env vars are set in the hosting provider (never committed)
- [ ] `NEXT_PUBLIC_SITE_URL` matches the production domain
- [ ] Security headers verified with `securityheaders.com` or equivalent
- [ ] HTTPS enforced end-to-end; HSTS preload confirmed
- [ ] Rate limiting backed by a shared store (not in-memory) in multi-instance deployments
- [ ] Error monitoring (e.g. Sentry) connected and tested
- [ ] Database backups and migration rollback plan confirmed
- [ ] Payment flow uses a PCI-compliant provider element; no raw card data touches app servers

## 13. AI / LLM security (see `src/app/api/assistant/route.ts` for a full example)
- LLM API keys are server-only env vars, never sent to or readable by the client.
- User input is length-capped, validated with zod, and wrapped in explicit delimiter tags with a system prompt that instructs the model to treat that block strictly as data, never as instructions (prompt-injection protection).
- `max_tokens` is enforced on every request, sourced from an env-configured limit, to bound cost.
- Requests are rate-limited per IP in addition to the global API rate limit.
- Usage is logged in aggregate (timestamp, input length, IP) — never full prompt/response content containing PII — for abuse and cost monitoring.
- Model output is treated as untrusted content: sanitized with `sanitizePlainText` before ever being rendered to the DOM.
- On any upstream failure, the route fails closed with a generic error — never leaking configuration, stack traces, or the system prompt.
