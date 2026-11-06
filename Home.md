# EGC - Extended Global Context

EGC gives every AI agent the same brain: persistent memory that remembers, understands, protects, filters, and coordinates across every session and every tool.

**Version:** 1.1.23 | **License:** Apache 2.0 | **Node.js:** >= 20

---

## What EGC does

One install. Every tool. Persistent memory.

After `npm install -g @egchq/egc && egc install`, two local MCP servers run in the background and the memory protocol is injected into the global instruction files for every AI coding tool you have installed. The AI calls `get_state({})` at the start of each session and `update_state({...})` at the end. State lives at `~/.egc/state/`, encrypted on your machine.

Around the two servers, the package also ships the Token Crusher (compresses noisy shell output before it reaches the model), the EGC Scrubber (strips AI provenance marks from content you own as it is written), and a real-time session mesh so parallel sessions announce presence, claim paths, and hand work to each other.

EGC also ships a prompt library: 61 agents, 232 skills, 77 commands, and 109 rules, written from real engineering sessions. It is optional: a bare `egc install` asks whether to add it (default no), and `egc install --prompt-library` adds it without the question.

---

## Quick start

```bash
npm install -g @egchq/egc
egc install
cd your-project
egc init
```

`egc install` prepares the runtime for every detected tool; `egc init`, run once per project, bootstraps the memory protocol, registers the MCP servers, and verifies the setup. Without a global install:

```bash
npx @egchq/egc install
```

Full guide: [Installation](https://github.com/Fmarzochi/EGC/blob/main/docs/installation.md)

---

## MCP servers at a glance

**egc-memory** - persistent project memory, lessons, team sync, and the session bus (24 tools)
- `get_state({})` reads context at session start
- `update_state({...})` saves decisions at session end
- `team_init`, `team_sync` and `team_status` keep that state in step across your own machines through a private git remote: see [Team Brain](Team-Brain)

**egc-guardian** - validation and routing layer (6 tools)
- blocks shell injection, destructive commands, and writes to credential paths
- routes every prompt against the component catalog

See [MCP Servers](MCP-Servers) for the full tool list.

---

## Supported tools

29 tools: Claude Code, Antigravity, Cursor, Codex CLI, OpenCode, CodeBuddy, Devin Desktop, Amp, VS Code Copilot, Zed, Kiro, Trae, JetBrains Junie, Goose, OpenHands, Aider, Cline, Warp, Qwen Code, Kimi Code CLI, Crush, Auggie (Augment Code), Mistral Vibe, Grok Build, Kilo Code CLI, MiMo Code, Pi, Droid (Factory), and Letta Code. See [Supported Tools](Supported-Tools) for the full tier breakdown.

---

Developed by Felipe Marzochi. [Repository](https://github.com/Fmarzochi/EGC) - [Report a vulnerability](https://github.com/Fmarzochi/EGC/security)
