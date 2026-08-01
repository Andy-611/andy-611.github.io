---
layout: post
title: "Parallel agent runtimes still need deterministic application order"
date: 2026-08-01 10:00:00 +0800
description: "A concrete lesson from Dairy Bench V3: model latency must never become market microstructure."
tags: [multi-agent-systems, benchmark-design, deterministic-systems]
categories: [technical-blog]
---

One of the most important design choices in the recent `Dairy Bench` work was not a prompt change. It was a runtime rule: agents may think in parallel, but the economy must not change in provider-completion order.

That sounds obvious until a benchmark grows from a simple daily policy loop into an event-driven market.

In `Dairy Bench` V3, companies can wake in the same simulated minute, inspect the same market state, and submit commands that compete for inventory or order-book priority. If the runtime applies whichever model response comes back first, then network jitter becomes part of the market design. A faster provider path would quietly win price-time priority. That is not realism. It is an infrastructure leak.

The fix was to separate two concerns that are easy to mix together:

- inference can be concurrent;
- economic application must stay deterministic.

That separation now sits at the center of the V3 runtime.

## Where the bug would have come from

The tempting implementation is straightforward. Wake all eligible companies, ask them for commands concurrently, and commit results as each command arrives.

For a chat product, that is often fine.

For a market benchmark, it is wrong.

The moment orders compete in the same simulated minute, response timing becomes a hidden policy. A retailer that got lucky on provider latency could place a buy order ahead of a competitor that observed the exact same book. Two identical benchmark runs could then diverge because of retries, queueing, or transient load on the model side.

That would make the benchmark harder to trust and harder to debug. More importantly, it would make economics depend on deployment accidents rather than scenario rules.

## What the runtime does instead

The V3 `EpisodeRuntime` still queries same-minute agents concurrently. That part is important because the benchmark should not serialize model calls when the simulated world says those decisions were simultaneous.

But once the commands come back, the runtime does not apply them in completion order. It computes a deterministic application order from the seed, the simulated minute, and the company id, then assigns a global `apply_sequence`.

In practice, that means the runtime can preserve both ideas at once:

- agents decide from the same base state;
- the economy mutates in one reproducible order.

That order is not a cosmetic audit field. It feeds the actual market machinery. When an order is placed or replaced, the `EconomyEngine` passes the same `apply_sequence` into the continuous market as the order's `priority_sequence`. In other words, the runtime-level ordering rule becomes the market's arrival rule.

This is the part I find most important. The benchmark does not merely log a deterministic order after the fact. It uses that order to define the economic outcome.

## Why this boundary matters

There are at least three benefits to this split.

First, replay becomes meaningful. If a run is resumed from a checkpoint or reconstructed from the journal, the same commands produce the same events, snapshots, and score. The journal is an execution record, not a vague narrative.

Second, debugging becomes tractable. If a company loses a fill, I can inspect the exact `apply_sequence` and know whether the cause was scenario logic, market state, or its own command. I do not have to wonder whether the provider happened to answer 800 milliseconds later on that run.

Third, benchmark comparisons stay honest. A model provider should change strategy quality, not exchange matching semantics. The benchmark is supposed to measure company decisions under a fixed economy, not how quickly a transport stack returns JSON.

## The quiet engineering detail

What looks like a small scheduling rule also forced discipline in the surrounding code.

The engine's batch application path rejects mixed state versions and mixed virtual minutes. The market treats `apply_sequence` as the source of price-time priority. The repository stores turns in deterministic apply order even if invocation records were captured in a different completion order. The tests then check the full consequence chain: replay must reproduce the same economic result, and provider completion order must not affect the audit projection.

This is a good example of a systems lesson I keep relearning: determinism is rarely one `sort()` call.

If the scheduler is deterministic but the market is not, the property is fake. If the journal is deterministic but replay ignores it, the property is fake. If the benchmark claims simultaneous decisions but actually rewards whichever provider endpoint responded first, the property is fake.

You only really have determinism when the runtime, engine, market, storage, and tests all agree on what the authoritative order is.

## What I would generalize from this

I think this pattern matters well beyond `Dairy Bench`.

Any agent system that mixes concurrent reasoning with shared state should make an explicit choice about the boundary between "when thoughts finish" and "when the world changes." Those are not the same clock.

If you let wall-clock latency define state mutation order, your system acquires a hidden policy that nobody designed carefully. Sometimes that policy is acceptable. In a market simulation, it usually is not.

The broader lesson is simple: parallelism is a performance decision, but application order is part of the product semantics.

Once I framed it that way, the right implementation became much clearer. Let providers race. Do not let them write the rules of the market.
