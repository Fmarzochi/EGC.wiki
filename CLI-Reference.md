# CLI Reference

The `egc` CLI is a thin dispatcher (`scripts/egc.js`) that spawns a dedicated script per subcommand. This page lists every subcommand as defined in the source, with the description string from the CLI's own help text.

```
egc <command> [args...]
egc [install args...]
```

Without a recognized command, arguments are routed to `install` (so `egc typescript` behaves like `egc install typescript`).

## Commands

| Command | What it does |
|---|---|
| `init` | First-run bootstrap: cognitive protocol plus MCP registration plus doctor |
| `install` | Install EGC content into a supported target |
| `plan` (alias: `install-plan`) | Inspect selective-install manifests and resolved plans |
| `catalog` | Discover install profiles and component IDs |
| `consult` | Recommend EGC components and profiles from a natural language query |
| `consolidate` | Compact oversized project state files into layered summaries |
| `list-installed` | Inspect install-state files for the current context |
| `doctor` | Diagnose missing or drifted EGC-managed files |
| `repair` | Restore drifted or missing EGC-managed files |
| `auto-update` | Pull latest EGC changes and reinstall the current managed targets |
| `status` | Query the EGC SQLite state store status summary |
| `overview` | Aggregated read-only view of every per-project memory state |
| `verify` | Run the project verification command and record a receipt for the commit gate |
| `sessions` | List or inspect EGC sessions from the SQLite state store |
| `replay` | List or replay recorded sessions with timeline scrubbing |
| `prompt` (shorthand: `-p`) | Execute an LLM prompt via the Gemini backend (EGC Bridge) |
| `session-inspect` | Emit canonical EGC session snapshots from dmux or Gemini history targets |
| `loop-status` | Inspect Gemini transcripts for stale loop wakeups and pending tool results |
| `uninstall` | Remove EGC-managed files recorded in install-state |
| `watch` | Watch tool config files and sync state changes bidirectionally |
| `telemetry` | Manage anonymous usage telemetry: `status`, `on`, `off` |
| `dashboard` | Start the EGC Dashboard on `localhost:7890`. Use `stop` or `status` as sub-args |
| `team` | Team memory sync: `init`, `sync`, or `status`. Share state across teammates |
| `budget` | Budget guardian: set, check status, or reset token/cost limits per session |
| `plugin` | Plugin registry: install, list, remove, update EGC plugins from npm or a local path |

`egc-install` is the legacy install entrypoint, retained for existing flows and equivalent to `egc install`.

## Global flags

```
egc --help / -h          Show help
egc --version / -v       Print the installed EGC version
egc help <command>       Show help for a specific subcommand
```

## Examples (from the CLI's own help text)

```bash
egc typescript
egc install --profile developer --target egc
egc plan --profile core --target cursor
egc catalog profiles
egc catalog components --family language
egc catalog show framework:nextjs
egc consult "security reviews"
egc consolidate --dry-run
egc list-installed --json
egc doctor --target cursor
egc repair --dry-run
egc auto-update --dry-run
egc status --json
egc overview
egc overview --json
egc verify
egc verify -- npm run test:unit
egc sessions
egc sessions session-active --json
egc session-inspect egc:latest
egc loop-status --json
egc uninstall --target antigravity --dry-run
egc watch
egc watch --project /path/to/project --quiet
egc telemetry status
egc telemetry off
```

## Install profiles

`egc install --profile <name>` accepts one of the profiles defined in `manifests/install-profiles.json`:

| Profile | Description |
|---|---|
| `minimal` | Low-context setup: rules, agents, commands, platform configs, and quality workflow support, no hook runtime |
| `core` | Minimal baseline plus commands, hooks, platform configs, and quality workflow support |
| `developer` | Default engineering profile for most EGC users working across app codebases |
| `security` | Security-heavy setup with baseline runtime support and security-specific guidance |
| `research` | Research and content-oriented setup for investigation, synthesis, and publishing workflows |
| `full` | Complete install with all currently classified modules |

See [[Configuration]] for how profiles map to install modules, and [[Supported-Tools]] for valid `--target` values.
