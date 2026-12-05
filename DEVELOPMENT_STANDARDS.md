# Development Standards

Global engineering rules are enforced automatically across all workspaces by the global plugin at `~/.gemini/config/plugins/engineering-standards/rules/AGENTS.md`.

## 1. Architecture & Code Conventions
- **Inspect Before Editing**: Read existing configs, types, and surrounding code before making changes; reuse existing helpers and patterns.
- **Layered Separation**: Keep Presentation/UI, Application/Business Logic, API/Transport, Data Access, and Infrastructure cleanly separated.
- **Simplicity & Modularity**: Favor small, single-purpose functions with shallow nesting and early returns. Avoid speculative abstractions and duplicate implementations.
- **Strong Typing**: Enable TypeScript `strict: true` in JS/TS projects and use explicit Python type hints + Pydantic models in Python projects.
- **Minimal Dependencies**: Prefer standard library and existing dependencies before introducing new packages.

## 2. Input Validation, Error Handling & Logging
- Validate all external inputs (HTTP requests, query/path params, CLI flags, webhooks, environment variables, LLM outputs) at system boundaries using allowlist schemas (`zod`, `pydantic`).
- Centralize error mapping so clients receive consistent, safe error payloads without internal stack traces or filesystem paths.
- Emit structured logs with request/correlation IDs; never log passwords, tokens, session cookies, API keys, or sensitive PII.

## 3. Security Requirements
- **Zero Hardcoded Secrets**: Load all credentials from environment variables or a secret manager; never commit `.env`, keys, or tokens.
- **Server-Side AuthN/AuthZ**: Enforce authentication and resource-level authorization server-side on every protected endpoint (fail closed).
- **Injection & Web Protections**: Use parameterized queries/ORM bindings only; escape untrusted HTML; use `HttpOnly`, `Secure`, `SameSite` on session cookies.
- **No Guardrail Bypassing**: Never disable CORS, TLS verification, auth checks, or security middleware to make tests or local dev pass.
- **Approval Before Destructive Actions**: Never run destructive DB/cloud operations or connect to production databases without explicit human approval.

## 4. Database & Transaction Standards
- Enforce integrity constraints (`NOT NULL`, `UNIQUE`, foreign keys, `CHECK`) in the schema itself.
- Wrap multi-step mutations in ACID transactions.
- Write reversible, backward-compatible migrations and inspect `EXPLAIN ANALYZE` for non-trivial queries.

## 5. Testing & Verification Standards
- Cover happy paths, edge cases, invalid inputs, and authorization failures (`401`/`403`).
- Write a failing regression test before fixing bugs when practical.
- Never present stubs, hardcoded mocks, or skipped tests as completed production functionality.
- Run linters, formatters, typecheckers, security scans (`gitleaks`), and test suites **after the final edit** and report only directly observed results.
