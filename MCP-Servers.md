# MCP Servers

EGC ships two Model Context Protocol servers, both local stdio processes with no network exposure: `egc-memory` (persistent project memory) and `egc-guardian` (command and write validation, catalog routing). Together they expose 28 tools, listed below with the exact input schemas from the source (`mcp/servers/egc-memory/src/index.ts` and `mcp/servers/egc-guardian/src/index.ts`).

Both are registered automatically by `egc install` in every supported tool's MCP config. You do not invoke them by hand: the AI calls them as part of the memory and safety protocol EGC injects into each tool's instruction file.

---

## egc-memory

Storage engine: SQLite with WAL mode, write-lock arbitration via a message queue. State files live at `~/.egc/state/<project-slug>/<branch>.md`, encrypted at rest with AES-256-GCM.

| Tool | Required args | What it does |
|---|---|---|
| `get_project_state` | none | Returns server health metadata (storage engine, write arbitration mode). Use to verify the server is running before calling `get_state` or `update_state`. |
| `get_state` | `project_path` (optional, defaults to cwd) | Returns the current project memory: decisions, preferences, things to avoid, next steps. Scoped to the current git branch, falling back to the default branch then the legacy flat state file. Call at the start of every session. |
| `update_state` | `project_path` (recommended to pass explicitly) | Updates project memory with `context`, `decisions`, `avoid`, `preferences`, `next`. Merges with existing state, does not erase it. Accepts `force: true` to recover from a state file that fails to decrypt: the corrupted file is renamed to a `.corrupted-backup-<timestamp>` sibling rather than deleted, and the call proceeds as a fresh write. |
| `store_decision` | `context`, `decision` | Persists a single decision to the SQLite store. Queryable via `query_history` and surfaced in `get_state`. |
| `query_history` | none (optional `limit`, `offset`) | Paginated list of past decisions, newest metadata included. |
| `search_history` | `query` (optional `limit`, `min_score`) | Keyword search over decision history with BM25 relevance ranking (SQLite FTS5). Returns a normalized score in [0, 1]. |
| `working_memory_set` | `key`, `value` (optional `ttl_seconds`, default 86400) | Stores a transient key-value entry scoped to the project. Overwrites silently. Not for data that must survive a session restart. |
| `working_memory_get` | `key` | Retrieves a transient entry. Returns null if missing or expired, does not throw. |
| `working_memory_list` | none | Lists all live transient entries for the project, expired ones excluded. |
| `lesson_save` | `content`, `context` | Persists a new lesson with an initial confidence score (default 0.7). Does not deduplicate; call `lesson_recall` first. |
| `lesson_recall` | `query` | Searches active lessons by keyword. Only lessons at or above `min_confidence` (default 0.2) are returned; results ranked by confidence descending. |
| `lesson_reinforce` | `id` | Increases a lesson's confidence by 0.15 (capped at 1.0) and unarchives it if it had decayed below threshold. |
| `detect_patterns` | none (optional `window_days`, `min_occurrences`) | Analyzes captured hook events for recurring shell commands or error signatures using frequency analysis; suggests automation. |
| `compress_observations` | none (optional `project_path`, `since`, `limit`) | Compresses raw hook observations into typed summaries (`tool_failure`, `tool_success`, `file_edit`, `generic`) to reduce token cost. Marks observations compressed rather than deleting them. |
| `team_init` | `remote` | Initializes a git-backed sync backend for sharing memory across teammates. Currently `git` is the only supported backend. |
| `team_sync` | none | Pulls remote lessons and pushes local ones, using last-write-wins timestamp comparison. |
| `team_status` | none | Reports last sync time, uncommitted changes, conflict count, and configured remote. |
| `session_announce` | `role` or `territory` (optional) | Registers this session on the local session bus (presence + territory claim); doubles as a heartbeat. Sessions silent for 10 minutes are swept. |
| `session_peers` | none | Lists live sessions on the bus with their roles and territories, so parallel tabs can split work instead of colliding. |
| `claim_path` | `path` | Takes a fail-fast cooperative lock on a file or directory before editing shared state. A refused claim means another live session holds it. |
| `release_path` | `path` | Releases a cooperative path lock held by this session. |
| `session_send` | `payload` (optional `to_session`, `kind`) | Publishes an event on the session bus, directed to one live session or broadcast to all. Payloads are size-capped and treated as untrusted data by receivers. |
| `session_events` | none (optional `peek`) | Reads this session's pending bus events exactly once per process (cursor-based); `peek` inspects without consuming. |

---

## egc-guardian

Runs automatically on every tool call, before it executes.

| Tool | Required args | What it does |
|---|---|---|
| `validate_command` | `command` | Validates shell command execution safety before it runs. |
| `validate_write` | `filepath` | Validates that a file write path is safe (not a credential file or protected path). |
| `reduce_context` | `filepaths` (optional `mode`: `FAST_RESPONSE` or `DEEP_COGNITION`) | Loads files and mutates payloads to save token budget (Adaptive Context Routing). |
| `orchestrate_task` | `prompt` (optional `filepaths`) | Routes a prompt against the EGC catalog of skills, agents, and rules. Uses semantic LLM routing when a provider API key is available (`ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, or `OPENROUTER_API_KEY`), falls back to local keyword scoring otherwise. Also returns context-reduction metrics for any file payloads. |
| `auto_learn` | `project_path` (optional `target_file`, `limit`) | Mines recent tool failures from session history and writes actionable recommendations to every AI tool config file found in the project (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md`, Cursor, Copilot, Windsurf, and others). Safe to call at any time; skips gracefully if no failures are found. |

---

## Registration

`egc install` registers both servers into the MCP config of every detected tool, using each tool's native mechanism (`.mcp.json`, `~/.continue/mcpServers/`, Zed's `context_servers` key in `settings.json`, and so on). Run `egc doctor` to confirm both servers are built, registered, and reachable.

Build output for both servers goes to `dist/` inside `mcp/servers/egc-guardian/` and `mcp/servers/egc-memory/` respectively, compiled from TypeScript via `tsc`.
