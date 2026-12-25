# Architecture Plan — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from repository evidence (`main` branch, commit `8b44d30`).
> **Purpose:** ISO/IEC/IEEE 42010-aligned Architecture Description covering identification, stakeholders & concerns, viewpoints/views, components, data flow, security, deployment, correspondence, and rationale.

---

## 0. Architecture Description Identification & Stakeholders (ISO/IEC/IEEE 42010)

### Identification

| Item | Value |
| --- | --- |
| System-of-Interest | Portfolio (`manry.is-a.dev`) |
| Version / Date | `1.0.0` / `2026-12-25` |
| Issuing Organization / Authors | Muhammad Hilman Ansory (`mdhilmansory@gmail.com`) |
| Project Type | Fullstack Web Application (Next.js SSR + API Routes + Legacy Serverless Functions) |
| Target Platform(s) | Modern Web Browsers (desktop & mobile) on Node.js `24.x` server/serverless runtime |
| Git Location | Single repository (`git@github.com:manry-hub/portfolio.git`) |

### Stakeholders & Concerns

| Stakeholder | Role / Interest | Architectural Concerns | Addressed By View |
| --- | --- | --- | --- |
| **Public Visitors / Recruiters** | Portfolio consumers | Visual polish, 3D responsiveness, searchability, working contact form, privacy | Context & Functional, Security |
| **Site Owner / Admin** | Content & inbox operator | Fast project updates, image uploads, secure single-admin access, message retention | Context & Functional, Information, Security |
| **Developer / Maintainer** | Codebase evolution | Clear separation of pages/layouts/components, lint rules, build reproducibility, tech debt visibility | Context & Functional, Information, Deployment |
| **Operators / Platform** | Hosting & runtime | Serverless filesystem constraints, env-var secret hygiene, Node 24 compatibility, observability | Deployment & Distribution, Security |

### Viewpoint Catalog & View Mapping

| Viewpoint | Conventions / Models Used | Target Document / Section |
| --- | --- | --- |
| Context & Functional | System context diagram, component breakdown, routing & sequence flows | `ARCHITECTURE.md` (Sections 1–4) |
| Information / Data | Storage topology, JSON schemas, upload handling, durability notes | `DATABASE.md` |
| Security | Trust boundaries, AuthN/AuthZ rules, controls, risks & mismatches | `ARCHITECTURE.md` (Section 5), `AUTHENTICATION.md`, `AUTHORIZATION.md`, `SECURITY.md` |
| Deployment & Distribution | Runtime topology, environments, legacy AWS vs Vercel/Node hosting | `ARCHITECTURE.md` (Section 6), `NETWORK-TOPOLOGY.md`, `DEPLOYMENT.md` |

---

## 1. System Design

### Architecture Pattern

**Fullstack Modular Web Monolith (Next.js Pages Router + File-backed API Routes)** with an isolated legacy serverless directory (`functions/`) retained from the upstream portfolio template.

**Rationale:** A single Next.js 12 codebase serves SSR pages, interactive Three.js client components, and REST-style API routes under `/api/*` with minimal operational overhead and zero external database dependency for the current single-owner scale.

### High-Level Diagram

```mermaid
flowchart LR
  subgraph Client["Client Boundary (Browser)"]
    UI["Next.js Pages & React 18 UI"]
    Three["Three.js / WebGL & GLSL Shaders"]
    Audio["GlobalAudio (/audio.mp3)"]
  end

  subgraph Server["Server / Serverless Boundary (Next.js 12)"]
    SSR["SSR Page Handlers (getServerSideProps)"]
    API["Next.js API Routes (/api/*)"]
    Auth["Auth Utility (src/utils/auth.js)"]
  end

  subgraph Storage["Data & Asset Boundary"]
    DataFiles["JSON Files (src/data/*.json)"]
    TmpFiles["Serverless Fallback (/tmp/*.json)"]
    Uploads["public/uploads/* or Base64 Data URI"]
  end

  subgraph External["External Services"]
    Fathom["Fathom Analytics (prod only)"]
    GDocs["Google Docs (/resume redirect)"]
    LegacyAWS["Legacy AWS Lambda / SES (functions/)"]
  end

  UI --> Three
  UI --> Audio
  UI --> SSR
  UI --> API
  SSR --> Auth
  API --> Auth
  SSR --> DataFiles
  SSR -. "fallback" .-> TmpFiles
  API --> DataFiles
  API -. "EROFS / VERCEL fallback" .-> TmpFiles
  API --> Uploads
  UI --> Fathom
  SSR -- "307 Redirect" --> GDocs
  LegacyAWS -. "Unwired / legacy" .-> External
```

---

## 2. Component Breakdown

| Component | Type | Responsibility | Technology |
| --- | --- | --- | --- |
| `src/pages/*` | SSR / Client Pages | Route entry points (`/`, `/projects`, `/environtment`, `/resume`, `/contact`, `/login`, `/dashboard`, `/404`). Uses `.page.js` extension. | Next.js 12, React 18 |
| `src/pages/api/*` | Backend API Routes | REST endpoints for auth (`/api/auth/*`), projects CRUD (`/api/projects`), contact messages (`/api/messages`), and image upload (`/api/upload`). Uses `.api.js` extension. | Next.js API Routes, Node `fs`/`crypto` |
| `src/utils/auth.js` | Shared Security Utility | Custom HMAC-SHA256 JWT-like signing/verification, cookie parsing, and `Set-Cookie` serialization. | Node `crypto` |
| `src/layouts/*` | Page Layouts | App shell (`reset.css`, `global.css`, `reducer.js`, `ScrollRestore.js`), `Home` (Intro, DisplacementSphere, ProjectSummary, Profile), and `Project` container layout. | CSS Modules, PostCSS |
| `src/components/*` | UI & 3D Component Library | 26 reusable components including `Model` (GLTF/Draco), `Carousel` (WebGL shader), `DecoderText`, `Navbar`, `ThemeProvider`, `GlobalAudio`, `Input`, `Button`, `Meta`, `Table`, `Transition`. | React 18, Three.js, Framer Motion, Styled Components |
| `src/hooks/*` | Client Hooks | Viewport detection, localStorage state, FOUC fix, parallax, window sizing, scroll-to-hash, form inputs. | React Hooks |
| `src/utils/*` | Helpers | Clamping, dates, delays, image helpers, MDX bundling, style utilities, Three.js disposal, throttling, timecode. | JavaScript |
| `src/data/*` | Data Store | File-backed JSON stores (`projects.json`, `messages.json`). | JSON |
| `scripts/*` | Build Utilities | Webpack server-build hooks: `generate-sitemap.js` and `draco.js` (copies Draco GLTF decoders to `public/draco`); `draco-storybook.js` for Storybook. | Node.js, `globby`, `fs-extra`, `mdx-bundler` |
| `.storybook/*` | Component Workbench | Isolated component documentation and accessibility/controls inspection on port `9009`. | Storybook 6.5 (Webpack 5) |
| `functions/*` | Legacy Serverless API | Upstream AWS Lambda Express + SES (`POST /message`) and CloudFront Lambda@Edge security/caching header injector. | Serverless Framework, Express, AWS SDK SES |

*(Technology versions are canonically maintained in [TECHNOLOGYSTACK.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/TECHNOLOGYSTACK.md).)*

---

## 3. Interface, Routing & Communication Strategy

### Web / API / Fullstack

Next.js Pages Router configured with `pageExtensions: ['page.js', 'api.js']` and `trailingSlash: true` (`next.config.js`).

#### Page Routes

| Route | Source File | Rendering | Auth |
| --- | --- | --- | --- |
| `/` | `src/pages/index.page.js` | SSR (`getServerSideProps`) | Public |
| `/projects/` | `src/pages/projects/index.page.js` | SSR (`getServerSideProps`) | Public |
| `/environtment/` | `src/pages/environtment/index.page.js` | Static / Client | Public |
| `/resume/` | `src/pages/resume/index.page.js` | SSR temporary redirect to Google Docs | Public |
| `/contact/` | `src/pages/contact/index.page.js` | Static / Client | Public |
| `/login/` | `src/pages/login/index.page.js` | Client form | Public |
| `/dashboard/` | `src/pages/dashboard/index.page.js` | SSR (`getServerSideProps`) | Cookie-gated (`auth_token`) |
| `/404/` | `src/pages/404/index.page.js` | Static | Public |

#### API Routes

| Method | Endpoint | Source File | Auth Required | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/login` | `src/pages/api/auth/login.api.js` | No (rate-limited) | Verify admin credentials and set `HttpOnly` `auth_token` cookie |
| `POST` | `/api/auth/logout` | `src/pages/api/auth/logout.api.js` | No | Clear `auth_token` cookie |
| `GET` | `/api/auth/check` | `src/pages/api/auth/check.api.js` | Yes (`auth_token`) | Verify active session cookie and return `{ authenticated, user }` |
| `GET` | `/api/projects` | `src/pages/api/projects.api.js` | No | Return `{ web: [], mobile: [] }` projects catalog |
| `POST` | `/api/projects` | `src/pages/api/projects.api.js` | Yes (`auth_token`) | Add sanitized project to `web` or `mobile` |
| `PUT` | `/api/projects` | `src/pages/api/projects.api.js` | Yes (`auth_token`) | Update/recategorize existing project |
| `PATCH` | `/api/projects` | `src/pages/api/projects.api.js` | Yes (`auth_token`) | Reorder projects within a category (verifies existing ID set) |
| `DELETE` | `/api/projects` | `src/pages/api/projects.api.js` | Yes (`auth_token`) | Delete project by `id` and `category` |
| `POST` | `/api/messages` | `src/pages/api/messages.api.js` | No | Public contact submission; strips HTML, validates lengths |
| `GET` | `/api/messages` | `src/pages/api/messages.api.js` | Yes (`auth_token`) | List stored contact messages |
| `DELETE` | `/api/messages` | `src/pages/api/messages.api.js` | Yes (`auth_token`) | Delete message by `id` |
| `POST` | `/api/upload` | `src/pages/api/upload.api.js` | Yes (`auth_token`) | Upload base64 image (≤5MB), validate MIME & magic bytes |

- **Body size limits:** `projects.api.js` and `upload.api.js` override Next.js API `bodyParser.sizeLimit` to `'10mb'`.
- **Legacy serverless endpoint:** `functions/index.js` defines `POST /message` (AWS SES) with strict CORS (`https://manry.is-a.dev`), Helmet, and DOMPurify — currently not invoked by `Contact.js`.
- **Non-web platforms (Desktop / Mobile / CLI / Library):** `N/A` — web-only application.

---

## 4. Data Flow

### Public Contact Submission & Admin Review

```mermaid
sequenceDiagram
  actor Visitor
  participant Contact as "/contact (Contact.js)"
  participant MsgAPI as "/api/messages"
  participant Store as "messages.json / /tmp/messages.json"
  actor Admin
  participant Dash as "/dashboard"

  Visitor->>Contact: Submit email & message
  Contact->>MsgAPI: POST /api/messages (JSON)
  MsgAPI->>MsgAPI: stripHtml + length validation
  MsgAPI->>Store: Append { id, email, message, date }
  MsgAPI-->>Contact: 201 Created
  Admin->>Dash: GET /dashboard (with auth_token cookie)
  Dash->>Store: Read messages (SSR)
  Dash-->>Admin: Render message inbox
```

### Admin Project Mutation & Image Upload

```mermaid
sequenceDiagram
  actor Admin
  participant Dash as "/dashboard"
  participant Upload as "/api/upload"
  participant ProjAPI as "/api/projects"
  participant FS as "public/uploads or Base64"
  participant JSON as "projects.json / /tmp/projects.json"

  Admin->>Dash: Select image file
  Dash->>Upload: POST /api/upload (base64 Data URI)
  Upload->>Upload: verifyToken + MIME + size + magic bytes
  alt Writable filesystem
    Upload->>FS: Write public/uploads/{uuid}.{ext}
    Upload-->>Dash: { url: "/uploads/{uuid}.{ext}" }
  else Read-only serverless filesystem
    Upload-->>Dash: { url: "data:image/...;base64,..." }
  end
  Admin->>Dash: Save project form
  Dash->>ProjAPI: POST/PUT/PATCH/DELETE /api/projects
  ProjAPI->>ProjAPI: verifyToken + sanitizeProject
  ProjAPI->>JSON: Persist updated catalog
  ProjAPI-->>Dash: 200/201 + updated data
```

---

## 5. Security Plan

Detailed identity, authorization, and control specifications live in [AUTHENTICATION.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/AUTHENTICATION.md), [AUTHORIZATION.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/AUTHORIZATION.md), and [SECURITY.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/dev/sdd/SECURITY.md).

| Area | Strategy |
| --- | --- |
| Authentication | Custom HMAC-SHA256 `auth_token` cookie (`HttpOnly`, `SameSite=Strict`, `Secure` in prod, 24h TTL). |
| Authorization | Binary gate: public vs single authenticated admin (`verifyToken`). |
| Input & Injection Protection | Regex `stripHtml()` on project and message strings; length caps; ID-set check on `PATCH` reorder; magic-byte check on uploads. |
| Web Controls (CSRF / XSS / CSP / CORS) | `SameSite=Strict` cookie; no explicit CSRF token; security headers only defined in legacy `functions/headers.js`, not in Next.js config/middleware. |
| Desktop / Mobile Controls | `N/A` — web-only application. |
| File / Data Handling | UUID filenames for local uploads; Base64 Data URI fallback on read-only FS; JSON storage with `/tmp` fallback. |

---

## 6. Deployment & Distribution Architecture

Detailed topology and operational runbooks live in [NETWORK-TOPOLOGY.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/prod/NETWORK-TOPOLOGY.md) and [DEPLOYMENT.md](file:///home/ughway/Debiancode/Myprojects/Portfolio/.agent-knowledge/dynamic/docs/prod/DEPLOYMENT.md).

```mermaid
flowchart LR
  Repo["GitHub (manry-hub/portfolio)"] --> Active["Active Target: Node 24 / Vercel-compatible Next.js SSR (Open Question: confirm live host)"]
  Repo -. "Legacy template scripts" .-> AWS["AWS S3 + CloudFront + Lambda (functions/)"]
  Active --> Domain["https://manry.is-a.dev"]
```

| Environment / Channel | Target | Endpoint / Artifact | Branch / Tag |
| --- | --- | --- | --- |
| Local / Dev | Developer machine (`next dev`, Node 24) | `http://localhost:3000` (Storybook `:9009`) | Working branch |
| Staging / Beta | Not configured in repository | `Open Question` | — |
| Production / Stable | Node.js / Serverless Next.js SSR *(legacy scripts reference AWS S3/Lambda)* | `https://manry.is-a.dev` | `main` |

---

## 7. Key Decisions (Architecture Rationale)

| # | Decision | Addressed Concerns | Affected Views | Rationale | ADR |
| --- | --- | --- | --- | --- | --- |
| 1 | Next.js 12 Pages Router with `.page.js` / `.api.js` extensions | Modularity, colocation | Context & Functional | Allows CSS modules, helpers, and subcomponents to live inside `src/pages/*` without becoming accidental routes. | Historical (no ADR) |
| 2 | File-backed JSON storage with `/tmp` fallback | Low operational complexity | Information, Deployment | Avoids provisioning an external DB while preventing `EROFS` crashes on read-only serverless filesystems (trade-off: ephemeral writes in serverless). | Historical (no ADR) |
| 3 | Webpack build hooks for Draco & sitemap | Asset availability, SEO | Functional, Deployment | Copies Three.js Draco GLTF decoders and regenerates `public/sitemap.xml` automatically on server builds (`next.config.js`). | Historical (no ADR) |
| 4 | Node.js `24.x` + `swcMinify: true` | Deployment compatibility | Deployment | Configured via `.nvmrc`, `package.json` `engines`, and `next.config.js` (commit `3261fc4`). | Historical (no ADR) |

---

## 8. View Correspondence & Consistency Rules

| Correspondence Rule | Linked Views / Elements | Verification Method |
| --- | --- | --- |
| Every component in Functional View has a runtime target in Deployment View | `Section 2` ↔ `Section 6 / DEPLOYMENT.md` | Manual doc cross-check against `package.json` and `next.config.js` |
| Every API route and data store has defined AuthN/AuthZ and security controls | `Section 3 & 4` ↔ `AUTHENTICATION.md / AUTHORIZATION.md / SECURITY.md / DATABASE.md` | Source inspection of `src/pages/api/*` and `src/utils/auth.js` |
| Every Stakeholder Concern maps to at least one View | `Section 0` ↔ `Viewpoint Catalog` | Architecture review |
