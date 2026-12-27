---
layout: single
title: "Azure Container Apps Sandboxes or dynamic sessions for agent code"
date: 2026-12-27 00:00:00 -0500
last_modified_at: 2026-12-27 00:00:00 -0500
categories: [Azure]
tags: [Azure Container Apps, Sandboxes, Dynamic Sessions, Agents, AI]
toc: true
excerpt: "How Azure Container Apps Sandboxes differ from dynamic sessions for running agent-written code, how each is billed, and which to pick."
---

An AI agent that writes code needs somewhere to run it, and that place should not be your application's own process. A script the model produced a second ago is untrusted code: it can read what its host can read and call what its host can call.

[Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview) now has two features built for this job. Dynamic sessions are the older one. Sandboxes entered public preview in June 2026, and Microsoft's [announcement dated September 23, 2026](https://techcommunity.microsoft.com/blog/appsonazureblog/azure-container-apps-sandboxes-now-generally-available/4559125) declared them generally available, which the [Ignite roundup in November](https://techcommunity.microsoft.com/blog/appsonazureblog/whats-new-in-azure-container-apps-at-ignite26/4573042) repeated.

Both promise strong isolation and sub-second start. This post compares them from Microsoft's documentation and announcement posts as they stood in December 2026: what state each keeps, how outbound traffic is controlled, how each is billed, and which to pick.

**TL;DR:** Dynamic sessions give you a pool-managed, short-lived execution slot behind one HTTP endpoint. Sandboxes give you individual microVMs that you create, suspend, snapshot and delete through a CLI or SDK, with persistent volumes and per-sandbox egress rules. Microsoft's documentation says to consider Sandboxes for new projects, and its preview announcement says dynamic sessions stay supported. Before you move, note that a sandbox has unrestricted outbound access until you add an egress policy, whereas a session blocks outbound requests by default.
{: .notice--info}

## Two models for the same job

### Dynamic sessions: a pool hands you a slot

[Dynamic sessions](https://learn.microsoft.com/en-us/azure/container-apps/sessions) are built around a **session pool**. The documentation describes a pool of prewarmed sessions behind a management endpoint. Your application sends an HTTP request with an `identifier` query parameter, and the pool routes it to the session that already has that identifier or allocates a new one. Each session runs under Hyper-V isolation. Once no request arrives for the configured cooldown period, the session is destroyed.

A pool is either a code interpreter pool with a built-in runtime or a custom container pool that runs your own image.

The [usage documentation](https://learn.microsoft.com/en-us/azure/container-apps/sessions-usage) shows the shape of a call:

```http
POST <POOL_MANAGEMENT_ENDPOINT>/<API_PATH_EXPOSED_BY_CONTAINER>?identifier=<USER_ID>
Authorization: Bearer <TOKEN>
```

The caller presents a Microsoft Entra token and needs the *Azure ContainerApps Session Executor* role on the pool.

### Sandboxes: you own each microVM

[Sandboxes](https://learn.microsoft.com/en-us/azure/container-apps/sandboxes-overview) are a separate resource type, `Microsoft.App/SandboxGroups`, which the overview lists alongside apps, jobs and dynamic sessions. A **sandbox group** is a regional resource that holds the sandboxes together with the disk images, snapshots, volumes, secrets and managed identities they share. Each sandbox is a microVM, and the general availability announcement says each one has its own Linux kernel rather than sharing the host's.

Instead of routing requests through a pool, you act on each sandbox directly. The [CLI quickstart](https://sandboxes.azure.com/docs/sandboxes/quickstart/setup-cli) uses a separate `aca` command-line tool and keeps `az` for signing in:

```bash
aca sandbox create \
  --disk ubuntu \
  --label name=my-first-sandbox
aca sandbox exec -l name=my-first-sandbox -c "echo 'Hello from ACA Sandbox.'"
aca sandbox delete -l name=my-first-sandbox --yes
```

According to the quickstart, these create a sandbox from the `ubuntu` disk image, run one command in it and delete it. Access is governed by its own role, **Container Apps SandboxGroup Data Owner**. The [.NET quickstart](https://sandboxes.azure.com/docs/sandboxes/quickstart/setup-dotnet-sdk) points out that Contributor alone does not grant access to the data plane.

## How the two differ

| | Dynamic sessions | Sandboxes |
| --- | --- | --- |
| How you reach it | HTTP requests to the pool management endpoint | CLI, SDK and REST calls on one sandbox |
| Isolation | Hyper-V per session | MicroVM with its own kernel |
| State | Destroyed after the cooldown period | Suspend and resume, snapshots, volumes |
| Image | Built-in code interpreter or your container | Microsoft-managed images or your own OCI image |
| Persistent storage | Not available | Azure Blob, Azure Blob BYO and Data Disk volumes |
| Outbound network by default | Blocked | Unrestricted until you set an egress policy |
| Billing | Per allocated session in one-hour steps, or Dedicated plan | Per second of vCPU and memory while running, plus storage |

Most rows paraphrase the comparison table in the Learn overview; the rest come from the pages linked below.

## State: what a sandbox keeps

A session's state is gone once its cooldown expires. A sandbox has two states, Running and Stopped, and the [lifecycle documentation](https://learn.microsoft.com/en-us/azure/container-apps/sandboxes-snapshots-state-management) describes a policy on each sandbox that moves it between them:

- **Auto-suspend** stops a sandbox after an idle interval. The overview counts a sandbox as idle when it has no incoming traffic, no command execution, no interactive shell session and no file operations.
- **Suspend mode** decides what survives. Memory mode keeps the full state, including process memory. Disk mode keeps the disk only, and the VM starts fresh on resume.
- **Auto-delete** removes a sandbox once it has been stopped for a set period.

A **snapshot** is the deliberate version of the same idea: a point-in-time capture that you use as the source for new sandboxes. One documented use is to prepare an environment once and then start many sandboxes from it.

The documentation lists limits that are easy to miss:

- With a Data Disk volume attached, only Disk mode is supported. Memory snapshots are not available.
- A sandbox created from a snapshot takes the CPU, memory and disk size captured in it, and you cannot change them.
- Networking settings are not part of a snapshot. The [snapshots page](https://sandboxes.azure.com/docs/sandboxes/snapshots) says egress policies, ingress ports and virtual network integration must be set on every sandbox created from one.
- Snapshots belong to one sandbox group, and a group is a regional resource.
- A snapshot captures local state only. The lifecycle page warns that tokens and locks can expire while a sandbox is inactive, and that a sandbox created from a snapshot can repeat earlier commands.

## Egress control: the part built for agents

The feature that most separates Sandboxes from dynamic sessions is the egress proxy. The overview describes it as a proxy outside the sandbox that enforces the policy and injects secrets without exposing them to the code inside.

The [egress documentation](https://sandboxes.azure.com/docs/sandboxes/sandbox/egress) describes a policy as a default action, Allow or Deny, plus rules that match hosts. Wildcards such as `*.github.com` are supported, rules are evaluated in order, and the first match wins. The general availability announcement adds that rules can also match IP ranges.

Two capabilities matter for agent workloads:

- **Credential injection.** A transform rule adds a header to matching outbound requests, taking its value from a secret stored on the sandbox group. The proxy can also inject a managed identity token. The general availability announcement's point is that the agent gets access without ever holding the API key.
- **Audit.** Allowed and denied requests appear in a Network audit view in the portal, and the CLI can list egress decisions.

Now the caveat. The Sandboxes overview states that without a policy, outbound access is unrestricted. Egress policies are opt-in.

Dynamic sessions start from the opposite position. Their usage documentation says sessions are prevented from making outbound requests by default, and you loosen that at the pool level.

## Billing and limits

The [cost page](https://sandboxes.azure.com/docs/sandboxes/cost) for Sandboxes lists three meters: vCPU per core-second and memory per GiB-second while a sandbox runs, and storage per GiB for as long as it is kept. The Learn overview adds that a stopped sandbox incurs no compute charge. As of December 2026 the cost page marks storage billing as coming soon. It will cover custom disk images, snapshots (including those taken automatically when a sandbox stops) and volumes.

For dynamic sessions, the [billing documentation](https://learn.microsoft.com/en-us/azure/container-apps/billing) says a code interpreter session is charged from allocation to deallocation in increments of one hour. Custom container pools use the Dedicated plan and run on dedicated E16 instances, whose number follows the active and ready sessions in the pool.

Neither page offers a worked comparison, and this post does not attempt one. The shapes differ, though: one model charges per second and drops to zero compute when a sandbox stops, the other charges by the hour or for the pool's instances.

The overview's size tiers run from 0.25 cores with 0.5 GiB of memory up to 16 cores with 32 GiB. The default is 1 core with 2 GiB.

The [quotas page](https://sandboxes.azure.com/docs/sandboxes/limits) sets these defaults:

| Limit | Default |
| --- | --- |
| Concurrently active cores | 300 per region per subscription; stopped sandboxes do not count |
| API requests | 3,000 per minute per region per subscription; beyond that, requests can receive HTTP 429 |
| Sandboxes per group | 100,000, not changeable |

The overview talks about bursting to thousands of sandboxes. Against a 300-core default, that works out to 300 running sandboxes at the default size, so a larger fleet starts with a quota request through Azure support.

## What is generally available and what is not

The service is generally available. Several pieces around it are not, as of December 2026:

| Piece | Status in the sources |
| --- | --- |
| Python and TypeScript SDKs | Listed as shipping with the GA release in the Ignite roundup |
| .NET SDK `Microsoft.Azure.ContainerApps.Sandbox` | Sources differ: Microsoft Learn lists it, the GA announcement called it on the way, and the quickstart installs it with `--prerelease` |
| `aca` CLI | The quickstart shows it reporting version `1.0.0-preview.4` |
| Terraform provider | Preview |
| Connectors and triggers | Preview, according to the GA announcement |
| Storage billing | Coming soon |

Connectors matter if you also build on Power Platform. The [preview announcement](https://techcommunity.microsoft.com/blog/appsonazureblog/introducing-azure-container-apps-sandboxes-secure-infrastructure-for-agentic-wor/4524131) describes attaching a connector gateway to a sandbox group so that sandboxes can call external systems through the Model Context Protocol. It says the runtime is the one behind Logic Apps and Power Platform connectors.

For coding agents, the GA announcement lists public images named `copilot` and `claude`, prepared for GitHub Copilot CLI and Claude Code workflows.

## Which one to pick

For new work, the sources point to Sandboxes. The Learn overview says to consider them instead of dynamic sessions for new projects. The preview announcement was blunter: dynamic sessions continue to be supported, but "all new investment goes into Sandboxes".

Dynamic sessions still fit a narrower case. The [comparison page](https://sandboxes.azure.com/docs/sandboxes/dynamic-sessions-vs-sandboxes) in the Sandboxes documentation recommends them when a session identifier is enough to route related requests, the work can be short-lived, and you would rather not manage individual compute instances. None of the pages read for this post gives a retirement date, so an existing session pool that does its job is no emergency.

If you choose Sandboxes, the sources above point to four things to settle early:

1. **Set egress to deny by default** before any agent-written code runs, because policies are opt-in.
2. **Reapply network settings** on every sandbox created from a snapshot, because the snapshot does not carry them.
3. **Configure auto-delete.** Stopped sandboxes cost no compute today, but their snapshots are storage, and storage billing is announced.
4. **Check the quota and the preview list** against your plan: 300 active cores by default, and a .NET SDK, Terraform provider and connectors that are not yet generally available.

## Sources

- [Azure Container Apps Sandboxes overview](https://learn.microsoft.com/en-us/azure/container-apps/sandboxes-overview) — Microsoft Learn, November 2026
- [Sandbox lifecycle in Azure Container Apps Sandboxes](https://learn.microsoft.com/en-us/azure/container-apps/sandboxes-snapshots-state-management) — Microsoft Learn, September 2026
- [Dynamic sessions in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/sessions) — Microsoft Learn, April 2026
- [Use dynamic sessions in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/sessions-usage) — Microsoft Learn, May 2026
- [Billing in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/billing) — Microsoft Learn, March 2026
- [Azure Container Apps Sandboxes, Now Generally Available](https://techcommunity.microsoft.com/blog/appsonazureblog/azure-container-apps-sandboxes-now-generally-available/4559125) — Microsoft Apps on Azure Blog, September 2026
- [Introducing Azure Container Apps Sandboxes: Secure Infrastructure for Agentic Workloads](https://techcommunity.microsoft.com/blog/appsonazureblog/introducing-azure-container-apps-sandboxes-secure-infrastructure-for-agentic-wor/4524131) — Microsoft Apps on Azure Blog, June 2026
- [What's new in Azure Container Apps at Ignite'26](https://techcommunity.microsoft.com/blog/appsonazureblog/whats-new-in-azure-container-apps-at-ignite26/4573042) — Microsoft Apps on Azure Blog, November 2026
- [Azure Container Apps Sandboxes documentation](https://sandboxes.azure.com/docs/sandboxes/) — Microsoft, December 2026
- [Dynamic Sessions and Sandboxes](https://sandboxes.azure.com/docs/sandboxes/dynamic-sessions-vs-sandboxes) — Microsoft, December 2026
- [Control egress](https://sandboxes.azure.com/docs/sandboxes/sandbox/egress) — Microsoft, December 2026
- [Capture and restore snapshots](https://sandboxes.azure.com/docs/sandboxes/snapshots) — Microsoft, December 2026
- [Quotas and limits](https://sandboxes.azure.com/docs/sandboxes/limits) — Microsoft, December 2026
- [Cost](https://sandboxes.azure.com/docs/sandboxes/cost) — Microsoft, December 2026
- [CLI quickstart](https://sandboxes.azure.com/docs/sandboxes/quickstart/setup-cli) — Microsoft, December 2026
- [.NET SDK quickstart](https://sandboxes.azure.com/docs/sandboxes/quickstart/setup-dotnet-sdk) — Microsoft, December 2026

*This post was researched and drafted with Claude, and reviewed by me before publishing.*
