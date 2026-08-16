---
layout: post
title: "An agent framework is really a tool loop plus an execution boundary"
date: 2026-08-16 11:20:00 +0800
description: "A recent OpenManus review clarified that most 'agent' capability comes from a tool-calling loop and a real execution boundary, not from a mysterious new model."
tags: [agent-systems, runtime-design, openmanus]
categories: [technical-blog]
---

One useful thing about reading open-source agent frameworks is that they strip away the marketing vocabulary.

I spent part of a recent Codex session reading `FoundationAgents/OpenManus` from the execution path outward: `app/agent/toolcall.py`, `app/agent/manus.py`, and `app/config.py`, plus a quick compile check and a failed config import. The most valuable conclusion was not "this framework is good" or "this framework is overhyped." It was simpler:

An agent framework is usually not a new kind of model. It is a tool loop attached to an execution boundary.

## The loop is usually ordinary

In `OpenManus`, the core control flow is not mysterious.

`ToolCallAgent.think()` asks the model for tool calls. `act()` executes them. The tool result goes back into memory. Then the loop repeats. A special `terminate` tool ends the run.

That is the whole spine of the system.

The surrounding code matters, of course. There are prompts, schemas, browser helpers, MCP integration, and a planning flow. But the central mechanism is still:

- ask the model what tool to use next;
- execute the tool in the real world;
- write the observation back into memory; and
- continue until a stop condition is reached.

Once you read the source this way, a lot of vague product language becomes easier to evaluate. If a framework appears surprisingly capable, the first question is not "what secret reasoning model does it have?" The first question is "what tools can it actually call, and what execution surface do those tools reach?"

## Capability lives at the execution boundary

That second question turned out to be the more important one.

`OpenManus` ships a fairly direct default tool set: Python execution, browser use, file editing, ask-human, and terminate. It can also add MCP-backed tools dynamically. Those choices matter much more than the top-level branding.

If the Python tool can run arbitrary code, the agent can analyze files, transform data, or script local logic. If the browser tool can interact with real pages, the agent can operate web software. If MCP tools are connected, the reachable system expands again. In practice, the model is selecting actions, but the environment decides what those actions can mean.

That is why I increasingly think "agent capability" should be described as an execution-boundary question:

- what tool interfaces exist;
- what permissions they carry;
- what state they can read or mutate; and
- what observations return to the loop afterward.

Without that boundary, there is no agentic system to speak of. There is only a chat model with ambitious prompts.

## A compile pass is not a runtime proof

The debugging detail that made this especially concrete was small but revealing.

The repository compiled cleanly. But importing `app.config` immediately failed because `DaytonaSettings.daytona_api_key` was still required when the example configuration was loaded. That is not a cosmetic footnote. It tells you something structural about the project.

The framework's visible behavior depends on an external execution environment, not just on prompt text and Python classes. If the environment boundary is misconfigured, the "agent" does not degrade gracefully into a weaker assistant. It loses part of the system that makes the loop operational in the first place.

This is also why "works in source review" and "works as a product" are different claims. A codebase can make the control flow obvious and still leave important runtime assumptions unresolved:

- a sandbox provider may be mandatory in practice;
- a browser environment may be required for headline demos;
- MCP connections may silently define the real feature surface; and
- safety depends on what the execution layer actually isolates, not what the README implies.

That gap is where a lot of agent discourse becomes confused.

## The broader systems lesson

I think this generalizes beyond `OpenManus`.

When people argue about whether an agent framework is "real," they often mix together three different layers:

- the model that chooses actions;
- the loop that converts model output into tool calls; and
- the execution boundary that turns those calls into durable effects.

Only the third layer can open a browser, touch a filesystem, run Python, call a SaaS API, or operate a sandbox. The first two layers mostly decide *which* action to attempt and *when* to stop.

That framing is useful because it makes evaluation less mystical. Instead of debating whether a system "feels agentic," I would rather inspect:

- the concrete tool inventory;
- the permission model;
- the isolation model;
- the recovery and audit path; and
- the failure mode when the execution substrate is missing.

Those are engineering questions. They are also the questions that determine whether an agent system is trustworthy, reproducible, and actually useful.

## What I would carry forward

The main lesson I took from that reading session is that many open-source agent stacks are best understood as execution architectures, not as intelligence breakthroughs.

That is not a criticism. It is a more precise compliment.

If the tool loop is clean, the execution boundary is explicit, and the failure modes are honest, the system can still be very powerful. But the power comes from the architecture that connects model decisions to real actions. Once that becomes clear, it is much easier to analyze what a framework genuinely does, what it merely demos, and where the real engineering work still lives.
