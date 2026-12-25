# Product Requirements Document — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from the existing repository implementation (`main` branch, commit `8b44d30`).
> **Purpose:** Single source of truth for product vision, user stories, implemented capabilities, constraints, and open questions.

---

## 1. Product Vision

### Elevator Pitch

**Portfolio** (`manry.is-a.dev`) is a personal fullstack web portfolio for **Muhammad Hilman Ansory** that showcases web and mobile engineering projects with interactive 3D WebGL visualizations, shares background and environment details, provides a resume link and contact inbox, and includes a single-admin dashboard for managing projects and messages.

### Problem Statement

Engineers and architects need a distinctive, maintainable way to present selected web and mobile work, communicate technical capabilities, receive inquiries directly, and update showcased projects without manually editing source code for every content change.

### Target Users

| Role | Description | Primary Need |
|------|-------------|--------------|
| **Public Visitor / Recruiter / Client** | Prospective employers, collaborators, or visitors browsing `manry.is-a.dev` | Quickly evaluate projects, experience, tech stack, and resume; submit contact inquiries. |
| **Site Owner / Admin** | Muhammad Hilman Ansory (single authenticated owner account) | Create, edit, reorder, toggle home visibility, upload screenshots, delete projects, and review/delete contact messages. |

---

## 2. User Stories / Use Cases

### Epic 1: Portfolio Showcase & Discovery

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| `US-001` | As a visitor, I want to view the interactive homepage with animated intro, featured web and mobile projects inside 3D device mockups, and owner profile so that I can assess the author's craft. | `P0` | Homepage (`src/pages/index.page.js`) renders SSR `projectsData` from `src/data/projects.json` (or `/tmp/projects.json`), filters items where `showOnHome !== false`, and renders `Intro`, `ProjectSummary` (with `Model` laptop/phone 3D GLB views), `Profile`, and `Footer`. |
| `US-002` | As a visitor, I want to browse and search the full catalog of web and mobile projects with pagination so that I can find relevant work. | `P0` | `/projects` (`src/pages/projects/index.page.js`) combines `web` and `mobile` arrays, filters by case-insensitive title/description match, and paginates at 6 cards per page. |
| `US-003` | As a visitor, I want to toggle between dark and light themes and experience ambient audio with an entry gate. | `P2` | `ThemeProvider` persists theme in `localStorage` (`theme`, defaulting to `dark`); `GlobalAudio` presents an entry overlay and plays `/audio.mp3` with fade transitions on route changes. *(Note: current `beforeunload` handler clears `localStorage`.)* |

### Epic 2: Author Profile, Resume & Environment

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| `US-004` | As a visitor, I want to view the author's technical environment and daily tooling. | `P1` | `/environtment` (`src/pages/environtment/Environtment.js`) renders technologies and setup details in a structured layout. *(Route spelling `environtment` is preserved from current source.)* |
| `US-005` | As a visitor, I want to access the author's latest resume. | `P1` | `/resume` (`src/pages/resume/Resume.js`) performs a temporary server-side redirect (`permanent: false`) to the configured external Google Docs URL. |

### Epic 3: Contact & Inquiry Intake

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| `US-006` | As a visitor, I want to send a message with my email address so that the owner can follow up. | `P0` | `/contact` (`src/pages/contact/Contact.js`) validates required fields (`maxLength` 512 for email, 4096 for message), posts JSON to `POST /api/messages`, strips HTML tags server-side, stores `{ id, email, message, date }`, and displays confirmation or error feedback. |

### Epic 4: Admin Content & Inbox Management

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| `US-007` | As the admin, I want to sign in and out of a protected dashboard using credentials. | `P0` | `/login` posts credentials to `POST /api/auth/login`; valid login sets an `HttpOnly`, `SameSite=Strict` (`Secure` in production) `auth_token` cookie and redirects to `/dashboard`. Unauthenticated access to `/dashboard` redirects server-side to `/login`. `POST /api/auth/logout` clears the cookie. |
| `US-008` | As the admin, I want to create, edit, recategorize, reorder, toggle homepage visibility, and delete web/mobile projects with uploaded images. | `P0` | Authenticated calls to `/api/projects` (`POST`/`PUT`/`DELETE`/`PATCH`) validate category (`web`/`mobile`), sanitize strings, enforce length limits, and update storage. `POST /api/upload` accepts base64 images up to 5MB (`webp`/`png`/`jpeg`/`jpg`/`gif`) verified via magic bytes. |
| `US-009` | As the admin, I want to view and delete submitted contact messages in the dashboard. | `P1` | `GET /api/messages` and `DELETE /api/messages` require a valid `auth_token` cookie; `/dashboard` renders initial messages via SSR and refreshes after deletion. |

---

## 3. Feature List

### MVP (Currently Implemented)

| # | Feature | Description | Epic |
|---|---------|-------------|------|
| 1 | Interactive 3D Homepage | Hero intro with displacement sphere shader, featured Web/Mobile project carousels with 3D laptop/phone GLB models, profile section. | Epic 1 |
| 2 | Full Projects Catalog | Searchable, paginated (`6`/page) listing of all Web (7 current) and Mobile (2 current) projects. | Epic 1 |
| 3 | Theme & Audio Experience | Dark/light theme toggle, Framer Motion route transitions, `GlobalAudio` welcome overlay and `/audio.mp3` playback. | Epic 1 |
| 4 | Environment Page | Tools, languages, and setup overview at `/environtment`. | Epic 2 |
| 5 | Resume Redirect | Temporary SSR redirect from `/resume` to external Google Docs resume. | Epic 2 |
| 6 | Contact Form & Storage API | Public `POST /api/messages` persisting sanitized inquiries to JSON storage. | Epic 3 |
| 7 | Admin Authentication | Cookie-based HMAC-SHA256 session auth (`/api/auth/login`, `/logout`, `/check`) with in-memory IP rate limiting. | Epic 4 |
| 8 | Admin CMS Dashboard | Protected `/dashboard` for project CRUD, reordering, category switching, image upload (`POST /api/upload`), and message inbox management. | Epic 4 |
| 9 | SEO & Component Docs | Dynamic sitemap generation (`scripts/generate-sitemap.js`), `robots.txt`, web manifest, Fathom analytics (production only), and Storybook component catalog. | Epic 1 |

### Post-MVP / Future (Not Implemented — Candidates / Open Items)

| # | Feature | Description | Priority |
|---|---------|-------------|----------|
| 1 | Durable Database & Object Storage | Replace local JSON files (`/tmp` fallback) and `public/uploads` (Base64 fallback) with a persistent database and object storage for serverless deployments. | High (Open Question) |
| 2 | Email Delivery Integration | Wire contact submissions to email notifications (legacy `functions/index.js` exists for AWS SES, and `@emailjs/browser` / `postmark` are installed but unused by `Contact.js`). | Medium |
| 3 | Automated Test Suite | Add unit, API, and E2E tests (`package.json` currently has placeholder `echo 'write some tests'`). | Medium |
| 4 | Multi-page Project Case Studies | Dedicated detail routes (currently `src/layouts/Project` is used for `/projects` and `/environtment`; no dynamic `/projects/[slug]` route exists). | Low |

---

## 4. Constraints & Assumptions

### Constraints

- **Runtime:** Node.js `24.x` (`.nvmrc` and `package.json` `engines.node`).
- **Framework:** Next.js `^12.2.5` (Pages Router with `pageExtensions: ['page.js', 'api.js']`, `trailingSlash: true`, `images.unoptimized: true`, `swcMinify: true`).
- **No external database:** Persistence relies on filesystem JSON files (`src/data/projects.json`, `src/data/messages.json`) with `/tmp` fallback on read-only serverless environments.
- **Single-admin model:** Authentication supports one configured admin account (`ADMIN_USERNAME` / `ADMIN_PASSWORD`), no user registration or multi-role RBAC.
- **Legacy artifacts present:** Upstream template AWS/Serverless files (`functions/*`, `deploy*` scripts) remain in the repository alongside Vercel-oriented API fallbacks.

### Assumptions

- **Primary production host:** Vercel or Node.js hosting serving `manry.is-a.dev` (evidenced by git commits `3261fc4`, `1ae47db`, and `process.env.VERCEL` handling). Exact live hosting provider is documented as an open question in `DEPLOYMENT.md`.
- **Single-owner editorial workflow:** Only the site owner accesses `/login` and `/dashboard`.
- **Public project assets:** Uploaded screenshots and project metadata are intended for public display.

---

## 5. Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Contact form submissions | Non-zero delivery without `5xx` errors | Dashboard inbox / Fathom events / server logs *(no automated SLA currently configured)* |
| Production pageviews & navigation | Tracked across route changes | `fathom-client` (`NEXT_PUBLIC_FATHOM_ID`, `NEXT_PUBLIC_FATHOM_URL` in production only) |
| Build & static checks | Clean `next build` on Node 24 | Manual / CI build verification *(no CI workflow file currently present in repo)* |
| Automated test coverage | Open Question | Not yet implemented (`npm test` is a placeholder) |

---

## 6. Out of Scope

**The following are not built in the current version:**

- Public user registration, multi-user accounts, or role-based permissions.
- External CMS, headless database, or cloud object storage (currently JSON + local/Base64 fallback).
- Blog / MDX article publishing pages (code references `src/posts` in `scripts/generate-sitemap.js`, but no `src/posts` directory exists).
- Automated CI/CD pipelines, monitoring dashboards, or automated backup jobs within this repository.
- Payment processing, internationalization (i18n), or public comment systems.

---

## Open Questions & Observed Mismatches

1. **Production Hosting Source of Truth:** Git commits and API code reference Vercel (`process.env.VERCEL`, `swcMinify`, Node 24), while `package.json` `deploy*` scripts and `functions/` reference AWS S3/Lambda/CloudFront (`hamish-portfolio-*`). Confirm whether AWS resources are retired.
2. **Route Typo `/environtment`:** Currently spelled `environtment` in `src/pages/environtment/`, `navData.js`, and `public/sitemap.xml`. Confirm whether to keep or rename with a redirect.
3. **Sitemap Exposure:** `scripts/generate-sitemap.js` currently includes `/login/` and `/dashboard/` in `public/sitemap.xml`. Confirm whether admin routes should be excluded.
4. **Unused Mail Dependencies:** `@aws-sdk/client-ses`, `@emailjs/browser`, and `postmark` are declared in `package.json`, but `Contact.js` only calls `POST /api/messages`.
5. **Stale `public/humans.txt`:** Lists `Remix` instead of `Next.js`.
6. **Client Storage Reset:** `src/components/GlobalAudio.jsx` calls `localStorage.clear()` on `beforeunload`, which also resets the saved `theme` preference.
