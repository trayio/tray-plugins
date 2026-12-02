# Changelog

All notable changes to the tray-workflows plugin are documented here.
This project follows Semantic Versioning.

## [2.1.1] — 2026-12-01

### Changed

- **The plugin's display name is now "Tray iPaaS".** This is the label shown in plugin lists and in the Anthropic plugin directory (regional plugins show, for example, "Tray iPaaS (EU)"). The install name stays `tray-workflows`, so install commands, skill commands, tool names, and permission rules are unchanged, and there is nothing to do when you update.

## [2.1.0] — 2026-12-01

Regional plugins, plus manifest metadata for the Anthropic plugin directory.

### Added

- **One plugin per region.** Tray's regions are separate, each with its own endpoint and sign-in, so the region is chosen by which plugin you install: `tray-workflows` (US, `https://api.tray.io/mcp`), `tray-workflows-eu` (`https://api.eu1.tray.io/mcp`), `tray-workflows-ap1` (`https://api.ap1.tray.io/mcp`), or `tray-workflows-ap2` (`https://api.ap2.tray.io/mcp`). This applies to both Claude Code and Codex. Previously the plugin reached other regions only through an environment variable.
- Directory listing metadata in the plugin manifest (display name, icon, privacy policy, terms of service, documentation, and support links) and a README inside the plugin folder.
- **Codex: regional plugins can be installed side by side.** Each regional Codex plugin now names its MCP server after its region (`tray-eu`, `tray-ap1`, `tray-ap2`; the US plugin keeps `tray`), so installing more than one no longer leaves you with a single server. Sign in to a regional server with, for example, `codex mcp login tray-eu`.
- Codex plugin manifests gain a logo, composer icon and support link, and shorter listing names.

### Changed

- **`TRAY_MCP_URL` environment override removed; each plugin's server URL is now fixed.** Anthropic's plugin directory refuses a server URL that is read from the environment or from a plugin option.
- **If your workspace is not in the US, switch plugins when you update.** `tray-workflows` now always connects to the US region. Install the plugin for your region (for example `/plugin install tray-workflows-eu@tray-plugins`), remove `tray-workflows`, and sign in again when prompted. Skill commands and tool names take the new plugin name (`/tray-workflows-eu:build-workflow`, `mcp__plugin_tray-workflows-eu_tray__*`), so update any permission rules that name them. Your workflows and workspace are not affected.
- The Codex README no longer says the plugin registers the `tray-researcher` subagent. Codex does not load subagents from a plugin; the README explains how to install it by hand.

## [2.0.1] — 2026-08-19

### Fixed

- **Callable-workflow test-fires now use the real runtime envelope.** `trigger_workflow` on a callable workflow takes its input fields flat — `data: {<your fields>}`, surfacing at `$.steps.trigger.<field>` — exactly the shape a real `call-workflow` step produces. Previously, jsonpaths that passed a test-fire could return `undefined` when the workflow was invoked for real. Legacy wrapped payloads are still accepted, and the `tray-gotchas` skill reflects the corrected shape.
- **Unknown operations are rejected at write time.** `add_workflow_steps` / `update_workflow_steps` fail immediately when a step names an operation the connector doesn't have, instead of saving a step that only fails at runtime.
- **`$.auth.` jsonpaths validate cleanly.** The workflow validator accepts `$.auth.*` references for injecting authentication values into connector fields, instead of flagging them as unknown roots.
- Removed a misleading step count and dead cursor fields from `get_workflow_execution` / `get_workflow_step_detail`.

### Added

- **Step-level pagination for large executions.** `get_workflow_execution` and `get_workflow_step_detail` can now page through executions with many steps (`step_before_id` / `step_after_id` inputs, `next_step_cursor` output) and report how many steps were truncated, instead of silently cutting off.

## [2.0.0] — 2026-07-08

**Breaking change:** your Tray workspace is no longer set in plugin config — it's chosen at sign-in.

### Changed

- **No more workspace config.** The `workspaceId` option is removed; you select your workspace during OAuth sign-in (it comes from the grant), not from config. Existing `workspaceId` values are ignored — remove them. If you previously pinned a workspace, re-authenticate and pick it at the consent screen.
- **`TRAY_MCP_URL` override** — point the plugin at a different MCP server URL via an environment variable.

### Removed

- The `set-workspace` skill and the workspace-config setup step.

## [1.0.3] — 2026-06-22

### Added

- **Codex packaging** for `tray-workflows` — the plugin is now installable in the [OpenAI Codex CLI](https://developers.openai.com/codex) (`codex plugin marketplace add trayio/tray-plugins`) alongside Claude Code. Same workflow tooling and skills, repackaged for Codex conventions (`AGENTS.md`, `.codex-plugin` manifest, TOML subagent). No change to the plugin's behaviour in Claude Code.

## [1.0.2] — 2026-06-03

Initial public release of **tray-workflows**, the Tray plugin for Claude Code — part of Tray Headless.

### Added

- Build, run, and validate Tray workflows from natural language, inside Claude Code.
- Connector research — discover any connector's operations, authentication, and required fields on demand.
- Built-in validation — every change is checked against Tray's structural rules before it runs.
- In-session run and debug — trigger a workflow, inspect executions, and drill into per-step input and output.
- OAuth2 authentication (PKCE) — sign in once in the browser; no API token to manage.
