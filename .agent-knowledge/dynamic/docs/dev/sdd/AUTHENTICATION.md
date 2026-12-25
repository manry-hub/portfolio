# Authentication — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from `src/utils/auth.js`, `src/pages/api/auth/login.api.js`, `src/pages/api/auth/logout.api.js`, `src/pages/api/auth/check.api.js`, `src/pages/login/index.page.js`, and `src/pages/dashboard/index.page.js`.
> **Purpose:** Document identities, login/logout flows, token format, cookie lifecycle, and credential handling.

---

## 1. Identity Model

| Identity Type | Mechanism | Source | Notes |
| --- | --- | --- | --- |
| **Anonymous Public Visitor** | Unauthenticated | N/A | Can browse public pages, fetch `GET /api/projects`, and submit `POST /api/messages`. |
| **Single Admin User** | Environment credentials | `process.env.ADMIN_USERNAME`, `process.env.ADMIN_PASSWORD` | Compared with `crypto.timingSafeEqual` in `login.api.js`. **Risk:** Falls back to `'admin'` / `'admin'` if env vars are unset. |
| **Service / Machine Identities** | `Not Applicable` | N/A | No API keys, OAuth clients, or service accounts exist for Next.js API routes. |

---

## 2. Authentication Flow

```mermaid
sequenceDiagram
  actor Admin
  participant Login as "/login"
  participant LoginAPI as "POST /api/auth/login"
  participant Auth as "src/utils/auth.js"
  participant Dash as "/dashboard (SSR)"

  Admin->>Login: Enter username & password
  Login->>LoginAPI: POST { username, password }
  LoginAPI->>LoginAPI: Check in-memory IP rate limit (5 / 15 min)
  LoginAPI->>LoginAPI: safeCompare() vs env credentials
  alt Valid
    LoginAPI->>Auth: signToken({ username }, 86400)
    Auth-->>LoginAPI: HMAC-SHA256 JWT-like token
    LoginAPI-->>Login: 200 OK + Set-Cookie: auth_token (HttpOnly, SameSite=Strict, Secure in prod)
    Login->>Dash: Navigate to /dashboard
    Dash->>Auth: verifyToken(auth_token)
    Auth-->>Dash: { username, exp }
    Dash-->>Admin: Render dashboard
  else Invalid
    LoginAPI->>LoginAPI: Increment IP failure count
    LoginAPI-->>Login: 401 Unauthorized (remaining attempts)
  end
```

---

## 3. Token & Cookie Lifecycle

| Attribute | Current Implementation | Source |
| --- | --- | --- |
| Token format | Custom 3-part base64url JWT-like string (`{ alg: 'HS256', typ: 'JWT' }.{ payload, exp }.signature`) | `src/utils/auth.js` |
| Signing key | `process.env.JWT_SECRET`; throws fatal error at module load if unset in `NODE_ENV === 'production'`. In dev, generates random ephemeral key per process start (`dev_only_insecure_key_<hex>`). | `src/utils/auth.js` |
| Expiration (`exp`) | `86400` seconds (24 hours) | `signToken()` default |
| Cookie name | `auth_token` | `serializeAuthCookie()` |
| Cookie flags (set) | `HttpOnly; Path=/; Max-Age=86400; SameSite=Strict` (+ `; Secure` when `NODE_ENV === 'production'`) | `src/utils/auth.js` |
| Cookie flags (clear) | `auth_token=; HttpOnly; Path=/; Max-Age=0; SameSite=Strict` *(omits `; Secure`)* | `clearAuthCookie()` |
| Session revocation / refresh | Stateless token — no server-side blocklist, rotation, or refresh endpoint. Logging out clears the browser cookie only. | `logout.api.js` |
| Session check endpoint | `GET /api/auth/check` returns `200 { authenticated: true, user }` or `401 { authenticated: false }`. | `check.api.js` |

---

## 4. Credential & Brute-Force Protection

- **Timing-safe credential comparison:** `safeCompare()` in `src/pages/api/auth/login.api.js` uses `crypto.timingSafeEqual` (handles unequal buffer lengths by self-comparing before returning `false`).
- **Rate limiting:** In-memory `Map` keyed by `x-forwarded-for` (first entry) or `req.socket.remoteAddress`, allowing `5` failed attempts per `15`-minute window before returning `429 Too Many Requests`. Cleared on successful login.
- **Limitation:** In-memory rate limiting resets on serverless cold starts and is not shared across concurrent instances.

---

## 5. Observed Auth Gaps / Risks

1. **Default credentials fallback:** `login.api.js` lines 77–78 default `ADMIN_USERNAME` and `ADMIN_PASSWORD` to `'admin'` if env vars are missing — even in production.
2. **Custom JWT implementation:** `verifyToken()` does not use `crypto.timingSafeEqual` for signature comparison and does not verify `header.alg === 'HS256'`, despite `jsonwebtoken` (`^9.0.3`) being installed in `package.json`.
3. **Cookie clear attribute mismatch:** `clearAuthCookie()` omits `; Secure` in production.
4. **Trusting `x-forwarded-for`:** Rate-limit client IP relies on the first entry of `x-forwarded-for`, which can be spoofed unless overwritten by a trusted reverse proxy/edge platform.
5. **No MFA / password hashing:** Admin password is stored and compared as plaintext env var.
