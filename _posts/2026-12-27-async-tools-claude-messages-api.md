---
layout: single
title: "Async tools in the Claude API: how late tool results work"
date: 2026-12-27 00:00:00 -0500
last_modified_at: 2026-12-27 00:00:00 -0500
categories: [AI Development]
tags: [AI, Claude API, Claude Code, MCP, Agents, Tool Use]
toc: true
excerpt: "How async tools let Claude keep working while a slow tool runs, what your application has to manage, and how they differ from MCP Tasks."
---

Tool use in the Claude API is a strict loop. Claude asks for a tool, your code runs it, and nothing else happens until the result goes back. That suits a lookup that takes a second. It suits a long test run far less, because the whole conversation waits with it.

On December 9, 2026, Anthropic [announced async tools](https://claude.com/resources/articles/async-tools) as generally available in the Messages API. Your application can tell Claude that a result will arrive later, and Claude keeps working in the meantime.

This post covers how the mechanism works, what your application has to manage, the documented limits, and three features that sound similar. It is written from the documentation as of December 2026, and the snippets were not run.

**TL;DR:** With async tools, your application answers a slow custom tool call at once with a `tool_result` marked `status: "running"`, then sends the real result in a later message. Claude carries on with other work and calls a `wait` tool when it has nothing left to do. The API stores nothing about the running call, so your code tracks it, times it out and closes it. Use it for tools that take minutes while Claude has other work; for quick tools the ordinary loop is simpler.
{: .notice--info}

## Why one slow tool blocks everything

In the ordinary loop, Claude stops with `stop_reason: "tool_use"`, your application runs each tool, and the rules for [handling tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) say each result must immediately follow its call.

The [async tools overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) spells out the consequence: until a slow tool returns, Claude gets no results at all, including those of quicker tools called in the same response. The announcement's example is a 20-minute test suite. With async tools, Claude writes unrelated release notes while it runs.

## How an async call works

Nothing in a tool's definition marks it as async. According to [Make tool calls async](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async), your application decides call by call:

1. Claude calls one of your custom tools, as usual.
2. Your application starts the work and answers at once with a `tool_result` whose `status` is `"running"`.
3. Claude continues. It can call other tools, tell the user what is happening and answer the user's next message.
4. When the work finishes, your application sends another `tool_result` with the same `tool_use_id` in a later `user` message. The docs call this a **late result**.

The first answer has this documented shape, with `content` wording of your own:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "status": "running",
  "content": "Started job 12. It is still running."
}
```

The docs recommend keeping it short and including an identifier such as a job ID. `status` can also be `completed` or `failed`. A result with neither `status` nor `is_error` counts as completed, and a block cannot carry both.

### The wait tool

Your request must also declare a **wait tool** next to your own tools:

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

Claude calls `wait` when it has nothing else to do or say until a result arrives. Your application leaves that call unanswered until a result is ready, the user sends a message, or the time limit passes.

Two details matter. `max_wait_seconds` is optional and accepts 1 to 86400, and the API passes it to Claude without enforcing it. Any request whose messages contain a running or late result must include the wait tool, even after every call has ended, or the API returns a 400 error listed in the [error reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors).

## What your application has to manage

The overview states that the API keeps no connection open during a wait, measures no timeout and does not report which calls are running. Running the work, tracking open calls and delivering each result are your application's job.

The docs turn that into rules:

- **Do not stop at `end_turn`.** Claude can end its turn while a call is still running. A loop that exits there never delivers the result.
- **Order results correctly.** Two results for the same call need a response from Claude between them, and `tool_result` blocks come before any text.
- **Batch progress updates.** A late result can itself be `running`. Each one costs a request and a response, per [Manage async tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls).
- **Close every call.** The API never requires a call to end, but Claude may then wait for a result that never comes. A `failed` result ends the call. Stopping the actual work is up to your code.
- **Make repeat calls safe.** In rare cases Claude calls the same tool again and does not use the late result.

The async pages state no separate price but document three costs. The API adds short text of its own to running and late results, which counts toward input tokens. A late result usually needs one more request and response. And a wait that outlasts the prompt cache lifetime [loses the cache](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features).

## Limits and availability

As of December 2026:

| Area | What the sources say |
| --- | --- |
| Models | Claude Opus 4.8 and newer, per the announcement |
| Platforms | Claude Platform, Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud, Microsoft Foundry |
| Eligible calls | Only custom tools the request defines. Not server tools, MCP connector tools, Anthropic-schema tools such as bash, or programmatic tool calls |
| Not available with | Batch processing, the SDK tool runner, on-demand compaction |
| Time limits | None enforced by the API, and no stated cap on concurrent running calls |
| Data handling | Eligible for zero data retention, with restrictions. Not HIPAA eligible |

Two gaps are worth knowing. The docs list models per platform, and some of those lists are narrower than the announcement's statement, so check yours. And none of the async tools pages mentions streaming responses, so how the two combine is not covered there.

## Late results and safety

Anthropic's page on [handling async tool output safely](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely) names two risks.

A result can arrive long after its call, which raises the chance that injected text in another tool's output passes for the result Claude is waiting for. The page is blunt: "The API can't prevent this, so plan for it."

Claude also keeps working while a call runs, so it may call a risky tool before an approval has finished. The guidance is to enforce gates for deploys, refunds and payments in your own code. A `user` message that contains only late results was not written by the user and should not count as approval.

## Three neighbours that are easy to confuse with it

Three other features also deal with slow tool calls. They differ in who decides that a result comes later and where the waiting state lives.

| Mechanism | Who decides | Where the waiting state lives | Status in December 2026 |
| --- | --- | --- | --- |
| Async tools, Messages API | Your application, per call | Your application's `messages` | Generally available |
| Async tools, Managed Agents | You, once per session | Anthropic's servers | Beta |
| Deferred tool call, Claude Code | A `PreToolUse` hook | The saved session on disk | Documented for `-p` runs |
| MCP Tasks | The MCP server, per request | The MCP server | Beta extension |

### Managed Agents: Anthropic runs the loop

In Claude Managed Agents, which is in beta, [async tools](https://platform.claude.com/docs/en/managed-agents/async-tools) are a session setting: you set `async_tools` to `{"type": "enabled"}` when you [create the session](https://platform.claude.com/docs/en/managed-agents/async-tools-run). The agent then stops calling tools directly. It writes short scripts that call them, and Anthropic's servers run the scripts. The docs point people who run their own tool loop back to the Messages API version.

### Claude Code: deferring a tool call

A `PreToolUse` hook can [defer a tool call](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later). It returns `permissionDecision: "defer"`, the tool does not run, and the turn ends with `stop_reason: "tool_deferred"`. This requires non-interactive mode with the `-p` flag, and the caller resumes the saved session later. The tool has not started and the turn has ended, so this is pause and resume, not concurrency.

### MCP Tasks: the server decides

[MCP Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) is an official MCP extension, listed at the Beta stage on the [extensions overview](https://modelcontextprotocol.io/extensions/overview). The MCP server decides, per request, to answer a `tools/call` with a task handle instead of a result. The MCP client then polls `tasks/get` until the task is `completed`, `failed` or `cancelled`, as [SEP-2663](https://modelcontextprotocol.io/seps/2663-tasks-extension) specifies.

That is a contract between an MCP client and an MCP server. Beyond allowing a status message to be shown to the user or model, those pages do not say what a host should tell the model while a task runs. Async tools sit on the other layer, between your application and the model, and in the Messages API an MCP connector tool call cannot be async.

If your tools reach Claude through an MCP server in Claude Code, as in the [Canvas Authoring MCP setup]({% post_url 2026-06-11-canvas-apps-claude-code-mcp-tutorial %}) covered earlier on this blog, you do not write the tool loop yourself. A slow call is then handled by Claude Code and that server.

## When to use it, and when not

Async tools fit a narrow case well, when all of these hold:

- A custom tool takes minutes, which is the case the docs name.
- Claude has other useful work during the wait, a condition the announcement states itself.
- You run your own tool loop and are prepared to keep state for open calls.

Stay with the ordinary loop when the tool returns in seconds: the docs say a late result usually costs an extra request and response. Async tools are not an option if you depend on Batch processing, the SDK tool runner or a HIPAA-configured organization. If you would rather not own the loop, Managed Agents is the documented alternative, though it is beta and works differently.

Two things to watch:

- **Bookkeeping is the real cost.** The mechanism is one field and one tool. The rules around it are where an implementation can go wrong: the error reference lists 400 errors for results sent in the wrong place, twice, or after a call ended.
- **Keep approvals in code.** The docs say the API cannot stop injected text from posing as a late result.

## Sources

Documentation pages show no publication date. For those, the month is when the page was read.

- [Keep agents working while they wait for tools](https://claude.com/resources/articles/async-tools) — Anthropic, December 2026
- [Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) — Anthropic, December 2026
- [Make tool calls async](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async) — Anthropic, December 2026
- [Manage async tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls) — Anthropic, December 2026
- [Async tools with other features](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features) — Anthropic, December 2026
- [Async tool errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors) — Anthropic, December 2026
- [Handle async tool output safely](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely) — Anthropic, December 2026
- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) — Anthropic, December 2026
- [Async tools in Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/async-tools) — Anthropic, December 2026
- [Run a session with async tools](https://platform.claude.com/docs/en/managed-agents/async-tools-run) — Anthropic, December 2026
- [Hooks reference](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later) — Anthropic, December 2026
- [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) — Model Context Protocol, December 2026
- [Extensions Overview](https://modelcontextprotocol.io/extensions/overview) — Model Context Protocol, December 2026
- [SEP-2663: Tasks Extension](https://modelcontextprotocol.io/seps/2663-tasks-extension) — Model Context Protocol, April 2026

*This post was researched and drafted with Claude, and reviewed by me before publishing.*
