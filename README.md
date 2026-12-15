# Flow Relay for Claude

Flow Relay turns the activity of your connected engineering and operations tools into project context that Claude can use. This plugin connects Claude Code, claude.ai, Claude Desktop and Cowork to the hosted Flow Relay MCP server and adds four skills for the most common workflows.

## What you can do

- Ask grounded questions about a project and get answers with citations back to the underlying events.
- Read or generate project handoffs, correlation insights, onboarding briefs, architecture briefs and release notes.
- Inspect and update the project plan: work items, dependencies, evidence links, change approvals and the RAID register.
- Check portfolio health and simulated P50, P80 and P95 finish dates.

## Skills

- get-started: connect your account, list your projects and pick the active one.
- project-handoff: read the latest handoff or generate a new one.
- project-onboarding: prepare a role-specific onboarding brief.
- weekly-status: compile a short status from the plan, the risks, the forecast and recent activity.

## Install

### Claude Code

```
/plugin marketplace add flow-relay/flowrelay-claude-plugin
/plugin install flow-relay@flow-relay
```

Then run /mcp and sign in to Flow Relay.

### claude.ai, Claude Desktop and Cowork

Open Customize, then Plugins, select Add and Add marketplace, enter flow-relay/flowrelay-claude-plugin and add Flow Relay from the list. Adding a plugin does not sign you in: open the plugin, select its Connectors tab and connect Flow Relay.

Other assistants (ChatGPT, Codex, Cursor, VS Code, Antigravity, Gemini CLI, Mistral Vibe) install Flow Relay from https://github.com/flow-relay/flowrelay-agent-plugin. The guide for every MCP client is at https://www.flowrelay.it/docs/mcp.

## Data and permissions

The plugin contains no scripts and runs no local code. Your assistant talks to https://www.flowrelay.it/mcp over HTTPS. Requests carry the arguments your assistant chooses for a tool (a project id or a question for example) and responses return project data that your account can access: handoffs, activity events, work plans and risk registers.

Sign-in uses OAuth 2.1 with the scopes mcp:read, mcp:ai and mcp:write, so grant only what you need. The tools only read your connected engineering and operations tools. The tools that write act on your Flow Relay project plan and register; the one exception is the Discord tool, which posts a message or an artifact to a channel you choose. Every tool carries MCP annotations that say whether it only reads or can change or delete data, so your client can ask before it runs one. Your client stores the OAuth tokens and the plugin stores nothing.

## AI models that write the answers

Some tools pass your request to another AI model, which writes the answer on Flow Relay's servers before your assistant sees it. These are ask_project, the generate_* tools (handoffs, correlation insights, onboarding briefs, architecture briefs, release notes and plan reviews) and plan_whatif. The model receives your question and the project data the tool needs, such as activity events, plan items and earlier artifacts. Every other tool reads or writes data without a model.

Who runs the model depends on the data residency of the project:

- Global projects (the default): Gemini models run by Google, with Claude models run by Anthropic as the fallback.
- EU projects: models run by Mistral AI on its EU platform, and open models (Qwen, Gemma and DeepSeek weights) run by Scaleway in its EU data centres. Google, Anthropic and China-hosted providers are never used.
- DeepSeek models run by DeepSeek in China only when a project admin turns that option on for a Global project. It is off by default and is never used for a run that includes meeting transcripts.

Search embeddings are computed by a Qwen embedding model run by Scaleway in the EU. A small sample of finished answers can be scored by a second model on a provider allowed for the project (off by default). Data sent through these APIs is not used to train the providers' models, and Flow Relay does not use your data to train any model. The privacy policy at https://www.flowrelay.it/privacy lists every provider and where it processes data.

## Privacy, terms and support

- Privacy policy: https://www.flowrelay.it/privacy
- Terms of service: https://www.flowrelay.it/terms
- Support: https://www.flowrelay.it/support

## License

AGPL-3.0-or-later. See the LICENSE file.
