# Network Topology — Portfolio (`manry.is-a.dev`)

> **Server / Scope:** Managed / Serverless Web Hosting (`manry.is-a.dev`) — **Verification Limit:** Live cloud/DNS/hosting console access is unavailable from this workspace; this document reflects repository evidence only.
> **Last Updated:** 2026-12-25
> **Status:** `CURRENT (Evidence-Limited)` — separates active app configuration from legacy AWS template artifacts.

---

## Network Overview

The repository contains evidence of **two distinct hosting topologies**:

1. **Active Application Evidence (Next.js SSR / Vercel-compatible):** Git commits (`3261fc4`, `1ae47db`), `next.config.js` (`swcMinify: true`), `.nvmrc` (`24`), and `/tmp` read-only filesystem fallbacks referencing `process.env.VERCEL` indicate the Next.js 12 application is built for managed Node.js / serverless hosting serving `https://manry.is-a.dev`.
2. **Legacy Upstream Template Artifacts (AWS):** `package.json` `deploy*` scripts (`s3://hamish-portfolio-site`, `s3://hamish-portfolio-storybook`) and `functions/serverless.yml` (`hamish-portfolio`, `us-east-1`, CloudFront distribution origin `https://d39w4n5rrkxzvy.cloudfront.net`, Lambda `api` + Lambda@Edge `headers` on `nodejs14.x`) remain in the repository from the upstream template.

No self-managed servers, VPCs, Docker networks, Nginx configs, or private database hosts exist in this repository.

---

## Network Diagram

```mermaid
flowchart TB
  Visitor["Public Visitor / Admin Browser"] --> Edge["Managed Edge / HTTPS Termination (manry.is-a.dev)"]
  Edge -- "HTTPS" --> NextApp["Next.js 12 SSR & API Routes (Node 24 / Serverless)"]
  NextApp --> Data["Local JSON / Serverless /tmp Fallback"]
  NextApp --> Assets["Static Public Assets & /uploads (or Base64 URI)"]
  Visitor -. "Production Analytics" .-> Fathom["Fathom Analytics (NEXT_PUBLIC_FATHOM_URL)"]
  NextApp -. "307 Redirect (/resume)" .-> GDocs["Google Docs (External)"]

  subgraph Legacy["Legacy AWS Artifacts (functions/ — Verification Required)"]
    CF["CloudFront (d39w4n5rrkxzvy.cloudfront.net)"]
    EdgeFn["Lambda@Edge (headers.js, x86_64)"]
    APIGW["API Gateway (ANY / and /{proxy+})"]
    ApiFn["Lambda (index.js, arm64, POST /message)"]
    SES["AWS SES (us-east-1)"]
    CF --> EdgeFn
    APIGW --> ApiFn --> SES
  end
```

---

## IP Addressing

`Not Applicable / Unverified` — No static server IP addresses are declared in the repository. Managed serverless platforms assign dynamic edge IPs. *(No IP addresses are invented.)*

---

## Ports & Services

### Inbound (Public)

| Port | Service | Source | Purpose |
| --- | --- | --- | --- |
| 443 | Managed HTTPS Edge | Internet | Public traffic to `https://manry.is-a.dev` *(exact edge provider unverified)* |

### Internal / Local Development

| Port | Service | Bind Address | Purpose |
| --- | --- | --- | --- |
| 3000 | Next.js dev/start (`next dev` / `next start`) | `localhost` | Local web & API development server |
| 9009 | Storybook (`start-storybook -p 9009 -h localhost`) | `localhost` | Local component documentation workbench |

### Outbound

| Destination | Port | Purpose | Evidence |
| --- | --- | --- | --- |
| Fathom Analytics (`NEXT_PUBLIC_FATHOM_URL`) | 443 | Client-side production analytics | `src/pages/_app.page.js` |
| Google Docs (`docs.google.com`) | 443 | External `/resume` redirect target | `src/pages/resume/Resume.js` |
| AWS SES (`us-east-1`) | 443 | Legacy contact email delivery *(unwired in active UI)* | `functions/index.js` |

---

## Firewall Rules

`Not Verified / Managed by Platform` — No `ufw`, `iptables`, Terraform security groups, or WAF rules exist in the repository. Legacy `functions/serverless.yml` exposes API Gateway endpoints with `cors: true`, and `functions/index.js` enforces an Express CORS allowlist (`https://manry.is-a.dev`).

---

## Docker Networks

`Not Applicable` — No `Dockerfile`, `docker-compose.yml`, or container network definitions exist in this repository.

---

## DNS Configuration

### Public Domain (Evidenced in Repository)

| Hostname / Domain | Role | Evidence |
| --- | --- | --- |
| `manry.is-a.dev` | Primary production domain & canonical sitemap host | `README.md`, `scripts/generate-sitemap.js`, `public/robots.txt`, `public/sitemap.xml`, `functions/index.js` |
| `d39w4n5rrkxzvy.cloudfront.net` | Legacy CloudFront origin *(verify if active or retired)* | `functions/serverless.yml` |

### Internal DNS

`Not Applicable` — No private network DNS records exist in the repository.

---

## SSL/TLS Configuration

- **Active Next.js hosting:** TLS termination, certificate provisioning, and renewal are managed by the hosting platform *(provider unverified — Open Question)*.
- **Legacy Lambda@Edge:** `functions/headers.js` sets `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` and `Content-Security-Policy: upgrade-insecure-requests;`. **Note:** These headers are **not** configured in `next.config.js`.

---

## Routing & Load Balancing

### Managed Platform / Next.js

- `next.config.js` configures `trailingSlash: true`, `images: { unoptimized: true }`, and `pageExtensions: ['page.js', 'api.js']`.
- Routing for `/`, `/projects/`, `/environtment/`, `/resume/`, `/contact/`, `/login/`, `/dashboard/`, and `/api/*` is handled directly by Next.js.

### Legacy AWS (`functions/`)

| Path / Event | Handler | Purpose |
| --- | --- | --- |
| CloudFront `origin-response` | `functions/headers.js` (`x86_64`) | Cache-Control (365d for static asset extensions, 0 otherwise) + security headers |
| API Gateway `ANY /` and `ANY /{proxy+}` | `functions/index.js` (`arm64`) | Express app exposing `POST /message` via AWS SES |

---

## Network Security

1. **HTTPS cookie enforcement:** `auth_token` adds `; Secure` when `NODE_ENV === 'production'` (`src/utils/auth.js`).
2. **Legacy CORS restriction:** `functions/index.js` restricts `Origin` to `https://manry.is-a.dev` (listed twice).
3. **Verification Limits:** WAF, DDoS protection, rate limiting at edge, SSH access controls, and DNS provider settings cannot be verified from repository files alone.

### SSH Access Control

`Not Applicable` — No self-managed SSH hosts are evidenced in the repository.

---

## Network Troubleshooting

| Issue | Symptoms | Verification Path |
| --- | --- | --- |
| Contact form returns `500` | Message submission fails | Check hosting runtime logs for `EROFS` or JSON parse errors in `messages.api.js` |
| Data resets after deploy/idle | Dashboard edits or messages disappear | Expected under `/tmp` serverless fallback (`src/pages/api/projects.api.js`, `messages.api.js`) |
| Missing canonical URL | `<link rel="canonical">` starts with `undefined` | Verify `NEXT_PUBLIC_WEBSITE_URL` is configured in hosting env vars |
| Analytics missing | No pageviews in Fathom | Verify `NEXT_PUBLIC_FATHOM_ID`, `NEXT_PUBLIC_FATHOM_URL`, and `NODE_ENV=production` |

---

## Network Monitoring

| Tool | Purpose | Status |
| --- | --- | --- |
| `fathom-client` | Production pageview analytics | Evidenced in `src/pages/_app.page.js` |
| Platform logs / uptime / APM | Error & latency monitoring | `Open Question` — none configured in repo |

---

## Open Questions & Verification Limits

1. **Live Hosting Provider:** Confirm whether production is hosted on **Vercel** (indicated by `process.env.VERCEL`, Node 24, `swcMinify`) or another provider.
2. **Legacy AWS Resources:** Confirm whether `hamish-portfolio` CloudFront (`d39w4n5rrkxzvy.cloudfront.net`), S3 buckets, and Lambda functions are completely retired.
3. **DNS & Edge Security Headers:** Confirm DNS registrar/provider (`is-a.dev` record target), TLS settings, and whether security headers are injected at the edge.
4. **Verification Limit:** No live network scans, cloud CLI queries, or `.env` inspections were performed.

**Last Updated:** 2026-12-25
**Maintained by:** Site Owner / DevOps
