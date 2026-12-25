# Software Design Documents — {Product Name}

> **IMMUTABLE — DO NOT MODIFY THIS FILE.**
>
> Use each section as a structural guide. Write or update content only in the output files listed below.

> **Status:** `{PLANNING / CURRENT}` — choose according to system status and change only with evidence or discussion.
> **Diagram Rule:** Use **Mermaid** (` ```mermaid `) for all diagrams (system context, data flow, sequence, deployment, ERD). Do **not** use plain-text ASCII diagrams (` ```text `). Quote node labels that contain special characters (e.g., parentheses, brackets, slashes, colons) and keep syntax compatible with standard Mermaid renderers (Obsidian, GitHub, etc.).

---

# Architecture Plan — {Product Name}

> **Output:** `.agent-knowledge/dynamic/docs/dev/sdd/ARCHITECTURE.md`
> **Purpose:** ISO/IEC/IEEE 42010-aligned Architecture Description covering identification, stakeholders & concerns, viewpoints/views, components, data flow, security, deployment, correspondence, and rationale.

## 0. Architecture Description Identification & Stakeholders (ISO/IEC/IEEE 42010)

### Identification

| Item | Value |
| --- | --- |
| System-of-Interest | `{Product Name}` |
| Version / Date | `{v1.0 / YYYY-MM-DD}` |
| Issuing Organization / Authors | `{team or role}` |
| Project Type | `{Web / API / Fullstack / Monolith / Desktop / Mobile / CLI / Library / Hybrid}` |
| Target Platform(s) | `{Browser / Windows, macOS, Linux / iOS, Android / Server / Cross-platform}` |
| Git Location | `{single repository / monorepo / multi-repository}` |

### Stakeholders & Concerns

| Stakeholder | Role / Interest | Architectural Concerns | Addressed By View |
| --- | --- | --- | --- |
| `{End Users}` | System consumers | `{Latency, availability, usability, privacy}` | `{Functional, Security}` |
| `{Developers}` | Builders & maintainers | `{Modularity, testability, maintainability}` | `{Context, Functional, Information}` |
| `{Operators / SRE}` | Deployment & runtime | `{Observability, scalability, resilience, rollback}` | `{Deployment & Infrastructure}` |
| `{Security / Compliance}` | Risk & governance | `{AuthN/AuthZ, data protection, auditability}` | `{Security}` |

### Viewpoint Catalog & View Mapping

| Viewpoint | Conventions / Models Used | Target Document / Section |
| --- | --- | --- |
| Context & Functional | System context diagram, component table, sequence/data flow | `ARCHITECTURE.md` (Sections 1–4) |
| Information / Data | ERD, schema (server DB, local/embedded storage, or N/A), indexing & migration tables | `DATABASE.md` |
| Security | Trust boundaries, AuthN/AuthZ matrices, sandbox/IPC/signing/storage controls | `ARCHITECTURE.md` (Section 5), `AUTHENTICATION.md`, `AUTHORIZATION.md`, `SECURITY.md` |
| Deployment & Distribution | Runtime topology, environments, CI/CD, app store/installer/updater/package release | `ARCHITECTURE.md` (Section 6), `NETWORK-TOPOLOGY.md`, `DEPLOYMENT.md` |

## 1. System Design

### Architecture Pattern

`{Monolith / Modular Monolith / Microservices / Layered / MVVM / Clean Architecture / Main-Renderer (IPC) / CLI Pipeline / Library}`

**Rationale:** `{why this pattern was selected}`

### High-Level Diagram

> Replace with the actual system context / boundary diagram for your project type using `mermaid` (e.g., `flowchart TB` / `flowchart LR`).

```mermaid
flowchart LR
  subgraph Client["Client Boundary"]
    UI["Client / UI"]
  end
  subgraph Server["Server / Core Boundary"]
    Core["API / Backend / Core"]
  end
  subgraph Data["Data / External Boundary"]
    Store["DB / Cache / Queue / External API"]
  end

  UI --> Core --> Store
```

*(Example variants: Web/API: `Client → Reverse Proxy → API → DB/Cache`; Desktop: `Renderer ⇄ Preload/IPC ⇄ Main/Core → OS/Local DB/API`; Mobile: `UI → Domain → Local/Secure Store & Remote API/Native Bridge`.)*

## 2. Component Breakdown

| Component | Type | Responsibility | Technology |
|----------|------|----------------|------------|
| `{Core / API / Main Process}` | `{Backend / Core / Privileged}` | `{description}` | `{technology}` |
| `{UI / Client / Renderer}` | `{Web / Desktop / Mobile UI}` | `{description}` | `{technology}` |
| `{Local Storage / Worker / Native Module}` | `{Storage / Background / Bridge}` | `{description}` | `{technology}` |

## 3. Interface, Routing & Communication Strategy

> Keep only the subsection(s) that match the project type; remove or mark others N/A.

### Web / API / Fullstack

- Route groups or API prefix (e.g., `/api/v1`), versioning, and module namespaces
- Middleware chain: auth, role/permission, rate limiting, validation
- Session/token strategy (cookie, JWT, Sanctum, OAuth) and CORS policy

### Desktop (Electron / Tauri / Native)

- Process boundary and privileged core responsibilities
- Typed IPC channels/commands, request-response vs push events, and input validation
- Deep links / custom URL schemes, file associations, tray/menu, and OS integrations

### Mobile (iOS / Android / Flutter / React Native)

- Navigation hierarchy (stacks, tabs, shells, auth guards)
- Deep links / universal links and native bridge (`MethodChannel` / JSI / native modules)
- Offline-first sync, background tasks, and push notification routing

### CLI / Library / SDK

- Command grammar or public API surface and semver compatibility policy
- Exit codes, stdout/stderr contract, configuration precedence, and error types

## 4. Data Flow

> Use `mermaid` (`flowchart` or `sequenceDiagram`) to show how data flows between components, including error/conflict or offline paths when applicable.

```mermaid
flowchart LR
  Input["Input / User Action / Event"] --> Validate["Validate"]
  Validate --> Handler["Handler / Use Case / IPC"]
  Handler --> Store["Store / API / OS"]
  Handler --> Bg["Background Job / Event / Notify"]
```

## 5. Security Plan

> Keep controls applicable to the project type and mark inapplicable rows `N/A` with a brief reason.

| Area | Strategy |
|------|----------|
| Authentication | `{session/token/OAuth/biometric/local-only/N/A}` |
| Authorization | `{RBAC / ABAC / OS capabilities / scoped permissions / N/A}` |
| Input & Injection Protection | `{validation, ORM/prepared statements, path sanitization, escaping}` |
| Web Controls (CSRF / XSS / CSP / CORS) | `{strategy or N/A}` |
| Desktop Controls (Process Isolation / IPC / Sandbox / Signing) | `{contextIsolation, capability allowlist, CSP, code signing, updater verification, or N/A}` |
| Mobile Controls (Secure Storage / Cert Pinning / Permissions) | `{Keychain/Keystore, runtime permissions, TLS pinning, or N/A}` |
| File / Data Handling | `{validation, encryption at rest, temp-to-rename atomic writes, or N/A}` |

## 6. Deployment & Distribution Architecture

> Use `mermaid` (`flowchart LR` or `flowchart TB`) for the build, release, and runtime topology.

```mermaid
flowchart LR
  Source["Source / Build"] --> CI["CI/CD & Signing"]
  CI --> Target["Server / App Store / Installer / Registry"]
  Target --> Ops["Update / Monitoring"]
```

| Environment / Channel | Target (Server / OS / Store / Registry) | Endpoint / Artifact / Domain | Branch / Tag |
|------------|--------|--------|--------|
| Local / Dev | `{localhost / simulator / dev build}` | `{—}` | `feature/*` |
| Staging / Beta | `{staging server / TestFlight / internal track / beta feed}` | `{URL or artifact}` | `develop` |
| Production / Stable | `{prod server / App Store / Play Store / DMG/MSI/AppImage / registry}` | `{URL, package, or feed}` | `main` / tag |

## 7. Key Decisions (Architecture Rationale)

| # | Decision | Addressed Concerns | Affected Views | Rationale | ADR |
|---|----------|--------------------|----------------|-----------|-----|
| 1 | `{decision}` | `{concern}` | `{view}` | `{rationale}` | `{ADR path}` |

## 8. View Correspondence & Consistency Rules

| Correspondence Rule | Linked Views / Elements | Verification Method |
| --- | --- | --- |
| Every component in Functional View has a runtime target in Deployment View | `Section 2 (Components)` ↔ `Section 6 / DEPLOYMENT.md` | `{Inspection / CI check}` |
| Every external integration or data store has defined AuthN/AuthZ and security controls | `Section 1 & 4` ↔ `Section 5 / SECURITY.md / DATABASE.md` | `{Security review / ADR check}` |
| Every Stakeholder Concern maps to at least one View and verification check | `Section 0 (Stakeholders)` ↔ `Viewpoint Catalog` | `{Architecture review}` |

---

# Technology Stack — {Product Name}

> **Output:** `.agent-knowledge/dynamic/docs/dev/sdd/TECHNOLOGYSTACK.md`
> **Purpose:** Canonical list of technologies, versions, and their roles in the system. Include only layers applicable to this project.

| Layer | Technology | Version | Role |
|-------|------------|---------|------|
| Platform / Target OS | `{Web / iOS / Android / Windows / macOS / Linux / Server}` | `{min version}` | `{target runtime}` |
| Core / Backend / Runtime | `{framework or runtime}` | `{version}` | `{role}` |
| UI / Frontend / Client | `{framework or UI kit}` | `{version}` | `{role}` |
| State / Navigation | `{library or router}` | `{version}` | `{role}` |
| Database / Local Storage | `{Postgres / SQLite / Room / MMKV / Keychain / N/A}` | `{version}` | `{role}` |
| Cache / Queue / Search | `{engine or N/A}` | `{version}` | `{role}` |
| Packaging / Distribution / Updater | `{Docker / electron-builder / Tauri bundler / EAS / Store / N/A}` | `{version}` | `{role}` |
| Testing / Observability | `{Vitest / Jest / Playwright / Maestro / Sentry / N/A}` | `{version}` | `{role}` |

---

# Database / Storage Plan — {Product Name}

> **Output:** `.agent-knowledge/dynamic/docs/dev/sdd/DATABASE.md`
> **Purpose:** Data persistence blueprint — server database, embedded/local storage (SQLite, Room, Core Data, MMKV, Keychain, local files), schema, relationships, and indexing strategy. Mark `Not Applicable` with evidence if the project is stateless.

## 1. Database Topology

> Covers server databases, embedded/local storage (SQLite, Room, Core Data, MMKV, Keychain, local files), or `Not Applicable` if stateless.

| Connection / Store | Engine / Mechanism | Name / Location | Purpose |
|-----------|----------|---------------|---------|
| `{default}` | `{PostgreSQL / MySQL / SQLite / Room / MMKV / SecureStore}` | `{database_name or path}` | Primary data |
| `{store_2}` | `{engine or OS keychain}` | `{name or key namespace}` | `{purpose}` |

## 2. Table Schemas

### `{table_name}`

| Column | Type | Constraints | Index | Notes |
|--------|------|-------------|-------|-------|
| `id` | `{bigint}` | PK, auto-increment | PRIMARY | |
| `{field}` | `{type}` | `{NOT NULL / nullable}` | `{INDEX / UNIQUE}` | `{notes}` |
| `created_at` | `timestamp` | | | |
| `updated_at` | `timestamp` | | | |
| `deleted_at` | `timestamp` | nullable | | Soft delete (if applicable) |

## 3. Relationships Summary

| Table A | Relation | Table B | Foreign Key |
|---------|----------|---------|-------------|
| `{table_a}` | `{hasMany}` | `{table_b}` | `{table_a}_id` |
| `{table_b}` | `{belongsTo}` | `{table_a}` | `{table_a}_id` |

## 4. Indexing Strategy

| Table | Index | Columns | Type | Reason |
|-------|-------|---------|------|--------|
| `{table}` | `{idx_name}` | `{field1, field2}` | `{BTREE / UNIQUE / FULLTEXT}` | `{rationale}` |

## 5. Migration Plan

| # | Migration | Table | Domain | Notes |
|---|-----------|-------|--------|-------|
| 1 | `create_users_table` | `users` | Core | |
| 2 | `create_{name}_table` | `{name}` | `{module}` | |

## 6. Seed Data

| Seeder | Purpose | Data Source |
|--------|---------|-------------|
| `{RoleSeeder}` | Initial roles | Hardcoded |
| `{AdminSeeder}` | Default admin user | Hardcoded |
