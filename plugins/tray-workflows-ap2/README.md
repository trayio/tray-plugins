# Tray workflows for Claude Code (APAC ap2)

Build, modify, and manage [Tray.ai](https://tray.ai) workflows in natural language, right inside Claude Code.

The `tray-workflows-ap2` plugin connects Claude Code to your Tray workspace so you can describe an integration in plain English — *"sync new Salesforce leads to Slack"* — and have it planned, built, validated, and test-fired without leaving your terminal.

> **⚠️ The plugin acts as you, in the Tray workspace you sign in to.** It operates with **your Tray identity and permissions**. It can create, modify, and **delete** projects, workflows, and authentications, and — with your explicit go-ahead — run workflows that have real side effects. Every action is taken as you, in that workspace.

## What you get

- **Workflow builder** — plan, build, and validate complete Tray workflows from a natural-language description
- **Connector research** — discover any connector's operations, authentication, and required fields on demand
- **Built-in validation** — every change is checked against Tray's structural rules so workflows are correct before you run them
- **Run and debug in-session** — trigger workflows, inspect executions, and drill into per-step input and output without switching tools

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A [Tray.ai](https://tray.ai) account in the region this plugin serves (see below)

## Region

This plugin connects to Tray's **APAC (ap2)** region (`https://api.ap2.tray.io/mcp`). Tray's regions are separate, each with its own sign-in, so install the plugin that matches your workspace:

| Your workspace's region | Plugin |
|---|---|
| US | `tray-workflows` |
| EU | `tray-workflows-eu` |
| APAC (ap1) | `tray-workflows-ap1` |
| APAC (ap2) | `tray-workflows-ap2` |

Not sure which? The hostname you use to open Tray in the browser contains `eu1`, `ap1`, or `ap2` for those regions; otherwise you're in the US. The regional plugins are in the Tray plugin marketplace, added in step 1 below.

## Installation

**1. Add the Tray plugin marketplace**

```
/plugin marketplace add trayio/tray-plugins
```

**2. Install the plugin**

```
/plugin install tray-workflows-ap2@tray-plugins
```

**3. Reload plugins**

```
/reload-plugins
```

**4. Authorize on first use**

The first time you use a Tray command, your browser opens to complete OAuth2 authorization. After authorizing, return to Claude Code — you're ready to build.

Authentication uses OAuth2 with PKCE for secure, automatic token management. There are no API tokens to create or manage by hand, and nothing to build or run locally: the plugin connects to Tray's hosted MCP server for its region.

## Getting started

Once installed, just describe what you want to build:

```
Build a workflow that syncs new Salesforce leads to Slack
```

Claude Code plans the workflow, researches the connectors it needs, builds the steps, and validates the result.

## Documentation and support

- [Tray Headless for Claude Code documentation](https://tray.ai/documentation/platform/tray-headless/headless-for-claude-code)
- [Tray support](https://support.tray.ai/hc/en-us)

## License

[Apache-2.0](https://github.com/trayio/tray-plugins/blob/main/LICENSE)
