# Setup and Maintenance Guide

## 1. Installed Locations Overview

| Component | Location | Scope |
| :--- | :--- | :--- |
| Global Skills | `~/.gemini/config/skills/<skill-name>/SKILL.md` | All projects |
| Global Rules Plugin | `~/.gemini/config/plugins/engineering-standards/` | All projects |
| Global MCP Config | `~/.gemini/config/mcp_config.json` (backup: `mcp_config.json.bak`) | All projects |
| Antigravity CLI (`agy`) | `~/.gemini/bin/agy` (symlinked at `~/.local/bin/agy`) | System-wide (`~/.zprofile` `PATH`) |
| Homebrew Tools | `/opt/homebrew/bin/` (`node`, `npm`, `pnpm`, `uv`, `gh`, `rg`, `ruff`, `gitleaks`) | System-wide |

## 2. Managing & Updating Skills

- **List / inspect global skills**:
  ```bash
  ls -1 ~/.gemini/config/skills
  ```
- **Edit a global skill**: Update `~/.gemini/config/skills/<skill-name>/SKILL.md`, keeping valid YAML frontmatter (`name`, `description`).
- **Override per project**: Create `.agents/skills/<skill-name>/SKILL.md` inside any repository; workspace skills automatically take precedence over global skills.
- **Validate the global plugin**:
  ```bash
  agy plugin validate --strict ~/.gemini/config/plugins/engineering-standards
  ```

## 3. Managing & Updating MCP Servers

- **List configured MCP servers**:
  ```bash
  agy mcp list
  ```
- **Enable / disable an MCP server**:
  ```bash
  agy mcp disable <name>
  agy mcp enable <name>
  ```
- **Remove an MCP server safely**:
  ```bash
  cp ~/.gemini/config/mcp_config.json ~/.gemini/config/mcp_config.json.bak
  agy mcp remove <name>
  ```
- **Update Playwright MCP**: Because `playwright` uses `@playwright/mcp@latest` via `npx`, clear npx cache if needed or check installed version via `npm cache clean --force`.
- **Add project-only MCPs**: Put database or service-specific servers in `<repo>/.agents/mcp_config.json` rather than `~/.gemini/config/mcp_config.json`.

## 4. Updating CLI Tools & Antigravity

- **Update Homebrew tools**:
  ```bash
  brew update && brew upgrade node pnpm uv gh ripgrep ruff gitleaks
  ```
- **Update Antigravity CLI**:
  ```bash
  agy update
  ```
- **Scan any repository for accidental secret leaks**:
  ```bash
  gitleaks detect --source . -v
  ```

## 5. Troubleshooting

- **`agy: command not found`**: Open a new terminal (or run `source ~/.zprofile`) so `/Users/apple/.local/bin` is loaded into `PATH`.
- **Playwright MCP fails to launch browser**: Confirm `/Applications/Google Chrome.app` exists, or run `npx -y playwright install chromium` and remove `--browser chrome` from the `playwright` args in `~/.gemini/config/mcp_config.json`.
- **MCP server connection errors**: Inspect `~/.gemini/config/mcp_config.json` with `jq . ~/.gemini/config/mcp_config.json` to ensure valid JSON, and check **Additional Options (...) > MCP Servers** in Antigravity UI.
- **Plugin changes not reflected**: Re-run `agy plugin validate --strict ~/.gemini/config/plugins/engineering-standards` or toggle the plugin in Customizations.
