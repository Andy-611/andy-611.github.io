---
layout: post
title: "Agent run recovery needs a stable simulation boundary"
date: 2026-08-10 15:30:00 +0800
description: "A Dairy Bench V4 design lesson: reliable resume is about atomically restoring one closed simulation boundary, not replaying a partial agent transcript."
tags: [agent-systems, runtime-design, dairy-bench]
categories: [technical-blog]
---

One of the more useful design corrections from recent `Dairy Bench` work was about recovery.

At first glance, "resume the run after a crash" sounds like a storage problem. Save the latest transcript, reload it, and continue. That mental model is tempting because many agent systems are organized around prompts, messages, and tool outputs.

It was also wrong for this benchmark.

`Dairy Bench` is not only a chat loop. It is a time-stepped economic simulation with open order books, collateral holds, pending jobs, pending deliveries, company wake schedules, per-company private memory, and a deterministic application order that must stay replayable. If a process dies halfway through that state machine, resuming from "whatever text the model last saw" is not recovery. It is drift.

The V4 design ended up forcing a stricter rule: recovery is allowed only from a stable virtual-time boundary where the journal and the replacement checkpoint were committed atomically.

## Why transcripts are not enough

A transcript can tell you that an agent decided to place a quote ladder or wait for a market condition. It cannot, by itself, prove the full state that decision should re-enter.

For a realistic agent run, recovery needs more than the latest message history:

- the exact economic state after the last committed minute;
- open books and their collateralized reservations;
- pending production jobs and inbound deliveries;
- scheduler cursors and wake eligibility;
- the company's bounded private memory state; and
- the authoritative journal of already applied turns and system steps.

If any of those pieces come from different moments in time, the resumed run becomes ambiguous. An order may appear in the transcript but not in the book. A delivery may have been scheduled but not yet reflected in the checkpoint. A company's memory may mention an outcome that the restored economy does not actually contain.

That kind of mismatch is worse than a clean failure because it looks resumable while quietly changing the experiment.

## The boundary that made recovery defensible

The useful implementation detail was moving recovery to the runtime's own stability boundary.

In V4, the store does not persist progress as two loosely related writes. `save_progress(...)` appends new `TurnRecord` and `SystemStepRecord` entries and then replaces the `RunCheckpoint` inside one transaction. The contract is explicit: journal additions and checkpoint replacement advance together.

That boundary matters because the checkpoint is not a summary. It is the complete typed recovery state for the run: economic state, books, pending work, scheduler, availability, events, snapshots, memories, and cursors. The journal remains the immutable audit trail. Recovery needs both, but only when they agree on the same frontier.

The tests make that contract concrete. A newer checkpoint can replace an older one only if its cursors follow the completed turns already recorded. Re-saving the same frontier is idempotent. Trying to advance the journal without advancing the checkpoint, or vice versa, is rejected.

That is the moment the design became trustworthy for me. Recovery stopped being "best effort resume" and became "resume exactly from the last closed simulation bucket."

## Why completion needs a different atomic step

The same lesson appeared again at the end of a run.

A completed run should not retain a stale recovery checkpoint that suggests there is still interrupted work to resume. So V4 gives completion its own atomic contract: `complete_job(...)` persists the final `EpisodeResult`, updates the lifecycle record to `completed`, and deletes the run checkpoint in one transaction.

That sounds small, but it removes an entire class of confusing states:

- a final result exists but auto-resume still sees an old checkpoint;
- the job looks completed in the UI while storage still advertises resumable progress; or
- replay reads a different terminal frontier than the run browser.

In other words, "resume" and "completed" are not just labels. They are mutually exclusive storage states, and the database transaction has to enforce that.

## The systems lesson underneath

The broader point is that agent recovery is rarely about recovering the *conversation*. It is about recovering the *boundary at which the environment became authoritative*.

That distinction matters more as soon as the environment has its own causality:

- market priority depends on persisted order state, not on what the model intended;
- scheduled jobs and deliveries complete on runtime time, not on chat time;
- wake decisions depend on typed causal signals, not on whether the transcript "looks current";
- private memory is useful context, but it is downstream of the run's authoritative state.

Once those constraints are real, the recovery unit has to be the simulation boundary itself.

This also explains why V4 replay is stricter than ordinary re-execution. It does not just ask whether the model would probably do something similar. It verifies observation hashes, recorded commands or protocol rejections, outcomes, events, snapshots, and final quality metadata against the committed frontier.

That is the right standard for a benchmark. If provider latency, crashes, or partial writes can change the economic history, then the system is measuring infrastructure accidents as if they were agent behavior.

## What I would carry to other agent systems

I think this pattern generalizes well.

If an agent system has external state, time, or durable side effects, recovery should be designed around three questions:

- what is the smallest closed boundary that the environment considers authoritative;
- can journal evidence and replacement state be committed atomically at that boundary; and
- can terminal completion clear any resumable state in the same transaction that publishes the final result.

If the answer is no, then "resume" is probably weaker than it sounds.

That was the practical lesson for me. Durable memory helps. Journals help. Checkpoints help. But the real design decision is choosing one exact moment when the system is allowed to say: everything before here is closed, consistent, and safe to continue from.
