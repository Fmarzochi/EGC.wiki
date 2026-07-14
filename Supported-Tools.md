# Supported Tools

EGC supports 14 AI coding tools ("harnesses") through 3 integration mechanisms, documented in `docs/spec/integration-tiers.md` in the repository. This page mirrors that source.

## Tiers

| Tier | Name | What ships | Install pipeline |
|---|---|---|---|
| 1 | Full unified | Skills, agents, rules, hooks, MCP, install manifest | `scripts/install-apply.js` via the shared install-target registry |
| 2 | Custom-script | Tool-specific assets via a dedicated installer | `.{tool}/install.sh` called from `install.sh` |
| 3 | Protocol-only | MCP server registration plus memory protocol injection | `scripts/bootstrap-cognitive.js` plus `install.sh` MCP registration |

## The 14 harnesses

| # | Tool | Tier | Target id | Install path |
|---|---|---|---|---|
| 1 | Claude Code | 1 | `claude` | `~/.claude/skills/<name>/SKILL.md`; MCP and cognitive bootstrap via `~/.claude/CLAUDE.md` |
| 2 | Antigravity (AGY) | 1 | `antigravity` | `.agents/` (project-scoped, per repo); no home-level target |
| 3 | Gemini CLI | 1 | `gemini` | `~/.gemini/`; cognitive bootstrap into `GEMINI.md` |
| 4 | Cursor | 1 | `cursor` | `~/.cursor/`; rules injected into global cursor rules |
| 5 | Codex CLI | 1 | `codex` | `~/.agents/skills/<name>/SKILL.md`; `persistent_instructions` appended |
| 6 | OpenCode | 1 | `opencode` | `~/.config/opencode/skills/<name>/SKILL.md`; native plugin events for hooks |
| 7 | CodeBuddy | 1 | `codebuddy` | `.codebuddy/skills/<name>/SKILL.md`; context injection |
| 8 | Windsurf | 1 | `windsurf` | `~/.codeium/windsurf/skills/<name>/SKILL.md` |
| 9 | Amp | 1 | `amp` | `~/.amp/skills/<name>/SKILL.md` |
| 10 | VS Code Copilot | 1 | `copilot` | `~/.github/skills/<name>/SKILL.md` |
| 11 | Zed | 1 | `zed` | `~/.config/zed/skills/<name>/`; MCP via `context_servers` in `settings.json`; bootstrap into `~/.config/zed/AGENTS.md` |
| 12 | Continue.dev | 1 | `continue` | `~/.continue/skills/<name>/SKILL.md`; MCP via YAML block files in `~/.continue/mcpServers/`; rules discovered natively at `.continue/rules/` |
| 13 | Kiro | 2 | (none, Tier 2) | `~/.kiro/` via `.kiro/install.sh`; session hooks to `~/.kiro/hooks/` |
| 14 | Trae | 2 | (none, Tier 2) | `~/.trae/` (or `~/.trae-cn/` with `TRAE_ENV=cn`) via `.trae/install.sh`; memory protocol to `~/.trae/MEMORY.md` |

Continue.dev was the most recently added harness, landing as the 14th.

## What "supported" guarantees

For all 14 harnesses:

- The install path is documented
- MCP server registration, where the tool supports MCP
- Memory protocol injection (the `get_state` / `update_state` instructions reach the AI)
- An uninstall path exists

For Tier 1 and Tier 2 only: skills, agents, and rules ship to the tool's filesystem and the tool can invoke EGC-defined workflows directly.

For Tier 1 only: a single pipeline produces all targets, conformance tests validate install output, and provenance metadata is recorded for every materialized file.

## Why three tiers

Tier 2 exists because Kiro and Trae landed in EGC before the unified pipeline was stable; their installers do similar work to the Tier 1 pipeline but with a different asset shape. Tier 3 is the entry point for any MCP-capable tool with no filesystem skill discovery. Claude Code, Windsurf, Amp, and VS Code Copilot were promoted from Tier 3 to Tier 1 once they gained a skill-discovery filesystem path.

See [[Installation]] for per-target install commands and [[Configuration]] for how `--target` and `--profile` combine.
