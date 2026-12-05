# Installed Global Antigravity Skills

All skills below are installed globally under `~/.gemini/config/skills/` so they are automatically discovered across every workspace on this machine via Antigravity's progressive-disclosure loader.

## Core Engineering Skills

| Skill Name | Location | Purpose | Activation Conditions | Classification |
| :--- | :--- | :--- | :--- | :--- |
| `software-architecture` | `~/.gemini/config/skills/software-architecture/SKILL.md` | System design, SOLID boundaries, design patterns, trade-off analysis | Designing services/modules, refactoring coupled code, planning major features | Essential |
| `senior-code-review` | `~/.gemini/config/skills/senior-code-review/SKILL.md` | Principal-level code review for bugs, security flaws, duplication, race conditions | Reviewing diffs, PRs, or completed implementations | Essential |
| `secure-software-development` | `~/.gemini/config/skills/secure-software-development/SKILL.md` | OWASP Top 10, auth/authz, input validation, injection/XSS/CSRF & secret safety | Building auth, endpoints, DB queries, file I/O, or security audits | Essential |
| `frontend-engineering` | `~/.gemini/config/skills/frontend-engineering/SKILL.md` | Accessible semantic UI, responsive layouts, state management, performance | Building or refactoring UI components, forms, pages, or client state | Essential |
| `backend-engineering` | `~/.gemini/config/skills/backend-engineering/SKILL.md` | REST/HTTP contracts, boundary validation, layered logic, logging, rate limits | Creating/modifying API routes, services, middleware, or background jobs | Essential |
| `database-engineering` | `~/.gemini/config/skills/database-engineering/SKILL.md` | Schema design, constraints, indexing, ACID transactions, safe migrations | Altering schemas, writing migrations, tuning queries or transactions | Essential |
| `testing-and-qa` | `~/.gemini/config/skills/testing-and-qa/SKILL.md` | Unit/integration/E2E strategy, deterministic fixtures, regression coverage | Writing tests, fixing bugs (test-first), or verifying release readiness | Essential |
| `debugging-and-performance` | `~/.gemini/config/skills/debugging-and-performance/SKILL.md` | Root-cause analysis, profiling, memory/CPU diagnostics, bottleneck fixes | Investigating crashes, flakiness, leaks, slow queries, or high latency | Essential |
| `devops-and-deployment` | `~/.gemini/config/skills/devops-and-deployment/SKILL.md` | Docker, CI/CD, `.env` hygiene, health/readiness probes, rollback planning | Writing Dockerfiles, GitHub Actions, deployment or readiness configs | Recommended |
| `documentation-engineering` | `~/.gemini/config/skills/documentation-engineering/SKILL.md` | Verified READMEs, API docs, ADRs, setup guides, and changelogs | Onboarding repos, shipping features, updating APIs or developer docs | Recommended |

## Specialist Skills (Aligned to Installed Runtimes)

| Skill Name | Location | Purpose | Activation Conditions | Classification |
| :--- | :--- | :--- | :--- | :--- |
| `fullstack-node-react` | `~/.gemini/config/skills/fullstack-node-react/SKILL.md` | TypeScript strictness, Node.js, React, Next.js/Vite patterns and validation | Working in JS/TS, Node.js, React, Vite, or Next.js projects | Recommended |
| `python-ai-ml-engineering` | `~/.gemini/config/skills/python-ai-ml-engineering/SKILL.md` | `uv`, `ruff`, `pydantic`, FastAPI, ML reproducibility, and LLM safety | Building Python services, data pipelines, ML workflows, or LLM apps | Recommended |

## Global Rules Plugin

| Plugin Name | Location | Purpose | Status |
| :--- | :--- | :--- | :--- |
| `engineering-standards` | `~/.gemini/config/plugins/engineering-standards/` | Enforces global code quality, validation, security, DB, and testing standards via `rules/AGENTS.md` | Global, Enabled, Validated (`agy plugin validate --strict`: 0 findings) |

## Built-in Skills Already Provided by Antigravity

In addition to the 12 user-global skills above, Antigravity bundles built-in skills under `~/.gemini/antigravity/builtin/skills/` including `agy-customizations`, `antigravity-guide`, `automation`, `conversations`, `generative_ui`, `mcp-app-development`, `migrate-agent-settings`, `migrate-workflows`, `plugin`, `run-workflow`, `swarm_monitor`, `swarm_pane`, and `ui-plugin-navigation`.
