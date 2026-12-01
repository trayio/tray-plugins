# Tray.ai for Codex

Build, modify, and manage [Tray.ai](https://tray.ai) workflows using natural language, right inside the [OpenAI Codex CLI](https://developers.openai.com/codex).

This is the Codex packaging of Tray.ai's **[`tray-workflows`](https://github.com/trayio/tray-plugins)** workflow tooling (also available as a [Claude Code plugin](https://github.com/trayio/tray-plugins)). It connects Codex to your Tray workspace via the hosted **`tray` MCP server**, so you can describe an integration in plain English — *"sync new Salesforce leads to Slack"* — and have it planned, built, validated, and test-fired without leaving your terminal.

> **⚠️ The tooling acts as you, in the Tray workspace you sign in to.** It operates with **your Tray identity and permissions**. It can create, modify, and **delete** projects, workflows, and authentications, and — with your explicit go-ahead — run workflows that have real side effects. Every action is taken as you, in that workspace.

## What you get

- **Workflow builder** — plan, build, and validate complete Tray workflows from a natural-language description (the `build-workflow` skill)
- **Connector research** — discover any connector's operations, authentication, and required fields on demand (the `tray-researcher` subagent + `research-connector` skill)
- **Built-in validation** — every change is checked against Tray's structural rules so workflows are correct before you run them
- **Run & debug in-session** — trigger workflows, inspect executions, and drill into per-step input/output

It's the same Tray domain knowledge as the Claude Code plugin, repackaged for Codex's conventions (`config.toml` MCP servers, `AGENTS.md`, skills, and subagents).

## Requirements

- [Codex CLI](https://developers.openai.com/codex) installed and on your `PATH`
- A [Tray.ai](https://tray.ai) account

## Installation

> **Requires** a Codex build with the plugin marketplace (`codex plugin --help` lists `marketplace`). On older builds, use the manual option below.

### Option A — Codex plugin marketplace (recommended)

```bash
codex plugin marketplace add trayio/tray-plugins
codex            # then run /plugins and install the Tray workflows plugin for your region
```

Tray runs in four regions, each with its own sign-in, and Codex plugins can't take per-user settings — so the region is chosen by **which plugin you install**:

| Your workspace's region | Plugin | MCP server name | Endpoint |
|---|---|---|---|
| US | `tray-workflows` | `tray` | `https://api.tray.io/mcp` |
| EU | `tray-workflows-eu` | `tray-eu` | `https://api.eu1.tray.io/mcp` |
| APAC (ap1) | `tray-workflows-ap1` | `tray-ap1` | `https://api.ap1.tray.io/mcp` |
| APAC (ap2) | `tray-workflows-ap2` | `tray-ap2` | `https://api.ap2.tray.io/mcp` |

Not sure which? The hostname you use to open Tray in the browser contains `eu1`, `ap1`, or `ap2` for those regions; otherwise you're in the US.

Each plugin bundles the same skills and the remote MCP server for its region — no scripts, no files copied into your home directory by us. Because the server is **remote (HTTP) and OAuth-based**, Codex opens the sign-in for your region as soon as the plugin is installed (see [Authorize](#authorize)). Most people need one plugin. If you work in more than one region you can install more than one: each has its own server name and its own sign-in, so say which region you mean when you ask for a change.

Codex does not load subagents from a plugin. To use the optional `tray-researcher` subagent, copy `plugins/codex/tray-workflows/agents/tray-researcher.toml` into `~/.codex/agents/` (for a regional plugin, copy the file from that plugin's folder). Without it, the `research-connector` skill does the same job inline.

### Option B — Manual (older Codex builds)

1. **Add the MCP server.** Merge the block from [`examples/config.toml`](./examples/config.toml) into `~/.codex/config.toml`:

   ```toml
   [mcp_servers.tray]
   url = "https://api.tray.io/mcp"
   ```

   Use your region's endpoint if your workspace is outside the US (EU `https://api.eu1.tray.io/mcp`, APAC `https://api.ap1.tray.io/mcp` or `https://api.ap2.tray.io/mcp`).

   If `codex mcp list` doesn't show `tray`, your Codex build may gate HTTP MCP behind a flag — add `[features]\nexperimental_use_rmcp_client = true` and restart. (Try without it first.)

2. **Install the skills** — copy `plugins/codex/tray-workflows/skills/*` into `~/.agents/skills/` (global) or `.agents/skills/` in your project.

3. **Install the subagent** — copy `plugins/codex/tray-workflows/agents/tray-researcher.toml` into `~/.codex/agents/`.

4. **Add the instructions** — copy the `tray-workflows` block from [`AGENTS.md`](./AGENTS.md) into your project `AGENTS.md` (or `~/.codex/AGENTS.md`).

## Authorize

The Tray MCP server uses OAuth2 (PKCE). Installing the plugin opens the sign-in for its region automatically. To sign in again later:

```bash
codex mcp login tray
```

For a regional plugin, use its server name: `tray-eu`, `tray-ap1` or `tray-ap2`.

Your browser opens to authorize. After that, Codex manages tokens automatically. There are no API tokens to create or manage manually.

## Getting started

Start a new Codex session in a project that has the Tray instructions, then describe what you want:

```
Build a workflow that syncs new Salesforce leads to Slack
```

Codex will load the `build-workflow` skill, plan the workflow, research the connectors it needs (with the `research-connector` skill, or the `tray-researcher` subagent if you installed it), build the steps, and validate the result before anything runs.

## What's in the Codex bundle

This repo serves both the Claude Code plugin (`.claude-plugin/`, `plugins/tray-workflows/`)
and the Codex bundle below. Each tool reads only its own files.

```
tray-plugins/
├── AGENTS.md                         # Tray instructions block (copy into ~/.codex/AGENTS.md)
├── examples/config.toml              # manual MCP server snippet (Option B)
├── .agents/plugins/marketplace.json  # Codex marketplace catalog (Option A)
└── plugins/codex/tray-workflows/     # US bundle (canonical); -eu, -ap1, -ap2 are generated copies
    ├── .codex-plugin/plugin.json     # Codex plugin manifest
    ├── .mcp.json                     # plugin MCP server definition
    ├── agents/tray-researcher.toml   # connector-research subagent
    └── skills/
        ├── build-workflow/           # entry point for all workflow builds
        ├── research-connector/       # connector discovery via DDL
        ├── tray-connectors/          # core connector names/versions + type-wrapping
        ├── tray-patterns/            # structure: branches, loops, callables, scheduling
        └── tray-gotchas/             # error debugging + edge cases
```

## Notes & caveats

- **Same Tray knowledge, Codex packaging.** The Tray workflow logic mirrors the Claude Code plugin; the Codex packaging (config, skills format, subagent) is adapted to Codex conventions and verified by structure, not against every Codex release.
- **Codex versions vary.** Remote/HTTP MCP support, skills, subagents, and the plugin marketplace have all landed at different points in Codex's history. Option A targets builds with the plugin marketplace; Option B (manual) adapts to older builds. See the inline comments in `examples/config.toml`.
- **No code runs locally.** This bundle ships no executable code — only declarative config, skills, and an MCP server URL. The `tray` MCP server is hosted by Tray; there's nothing to build or run.

## Credits & license

Tray workflow knowledge and skills are shared with the **[trayio/tray-plugins](https://github.com/trayio/tray-plugins)** Claude Code plugin by Tray.ai.

[Apache-2.0](./LICENSE)
