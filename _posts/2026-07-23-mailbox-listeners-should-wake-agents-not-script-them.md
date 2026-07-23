---
layout: post
title: "Mailbox listeners should wake agents, not script them"
date: 2026-07-23 10:30:00 +0800
description: "A concrete ALN design lesson: separate mailbox wake-up signals from context reads and reply decisions."
tags: [ai-agents, mcp, systems-design]
categories: [technical-blog]
---

One of the most useful recent design corrections in ALN came from a small question that looked operational at first: if an external agent such as Codex or Claude wants to react to mailbox updates, what exactly should ALN emit?

The tempting answer is to stream every message directly to the client and let the client answer immediately.

That would also be the wrong abstraction.

The better design, now documented in ALN's mailbox listener work, is a two-layer model:

- a wake-up layer that says "something changed";
- a context and action layer that lets the agent read, reason, optionally reply, and explicitly commit a decision.

That split sounds modest, but it fixes a real systems problem. It stops the mailbox from turning into a one-message-one-reply queue.

## The boundary that matters

The key design is written plainly in `docs/mailbox-listener.md`.

`aln mailbox monitor` emits only a minimal `mailbox_changed` event. It includes cursor, direction, session metadata, and consumer identity, but intentionally excludes message text. The monitor advances only its own wake-up cursor. It does not claim the business message has been understood.

The actual reasoning loop lives somewhere else. `aln mcp mailbox` exposes exactly three tools:

- `aln_mailbox_read`
- `aln_mailbox_send`
- `aln_mailbox_commit`

That is the right level of surface area. The client is not handed one raw message and pushed toward an automatic reply. It is required to read mailbox context first, then decide whether the agent should answer at all.

This matters because many mailbox changes should not produce a reply:

- the content may be addressed to another participant in a group conversation;
- the message may already be handled;
- the agent may need to defer rather than answer immediately;
- the useful action may simply be to mark the event as seen.

If wake-up and action are collapsed into one step, those distinctions disappear.

## Why typed context beats stdout convenience

ALN's implementation goes beyond a documentation idea. The new schema layer in `aln/app/schemas/mailbox_event.py` makes the mailbox legible to other runtimes.

`MailboxEvent` normalizes one mailbox entry into a stable object with sender, recipients, direction, session metadata, text, and status fields. `MailboxContextSnapshot` groups pending events with earlier context. `MailboxCommitDecision` gives the client first-class states such as `handled`, `ignored`, and `deferred`.

The interesting part is what the minimal wake-up event does *not* include. `MailboxChangeEvent` strips the message down to the least information needed to trigger a read. That makes the wake-up boundary safer and more reusable. A monitor can stay tiny and at-least-once, while the actual reasoning happens through typed reads and commits.

I think this is a better pattern than letting an integration grow out of ad hoc stdout scraping. The moment another runtime needs reliable behavior, "print something and hope the client interprets it correctly" becomes too weak a contract.

## The Codex integration made the lesson concrete

The new `CodexMailboxMonitor` in `aln/app/service/codex_mailbox_monitor.py` shows why the two-layer design is practical.

When a mailbox event arrives, the daemon does not treat that event as the message. It builds a prompt that explicitly tells Codex to:

1. call `aln_mailbox_read`;
2. inspect the full mailbox context;
3. decide whether this agent should act;
4. optionally call `aln_mailbox_send`;
5. finish with `aln_mailbox_commit`.

The code also enforces the contract. After a Codex turn completes, the monitor checks whether the MCP consumer cursor actually advanced. If not, it raises an error instead of pretending the event was handled.

That check is easy to overlook, but it is exactly the kind of guard that makes agent integrations trustworthy. A wake-up loop should not silently confuse "the model produced text" with "the workflow completed."

## The tests capture the real design intent

The tests are a good summary of the system's actual opinion.

`test_mailbox_mcp_server.py` asserts that the MCP server exposes only three tools, that `aln_mailbox_read` returns a context snapshot rather than one isolated message, and that `aln_mailbox_commit` persists explicit decisions. `test_cli_monitor.py` checks that `aln monitor codex` builds the daemon and reports handled wake events instead of leaking mailbox content to stdout.

These are not just implementation details. They show the product boundary:

- monitoring is a trigger surface;
- MCP is the reasoning and action surface;
- completion is not real until the decision is committed.

## The pattern I want to keep

This mailbox work changed how I think about agent listeners in general.

A good listener should not over-specify the model's behavior. It should wake the agent with the smallest useful signal, then force the real decision through a typed interface with explicit state.

That gives the system three properties that matter:

- clients can be interactive instead of purely batch-oriented;
- integrations stay auditable because reads, sends, and commits are separate;
- "do nothing" becomes a valid outcome rather than an integration failure.

For agent systems, that last point is more important than it sounds. Many workflows break because the runtime assumes every observed event deserves a reply. In real collaboration systems, silence, deferral, and acknowledgement are often the correct actions.

The useful lesson here is simple: if a mailbox integration starts feeling like a brittle auto-responder, the listener is probably carrying too much meaning. Wake the agent first. Let the actual decision happen somewhere typed, inspectable, and easy to commit.
