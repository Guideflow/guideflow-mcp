# Guideflow MCP plugin

Create, edit, share, and analyze interactive demos, HTML sandboxes, demo centers, and product videos in your Guideflow workspace from your AI agent. You need a Guideflow account and access to a workspace with MCP enabled; available tools follow your Guideflow role and plan features.

For a direct connection, use `https://app.guideflow.com/v1/mcp` as the MCP server URL. Choose OAuth for sign-in and Streamable HTTP if your agent asks for a transport.

## CLI setup

### Claude Code

Run these commands inside a Claude Code session to install from GitHub.

```text
/plugin marketplace add Guideflow/guideflow-mcp
/plugin install guideflow@guideflow-marketplace
```

If Claude Code prompts you to load the plugin, run `/reload-plugins`. Then run `/mcp`, select Guideflow, and choose **Authenticate**.

### Codex CLI

Run these commands in your terminal.

```sh
codex plugin marketplace add Guideflow/guideflow-mcp
codex plugin add guideflow@guideflow-marketplace
codex mcp login guideflow
```

[Codex plugin installation](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

### OpenClaw

On your personal OpenClaw instance, install the plugin from GitHub. Review the source and permissions when OpenClaw asks for confirmation.

```sh
openclaw plugins install guideflow --marketplace Guideflow/guideflow-mcp
```

Enable OAuth sign-in for Guideflow and open the sign-in link that OpenClaw prints.

```sh
openclaw mcp set guideflow '{"url":"https://app.guideflow.com/v1/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login guideflow
```

[OpenClaw plugin installation](https://docs.openclaw.ai/cli/plugins/install) · [OpenClaw OAuth sign-in](https://docs.openclaw.ai/cli/mcp/transports#oauth-workflow)

### Google Antigravity

Choose one setup method. If you have access to the GitHub repository, install the plugin.

```sh
agy plugin install https://github.com/Guideflow/guideflow-mcp
```

You can also connect directly to the MCP server.

```sh
agy mcp add guideflow https://app.guideflow.com/v1/mcp
```

In an Antigravity CLI session, open `/mcp`. Select `guideflow_guideflow` if you installed the plugin, or `guideflow` if you connected directly. Follow the sign-in prompts. [Antigravity plugin installation](https://antigravity.google/docs/marketplace/#install-from-your-shell-agy-plugin) · [Antigravity CLI MCP setup](https://antigravity.google/docs/mcp?tab=cli#antigravity-cli)

### Grok Build (formerly Cursor)

Add Guideflow from your terminal.

```sh
grok mcp add --transport http guideflow https://app.guideflow.com/v1/mcp
```

In a Grok Build session, open `/mcps`, select `guideflow`, and press `i` to sign in. [Grok Build CLI MCP setup](https://docs.grok.com/build/features/mcp-servers)

If you use the legacy Cursor CLI, add the server to `~/.cursor/mcp.json` using the [desktop configuration below](#grok-build-desktop-formerly-cursor). Then run `cursor-agent mcp login guideflow`.

## App and web setup

### Claude (web and desktop)

Open **Customize → Connectors → Add custom connector**. Name it **Guideflow**, paste the MCP server URL, and choose **Sign in now**. If your Claude organization manages connectors for you, ask an owner to add it. Then select **Guideflow → Connect**. [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Google Antigravity App

In the Antigravity App, open **Customizations → Installed**. Under **MCP Servers**, select **Copy Config File Path** and open that file. Add the `guideflow` entry to `mcpServers` and keep any servers already listed.

```json
{
  "mcpServers": {
    "guideflow": {
      "serverUrl": "https://app.guideflow.com/v1/mcp"
    }
  }
}
```

Back in **MCP Servers**, select **Authenticate** next to Guideflow. Sign in to Guideflow in your browser. Paste the authorization code into Antigravity and select **Submit**. [Antigravity MCP setup](https://antigravity.google/docs/mcp#authenticate-a-server)

### Grok Build desktop (formerly Cursor)

Open or create `~/.cursor/mcp.json`. Add the `guideflow` entry to `mcpServers` and keep any servers already listed.

```json
{
  "mcpServers": {
    "guideflow": {
      "url": "https://app.guideflow.com/v1/mcp"
    }
  }
}
```

In the app, open **Customize → MCPs**, select Guideflow, and follow the sign-in prompt. [Grok Build desktop MCP setup](https://docs.grok.com/build/agents-window/mcp)

### ChatGPT

On the web, open **Plugins**, choose **+ → Add custom MCP server**, and enter **Guideflow** and the MCP server URL. Select **OAuth**, choose **Create as a plugin**, and install it from your plugins. Your workspace must allow custom MCP servers. [ChatGPT custom MCP setup](https://developers.openai.com/api/docs/guides/custom-mcp-server)

## Connect your workspace

Sign in to Guideflow when your browser opens. Select your workspace and approve access.

## Try it

- “Which Guideflow workspace am I connected to, and what folders do I have?”
- “Create an interactive demo named Onboarding Tour with a welcome overlay step.”
- “Show me my recent Guideflow demos, videos, and 30-day workspace analytics.”

## Skills

### Update a guideflow from the live product

[`skills/update-guideflow`](skills/update-guideflow/SKILL.md) teaches your agent to go through the steps of a guideflow on the live product in your own browser, in their order, and to update the steps that changed. Guideflow compares each new capture with the step by pixels and by HTML, so the result does not depend on how well your model sees. Choose the manual mode to say yes or no to each change, or the automatic mode to get all changes in one report at the end. Before the start the agent lists the clicks it will make in your product, the clicks of the recording. In the automatic mode one yes covers the list; in the manual mode it also asks before each click. A no ends the run. It types only the text you gave it and never a password, a code or a card number. It never publishes the guideflow, and every update can be undone.

You need:

- an agent with a browser tool that works in your own browser, for example [Claude in Chrome](https://claude.com/chrome);
- the [Guideflow extension for Chrome](https://chromewebstore.google.com/detail/guideflow/neabdmkliomokekhgnogbeonopbjmajc) in the same browser;
- the Admin role in the workspace, and step updates turned on for the workspace. Without them the agent can check the steps and report, but not update them.

Try it: “Check the guideflow Onboarding Tour against the live product and tell me which steps are out of date.”

**Claude Code and Codex CLI.** The skill comes with the plugin. If you installed the plugin before, update it (`/plugin update guideflow@guideflow-marketplace` in Claude Code).

**Claude (web and desktop).** Download the skill as a ZIP file and upload it:

```sh
mkdir update-guideflow
curl -fsSL -o update-guideflow/SKILL.md https://raw.githubusercontent.com/Guideflow/guideflow-mcp/main/skills/update-guideflow/SKILL.md
zip -r update-guideflow.zip update-guideflow
```

Then open **Customize → Skills → + → Upload a skill** and choose `update-guideflow.zip`. **Code execution and file creation** must be on in **Settings → Capabilities**. [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)

**Other agents.** Put [`SKILL.md`](skills/update-guideflow/SKILL.md) into `update-guideflow/` in the skills folder of your agent, for example `~/.claude/skills/update-guideflow/SKILL.md`.

## Help and license

If your workspace is missing, ask your workspace admin to check that you have access and MCP is enabled.

[Guideflow Help Center](https://docs.guideflow.com/help) · [Guideflow Privacy Policy](https://www.iubenda.com/privacy-policy/62163346)

You may install, update, and use the plugin free of charge for personal or business purposes. You may copy and share it for noncommercial purposes if you include the copyright notice and license. Commercial copying or redistribution beyond the permissions in the license requires prior written permission from SaaSflow OÜ. See the [Guideflow MCP Plugin License](LICENSE) for the full terms.
