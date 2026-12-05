# MCP Servers Inventory & Configuration

## 1. Configured Global MCP Servers

Global MCP configuration lives at `~/.gemini/config/mcp_config.json` (backup saved at `~/.gemini/config/mcp_config.json.bak`).

| Server | Classification | Purpose | Scope | Transport & Command | Auth Requirement | Permission Level | Connection Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `playwright` | Essential | Browser automation, UI verification, E2E testing, DOM/console inspection (`@playwright/mcp` v0.0.86) | Global (`~/.gemini/config/mcp_config.json`) | Stdio: `npx -y @playwright/mcp@latest --browser chrome` | None | Workspace-scoped file access (default; `--allow-unrestricted-file-access` disabled) | Verified (`Playwright 1.66.0-alpha-2026-11-18` MCP `initialize` handshake succeeded) |

## 2. Recommended Marketplace / Auth-Gated MCP Servers

| Server / Plugin | Classification | Purpose | Source | Auth Requirement | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Context7` (`context7`) | Recommended | Live version-specific library & framework docs (`antigravity-plugins-partners/plugin/context7`) | Antigravity Marketplace | Optional Context7 API key / OAuth | Installed & Enabled (`v1.0.1`, MCP: `context7`) |
| `GitHub MCP` | Recommended | Issues, PRs, repo & code search via GitHub's official remote MCP (`https://api.githubcopilot.com/mcp/`) | GitHub Official Remote MCP | GitHub PAT or OAuth | Pending user PAT / authentication |
| `Google Developer Knowledge` (`knowledge`) | Optional | Official docs for Google Cloud, Gemini, Firebase, Android, Flutter, Web (`antigravity-plugins-official/plugin/google-developer-knowledge`) | Antigravity Marketplace (Google Official) | Google Cloud ADC or API key | Installed & Enabled (`v1.0.5`, MCP: `knowledge`) |

## 3. Stack-Specific Servers (Not Installed Globally — Add Per-Project Only)

Per least-privilege and minimal-footprint rules, database, observability, and payment MCP servers should **not** be installed globally until a project actually uses them:

- **Databases**: PostgreSQL, Supabase, Neon, MySQL, MongoDB, Redis, Firebase — configure read-only initially in `.agents/mcp_config.json` when used.
- **Monitoring**: Sentry, Datadog — configure per-project with scoped read tokens.
- **Design / Payments**: Figma, Stripe — install via Antigravity Marketplace or per-project config when needed.

## 4. Adding GitHub MCP Safely (Once You Have a Fine-Grained PAT)

Store your token in an environment variable or pass it directly when registering (never commit tokens to git):

```bash
agy mcp add --type http --header "Authorization: Bearer YOUR_GITHUB_PAT" github https://api.githubcopilot.com/mcp/
```
