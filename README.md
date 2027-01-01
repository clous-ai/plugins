# Clous Plugins

This repository publishes the Clous plugin marketplace for AI coding agents, assistant hosts, and agent-company deployments.

**Agents for people teams.** Try a 30/60/90-day onboarding plan, inspect how each role changes the goals and export a draft for manager review.

[Offline planner](docs/launch/index.html) · [Watch the 30-second walkthrough](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Contributing](CONTRIBUTING.md) · [MIT](LICENSE)

[![Clous onboarding example with role selection, a 30-day checkpoint and editable plan options](docs/launch/preview.png)](docs/launch/demo.mp4)

### Try it without credentials

Download [index.html](docs/launch/index.html) via **Download raw file** and open it in your browser. The planner uses fictional inputs and the [onboarding template](clous-hr/skills/onboarding/templates/30-60-90-template.json). It runs locally without a login or API key. Live workspace operations require an approved connection and appropriate permissions.

### Get the marketplace

[Download the repository ZIP](https://github.com/clous-ai/plugins/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/clous-ai/plugins.git clous-plugins`. Follow [Quick start](QUICK_START.md) for your host and select one plugin below. Host setup varies.

### Install the SDK and CLI in one command

From the checkout root with a Python 3.10+ virtual environment active, run

```bash
python -m pip install ./clous-development/sdk/python
```

Run `clous mcp config` to print the server configuration locally. Choose the server for your audience before connecting a host. Installing the SDK does not activate marketplace plugins.

## Plugins

| Plugin | Audience | Purpose |
|---|---|---|
| `clous-development` | Developers | Build production integrations with Clous SDKs, CLI, API v1, remote MCP, OAuth, A2A, and webhooks. |
| `clous-use` | External AI agents | Operate Clous safely through CLI, MCP, SDK, and API surfaces. |
| `clous-hr` | People teams and managers | Run structured people operations workflows across hiring, onboarding, career paths, performance, workload health, reporting, change, and HR/legal. |

## Marketplaces

- Codex: `.agents/plugins/marketplace.json`
- Claude: `.claude-plugin/marketplace.json`
- Cursor-compatible: `.cursor-plugin/marketplace.json`

Each plugin root includes `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.mcp.json`, `TEAM.md`, `profile.yaml`, `skills/`, `commands/`, `agents/`, `hooks/`, `scripts/`, and `assets/`.

## Validation

```bash
python scripts/validate_plugins.py
python clous-development/scripts/check-development-plugin.py
python clous-use/scripts/check-use-plugin.py
python clous-hr/scripts/check-hr-plugin.py
```

## SDKs

The production SDK surfaces live in `clous-development/sdk/`:

- Python: `clous-development/sdk/python`
- TypeScript: `clous-development/sdk/typescript`

The Python package exposes `clous_sdk` and the `clous` console command. The TypeScript package exposes `@clous/sdk`.
