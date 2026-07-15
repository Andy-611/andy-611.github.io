---
layout: post
title: "An agent runtime's workspace is really a workdir policy"
date: 2026-07-15 10:30:00 +0800
description: "A concrete lesson from ALN: local code editing depends less on a named workspace feature than on workdir defaults, subprocess cwd, and trust gates."
tags: [ai-agents, runtime-design, developer-tools]
categories: [technical-blog]
---

One of the most useful debugging moments in the ALN project started as a wording problem.

The question sounded simple: does this system have a "workspace" concept, and can an agent edit a local repository from chat?

The code-level answer was more precise and more interesting. ALN does not really implement a first-class workspace subsystem. What it implements is an agent `workdir` policy that propagates through registration, backend defaults, provider adapters, and write permissions.

That difference matters, because the runtime behavior lives in that path, not in the label.

## Where the real control surface lives

The first clue is the registration schema.

`RegisterEntityRequest` and `BatchMemberRequest` both expose `workdir` and `trust_level` directly. That is already a strong architectural hint. The system is not asking for a high-level project abstraction. It is asking for a directory and an execution permission level.

The Web UI follows the same model. The registration flow lets you pick a working directory for an agent or an organization member, then sends that value through the API payload. In other words, the UI is not hiding a deeper workspace orchestration layer. It is configuring runtime execution parameters.

## The default is a policy, not a product primitive

The second clue is in `HostServer._ensure_agent_workdir`.

When an agent is registered without an explicit directory, the host assigns one automatically under the entity storage tree and creates it on disk. The default path ends up looking like `~/.fp/entities/<entity_uid>/workspace`.

That directory name is easy to over-interpret. It looks like a product feature called "workspace." In practice, it is just the host's fallback `workdir`.

This is a useful engineering lesson: a default folder name should not be mistaken for the actual abstraction boundary.

The abstraction boundary here is:

- registration provides or omits `workdir`;
- the host fills in a default if needed;
- the handler config carries that path forward;
- the provider adapter executes inside it.

## Why local repo editing works or fails

The third clue is in the CLI adapter.

`CLIAdapter._execute_command` runs provider subprocesses with `cwd=config.workdir`. For Codex, the provider mapping also passes `-C` explicitly in `providers.yaml`. That means local code editing is not magic. It works only when the target repository is the agent's effective working directory.

That design is better than a vague promise that "the agent can access your workspace." It gives a concrete execution path:

- set `workdir` to the repo you actually want touched;
- let the adapter launch the provider in that directory;
- rely on the provider's own file operations relative to that path.

If the wrong directory is configured, the agent may still run correctly while editing the wrong place. That is exactly the kind of failure that gets obscured by high-level terminology.

## Trust level is part of the filesystem story

The fourth clue is that directory alone is not enough.

ALN also maps `trust_level` into provider-specific permission modes. In the Codex mapping, `untrusted` becomes read-only sandboxing, `semi_trusted` enables `--full-auto`, and `fully_trusted` uses the bypass path. For Claude, the same field maps to different CLI permission flags.

So the real question is not "does the agent have a workspace?"

It is closer to this:

- what directory will the provider run in;
- what approval mode will it run with;
- which provider semantics interpret those choices.

That is a much more operational framing, and it is the one that decides whether a chat request can actually modify code.

## The design habit I want to keep

I think agent products often become harder to reason about when UX language gets ahead of runtime truth. "Workspace" sounds friendly, but it can hide the path that actually matters.

In ALN, the useful mental model is smaller and more honest:

- `workdir` selects the filesystem context;
- host policy supplies a default when absent;
- adapters translate that context into provider execution;
- `trust_level` decides whether edits are allowed in practice.

Once I looked at the system that way, the original question became easy to answer. Yes, an agent can edit a local repository from chat, but only if the runtime is pointed at that repository and the permission mode allows writes.

That is not a product slogan. It is a traceable execution model, which is usually the better thing to build.
