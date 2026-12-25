# GitHub Actions Agent Rules

## Structure & Naming

- Use kebab-case for workflow filenames: `ci.yml`, `deploy-production.yml`, `release-please.yml`, `codeql-analysis.yml`.
- Give workflows descriptive names (`CI`, `Deploy Production`, `Release`, `Security Scan`) and clear `name:` labels on every step.
- Use consistent triggers: `push` and `pull_request` on main branches, `schedule` for nightly jobs, and `workflow_dispatch` with typed inputs (environment, version, dry-run) for manual operations.
- Define shared configuration (versions, registry URLs) in top-level `env` blocks; scope job- and step-specific variables to the job or step.

## Reusability

- Extract shared CI/CD pipelines into reusable workflows (`on: workflow_call`) stored in a central `.github` repository or dedicated actions repo rather than copy-pasting YAML across repositories.
- Use composite actions (`action.yml` with `using: composite`) for reusable step sequences within a single job (checkout + cache + install + build).
- Define clear contracts on reusable components: `inputs` (descriptions, `required`, defaults), `outputs`, and explicit `secrets` passing (never rely on ambient secret access).
- Version reusable workflows with tags (e.g., `uses: org/.github/.github/workflows/ci.yml@v2`) and document them with a README and example caller workflow.
- Use strategy matrices in caller workflows for OS or language-version variation while keeping pipelines DRY.

## Security

- Pin third-party actions to full commit SHAs (`uses: actions/checkout@<full-sha>`), not mutable tags like `@v2`, to prevent supply-chain hijacking.
- Set minimal `GITHUB_TOKEN` permissions at the workflow level (`permissions: { contents: read }`) and override per job only when needed.
- Store secrets in GitHub Secrets (repo or org level) — never hardcode them in YAML or repository code. Never echo secrets, avoid passing secrets as CLI args, and use `::add-mask::` for dynamic values.
- Prefer OIDC (OpenID Connect) for cloud provider authentication (AWS/Azure/GCP) instead of long-lived access keys.
- Use environment protection rules (required reviewers, wait timers, deployment branch restrictions) for production deployments.
- Avoid `pull_request_target` with checkout of untrusted PR code (code injection risk).
- Enable Dependabot or Renovate to keep action versions patched, and use CodeQL and dependency review actions for automated security analysis.

## Performance & Caching

- Parallelize independent jobs (`lint`, `type-check`, `unit-test`, `e2e-test`) and chain dependent jobs with `needs:`.
- Use path filters (`on.push.paths` / `paths-ignore`) to skip CI on irrelevant changes (e.g., docs-only).
- Use `concurrency` groups with `cancel-in-progress: true` on PRs to cancel superseded runs, and without cancellation on sensitive deployments (`group: deploy-prod`).
- Choose right-sized runners (`ubuntu-latest` for most jobs, larger runners only for memory-heavy builds).
- Cache dependencies with `actions/cache` or built-in `setup-*` caching (`cache: 'npm'`, `cache: 'pip'`, Go module cache) keyed on lockfile hashes with prefix `restore-keys` fallback.
- Cache build outputs (`.next/cache`, `dist/`, `.turbo/`) and Docker layers (`docker/build-push-action` `cache-from`/`cache-to`) where beneficial.
- Pass build outputs between jobs via `actions/upload-artifact` and `actions/download-artifact` instead of rebuilding in each job.
- Set `SEGMENT_DOWNLOAD_TIMEOUT` for large caches when needed to avoid timeout failures.

## Error Handling & Reliability

- Set `timeout-minutes` on every job (and critical steps) to prevent hung runners from consuming minutes indefinitely (e.g., `10` for lint/test, `30` for builds, `60` for E2E).
- Use `if: failure()` for failure cleanup/notifications, `if: steps.<id>.outcome == 'failure'` for step-specific reactions, and `if: always()` for cleanup that must run regardless of outcome.
- Set `continue-on-error: true` only on optional/informational steps — never on critical tests or deployments.
- Set `fail-fast: true` (default) for fast PR feedback, and `fail-fast: false` on release/matrix validation when all OS/version combinations should complete.
- Retry flaky network steps cleanly (e.g., `nick-fields/retry` or a bounded shell loop).
- Emit structured annotations with `::error file=...,line=...::message` to surface failures clearly in the GitHub UI.
- Use `on.workflow_run` triggers to run notifications or rollback workflows when a deployment workflow fails.
