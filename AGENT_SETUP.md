# Connect your agent to Nebius AI Cloud

## Choose the setup for your agent

Identify the agent client and where it runs, then follow the setup path for that environment.

- **Agent running on the user's machine:** Connect it to the cloud-hosted [Nebius MCP Gateway](#connect-a-local-agent-to-nebius-mcp-gateway) and have the user sign in through their browser.
- **Autonomous agent running on a cloud host:** Install the [legacy Nebius MCP Server](#set-up-the-legacy-server-for-a-cloud-hosted-agent) and Nebius CLI on the same host as the agent. The agent connects to the server over `stdio`.

## Connect a local agent to Nebius MCP Gateway

MCP Gateway connects over Streamable HTTP at `https://api.nebius.cloud/mcp` and uses the OAuth client ID `nebius-mcp`. Gateway setup requires a Nebius AI Cloud account and browser sign-in. The agent acts with the account's IAM roles. For separate Nebius CLI and Agent Skills setup, see [Connect your AI agent to Nebius AI Cloud](https://docs.nebius.com/ai-agents/connect.md).

### 1. Check the existing MCP configuration

Inspect the current client's configuration. If it already has a Gateway entry for this URL, reuse it and sign in if needed. If the legacy Nebius `stdio` server is configured, replace that entry with the Gateway configuration to avoid exposing overlapping tools. Use the existing entry's scope when removing it and preserve the client's other MCP servers. See [how to disconnect the legacy server](https://docs.nebius.com/ai-agents/connect#how-to-disconnect-your-agent).

### 2. Add the Gateway and sign in

Add the Gateway as `nebius` using the section for the current client. Let the user complete Nebius sign-in in their browser. If the client requires a manual configuration or sign-in action, give the user the steps for that client and resume verification after they finish.

#### Claude Code

Run this in the local Claude Code environment:

```bash
claude mcp add-json --scope user nebius '{
  "type": "http",
  "url": "https://api.nebius.cloud/mcp",
  "oauth": { "clientId": "nebius-mcp" }
}'
```

If the existing Gateway entry sets `oauth.authServerMetadataUrl`, remove that field so Claude Code can discover the authorization server. Run `claude mcp login nebius` to start browser sign-in.

#### Codex

The Codex app and CLI share their MCP configuration. Run:

```bash
codex mcp add nebius \
  --url https://api.nebius.cloud/mcp \
  --oauth-client-id nebius-mcp
```

If the Codex app is available and the `codex` command is missing, add these tables to its user configuration (normally `~/.codex/config.toml`):

```toml
[mcp_servers.nebius]
url = "https://api.nebius.cloud/mcp"

[mcp_servers.nebius.oauth]
client_id = "nebius-mcp"
```

If the CLI doesn't open the browser, run `codex mcp login nebius`. In the Codex app, go to **Settings → MCP servers** and select **Authenticate** next to `nebius`. Restart if prompted.

#### Cursor and Grok Build

Merge this entry into `mcpServers` in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nebius": {
      "url": "https://api.nebius.cloud/mcp",
      "auth": {
        "CLIENT_ID": "nebius-mcp",
        "scopes": ["openid"]
      }
    }
  }
}
```

In Cursor, open MCP settings and use the sign-in action for `nebius`. In Grok Build, open **Customize → MCPs** and sign in next to `nebius`. In the `grok` terminal app, run `/mcps`, select `nebius`, and press `i`.

#### GitHub Copilot in VS Code

1. Open a local folder and start a chat with **Copilot** as the session target.
2. Run **Chat: Open Customizations** from the Command Palette, then choose **MCP Servers → Add Server**.
3. Choose **HTTP**, enter `https://api.nebius.cloud/mcp` and server ID `nebius`, then select **Global → Copilot Global**.
4. Open **Other Properties** for `nebius`, set `"oauthClientId": "nebius-mcp"` on the server entry, and save.
5. Start `nebius` if it is stopped, then select **Authenticate** to sign in.

#### OpenCode 2

Run:

```bash
opencode mcp add nebius --global --url https://api.nebius.cloud/mcp
```

For a desktop-only macOS installation, use `/Applications/OpenCode.app/Contents/Resources/opencode-cli` in place of `opencode`.

In `~/.config/opencode/opencode.json`, set `oauth.client_id` to `nebius-mcp` on `mcp.servers.nebius`. Remove any `oauth.auth_server_metadata_url` or `oauth.scope` fields from that entry so OpenCode can discover them. Run `opencode mcp auth nebius` or sign in from `/mcps`.

#### Other MCP clients

In the client's MCP settings, add a Streamable HTTP server named `nebius` with URL `https://api.nebius.cloud/mcp` and OAuth client ID `nebius-mcp`. Use the client's sign-in action. If the client is missing Streamable HTTP or support for a pre-registered OAuth client ID, report which capability is missing.

### 3. Verify the Gateway connection

After sign-in, use the `nebius` MCP server to list the user's Nebius tenants. Confirm that the request went through the Gateway. If sign-in or a restart is pending, report what the user needs to do and leave verification pending.

After verifying the connection, tell the user that Gateway read-only mode exposes only read operations and documentation tools, and that tool selection lets them choose which Gateway tools the agent can use. Include a link to the [Nebius MCP Gateway documentation](https://docs.nebius.com/ai-agents/mcp-gateway).

See the [Nebius MCP Gateway guide](https://docs.nebius.com/ai-agents/mcp-gateway.md) for client troubleshooting and for [read-only or tool-specific connection settings](https://docs.nebius.com/ai-agents/mcp-gateway#how-to-set-read-only-mode-or-limit-mcp-tools).

## Set up the legacy server for a cloud-hosted agent

Run these steps on the host where the autonomous agent runs. They configure the legacy Nebius MCP Server and Nebius Agent Skills on that host.

### Before starting: check Claude environment

If you are Claude, use a Claude Code session with terminal and MCP configuration access on the agent's host. If those are unavailable, ask the user to open Claude Code on the target host and provide this guide there.

### 1. Detect the environment
Determine:
- Operating system: macOS, Linux, Windows, or WSL
- Active shell
Run version checks without failing the entire workflow:
```
codex --version
claude --version
python3 --version
python --version
uv --version
uvx --version
nebius version
node --version
npx --version
```
The Nebius MCP Server requires Python 3.13 or newer.
If Python is missing or older, resolve a separate runtime in step 2; do not stop setup or change the user's default Python.
Node.js and npx are only needed to install Nebius Agent Skills for some agents (step 6). Do not stop if they are missing.
Nebius CLI is officially supported on macOS and Linux.
On native Windows, explain that Nebius CLI must run under WSL2 Ubuntu.

### 2. Ensure uv and uvx are installed
If uvx --version succeeds, keep the existing installation.
Otherwise, choose the first suitable method for the detected platform.
#### macOS
Prefer Homebrew when it is already installed:
`brew install uv`
If Homebrew is unavailable, use the official standalone installer:
`curl -LsSf https://astral.sh/uv/install.sh | sh`
#### Ubuntu, Linux, or WSL
Prefer the official standalone installer:
`curl -LsSf https://astral.sh/uv/install.sh | sh`
When pipx is already installed, this is an acceptable fallback:
`pipx install uv`
Reload the applicable shell configuration or add the installer’s binary directory to PATH for the current session. Do not replace the running agent shell with exec.
Verify both commands:
- `uv --version`
- `uvx --version`

#### Python runtime
Run `uv python find --system --no-python-downloads ">=3.13"` to find a compatible interpreter outside project virtual environments.
If none is found, ask the user to choose, even if they already requested MCP installation:
- **Install Python 3.13 with uv (recommended):** after explicit approval, run `uv python install 3.13` without `--default`, preserving their default Python, then repeat the check.
- **Skip MCP for now:** keep their Python and continue installing the CLI and skills.

If approval is declined or unavailable, or installation fails, defer step 5 and continue steps 3, 4, and 6. Do not bypass the Python requirement or repeatedly request an upgrade.
Reference: https://docs.astral.sh/uv/guides/install-python/

### 3. Install and configure Nebius CLI
First run: `nebius version`
If Nebius CLI is installed but its version is lower than 0.12.277, run: `nebius update` and proceed with the next step.
If it fails, install Nebius CLI on macOS, Ubuntu, or WSL Ubuntu using:
`curl -sSL https://storage.eu-north1.nebius.cloud/cli/install.sh | bash`
Reload the relevant shell configuration or update PATH for the current session without replacing the running agent shell.
Verify: `nebius version`. Stop if the command still cannot be found.

### 4. Configure and verify Nebius login
Check the existing configuration:
- `nebius profile list`
- `nebius profile active`
Reuse the intended existing profile. If no suitable profile exists, run `nebius profile create` interactively and let the user choose the profile, tenant, and other account-specific values. Do not invent identifiers or credentials.
Verify authentication with `nebius --profile "<profile-name>" iam whoami`, replacing the placeholder with the selected profile name. Reuse a valid session; an expired session requires sign-in, not recreating the profile.

For user-account sign-in, let the CLI open the host's default external browser when one is available. If the host is headless or the browser launch fails, use the CLI's `--no-browser` option and give the authorization URL to the user to open in their browser.
Keep one authentication command running while the user signs in. After it completes, verify authentication again with the selected profile. If the agent cannot keep the process running, give the user the exact command to run in a terminal on the agent's host, then resume verification afterward.
If sign-in is postponed or fails, continue independent installation steps and report account authentication as pending or failed. Do not display tokens or private keys.

### 5. Install the Nebius MCP Server for AI agent
If step 2 found no compatible Python, leave existing MCP configuration unchanged and continue to step 6.
For every `uvx` launch below, insert `--python ">=3.13" --no-python-downloads` before the package arguments, including as separate strings in JSON `args` or `command` arrays. This selects a compatible runtime without automatic Python downloads; if that runtime is later removed, restore it before retrying.
Use the correct section for the specific AI agent below.

#### Codex
codex mcp add nebius \
  --env SAFE_MODE=true \
  -- uvx \
  --python 3.14 \
  --refresh-package nebius-mcp-server \
  --from "git+https://github.com/nebius/mcp-server@main" \
  nebius-mcp-server

Verify the configuration: `codex mcp list`
Codex stores user-level MCP configuration in: `~/.codex/config.toml`
Documentation for troubleshooting: https://learn.chatgpt.com/docs/extend/mcp

#### Claude Code
claude mcp add \
  --env SAFE_MODE=true \
  --transport stdio \
  --scope user \
  nebius \
  -- uvx \
  --python 3.14 \
  --refresh-package nebius-mcp-server \
  --from "git+https://github.com/nebius/mcp-server@main" \
  nebius-mcp-server

Verify the configuration: `claude mcp list`
Claude Code stores user-scoped MCP configuration in: `~/.claude.json`
Documentation for troubleshooting: https://docs.anthropic.com/en/docs/claude-code/mcp

#### Cursor
Configuration locations:
Global: `~/.cursor/mcp.json`
Project: `.cursor/mcp.json`

Merge the following entry into the top-level mcpServers object:
```
{
  "mcpServers": {
    "nebius": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--python",
        "3.14",
        "--refresh-package",
        "nebius-mcp-server",
        "--from",
        "git+https://github.com/nebius/mcp-server@main",
        "nebius-mcp-server"
      ],
      "env": {
        "SAFE_MODE": "true"
      }
    }
  }
}
```
Documentation for troubleshooting: https://cursor.com/docs/mcp

#### GitHub Copilot in VS Code
Project configuration location: `.vscode/mcp.json`

Merge the following entry into the top-level servers object:
```
{
  "servers": {
    "nebius": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--python",
        "3.14",
        "--refresh-package",
        "nebius-mcp-server",
        "--from",
        "git+https://github.com/nebius/mcp-server@main",
        "nebius-mcp-server"
      ],
      "env": {
        "SAFE_MODE": "true"
      }
    }
  }
}
```
Documentation for troubleshooting: https://code.visualstudio.com/docs/copilot/customization/mcp-servers

#### GitHub Copilot CLI
The recommended installation method is the Copilot CLI command:
```
copilot mcp add nebius \
  --env SAFE_MODE=true \
  -- uvx \
  --python 3.14 \
  --refresh-package nebius-mcp-server \
  --from "git+https://github.com/nebius/mcp-server@main" \
  nebius-mcp-server
```

Configuration locations:
Global: `~/.copilot/mcp-config.json`
Project-local: `.mcp.json`

For manual configuration, merge the following entry into the top-level mcpServers object:
```
{
  "mcpServers": {
    "nebius": {
      "type": "local",
      "command": "uvx",
      "args": [
        "--python",
        "3.14",
        "--refresh-package",
        "nebius-mcp-server",
        "--from",
        "git+https://github.com/nebius/mcp-server@main",
        "nebius-mcp-server"
      ],
      "env": {
        "SAFE_MODE": "true"
      }
    }
  }
}
```

#### OpenCode
Configuration locations:
Global: `~/.config/opencode/opencode.json`
Project: `opencode.json`

Merge the nebius entry into the top-level mcp object:
```
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "nebius": {
      "type": "local",
      "command": [
        "uvx",
        "--python",
        "3.14",
        "--refresh-package",
        "nebius-mcp-server",
        "--from",
        "git+https://github.com/nebius/mcp-server@main",
        "nebius-mcp-server"
      ],
      "environment": {
        "SAFE_MODE": "true"
      },
      "enabled": true
    }
  }
}
```
Documentation for troubleshooting: https://opencode.ai/docs/mcp-servers

#### Windsurf
Devin Local is the default agent in current Windsurf versions.
Configuration locations:
Global: `~/.config/devin/mcp_config.json`
Project: `.devin/mcp_config.json`

Windsurf Cascade (legacy) global configuration location: `~/.codeium/windsurf/mcp_config.json`

Merge the following entry into the top-level mcpServers object:
```
{
  "mcpServers": {
    "nebius": {
      "command": "uvx",
      "args": [
        "--python",
        "3.14",
        "--refresh-package",
        "nebius-mcp-server",
        "--from",
        "git+https://github.com/nebius/mcp-server@main",
        "nebius-mcp-server"
      ],
      "env": {
        "SAFE_MODE": "true"
      }
    }
  }
}
```
Documentation for troubleshooting: https://docs.windsurf.com/windsurf/cascade/mcp

#### Any other MCP-compatible agent
1. Locate its official user-level or project-level MCP configuration file.
2. Confirm that it supports local MCP servers using the STDIO transport.
3. Determine the expected top-level field, such as mcpServers, servers, or mcp.
4. Determine whether the client expects:
  - command and args as separate fields;
  - a single command array;
  - env or environment;
  - an explicit transport type such as stdio or local.
5. Configure the equivalent of:
```
{
  "nebius": {
    "command": "uvx",
    "args": [
      "--python",
      "3.14",
      "--refresh-package",
      "nebius-mcp-server",
      "--from",
      "git+https://github.com/nebius/mcp-server@main",
      "nebius-mcp-server"
    ],
    "env": {
      "SAFE_MODE": "true"
    }
  }
}
```
If the agent does not support local STDIO MCP servers, explain that the Nebius MCP Server cannot be configured using this local installation method.

#### Verify the MCP connection
Use the client's MCP diagnostics or an available MCP Inspector to confirm a connection and list tools using the saved configuration. Configuration listings alone do not prove connectivity. If verification requires a restart, report **configured; connection pending**; if it fails, report the error without credentials and continue to step 6. Report MCP as ready only after successful verification.

### 6. Install Nebius Agent Skills
Nebius Agent Skills (https://github.com/nebius/skills) provide Nebius CLI workflows for inventory, capacity and quotas, provisioning, serverless jobs and endpoints, devlabs, and billing. They are installed independently and do not require the Nebius MCP Server.
They use the Nebius CLI and the profile configured in steps 3 and 4, and follow a three-tier safety model: read, gated write, refuse.
Install Nebius Agent Skills as a required part of setup without asking whether to install them.
If the commands below disagree with the README of https://github.com/nebius/skills, the README wins.

#### Claude Code
Register the Nebius marketplace from its GitHub repository, then install its `nebius-cloud` plugin.
```
claude plugin marketplace add https://github.com/nebius/skills.git
claude plugin install nebius-cloud@nebius
```

Verify the installation: `claude plugin list`

#### Codex
Register the Nebius marketplace from its GitHub repository, then install its `nebius-cloud` plugin.
```
codex plugin marketplace add https://github.com/nebius/skills.git
codex plugin add nebius-cloud@nebius
```

If `codex plugin add` is not available, ask the user to restart Codex and enable the `nebius-cloud` plugin from the `/plugins` browser.

#### Cursor, GitHub Copilot (VS Code and CLI), OpenCode, Windsurf, and any other agent
Requires Node.js 22.20 or newer (`node --version`). Install with the `skills` CLI (https://github.com/vercel-labs/skills):
```
npx skills add nebius/skills --global --agent <agent-id> --yes
```
Use one of these agent IDs: `cursor`, `github-copilot`, `opencode`, `windsurf`. For any other agent, find its ID in https://github.com/vercel-labs/skills/blob/main/docs/agents.md.

If Node.js is unavailable or too old, copy `skills/*` from the https://github.com/nebius/skills repository into the agent's user-level skills directory. Tell the user that this method has no update path.

### 7. Final
Summarize each component’s status: installed, skipped by choice, failed, or deferred. For MCP, report whether connectivity was verified or remains pending. Report account authentication separately; a working MCP connection does not prove account access.

For failed or deferred components, explain the blocker and the specific action needed to continue. Ask once whether the user wants help completing those steps now. Do not repeat installation questions for components they explicitly declined.

If a restart is needed, ask the user to restart the AI agent to connect to configured MCP servers and load installed skills. Explain how to verify any pending connection afterward.

#### Print scenarios examples for this MCP server (if configured):
Get and analyze the documentation for every service:
- How to create a compute instance at Nebius?
- How to create a storage bucket at Nebius?
Execute commands and get results:
- Provide me a list of all storage buckets within the project: project-e00some-cool-project
- Get me a list of the available compute platforms
- Show the details about the compute instance by name: some-cool-instance

#### Print scenarios examples for Nebius Agent Skills (if installed):
- Can I launch 8×B200 in us-central1-b?
- How much will an H100 VM cost per month?
- Run this container as a batch job on one H100.
