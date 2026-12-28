---
layout: single
title: "Copilot Studio MCP: build and manage agents from VS Code or a CLI"
date: 2026-12-28 00:00:00 -0500
last_modified_at: 2026-12-28 00:00:00 -0500
categories: [Power Platform]
tags: [Copilot Studio, MCP, GitHub Copilot, VS Code, Agents, AI]
toc: true
excerpt: "What the Copilot Studio MCP server does, how to connect it to VS Code or GitHub Copilot CLI, and what its tools can change in your environment."
---

The October 2026 section of the [Copilot Studio what's new list](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new) has an easily missed entry: connect MCP-compatible tools such as Visual Studio Code and GitHub Copilot CLI to **Copilot Studio MCP**, then create, test, deploy and monitor agents and workflows from there.

That is not the MCP support [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) already had, where an agent calls an MCP server as a tool. This server points the other way: the coding agent in your editor or terminal calls Copilot Studio.

This post covers what the server is, what its five tools do, how to connect a client, and what to settle first. It draws on Microsoft's documentation, the package README and the registry entry as of December 2026.

**TL;DR:** [Copilot Studio MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp) is an npm package, `@microsoft/copilot-studio-mcp`, that your MCP client launches locally with `npx`. After you sign in with a work account and pick an environment, it exposes five tools covering discovery, authoring and publishing of agents and workflows, tests and evaluations, and credit consumption. Microsoft documents setup for VS Code and GitHub Copilot CLI only. Registering the server grants nothing: your Copilot Studio permissions decide what the tools can do. Those tools can publish, share and run real things, so start in a development environment with your client's approval prompts on.
{: .notice--info}

## Three things called MCP in Copilot Studio

A note in the Learn overview separates three features whose names are close and whose directions differ.

| Feature | Who calls whom | Status in the docs, December 2026 |
| --- | --- | --- |
| [MCP server as an agent tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server) | Your agent calls an external MCP server | Preview for the Microsoft Copilot harness |
| [MCP client channel](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-channels-mcp-agent-to-agent) | An external MCP client calls your published agent | Preview, in early release cycle environments only |
| Copilot Studio MCP | Your coding agent calls Copilot Studio itself | No preview or general availability label |

The third row is the subject here. The what's new list marks many entries "(Preview)" or "(General availability)", and this one has neither. The three Learn articles about it carry no prerelease banner, and the README states no status. Read that as not marked preview, which is weaker than a statement of general availability.

## What you install and what runs where

According to the overview, there is no remote MCP URL to enter. Your client starts the npm package as a local process and talks to it over standard input and output. The package connects to the hosted Copilot Studio service once you have signed in and selected an environment.

The [README](https://github.com/microsoft/copilot-studio-mcp) asks for Node.js 22.18 or later and recommends Node.js 24 LTS. The [configuration page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-configure) adds a Microsoft work account with a Copilot Studio entitlement and access to the environment, a client that can launch a local stdio server, and network access to npm, Copilot Studio and its authentication services. Node.js has to be installed where the client launches server processes, which in a dev container or remote session can be a different machine from your desktop.

**Versions.** The [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.microsoft/copilot-studio) lists the server as `com.microsoft/copilot-studio`. It shows version 1.0.0 published on October 16, 2026, and 1.0.4, published on November 10, as the latest as of December 2026. Microsoft's sample configuration uses `@latest`, and the [client setup page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-vscode-copilot-cli) says to use an approved fixed version if your organisation requires pinning.

**Source code.** Here the sources disagree. The Learn overview says the public repository holds README-based documentation and not the server's source. The README says: "This repository hosts the source for the MCP server." On December 28, 2026 the repository root listed a README, an MIT licence, a `.gitignore` and three policy files, and no code.

## The five tools

The overview and the README list the same five tools, available after sign-in.

| Tool | What it covers |
| --- | --- |
| `get_copilot_studio_skills` | Guidance for the client to read before it authors anything |
| `discover_resources` | Connector operations and schemas, existing connections, resources that can be attached |
| `manage_agents` | Agent inventory, draft authoring, lifecycle, sharing of published agents, previews of saved drafts, evaluation suites and runs |
| `manage_workflows` | Workflow inventory, draft authoring, lifecycle, real tests, run diagnostics |
| `get_consumption` | Past credit consumption of an agent or workflow, and the environment's current credit capacity |

Five tools cover the whole lifecycle because each is a dispatcher. The documentation says the management, discovery and consumption tools take an `action` and `parameters`, and that `discover_resources` with `action=describe_actions` returns an action's contract and side effects before the client builds its arguments.

The guidance tool serves four named skills: `agent-authoring`, `workflow-authoring`, `workflow-troubleshooting` and `testing-and-credits`. The overview also describes the division of labour: the client authors complete definitions locally, and the management tools validate and save what it supplies.

The catalog you see can depend on service rollout, environment, permissions and client policy, and only the connection tools appear until you have signed in and picked an environment.

## Connecting a client

Microsoft documents two clients. The shape matches this blog's [canvas apps MCP tutorial]({% post_url 2026-06-11-canvas-apps-claude-code-mcp-tutorial %}): a Microsoft-published server that the client launches locally over stdio.

### Visual Studio Code

Per the setup page, search the Extensions view for `@mcp copilot-studio` and install the Microsoft listing, or add the server by hand to `.vscode/mcp.json`:

```json
{
  "servers": {
    "copilot-studio-mcp": {
      "command": "npx",
      "args": ["-y", "@microsoft/copilot-studio-mcp@latest"]
    }
  }
}
```

The page is precise about `-y`: it accepts npm's prompt to fetch the package, not the client's trust prompt, the sign-in consent or any tool approval.

### GitHub Copilot CLI

In the CLI you can run `/mcp add` and fill in the form with a local, stdio server type, or register the server from the terminal:

```powershell
copilot mcp add copilot-studio-mcp -- npx -y @microsoft/copilot-studio-mcp@latest
```

Both the Learn page and [GitHub's documentation](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) note that Copilot CLI does not read `.vscode/mcp.json`. It keeps its own `mcp-config.json` in the `.copilot` folder of your user profile.

For either client the documentation suggests a first request that changes nothing: ask the client to connect, list your environments, and not create, publish, run or repair anything. Sign-in happens in the browser with your work account, and then you choose the environment.

### Other clients

The README names GitHub Copilot CLI and Visual Studio Code, and allows for other MCP-compatible hosts without listing any. Neither it nor the Learn pages name Claude Code, Cursor or any other client. The stated requirement is a client that can launch a local stdio server. Whether a particular third-party client gets through the sign-in flow is not documented.

## What registering the server does not do

The configuration page makes one point in several forms: adding the server to a client grants no permissions.

- **Access follows your account.** For a denied operation, the page says to check permissions on that action and resource.
- **Connectors are separate.** Access to the server does not authorise the connections an agent or workflow needs.
- **Removal is not an undo.** Removing the registration deletes no agents, workflows or connections, and does not by itself revoke consent you granted.

## Draft, publish and run are separate outcomes

The overview asks you to keep four things apart: a proposal, a saved change, a published version and an execution result. Saving or updating a draft does not publish it.

The tool list does not draw that line for you: the same `manage_agents` tool that saves a draft also covers lifecycle and the sharing of published agents. Your approvals draw it. The documentation's advice is to keep the client's approval controls enabled, and to name the target artifact and environment before any action that creates, updates, publishes, deploys, runs or deletes.

It also warns that a client time-out does not prove a server-side change failed or was rolled back, so inspect the state before retrying. The overview includes starter instructions for the client that encode these rules.

## What testing costs

The server has a tool for reading credit consumption and a skill named `testing-and-credits`. Its documentation gives no price for anything a tool call starts.

Billing depends on the [harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview), the runtime an agent or workflow runs on, and the MCP articles do not say which harness an agent created through the server uses.

The [usage-based billing overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview) says that on the Microsoft Copilot harness, credits are charged from the moment you start building, and previewing and testing an agent or creating evaluations all consume Copilot Credits. On the standard harness, billing starts after publishing.

The inference, which Microsoft does not state for this server: a preview or evaluation that a coding agent starts through `manage_agents` is presumably billed like one started in the portal. The documentation for the separate Copilot Studio CLI says as much about itself: cloud operations run from a local terminal are not dry runs and can consume Copilot Credits.

## How it sits beside the VS Code extension and the CLI

Microsoft now documents three developer routes into Copilot Studio.

| | Copilot Studio MCP | [VS Code extension](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview) | [Copilot Studio CLI](https://learn.microsoft.com/en-us/copilot/managed-runtime/developer/agents/cli/) |
| --- | --- | --- | --- |
| Status | No label | Generally available | Preview |
| How you work | Ask a coding agent, which calls the tools | Clone the agent definition, edit YAML, apply changes | Edit local definition files, then deploy and publish with `msagent` |
| Scope noted in the docs | Agents and workflows | Overview applies to the standard harness | Agents and standalone workflows |

The extension and the CLI both put the agent definition on disk as files, and both overviews give Git review as a reason to use them. The MCP pages say the client authors definitions locally, but describe no workspace format and no source-control workflow.

## When to use it and what to watch

**It fits** when you already work in VS Code with GitHub Copilot or in Copilot CLI and want to inspect agents, draft changes, run tests and check consumption without moving to the portal.

**It fits less well** in four cases:

- You need file-based review of agent changes. The extension and the CLI are the documented routes.
- You need to read the code you run. The repository holds none.
- Your organisation requires FedRAMP High. A notice in the overview says the Microsoft Copilot harness agent is then turned off at runtime.
- Your client is not one of the two documented ones.

If you do connect it, settle three things first:

1. **Start in a development environment**, as the configuration page advises.
2. **Keep approval prompts on**, and check `get_consumption` during any session that runs tests or evaluations.
3. **Pin the version** if your policy needs it, and treat the status as unlabelled: nothing read for this post calls the server generally available.

## Sources

- [Connect to Microsoft Copilot Studio with MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp) — Microsoft Learn, November 2026
- [Configure access to Copilot Studio MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-configure) — Microsoft Learn, October 2026
- [Connect to Copilot Studio MCP with Visual Studio Code and GitHub Copilot CLI](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-vscode-copilot-cli) — Microsoft Learn, October 2026
- [What's new in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new) — Microsoft Learn, December 2026
- [Copilot Studio MCP repository and README](https://github.com/microsoft/copilot-studio-mcp) — Microsoft on GitHub, October 2026
- [Copilot Studio entry in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.microsoft/copilot-studio) — Model Context Protocol Registry, November 2026
- [Overview of usage-based billing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview) — Microsoft Learn, December 2026
- [Harnesses in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview) — Microsoft Learn, November 2026
- [Add a Model Context Protocol (MCP) server to your agent as a tool (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server) — Microsoft Learn, December 2026
- [Connect clients to your agent with the MCP and A2A channels (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-channels-mcp-agent-to-agent) — Microsoft Learn, November 2026
- [Overview of the Microsoft Copilot Studio extension for Microsoft Visual Studio Code](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview) — Microsoft Learn, December 2026
- [Develop Copilot Studio agents with the CLI (preview)](https://learn.microsoft.com/en-us/copilot/managed-runtime/developer/agents/cli/) — Microsoft Learn, December 2026
- [Adding MCP servers for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) — GitHub Docs, December 2026

*This post was researched and drafted with Claude, and reviewed by me before publishing.*
