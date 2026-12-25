# Database / Storage Plan — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from `src/pages/api/projects.api.js`, `src/pages/api/messages.api.js`, `src/pages/api/upload.api.js`, `src/pages/index.page.js`, `src/pages/projects/index.page.js`, and `src/pages/dashboard/index.page.js`.
> **Purpose:** Document the actual file-based data persistence topology, JSON schemas, media storage, and durability limitations.

> **Note:** There is **no** relational or NoSQL database server in this project (no PostgreSQL, MySQL, MongoDB, SQLite, or Redis). Persistence is handled entirely via JSON files on disk and ephemeral serverless `/tmp` fallbacks.

---

## 1. Database / Storage Topology

| Connection / Store | Engine / Mechanism | Name / Location | Purpose |
| --- | --- | --- | --- |
| `projects` (primary) | Local JSON file (`fs`) | `src/data/projects.json` | Canonical Web (`7` entries) and Mobile (`2` entries) project catalog |
| `projects` (fallback) | Serverless `/tmp` JSON | `/tmp/projects.json` | Read-first, write-fallback when `src/data/projects.json` is read-only (`EROFS`) |
| `messages` (primary) | Local JSON file (`fs`) | `src/data/messages.json` | Contact form submissions (`0` entries currently in repo) |
| `messages` (fallback) | Serverless `/tmp` JSON | `/tmp/messages.json` | Read-first, write-fallback when `EROFS` or `process.env.VERCEL` is set |
| `uploads` (primary) | Local filesystem | `public/uploads/{uuid}.{ext}` | Uploaded project images (14 `.webp` files currently tracked in repo) |
| `uploads` (fallback) | Inline Data URI | Stored inside `projects.json` `textures[].src` | Fallback when filesystem writes fail on serverless hosts (capped at 5MB per string) |
| Client preferences | Browser `localStorage` | `theme`, `bg-music-time`, `bg-music-playing`, `bg-audio-unlocked` | Theme and audio playback state *(cleared on `beforeunload` by `GlobalAudio.jsx`)* |
| Client session flag | Browser `sessionStorage` | `campaign-popup-shown` | Tracks UTM-triggered welcome overlay |

---

## 2. Schemas

### `projects.json`

Top-level object keyed by allowed category (`web`, `mobile`), each containing an ordered array of project objects:

```json
{
  "web": [ /* Project[] */ ],
  "mobile": [ /* Project[] */ ]
}
```

#### Project Object Fields

| Field | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `string` | Max 50 chars; auto-generated as `project-${Date.now()}` if omitted | Used for update/delete/reorder matching |
| `title` | `string` | Required, HTML-stripped, max 200 chars | Displayed on Home, `/projects`, `/dashboard` |
| `description` | `string` | HTML-stripped, max 1000 chars | Searchable in `/projects` |
| `buttonText` | `string` | HTML-stripped, max 50 chars, default `'View Project'` | CTA label |
| `buttonLink` | `string` | Trimmed, max 500 chars | External project URL *(no scheme allowlist currently enforced)* |
| `showOnHome` | `boolean` | Default `true` (`raw.showOnHome === false ? false : true`) | Controls inclusion on `/` |
| `model` | `object` | `{ type, alt, textures }` | Controls 3D mockup rendering in `ProjectSummary` |
| `model.type` | `'laptop' \| 'phone'` | Defaults to `'laptop'` if invalid | Selects GLB model |
| `model.alt` | `string` | HTML-stripped | Accessible alt text for textures |
| `model.textures` | `Array<{ src, placeholder }>` | Max 5 items; `src`/`placeholder` max 500 chars or 5MB for `data:image/` | References `imageMap` key, `/uploads/*` path, URL, or Base64 Data URI |

### `messages.json`

Top-level JSON array of contact message objects:

| Field | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `string` | Auto-generated as `msg-${Date.now()}-${Math.floor(Math.random() * 1000)}` | Used for `DELETE /api/messages` |
| `email` | `string` | Required, HTML-stripped, max 512 chars | Sender email |
| `message` | `string` | Required, HTML-stripped, max 4096 chars | Message body |
| `date` | `string` | ISO-8601 timestamp (`new Date().toISOString()`) | Submission timestamp |

---

## 3. Relationships Summary

| Entity A | Relation | Entity B | Reference |
| --- | --- | --- | --- |
| `projects.web` / `projects.mobile` | Array order | Display order on `/` and `/projects` | Mutated via `PATCH /api/projects` |
| `project.model.textures[].src` | Logical link | `public/uploads/{uuid}.{ext}` or `src/layouts/Home/Home.js` `imageMap` key | No referential integrity; deleting a project does not delete its uploaded file |

---

## 4. Indexing Strategy

`Not Applicable` — JSON files are read and parsed in full via `fs.readFileSync` + `JSON.parse` per request. No database indexes exist.

---

## 5. Migration Plan

`Not Applicable` — No schema migration framework is used. Schema validation is applied on write by `sanitizeProject()` in `src/pages/api/projects.api.js` and handler checks in `src/pages/api/messages.api.js`.

---

## 6. Seed Data

| File | Purpose | Data Source |
| --- | --- | --- |
| `src/data/projects.json` | Initial portfolio catalog (`7` web, `2` mobile projects) | Committed directly in repository |
| `src/data/messages.json` | Empty inbox array (`[]`) | Committed directly in repository |

---

## Operational & Durability Limitations

- **Ephemeral serverless writes:** On read-only hosts (e.g., Vercel), writes fall back to `/tmp/*.json`, which is local to a single lambda/container instance and lost on cold starts or redeploys.
- **Read preference order:** Readers (`projects.api.js`, `messages.api.js`, `index.page.js`, `projects/index.page.js`, `dashboard/index.page.js`) check `/tmp/*.json` before `src/data/*.json`.
- **No concurrency locking:** Simultaneous writes to the same JSON file can cause lost updates.
- **Orphaned uploads:** Deleting or editing a project does not remove old files from `public/uploads/`.
