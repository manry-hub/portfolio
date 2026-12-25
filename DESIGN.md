# Design System & Guidance — Portfolio (`manry.is-a.dev`)

> **Status:** `CURRENT` — initialized from existing repository source code (`main` branch, commit `8b44d30`).
> **Runtime Inspection Limit:** Derived from source files, stylesheets, and assets only. No live browser, Playwright, or Chrome DevTools visual audit was executed in this task. No `.pen` files exist in the repository.

---

## 1. Visual Principles & Direction

### Current Appearance (Source-Evidenced)

- **Character:** Dark-first, high-contrast minimalist engineering portfolio with subtle 3D WebGL depth (displacement sphere shader, 3D laptop/phone GLTF device mockups), sharp chamfered primary buttons, vertical left-rail navigation, and restrained cyan accent usage.
- **Dial Summary (Observed):**
  - **Energy:** Controlled, technical, cinematic (`#111111` ground, crisp white typography, single cyan accent `#00e5ff`).
  - **Rhythm:** Vertical editorial sections on `/` (`Intro` → `ProjectSummary` Web → `ProjectSummary` Mobile → `Profile` → `Footer`); grid catalog on `/projects`; utility list/form layouts on `/contact`, `/login`, `/dashboard`.
  - **Motion:** Purposeful Framer Motion page crossfades and scroll-triggered reveals paired with Three.js continuous shaders *(plus continuous CSS loader loop in `GlobalAudio.jsx`)*.
- **Brand Assets:** Monogram SVG (`src/components/Monogram`), katakana decorative SVGs (`src/layouts/Home/katakana.svg`, `src/assets/katakana-*.svg`), custom SVG icon set (`src/components/Icon/svg/*`), Gotham WOFF2 font family (`src/assets/fonts/`), GLB models (`iphone-11.glb`, `macbook-pro.glb`), and environment HDR maps (`src/assets/*.hdr`).

### User Direction

- No new visual redesign direction has been requested. Preserve existing visual tokens, dark/light theme parity, and component patterns when adding or updating features.

---

## 2. Tokens (Canonical Source: `src/components/ThemeProvider/theme.js`)

### Color System

Values are stored as space-separated RGB channels for CSS Color 4 slash syntax (`rgb(var(--rgbText) / 0.8)`).

| Token | Dark Theme (Default) | Light Theme | Role |
| --- | --- | --- | --- |
| `--rgbBackground` | `17 17 17` (`#111111`) | `242 242 242` (`#f2f2f2`) | Page canvas |
| `--rgbBackgroundLight` | `26 26 26` (`#1a1a1a`) | `255 255 255` (`#ffffff`) | Elevated surfaces |
| `--rgbPrimary` | `0 229 255` (`#00e5ff`) | `0 0 0` (`#000000`) | Primary button fill & interactive highlight |
| `--rgbAccent` | `0 229 255` (`#00e5ff`) | `0 229 255` (`#00e5ff`) | Text selection, nav underline, key accent |
| `--rgbText` | `255 255 255` | `0 0 0` | Base ink channel |
| `--rgbError` | `255 55 102` | `255 0 60` | Error feedback & validation states |
| `--colorTextTitle` | `rgb(var(--rgbText) / 1)` | `rgb(var(--rgbText) / 1)` | Headings & emphasis |
| `--colorTextBody` | `rgb(var(--rgbText) / 0.8)` | `rgb(var(--rgbText) / 0.8)` | Body copy |
| `--colorTextLight` | `rgb(var(--rgbText) / 0.6)` | `rgb(var(--rgbText) / 0.6)` | Muted/secondary text |

Theme switching persists `theme` in `localStorage`, updates `document.body.dataset.theme`, and syncs `<meta name="theme-color">` (`src/components/ThemeProvider/ThemeProvider.js`).

### Typography

- **Primary Sans:** `Gotham` (weights `400`, `500`, `700`, normal & italic, self-hosted WOFF2) → system UI fallback (`--fontStack`).
- **Mono:** `--monoFontStack` (`ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, ...`).
- **Japanese Accent:** `--japaneseFontStack` (`Hiragino Kaku Gothic Pro`, `Meiryo`, ...).
- **Scale:** `--fontSizeH0` (`140px` base → `42px` mobileS) through `--fontSizeH5` (`24px` → `20px`), `--fontSizeBodyXL` (`22px`) to `--fontSizeBodyXS` (`14px`); `--lineHeightTitle: 1.1`, `--lineHeightBody: 1.6`.
- **Preloading:** `gotham-medium.woff2` and `gotham-book.woff2` are preloaded in `src/pages/_document.page.js`.

### Spacing, Layout Widths & Breakpoints

- **Spacing Scale:** `--spaceXS` (`4px`), `--spaceS` (`8px`), `--spaceM` (`16px`), `--spaceL` (`24px`), `--spaceXL` (`32px`), `--space2XL` (`48px`), `--space3XL` (`64px`), `--space4XL` (`96px`), `--space5XL` (`128px`), and fluid `--spaceOuter` (`64px` → `48px` laptop → `24px` mobile → `16px` mobileS).
- **Max Widths:** `--maxWidthS` (`540px`), `--maxWidthM` (`720px`), `--maxWidthL` (`1096px`), `--maxWidthXL` (`1680px`).
- **Breakpoints (`src/utils/style.js` & `src/layouts/App/global.css`):**
  - `--mediaDesktop`: `max-width: 2080px`
  - `--mediaLaptop`: `max-width: 1680px`
  - `--mediaTablet`: `max-width: 1040px`
  - `--mediaMobile`: `max-width: 696px`
  - `--mediaMobileLS`: `max-height: 696px`
  - `--mediaMobileS`: `max-width: 400px`
- **Z-Index Layers:** `--zIndex0` (`0`) → `--zIndex5` (`64`); fixed `Navbar` sits at `--zIndex4` (`32`). `GlobalAudio` overlay sits at hardcoded `z-index: 9999` / `10000`.

### Motion & Shape

- **Timing & Easing:** `--bezierFastoutSlowin: cubic-bezier(0.4, 0.0, 0.2, 1)`; durations `--durationXS` (`200ms`), `--durationS` (`300ms`), `--durationM` (`400ms`), `--durationL` (`600ms`), `--durationXL` (`800ms`).
- **Reduced Motion:** `--mediaUseMotion` / `--mediaReduceMotion` custom media queries are defined and used in `Navbar` and `Button`.
- **Shape Language:** Core `Button` uses a sharp bottom-right chamfered `clip-path` polygon (0px border-radius); secondary buttons use flat sweep-fill underlines (`scale3d`). Newer pages (`/projects`, `/dashboard`) introduce rounded cards (`8px` / `12px`).

---

## 3. Layout, Navigation & Shared Components

- **App Shell (`src/pages/_app.page.js`):** `GlobalAudio` overlay → `VisuallyHidden` skip link (`#MainContent`) → fixed vertical `Navbar` → `<main>` with `AnimatePresence` page fade (`durationS`).
- **Navigation (`src/components/Navbar/`):** Fixed left vertical rail on desktop with rotated links (`Projects`, `Environtment`, `Resume`, `Contact`), social icons (`Github`, `Linkedin`, `Instagram`, `Spotify`), and `ThemeToggle`. Collapses to drawer toggle (`NavToggle`) at `--mediaMobile` / `--mediaMobileLS`.
- **Icons (`src/components/Icon/Icon.js`):** 19 custom inline SVG components imported via `@svgr/webpack` with `aria-hidden`.
- **Forms & Actions:** Shared `Input`, `TextArea`, `Button` (primary chamfered, secondary sweep, icon-only, loading state), `SegmentedControl`.
- **Storybook (`.storybook/`):** Available for isolated component review on `localhost:9009` (`pnpm storybook`).

---

## 4. Accessibility & Interaction States (Current Evidence)

- **Skip link:** Present (`Skip to main content` → `#MainContent`).
- **Focus states:** Global `:focus` (`4px solid rgb(var(--rgbText))`, offset `4px`) suppressed for mouse clicks via `:focus:not(:focus-visible)` (`src/layouts/App/global.css`).
- **ARIA:** `Icon` sets `aria-hidden`; `Contact` completion panel uses `aria-live="polite"`; `Navbar` uses `aria-current='page'` for active route indicator.
- **Loading & error states:** `Button` supports `loading` / `loadingText`; `Contact` renders animated inline error banner; `Login` shows error text in `rgb(var(--rgbError))`.
- **Theme toggle:** `ThemeProvider` handles dark/light switching and persists to `localStorage`.

---

## 5. Observed Inconsistencies & Proposals (Audit Only — Not Approved / Not Implemented)

| Priority | Location | Issue (Current Evidence) | Proposed Fix |
| --- | --- | --- | --- |
| High | `src/pages/projects/projects.module.css:23-25,35,55`, `src/pages/dashboard/dashboard.module.css:27-29,41,51-53,75` | Uses invalid `rgba(var(--rgbText), 0.1)` and `rgba(var(--rgbBackgroundLight), 0.05)` with space-separated RGB tokens (`255 255 255`). Modern browsers ignore these declarations, causing transparent card backgrounds/borders and broken muted text opacity. | Replace with CSS Color 4 slash syntax: `rgb(var(--rgbText) / 0.1)` and `rgb(var(--rgbBackgroundLight) / 0.05)`. |
| Medium | `src/components/GlobalAudio.jsx`, `src/components/GlobalAudio.module.css` | Mixes `styled-components` with CSS Modules; uses hardcoded colors (`#0a0a0a`, `aqua`, `#0077ff`) instead of theme tokens; runs endless keyframe loader animations without `@media (--mediaReduceMotion)`; and clears all `localStorage` on `beforeunload` (wiping saved `theme`). | Align colors to theme tokens, guard infinite keyframes with `prefers-reduced-motion`, and remove only audio keys on `beforeunload` (or avoid clearing). |
| Medium | `src/components/ThemeProvider/ThemeProvider.js:126-176` | `@font-face` rules use `font-display: block`, which can hide text until Gotham WOFF2 loads. | Consider `font-display: swap` to reduce invisible-text flash (per `WEB-INTERFACE-GUIDELINES.md`). |
| Medium | `src/pages/projects/index.page.js:97-112` | Pagination icon-only buttons (`arrowLeft`, `arrowRight`) have no `aria-label`. | Add `aria-label="Previous page"` and `aria-label="Next page"`. |
| Low | `src/components/Navbar/Navbar.module.css:73-97` | Uses `:focus` alongside `:hover` for nav underline/color instead of `:focus-visible`. | Prefer `:focus-visible` to avoid persistent active styling after pointer clicks. |
| Low | `src/pages/projects/projects.module.css:25`, `src/pages/dashboard/dashboard.module.css:28,52` | Rounded card radii (`8px` / `12px`) diverge from the sharp chamfered `0px` geometry of `Button` and core layouts. | Align card styling decision explicitly (keep rounded for catalog/admin vs standardize sharp corners). |
| Low | `src/components/Navbar/navData.js:7`, `src/pages/environtment/` | Label/route typo `Environtment` / `/environtment`. | Confirm whether to rename to `Environment` / `/environment` with a redirect. |
| Low | `src/layouts/App/global.css:22` | `width: 100vw; overflow-x: hidden;` on `body` can cause subtle scrollbar clipping on Windows browsers. | Prefer `width: 100%` (with `overflow-x: clip` where needed). |
| Low | `src/pages/dashboard/dashboard.module.css:67` | Uses hardcoded `@media (max-width: 768px)` instead of project breakpoint token `--mediaTablet` / `--mediaMobile`. | Use project custom media queries from `global.css`. |
| Low | `src/components/Icon/Icon.js:41-42` | Mixed key casing (`Instagram`, `Spotify` capitalized vs all other keys camelCase). | Standardize only if touching icon consumers. |
