# Guideflow MCP plugin

Create, edit, publish, share, delete, and analyze interactive demos, HTML sandboxes, demo centers, and product videos in your Guideflow workspace from your AI agent. You need a Guideflow account and access to a workspace with MCP enabled; available tools follow your Guideflow role and plan features.

For a direct connection, use `https://app.guideflow.com/v1/mcp` as the MCP server URL. Choose OAuth for sign-in and Streamable HTTP if your agent asks for a transport.

## What these tools can do

- **Browse and inspect.** View workspace details, folders, tags, demos, steps, HTML sandboxes, demo centers, video timelines, sharing settings, sessions, visitors, and captured leads. Analytics cover the last 30 days by default. You can choose a different date range.
- **Create and edit.** Build demos with CTAs, hotspots, overlays, checklists, themes, and HTML sandboxes. Add voiceovers and AI presenters to demo steps. Edit video timelines with chapters, zooms, effects, captions, and AI narration.
- **Restore and export.** Restore a demo to a saved version. Export demos as video, GIF, PDF, or HTML and get download links for rendered product videos.
- **Publish and change access.** Publish demos and rendered product videos, turn public sharing on or off, set or clear link passwords, and create, update, enable, disable, or delete personalized share links.
- **Send lead data.** Configure webhooks on demo overlay forms and demo center forms to send submitted leads to an endpoint you choose. Overlay surveys can also store a webhook URL.
- **Delete or remove content.** You can recover demos and videos from the trash for 30 days. To move a video to the trash with `delete_video`, your MCP client must send `confirm: true`. For `delete_guideflow`, the client only needs this flag for permanent deletion (`permanent: true`). Whether you see a confirmation prompt depends on your client. You can also remove steps, timeline clips, demo center items, CTAs, checklist items, effects, step voiceovers, step avatars, custom share links, saved themes, and variables.
- **Billing limits.** Tools cannot view payment cards, make payments, or change subscription billing.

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

## Help and license

If your workspace is missing, ask your workspace admin to check that you have access and MCP is enabled.

[Guideflow Help Center](https://docs.guideflow.com/help) · [Guideflow Privacy Policy](https://www.iubenda.com/privacy-policy/62163346)

You may install, update, and use the plugin free of charge for personal or business purposes. You may copy and share it for noncommercial purposes if you include the copyright notice and license. Commercial copying or redistribution beyond the permissions in the license requires prior written permission from SaaSflow OÜ. See the [Guideflow MCP Plugin License](LICENSE) for the full terms.
