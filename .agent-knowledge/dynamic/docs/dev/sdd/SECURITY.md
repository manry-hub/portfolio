# Security — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from repository source inspection (`main` branch, commit `8b44d30`).
> **Purpose:** Document security controls, secret handling, auditing, monitoring, privileged access, and observed findings. *(Cross-references [AUTHENTICATION.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/AUTHENTICATION.md) and [AUTHORIZATION.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/AUTHORIZATION.md) rather than duplicating them.)*

---

## 1. Secret Handling

No `.env` file contents were inspected or documented here. Environment variable **names** referenced in source code:

| Variable Name | Scope | Purpose | Failure Behavior if Missing |
| --- | --- | --- | --- |
| `JWT_SECRET` | Server only | HMAC-SHA256 signing key (`src/utils/auth.js`) | **Production:** throws fatal error. **Dev:** random per-process key. |
| `ADMIN_USERNAME` | Server only | Admin login username (`login.api.js`) | **Risk:** defaults to `'admin'`. |
| `ADMIN_PASSWORD` | Server only | Admin login password (`login.api.js`) | **Risk:** defaults to `'admin'`. |
| `VERCEL` | Platform | Triggers `/tmp` write fallback in `messages.api.js` | Falls back on `EROFS` error code instead. |
| `NODE_ENV` | Runtime | Enables `Secure` cookie flag, production Fathom analytics, fatal `JWT_SECRET` check | Defaults per Next.js runtime. |
| `NEXT_PUBLIC_WEBSITE_URL` | Public (bundled) | Canonical URL in `_app.page.js` and `Meta.js` | Renders `undefined` prefix. |
| `NEXT_PUBLIC_FATHOM_ID` | Public (bundled) | Fathom Analytics site ID (`_app.page.js`) | Analytics fails to initialize in prod. |
| `NEXT_PUBLIC_FATHOM_URL` | Public (bundled) | Fathom Analytics script URL (`_app.page.js`) | Analytics fails to initialize in prod. |

---

## 2. Implemented Security Controls

| Control Area | Current Implementation | Evidence |
| --- | --- | --- |
| Cookie flags | `HttpOnly`, `SameSite=Strict`, `Secure` (production) on `auth_token` | `src/utils/auth.js` |
| Input sanitization | Regex `stripHtml()` removes `<...>` tags; string length limits enforced | `src/pages/api/projects.api.js`, `src/pages/api/messages.api.js` |
| Upload validation | Allowlisted MIME types, 5MB decoded buffer cap, magic-byte file-signature verification, UUID filenames (`crypto.randomUUID()`) | `src/pages/api/upload.api.js` |
| Credential timing safety | `crypto.timingSafeEqual` on username and password comparisons | `src/pages/api/auth/login.api.js` |
| Login brute-force throttling | In-memory IP map (`5` attempts / `15` min window) | `src/pages/api/auth/login.api.js` |
| Reorder integrity | `PATCH /api/projects` verifies incoming IDs exactly match existing ID set | `src/pages/api/projects.api.js` |
| Legacy Lambda headers | `helmet()`, CORS allowlist, DOMPurify (`functions/index.js`); HSTS, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, CSP `upgrade-insecure-requests` (`functions/headers.js`) | `functions/*` *(not applied to Next.js app directly)* |

---

## 3. Audit, Logging & Monitoring

- **Application logging:** Standard `console.error`, `console.warn`, and `console.info` statements only. No structured audit log for admin logins, failed attempts, project mutations, or message deletions.
- **Analytics:** `fathom-client` tracks pageviews in production only (`_app.page.js`).
- **Alerting & SIEM:** None configured in repository.

---

## 4. Privileged Access

- Single admin account accesses `/login` → `/dashboard`.
- Repository has no RBAC, SSO, MFA, IP allowlist on `/login` or `/dashboard`, or audit trail for privileged changes.

---

## 5. Observed Security Gaps & Tech Debt

*(Documented as findings only — no source code was modified in this task.)*

| Severity | Finding | Location | Recommended Follow-up |
| --- | --- | --- | --- |
| High | Default `'admin'` / `'admin'` credential fallback if env vars are unset | `src/pages/api/auth/login.api.js:77-78` | Fail closed in production when `ADMIN_USERNAME` or `ADMIN_PASSWORD` is missing. |
| Medium | Custom JWT verification uses `!==` instead of `timingSafeEqual` and ignores `header.alg` | `src/utils/auth.js:52-79` | Use installed `jsonwebtoken` with explicit `algorithms: ['HS256']`. |
| Medium | No URL scheme validation on `buttonLink` (e.g., `javascript:` URIs) rendered in `<a href>` on `/projects` | `src/pages/api/projects.api.js:84`, `src/pages/projects/index.page.js:75` | Restrict to `https:`, `http:`, or relative paths (`/`). |
| Medium | Missing security headers (CSP, HSTS, `X-Frame-Options`, `X-Content-Type-Options`) in Next.js (`next.config.js`); headers only exist in legacy `functions/headers.js` | `next.config.js` | Add `async headers()` in `next.config.js` (or edge platform config). |
| Medium | In-memory login rate limiter resets on cold starts and isn't shared across serverless instances | `src/pages/api/auth/login.api.js:5-41` | Move to edge/distributed store if brute-force durability is required. |
| Low | `POST /api/messages` has no rate limit or spam protection (honeypot/CAPTCHA) | `src/pages/api/messages.api.js` | Add rate limiting or spam check to prevent inbox flooding. |
| Low | Legacy AWS Lambda runtime `nodejs14.x` (end-of-life) and outdated dependencies (Next 12, React 18) | `functions/serverless.yml`, `package.json` | Confirm whether `functions/` is retired; plan upgrades as needed. |
| Low | `/login/` and `/dashboard/` included in `public/sitemap.xml` | `scripts/generate-sitemap.js`, `public/sitemap.xml` | Exclude admin routes from sitemap generation. |
| Low | `clearAuthCookie()` omits `; Secure` flag in production | `src/utils/auth.js:112-114` | Match `Secure` attribute from `serializeAuthCookie()`. |
