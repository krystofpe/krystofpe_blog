---
layout: single
title: "Copilot Studio MCP: build and manage agents from VS Code or a CLI"
date: 2026-12-28 00:00:00 -0500
last_modified_at: 2026-12-28 00:00:00 -0500
categories: [Power Platform]
tags: [Copilot Studio, MCP, GitHub Copilot, VS Code, Agents, AI]
toc: true
excerpt: "What the Copilot Studio MCP server does, how to connect VS Code or GitHub Copilot CLI, and why your approval prompt is the brake pedal."
---

A driving-school car has two brake pedals: one for the learner, and one for the instructor who would like to get home tonight. [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) can now be driven the same way, with the coding agent in your editor at the wheel and you on the second pedal. This post is about the server that makes it possible, **Copilot Studio MCP**: what it is, what its five tools do, how to connect a client, and where your pedal is.

It appears as one entry in the October 2026 section of the [Copilot Studio what's new list](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new): connect MCP-compatible tools such as Visual Studio Code and GitHub Copilot CLI, then create, test, deploy and monitor agents and workflows from there. Copilot Studio agents could already call MCP servers as tools. This server points the other way. Same three letters, opposite direction.

What follows draws on Microsoft's documentation, the package README and the registry entry as of December 2026. That is the highway code, not a test drive.

**TL;DR:** [Copilot Studio MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp) is an npm package, `@microsoft/copilot-studio-mcp`, that your MCP client launches locally with `npx`. After you sign in with a work account and pick an environment, it exposes five tools covering discovery, authoring and publishing of agents and workflows, tests and evaluations, and credit consumption. Microsoft documents setup for VS Code and GitHub Copilot CLI only. Registering the server grants nothing: your Copilot Studio permissions decide what the tools can do. Those tools can publish, share and run real things, so start in a development environment with your client's approval prompts on.
{: .notice--info}

## Three things called MCP, because one was too simple

The Learn overview separates three features with similar names and different directions.

| Feature | Who calls whom | Status in the docs, December 2026 |
| --- | --- | --- |
| [MCP server as an agent tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server) | Your agent calls an external MCP server | Preview for the Microsoft Copilot harness |
| [MCP client channel](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-channels-mcp-agent-to-agent) | An external MCP client calls your published agent | Preview, in early release cycle environments only |
| Copilot Studio MCP | Your coding agent calls Copilot Studio itself | No preview or general availability label |

The what's new list marks many entries "(Preview)" or "(General availability)", and the third row's entry has neither. The three Learn articles about it carry no prerelease banner, and the README states no status.

**What the label says:** nothing. **What that means:** not marked preview, which is weaker than a statement of general availability.

## What you install, and why there is no URL to paste

According to the overview, there is no remote MCP URL to enter: your client starts the npm package as a local process and talks to it over standard input and output, and the package connects to the hosted Copilot Studio service after sign-in.

The [README](https://github.com/microsoft/copilot-studio-mcp) asks for Node.js 22.18 or later and recommends Node.js 24 LTS. The [configuration page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-configure) adds a Microsoft work account with a Copilot Studio entitlement and access to the environment, and a client that can launch a local stdio server. Node.js has to be installed where the client launches server processes, which in a dev container or remote session may not be your desktop.

**Versions.** The [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.microsoft/copilot-studio) lists the server as `com.microsoft/copilot-studio`. It shows 1.0.0 published on October 16, 2026, and 1.0.4, from November 10, as the latest as of December 2026. Microsoft's sample configuration uses `@latest`, and the [client setup page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp-vscode-copilot-cli) says to use an approved fixed version if your organisation requires pinning.

**Source code.** Here the sources disagree. The Learn overview says the public repository holds README-based documentation and not the server's source. The README says: "This repository hosts the source for the MCP server." On December 28, 2026 the repository root listed a README, an MIT licence, a `.gitignore` and three policy files, and no code. It is an excellent place to read a licence.

## Five tools, many more actions

The overview and the README list the same five tools.

| Tool | What it covers |
| --- | --- |
| `get_copilot_studio_skills` | Guidance for the client to read before it authors anything |
| `discover_resources` | Connector operations and schemas, existing connections, resources that can be attached |
| `manage_agents` | Agent inventory, draft authoring, lifecycle, sharing of published agents, previews of saved drafts, evaluation suites and runs |
| `manage_workflows` | Workflow inventory, draft authoring, lifecycle, real tests, run diagnostics |
| `get_consumption` | Past credit consumption of an agent or workflow, and the environment's current credit capacity |

Five tools cover the whole lifecycle because each is a dispatcher. The documentation says the management, discovery and consumption tools take an `action` and `parameters`, and that `discover_resources` with `action=describe_actions` returns an action's contract and side effects before the client builds its arguments.

The guidance tool serves four named skills: `agent-authoring`, `workflow-authoring`, `workflow-troubleshooting` and `testing-and-credits`. Until you have signed in and picked an environment, only the connection tools appear.

## Connecting a client: two documented, the rest uncharted

Microsoft documents two clients. The shape matches this blog's [canvas apps MCP tutorial]({{ site.baseurl }}{% post_url 2026-06-11-canvas-apps-claude-code-mcp-tutorial %}): a Microsoft-published server that the client launches locally over stdio.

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

The page is precise about `-y`: it accepts npm's prompt to fetch the package, not the client's trust prompt, the sign-in consent or any tool approval. It says yes to the download and to nothing else.

### GitHub Copilot CLI

In the CLI, run `/mcp add` and choose a local, stdio server type, or register the server from the terminal:

```powershell
copilot mcp add copilot-studio-mcp -- npx -y @microsoft/copilot-studio-mcp@latest
```

Both the Learn page and [GitHub's documentation](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) note that Copilot CLI does not read `.vscode/mcp.json`. It keeps its own `mcp-config.json` in the `.copilot` folder of your user profile.

The documentation suggests a first request that changes nothing: ask the client to connect, list your environments, and not create, publish, run or repair anything.

### Other clients

The README names GitHub Copilot CLI and Visual Studio Code, and allows for other MCP-compatible hosts without listing any. Neither it nor the Learn pages name Claude Code, Cursor or any other client, and whether one gets through the sign-in flow is not documented.

## What registering the server does not do (most things)

Per the configuration page, adding the server to a client grants no permissions.

- **Access follows your account.** For a denied operation, the page says to check permissions on that action and resource.
- **Connectors are separate.** Access to the server does not authorise the connections an agent or workflow needs.
- **Removal is not an undo.** Removing the registration deletes no agents, workflows or connections, and does not by itself revoke consent you granted.

## Saved is not published: where the brake pedal is

The overview asks you to keep four things apart: a proposal, a saved change, a published version and an execution result. Saving or updating a draft does not publish it.

The tool list does not draw that line for you: the same `manage_agents` tool that saves a draft also covers lifecycle and the sharing of published agents. Your approvals draw it, which makes the client's approval prompt your second brake pedal. The documentation's advice is to keep the client's approval controls enabled, and to name the target artifact and environment before any action that creates, updates, publishes, deploys, runs or deletes.

It also warns that a client time-out does not prove a server-side change failed or was rolled back, so inspect the state before retrying. The overview includes starter instructions for the client that encode these rules.

## What testing costs: a fuel gauge, no price at the pump

The gauge is there: the server has a tool for reading credit consumption and a skill named `testing-and-credits`. The price is not: its documentation gives no price for anything a tool call starts.

Billing depends on the [harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview), the runtime an agent or workflow runs on, and the MCP articles do not say which harness an agent created through the server uses.

The [usage-based billing overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview) says that on the Microsoft Copilot harness, credits are charged from the moment you start building, and previewing and testing an agent or creating evaluations all consume Copilot Credits. On the standard harness, billing starts after publishing.

The inference, which Microsoft does not state for this server: a preview or evaluation that a coding agent starts through `manage_agents` is presumably billed like one started in the portal. The documentation for the separate Copilot Studio CLI says as much about itself: cloud operations run from a local terminal are not dry runs and can consume Copilot Credits. Local terminal, cloud meter.

## Three routes into Copilot Studio: MCP, the extension and the CLI

| | Copilot Studio MCP | [VS Code extension](https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview) | [Copilot Studio CLI](https://learn.microsoft.com/en-us/copilot/managed-runtime/developer/agents/cli/) |
| --- | --- | --- | --- |
| Status | No label | Generally available | Preview |
| How you work | Ask a coding agent, which calls the tools | Clone the agent definition, edit YAML, apply changes | Edit local definition files, then deploy and publish with `msagent` |
| Scope noted in the docs | Agents and workflows | Overview applies to the standard harness | Agents and standalone workflows |

The extension and the CLI both put the agent definition on disk as files, and both overviews give Git review as a reason to use them. The MCP pages say the client authors definitions locally, but describe no workspace format and no source-control workflow.

## When to hand over the wheel, and what to watch

**It fits** when you already work in VS Code with GitHub Copilot or in Copilot CLI and want to inspect agents, draft changes, run tests and check consumption without moving to the portal.

**It fits less well** in three cases:

- You need file-based review of agent changes. The extension and the CLI are the documented routes.
- You need to read the code you run. The repository holds none.
- Your organisation requires FedRAMP High. A notice in the overview says the Microsoft Copilot harness agent is then turned off at runtime.

If you do connect it, settle three things first:

1. **Start in a development environment**, as the configuration page advises.
2. **Keep approval prompts on**, and check `get_consumption` during any session that runs tests or evaluations.
3. **Pin the version** if your policy needs it, and treat the status as unlabelled: nothing read for this post calls the server generally available.

Empty car park first, foot over the brake, eye on the gauge. The coding agent can do the driving. The paperwork still has your name on it.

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
