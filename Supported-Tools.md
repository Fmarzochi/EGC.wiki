# Supported Tools

EGC supports 23 AI coding tools ("harnesses") through 3 integration mechanisms, documented in `docs/spec/integration-tiers.md` in the repository. This page mirrors that source.

## Tiers

| Tier | Name | What ships | Install pipeline |
|---|---|---|---|
| 1 | Full unified | Skills, agents, rules, hooks, MCP, install manifest | `scripts/install-apply.js` via the shared install-target registry |
| 2 | Custom-script | Tool-specific assets via a dedicated installer | `.{tool}/install.sh` called from `install.sh` |
| 3 | Protocol-only | MCP server registration plus memory protocol injection | `scripts/bootstrap-cognitive.js` plus `install.sh` MCP registration |

## The 23 harnesses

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
| 13 | Kiro | 1 | `kiro` | `~/.kiro/skills/<name>/` (home) and `.kiro/skills/<name>/` (project); legacy `.kiro/install.sh` still handles project-local agents, steering docs, hooks, and settings |
| 14 | Trae | 1 | `trae` | `.trae/skills/<name>/` (project only); legacy `.trae/install.sh` still handles commands, agents, rules, and the `~/.trae/MEMORY.md` memory protocol (`TRAE_ENV=cn` for `~/.trae-cn/`) |
| 15 | JetBrains Junie | 1 | `junie` | `.junie/guidelines.md` (project only) |
| 16 | Goose | 1 | `goose` | `~/.agents/skills/<name>/SKILL.md` (shared with Codex); discoverability-only, no hook wiring |
| 17 | Amazon Q Developer CLI | 1 | `amazonq` | `.amazonq/rules/` (project only); no hook wiring |
| 18 | OpenHands | 1 | `openhands` | `~/.agents/skills/<name>/SKILL.md` (shared with Codex/Goose); discoverability-only |
| 19 | Aider | 1 | `aider` | `.aider/skills/<name>.md` (project only); paths merged into `.aider.conf.yml`'s `read:` list |
| 20 | Roo Code | 1 | `roocode` | `.roo/rules/` (project only); no hook wiring |
| 21 | Cline | 1 | `cline` | `.clinerules/` (project only) |
| 22 | Warp | 1 | `warp` | `.warp/skills/<name>.md` + index merged into project root `AGENTS.md` (project only) |
| 23 | Qwen Code | 1 | `qwen` | `.qwen/skills/<name>/SKILL.md` (project only); no hook wiring |

Kiro and Trae's skill distribution has since migrated to Tier 1; their non-skill assets (Kiro: agents/steering/hooks/settings, Trae: commands/agents/rules/memory protocol) still ship through their original `.{tool}/install.sh` scripts, so both remain first-class but technically hybrid.

## What "supported" guarantees

For all 23 harnesses:

- The install path is documented
- MCP server registration, where the tool supports MCP
- Memory protocol injection (the `get_state` / `update_state` instructions reach the AI)
- An uninstall path exists

For Tier 1 and Tier 2 only: skills, agents, and rules ship to the tool's filesystem and the tool can invoke EGC-defined workflows directly.

For Tier 1 only: a single pipeline produces all targets, conformance tests validate install output, and provenance metadata is recorded for every materialized file.

## Why three tiers

Tier 2 is now reserved for the non-skill assets of Kiro and Trae, which landed in EGC before the unified pipeline was stable; those installers do similar work to the Tier 1 pipeline but with a different asset shape. Tier 3 is the entry point for any MCP-capable tool with no filesystem skill discovery. Claude Code, Windsurf, Amp, and VS Code Copilot were promoted from Tier 3 to Tier 1 once they gained a skill-discovery filesystem path.

See [[Installation]] for per-target install commands and [[Configuration]] for how `--target` and `--profile` combine.
