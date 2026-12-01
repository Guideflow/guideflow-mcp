# Guideflow MCP plugin

Find your Guideflow folders and interactive demos from your AI agent. You need a Guideflow account and access to a workspace with MCP enabled.

## Install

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

### GitHub Copilot CLI

Run these commands in your terminal.

```sh
copilot plugin marketplace add Guideflow/guideflow-mcp
copilot plugin install guideflow@guideflow-marketplace
```

In a Copilot CLI session, run `/mcp auth guideflow` to sign in. [Copilot CLI plugin installation](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing)

## Connect your workspace

Sign in to Guideflow when your browser opens. Select your workspace and approve access.

## Try it

- “Which Guideflow workspace am I connected to?”
- “Show me my Guideflow folders.”
- “Show me the interactive demos in my onboarding folder.”

## Help and license

If your workspace is missing, ask your workspace admin to check that you have access and MCP is enabled.

[Guideflow Help Center](https://docs.guideflow.com/help) · [Guideflow Privacy Policy](https://www.iubenda.com/privacy-policy/62163346)

You may install, update, and use the plugin free of charge for personal or business purposes. You may copy and share it for noncommercial purposes if you include the copyright notice and license. Commercial copying or redistribution beyond the permissions in the license requires prior written permission from SaaSflow OÜ. See the [Guideflow MCP Plugin License](LICENSE) for the full terms.
