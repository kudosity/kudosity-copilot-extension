# Kudosity GitHub Copilot Extension — Project Plan

## Project Overview

| Field | Value |
|-------|-------|
| **Project** | Port Kudosity SMS Claude Code plugin → GitHub Copilot (VS Code) |
| **Source Repo** | `https://github.com/kudosity/kudosity-claude-sms-plugin` |
| **Sibling** | `https://github.com/kudosity/gemini-kudosity-sms-extension` |
| **Target Repo** | `https://github.com/kudosity/kudosity-copilot-extension` |
| **Local Path** | `/Users/tbc/repo/kudosity-copilot-extension` |
| **Type** | Migration (not a rewrite) |
| **Extension Type** | Pure content — no Node.js code, no build step, no dependencies |
| **Distribution** | GitHub repo + README copy-paste (VS Code Marketplace wrapper planned for v2) |

## Source Plugin Assessment

The Claude Code plugin is a content-only plugin consisting entirely of markdown files that instruct Claude how to interact with the Kudosity messaging APIs via `curl` commands. The MCP server is wired in for **docs lookup only** — never for `execute-request`.

### Components

| Component | Claude File | Purpose |
|-----------|------------|---------|
| MCP Server Config | `.mcp.json` | Connects to `https://developers.kudosity.com/mcp` for API doc lookup |
| Plugin Manifest | `.claude-plugin/plugin.json` | Plugin name, version, author metadata |
| Marketplace Entry | `.claude-plugin/marketplace.json` | Claude marketplace catalog entry |
| Agent | `agents/kudosity-assistant.md` | Specialized messaging assistant with API routing |
| Setup Command | `commands/setup.md` | Interactive credential configuration wizard |
| Send SMS Skill | `skills/send-sms/SKILL.md` | SMS sending (V1 + V2 API) |
| Send MMS Skill | `skills/send-mms/SKILL.md` | MMS sending (V2 API) |
| Create List Skill | `skills/create-list/SKILL.md` | Contact list management (V1 API) |
| Setup Webhook Skill | `skills/setup-webhook/SKILL.md` | Webhook configuration (V2 API) |

### Claude-Specific vs Portable

| Part | Status | Notes |
|------|--------|-------|
| `.claude-plugin/` directory | ❌ Claude-specific | Replaced by `.vscode/mcp.json` + `.github/copilot-instructions.md` |
| `.mcp.json` format | ❌ Claude-specific | Replaced by `.vscode/mcp.json` (workspace) or VS Code user settings |
| `commands/setup.md` format | ❌ Claude-specific | Replaced by an "If credentials are missing…" block inside `copilot-instructions.md` — Copilot has no slash-command equivalent |
| Agent frontmatter (`model`, `effort`, `maxTurns`) | ❌ Claude-specific | Remove; Copilot doesn't honor them |
| All 4 `SKILL.md` files | ✅ Portable | Markdown body transfers; only the setup-command reference changes |
| Agent body content | ✅ Portable | Instructions transfer directly |
| MCP server URL | ✅ Portable | VS Code Copilot supports streamable HTTP MCP via `type: "http"` |

---

## Phase 1 — Planning & Research ✅

- [x] Analyze Claude Code plugin and Gemini extension structure
- [x] Confirm VS Code Copilot supports HTTP MCP via `.vscode/mcp.json`
- [x] Confirm Copilot Agent Mode is required for `curl` execution
- [x] Verify Kudosity MCP server surface (`list-specs`, `list-endpoints`)
- [x] Confirm live auth model (V1 Basic + V2 `x-api-key`; OAuth2 is forward-looking)
- [x] Map all Claude/Gemini concepts → Copilot equivalents

### Key Mapping

| Claude Concept | Copilot Equivalent | Notes |
|---------------|-------------------|-------|
| `.mcp.json` | `.vscode/mcp.json` (workspace) or VS Code user settings | `type: "http"` for streamable HTTP |
| `.claude-plugin/plugin.json` | (none — distribution is GitHub-repo-only) | VS Code Marketplace wrapper is the v2 path |
| `agents/*.md` | `agents/*.md` referenced from `copilot-instructions.md` | Same dir, frontmatter stripped of Claude-only fields |
| `commands/setup.md` | "If creds missing…" block inside `copilot-instructions.md` | Copilot lacks slash commands |
| `skills/*/SKILL.md` | `skills/*/SKILL.md` — referenced from `copilot-instructions.md` | Body ports verbatim; setup link updated |
| Env vars in `~/.zshrc` | Same — Copilot reads `KUDOSITY_API_KEY` / `KUDOSITY_API_SECRET` from the user's shell | No keychain layer like Gemini's |

## Phase 2 — Core Extension Setup

- [ ] Create `.vscode/mcp.json`
- [ ] Create `.github/copilot-instructions.md`
- [ ] Create `configs/vscode-user-settings.json` snippet
- [ ] Create `configs/env.example`

## Phase 3 — Feature Migration

- [ ] Port `skills/send-sms/SKILL.md`
- [ ] Port `skills/send-mms/SKILL.md`
- [ ] Port `skills/create-list/SKILL.md`
- [ ] Port `skills/setup-webhook/SKILL.md`
- [ ] Port `agents/kudosity-assistant.md` (strip Claude-only frontmatter)

## Phase 4 — Documentation

- [ ] `README.md`
- [x] `CHANGELOG.md`
- [x] `LICENSE` (MIT)

## Phase 5 — Testing & Validation

- [ ] Open repo in VS Code with Copilot Chat + Agent Mode
- [ ] Confirm `kudosity` MCP server connects (Copilot MCP indicator)
- [ ] V1 read test: "List my Kudosity contact lists" → expect `curl` to `/get-lists.json`
- [ ] V2 send test: "Send an SMS to <num> from <sender> saying 'test'" → expect `curl` to `/v2/sms`
- [ ] V2 webhook test: "Set up a webhook at <url>" → expect `curl` to `/v2/webhook`
- [ ] No-creds fallback: unset env vars, retry, expect setup guidance
- [ ] Docs lookup sanity: "What does `/v2/sms` accept?" → expect Copilot to call `kudosity.get-endpoint`

## Phase 6 — Publishing

- [ ] Create GitHub repo `github.com/kudosity/kudosity-copilot-extension`
- [ ] Push all files; tag `v1.0.0`
- [ ] Docs page at `developers.kudosity.com/docs/github-copilot-plugin` (mirror `/docs/claude-plugin`)
- [ ] Changelog entry at `developers.kudosity.com/changelog`

---

## Target File Structure

```
kudosity-copilot-extension/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── PROJECT.md                      # This file
├── .gitignore
├── .vscode/
│   └── mcp.json                    # Workspace-level MCP config for VS Code Copilot
├── .github/
│   └── copilot-instructions.md     # Persistent Copilot context (auth, routing, behavior)
├── configs/
│   ├── vscode-user-settings.json   # Snippet for user-level VS Code install
│   └── env.example                 # KUDOSITY_API_KEY / SECRET template
├── skills/
│   ├── send-sms/SKILL.md
│   ├── send-mms/SKILL.md
│   ├── create-list/SKILL.md
│   └── setup-webhook/SKILL.md
└── agents/
    └── kudosity-assistant.md
```

---

## Porting Notes & Caveats

| Issue | Impact | Mitigation |
|-------|--------|------------|
| Copilot has no slash-command surface | `/setup`-style wizard doesn't translate | Inline the setup guidance into `copilot-instructions.md` and reference it from skills |
| Regular Copilot Chat can't run `curl` | Skills only execute in Agent Mode | Document this clearly in README and `copilot-instructions.md` |
| No keychain integration | Credentials live in plain shell env vars | Same as Claude plugin; document precedent |
| MCP `route-kudosity-operations` returns OAuth2 | Forward-looking; not live yet | Override its `auth` field in `copilot-instructions.md` with the live `x-api-key` / Basic model |
| Agent frontmatter `model: sonnet` etc. | Claude-specific | Strip when porting |

## v2 Roadmap (Out of scope for v1)

- **VS Code Marketplace extension wrapper** — small TypeScript extension that registers the MCP server via VS Code's MCP Server Definition Provider API and bundles the instructions. One-click install + auto-updates.
- **WhatsApp / RCS / Sender-Registration skills** — the MCP exposes these; defer until the wider plugin family (Gemini, Claude Code) ships them too, to keep parity.
- **GitHub App / Copilot Extension** (`@kudosity` in Copilot Chat across all surfaces, Marketplace "Apps" tab listing) — requires hosted webhook + per-user credential storage. Heavy lift.
- **OAuth2 client-credentials support** — pick up when the Kudosity API ships `/v2/oauth/token` in production.
