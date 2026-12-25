# Rules: Writing Docker Compose (Optimization)

Use these rules whenever creating or modifying `docker-compose.yml` / `compose.yaml`.

## 1. Image & Build Optimization

- Use small base images: `-alpine`, `-slim`, or distroless (watch out for musl on Alpine with some native Python/Node packages).
- REQUIRED multi-stage build: separate the build stage from the runtime stage.
- Pin specific image versions (e.g., `postgres:16.4-alpine`), NEVER `latest`. For production, prefer pinning digests.
- Order Dockerfile instructions for effective caching: copy dependency manifests first (`package*.json`, `requirements.txt`, `go.mod`), install, then copy source code.
- Use BuildKit cache mounts (`RUN --mount=type=cache,...`) for package managers.
- Use BuildKit secrets (`--mount=type=secret`) for build-time secrets — NEVER bake secrets into `ENV` or `ARG`.
- Add a brief smoke test in the build stage before the final stage (e.g., `RUN /app/server --version`) to catch build errors early.
- Support multi-arch when needed with `--platform linux/amd64,linux/arm64`.
- REQUIRED `.dockerignore` (`.git`, `node_modules`, `.env`, `*.log`, `dist` as needed, `docker-compose*.yml`).
- Run as a non-root user (`USER`), and clear package manager caches in the same layer (`--no-cache`, `rm -rf /var/lib/apt/lists/*`).
- Combine related `RUN` commands to reduce layers; use `dive <image>:<tag>` to inspect layer sizes if the image is too large.

### 1.1 Image Lifecycle

Use the following four commands to manage images from development through distribution:

- `docker pull <image>:<tag>`: download an existing image from a registry for local use or testing.
- `docker build -t <registry>/<namespace>/<image>:<tag> .`: build a custom image; use a specific version tag, not `latest`.
- `docker push <registry>/<namespace>/<image>:<tag>`: upload a tested image to a registry so the team or other environments can use it.
- `docker rmi <image>:<tag>`: remove unused local images. Verify the target first with `docker image ls`; use `docker image prune` periodically to clean up dangling images.

Example flow:

```bash
docker pull node:20-alpine
docker build -t registry.example.com/myteam/web:1.0.0 .
docker push registry.example.com/myteam/web:1.0.0
docker rmi registry.example.com/myteam/web:1.0.0
```

## 2. Runtime Optimization in Compose

### 2.1 Required on Every Service

- `restart: unless-stopped` (production) or `no`/`on-failure` (dev/one-off jobs)
- `init: true` so zombie processes and signals are handled properly
- Lightweight `healthcheck` (interval 10-30s, timeout 3-5s, retries 3-5, `start_period` matched to boot time)
- `logging` with rotation (send structured JSON logs to `stdout`/`stderr`; do not write log files inside containers):
  ```yaml
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"
  ```
- `depends_on` with `condition: service_healthy` for dependencies (DB, cache), not just startup order
- `stop_grace_period` matched to application shutdown needs (default 10s; increase for DBs/workers)

### 2.2 Hardening

- `security_opt: ["no-new-privileges:true"]`
- `cap_drop: [ALL]`, add `cap_add` only for capabilities that are strictly needed
- `read_only: true` when the application supports it; provide required writable paths explicitly (e.g., `tmpfs: [/tmp]`)
- In CI, scan images with Trivy, Grype, or Snyk (fail the build on HIGH/CRITICAL CVEs) before pushing to a registry
- For production releases, sign images with `cosign`/Notary and verify signatures (`DOCKER_CONTENT_TRUST=1` when supported by the registry)
- In CI, use `docker compose up --exit-code-from <service>` so the test container's exit code is propagated to the job, and do not swallow `docker run` exit codes with `|| true`

### 2.3 Networking

- Separate networks: `frontend` (public/proxy) and `backend` (`internal: true` for DB/cache).
- NEVER publish database/cache ports to the host. If strictly necessary, bind to localhost: `"127.0.0.1:5432:5432"`.
- Only the reverse proxy should publish ports 80/443.
- Communicate between services by service name (internal DNS), not IP address.

### 2.4 Volumes

- Use named volumes for persistent data; bind mounts only for dev (source code, read-only config `:ro`).
- Do not store important data in the container's writable layer.

### 2.5 Configuration & Secrets

- Pass variables via `.env` / `env_file`; NEVER hardcode passwords in Compose or commit `.env` to git (provide `.env.example`).
- Enforce required variables: `${DB_PASSWORD:?DB_PASSWORD must be set}`.
- For production, use `secrets:` (file-based) or a secret manager instead of plaintext environment variables when possible.

### 2.6 Structure & Readability

- Do not use the `version:` key (obsolete in Compose v2).
- Use YAML anchors/extensions (`x-common: &common`) to avoid duplication (logging, restart, security_opt).
- Use `profiles:` for optional services (debug, migrate, adminer, test) so they do not start by default.
- Set project name/`container_name` only when necessary (`container_name` prevents scaling).

### 2.7 Dev vs Production Separation

- `compose.yaml` = base (shared), `compose.override.yaml` = dev (bind mounts, hot reload, debug ports), `compose.prod.yaml` = production (no bind mounts and no debug ports).
- Run production with `docker compose -f compose.yaml -f compose.prod.yaml up -d`.

## 3. Specific Performance Notes

- Stateless apps can be scaled: `docker compose up -d --scale app=N` (avoid `container_name` and fixed host ports; use a load balancer).
- Databases: keep config in a file mounted `:ro` when needed.
- Place caches (Redis) on the same network as the app.
- Avoid cross-OS bind mounts on macOS/Windows for I/O-heavy paths (use named volumes).
- Shrink the build context with `.dockerignore` for faster builds.

## 4. Pre-Delivery Checklist

- \[ \] Images are version-pinned, use small variants, multi-stage, and `.dockerignore` exists
- \[ \] Healthcheck + `depends_on: service_healthy` configured
- \[ \] Logging rotation configured
- \[ \] DB/cache ports are not publicly exposed
- \[ \] No hardcoded secrets; `.env.example` provided
- \[ \] Networks separated (internal backend)
- \[ \] Non-root container, `no-new-privileges`, `cap_drop` applied where possible
- \[ \] No secrets in build `ENV`/`ARG`; images scanned (Trivy/Grype/Snyk) in CI before release
- \[ \] No `version:` key; no `latest` tags
- \[ \] Validated: `docker compose config` passes with no errors

## 5. Agent Response Format

1. State relevant assumptions, such as the environment and data persistence requirements.
2. Provide the complete Compose file.
3. Mention verification commands: `docker compose config` and `docker compose up -d`.

## 6. Compact Template

```yaml
x-common: &common
  restart: unless-stopped
  init: true
  security_opt: ["no-new-privileges:true"]
  logging:
    driver: json-file
    options: { max-size: "10m", max-file: "3" }

services:
  app:
    <<: *common
    image: myorg/app:1.0.0
    env_file: .env
    depends_on:
      db: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s
    networks: [frontend, backend]

  db:
    <<: *common
    image: postgres:16.4-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD must be set}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    stop_grace_period: 30s
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true

volumes:
  pgdata:
```
