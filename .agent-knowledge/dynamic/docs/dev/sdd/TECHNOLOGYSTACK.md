# Technology Stack — Portfolio (Muhammad Hilman Ansory)

> **Status:** `CURRENT` — derived from `package.json`, `pnpm-lock.yaml`, `.nvmrc`, `next.config.js`, and `functions/package.json`.
> **Purpose:** Canonical list of technologies, versions, and their roles in the system.

| Layer | Technology | Version | Role |
| --- | --- | --- | --- |
| Platform / Target OS | Web Browsers (`>10%, not dead, not ie 11`) on Node.js | Node `24.x` (`.nvmrc`, `engines.node`) | Primary runtime and target clients |
| Package Manager | pnpm (lockfile) / npm (`>=8.6.0` declared) | `pnpm-lock.yaml` present | Dependency resolution and scripts *(note: `engines` specifies `npm >=8.6.0`, lockfile is pnpm)* |
| Core / Backend / Framework | Next.js (Pages Router) | `^12.2.5` | SSR pages, routing (`.page.js`), API routes (`.api.js`), SWC minification |
| UI / Frontend | React / React DOM | `^18.2.0` | Component rendering and hooks |
| Styling | CSS Modules, PostCSS (`postcss-preset-env`, `postcss-flexbugs-fixes`), Styled Components | `postcss ^8.4.16`, `styled-components ^6.1.19` | Scoped component styles, custom media queries, Loader/Overlay styles in `GlobalAudio` |
| Animation & Motion | Framer Motion / Motion | `framer-motion ^7.1.0`, `motion ^12.34.3` | Route transitions, reveals, interactive UI motion |
| 3D / Graphics & Shaders | Three.js, `three-stdlib`, Draco GLTF decoder, GLSL shaders | `three ^0.146.0`, `three-stdlib ^2.18.1` | Displacement sphere, 3D laptop/phone models, WebGL carousel transitions |
| Content / MDX | `mdx-bundler`, `esbuild`, `@mapbox/rehype-prism`, `rehype-img-size`, `rehype-preset-minify`, `rehype-slug`, `reading-time` | `mdx-bundler ^9.0.1`, `esbuild ^0.15.2` | Used by `src/utils/mdx.js` and `scripts/generate-sitemap.js` |
| Database / Local Storage | Local JSON files (`src/data/*.json`) + `/tmp` fallback; `public/uploads` + Base64 fallback | Node `fs` (built-in) | Primary data persistence (no relational/NoSQL DB) |
| Auth / Crypto | Custom HMAC-SHA256 helper (`src/utils/auth.js`); `jsonwebtoken` installed | Node `crypto`; `jsonwebtoken ^9.0.3` *(unused)* | Admin cookie token signing/verification |
| Email / Contact (Unused / Legacy) | `@aws-sdk/client-ses`, `@emailjs/browser`, `postmark` | `^3.145.0`, `^3.10.0`, `^4.0.5` | Legacy AWS Lambda SES (`functions/index.js`); client/API uses JSON storage instead |
| Analytics | `fathom-client` | `^3.5.0` | Production-only pageview tracking in `_app.page.js` |
| Asset Tooling | `@svgr/webpack`, `fs-extra`, `globby`, `puppeteer` | `^6.3.1`, `^10.1.0`, `^13.1.2`, `^16.1.0` | SVG-as-React imports, Draco copying, sitemap globbing |
| Component Docs | Storybook (Webpack 5 builder + a11y/actions/controls/toolbars + `storybook-addon-next`) | `^6.5.10` | UI component catalog on `localhost:9009` |
| Linting & Formatting | ESLint (`eslint-config-next`), Stylelint (`standard`, `css-modules`, `prettier`), Prettier | `eslint ^8.21.0`, `stylelint ^14.9.1`, `prettier ^2.7.1` | Code and CSS quality checks |
| Legacy Serverless (`functions/`) | Serverless Framework, Express, `serverless-http`, `cors`, `helmet`, `dompurify`, `jsdom` | Node `14.19.1` (`functions/package.json`), `nodejs14.x` (`serverless.yml`) | Legacy AWS Lambda API & CloudFront Lambda@Edge headers *(outdated runtime)* |
| Testing | None configured | `N/A` | `package.json` `test` script is `echo 'write some tests'` |
| Observability / Error Tracking | Console logging only (`console.error` / `console.warn` / `console.info`) | Built-in | No Sentry, APM, or structured log aggregator configured |
