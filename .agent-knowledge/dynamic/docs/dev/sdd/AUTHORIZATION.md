# Authorization — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from `src/pages/api/*.api.js` and `src/pages/dashboard/index.page.js`.
> **Purpose:** Document access-control policy, resource scope, and enforcement boundaries.

---

## 1. Access-Control Model

**Binary Authentication Gate (Public vs Single Admin).**

There is no RBAC, ABAC, multi-tenant isolation, or OAuth scope system. Any request carrying a valid, unexpired `auth_token` cookie is granted full admin permissions over all projects, uploads, and messages.

*(Identity and token mechanics are documented in [AUTHENTICATION.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/AUTHENTICATION.md).)*

---

## 2. Permission Matrix

| Resource / Action | Public Visitor | Authenticated Admin | Enforcement Point |
| --- | --- | --- | --- |
| View `/`, `/projects`, `/environtment`, `/resume`, `/contact`, `/login`, `/404` | Allow | Allow | Public Next.js routes |
| View `/dashboard` | Deny (`302` → `/login`) | Allow | `getServerSideProps` in `src/pages/dashboard/index.page.js` |
| `GET /api/projects` | Allow | Allow | `src/pages/api/projects.api.js` |
| `POST / PUT / PATCH / DELETE /api/projects` | Deny (`401`) | Allow | `isAuthenticated(req)` in `projects.api.js` |
| `POST /api/messages` | Allow | Allow | Public submission in `src/pages/api/messages.api.js` |
| `GET / DELETE /api/messages` | Deny (`401`) | Allow | `isAuthenticated(req)` in `messages.api.js` |
| `POST /api/upload` | Deny (`401`) | Allow | `isAuthenticated(req)` in `src/pages/api/upload.api.js` |
| `GET /api/auth/check` | Deny (`401`) | Allow (`200`) | `src/pages/api/auth/check.api.js` |
| `POST /api/auth/login` | Allow (rate-limited) | Allow | `src/pages/api/auth/login.api.js` |
| `POST /api/auth/logout` | Allow | Allow | `src/pages/api/auth/logout.api.js` |
| `POST /message` (legacy AWS Lambda) | Allow if CORS `Origin` matches | Allow if CORS `Origin` matches | `functions/index.js` (`ORIGINS` check) |

---

## 3. Resource Scope & Validation Boundaries

- **Projects:** Mutating endpoints restrict `category` to `['web', 'mobile']` and `model.type` to `['laptop', 'phone']`. `PATCH` (reorder) rejects payloads containing unknown IDs or missing existing IDs in the target category.
- **Uploads:** Restricted to authenticated admin; enforces allowed MIME types (`image/webp`, `image/png`, `image/jpeg`, `image/jpg`, `image/gif`), max size (`5MB`), and magic-byte signature validation.
- **Messages:** Public visitors can only create messages; listing and deleting require `auth_token`.

---

## 4. OS / Capability / Integration Permissions

`Not Applicable` — Web application with no native OS permissions, desktop sandbox capabilities, or third-party OAuth scopes. Legacy `functions/serverless.yml` deploys AWS Lambda functions without explicit IAM role statements defined in the repo (SES permissions would be required externally).
