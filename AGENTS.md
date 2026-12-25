# Agent Guidance

Shared rules across agents. More specific project or task instructions take precedence while preserving the requested scope.

## Safety & Data Protection

- For sensitive data, dependencies, deletion/overwrite, Git history/branches, or external side effects, follow `.agent-knowledge/static/rules/SAFE-OPERATIONS.md`.

## Understand the Project and Request

- When the user names a role profile, read its file in `.agent-knowledge/static/agents/` and apply it in the current session. Tell the user if it is a placeholder.
- Treat the user's request and repository state as the source of truth. Check `.agent-knowledge/dynamic/reports/LESSON.md` before starting work to apply reusable prevention rules.
- For code discovery, call-path tracing, and blast-radius checks (`trace_path` / `detect_changes`), prefer `codebase-memory-mcp` when available; fall back to grep/glob/direct reads for literals, logs, configs, or unindexed ranges.
- Inspect manifests, lockfiles, runtime versions, and tool config before running commands or changing dependencies. Follow declared versions and scripts, and read only the matching guide(s) under `.agent-knowledge/static/rules/codestyle/`.
- Make consequential assumptions and tradeoffs explicit. Ask a focused question when ambiguity could materially change the result; otherwise proceed with the clearest supported interpretation.

## Plan and Implement Proportionately

- For substantial, multi-step, or architectural work, define outcome, scope, assumptions, and completion criteria, then outline a concise plan. Small, clear tasks can proceed directly.
- Use Orca orchestration exclusively for testing and quality verification per `.agent-knowledge/static/rules/ORCA-ORCHESTRATION.md`—never for parallel feature authoring.
- Pause and revise the plan (asking input if unauthorized) when a key assumption fails or scope materially changes.
- Prefer the simplest maintainable solution. Keep changes surgical, follow repository conventions, remove only artifacts made obsolete by the change, and fix root causes instead of masking them.

## Verify and Report

- Choose verification suited to the change (tests, lint, type checks, build, manual checks, or diff review). Never claim a check passed unless it was run; report skipped checks and remaining gaps.
- Follow the two-tier testing model in `.agent-knowledge/static/rules/ORCA-ORCHESTRATION.md`:
  - **In-session regression:** Run existing unit/integration suites and static checks directly in the primary session.
  - **Test integrity:** Do not modify or weaken existing test assertions without explicit user authorization. Verify via `git diff --stat -- <test-dir>` (e.g., `tests/`, `test/`, `__tests__/`) that baselines stay intact.
  - **Isolated Orca QA (`tester.md`):** Dispatch black-box tests from specs, adversarial/security checks, stateful E2E suites, and independent diff audits to an isolated Orca session.
- Summarize material changes, verification results, and unresolved issues in the final response.

## Task Records & Living Docs

- Consult `.agent-knowledge/dynamic/docs/README.md` for living-doc mappings and update or retire only affected sections after material changes. Keep external research (with sources/dates) distinct from project facts.
- Use the highest existing numeric prefix + 1 (starting at `1`) and recheck before creating numbered files; skip tracking records for trivial work:
  - Execution plans (substantial multi-stage work): `.agent-knowledge/dynamic/workflows/` via `.agent-knowledge/static/templates/WORKFLOW-TEMPLATE.md`.
  - Task reports (substantial/long-running work): `.agent-knowledge/dynamic/reports/tasks/` via `.agent-knowledge/static/templates/TASKS-TEMPLATE.md`.
  - ADRs (durable architectural decisions): `.agent-knowledge/dynamic/docs/notes/` via `.agent-knowledge/static/templates/ADR-TEMPLATE.md` (sync via `manage_adr` when `codebase-memory-mcp` is available).
  - Architecture & test contracts: ISO 42010 sections from `.agent-knowledge/static/templates/SDD-TEMPLATE.md`, and proportional ISO 29119-3 docs from `TEST-PLAN-TEMPLATE.md`, `TEST-SPEC-TEMPLATE.md`, and `TEST-REPORT-TEMPLATE.md` in `.agent-knowledge/static/templates/` for substantial features or Tier 2 QA.
  - Lessons (reusable prevention rules from corrections, not a log): `.agent-knowledge/dynamic/reports/LESSON.md` via `.agent-knowledge/static/templates/LESSON-TEMPLATE.md`.

## Domain References

- **Git:** `.agent-knowledge/static/rules/GIT.md` for branch, commit, merge, or PR work.
- **Security:** Applicable controls in `.agent-knowledge/static/rules/SECURITY-BASELINE.md`. For security audits/reviews, use the global `owasp-secure-agent-playbook` skill (load only the smallest matching procedure); keep `SAFE-OPERATIONS.md` and `SECURITY-BASELINE.md` authoritative.
- **UI & Design:** Consult root `DESIGN.md` and update affected guidance as implementation and approved decisions evolve (keep current patterns, targets, and proposals distinct). For web UI compliance and anti-slop rules, follow `.agent-knowledge/static/rules/WEB-INTERFACE-GUIDELINES.md` and `.agent-knowledge/static/rules/antislop/UI.md`. For motion, gestures, polish, and design-engineering skills, use the global `emilkowalski/skills` suite (`ask-emil` to route) while keeping `DESIGN.md`, `WEB-INTERFACE-GUIDELINES.md`, and `antislop/UI.md` authoritative.
