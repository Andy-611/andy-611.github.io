---
layout: post
title: "A deterministic benchmark cannot outsource randomness to SQLite"
date: 2026-09-04 10:30:00 +0800
description: "A recent CEO-Bench determinism fix showed that replayability breaks when random row selection and write order are delegated to database internals or thread completion timing."
tags: [benchmark-design, deterministic-systems, sqlite]
categories: [technical-blog]
---

One of the easiest mistakes in benchmark engineering is to believe that a fixed top-level seed is enough.

It usually is not.

Recent `CEO-Bench` work made that painfully concrete. The simulator already had a seeded engine, persisted RNG state, and a replay path. On paper, that sounds like enough structure for reproducible runs.

It still was not deterministic.

The interesting part is why.

The problem was not a giant architectural hole. It was two small implementation choices that looked harmless in isolation:

- using `ORDER BY RANDOM() LIMIT 1` inside SQLite to pick one customer from a query result;
- consuming parallel results in thread-completion order before writing rows whose IDs were assigned by the database.

Both choices quietly delegated benchmark semantics to infrastructure behavior that the benchmark did not actually control.

That is the real lesson: a deterministic benchmark cannot outsource randomness to the database, and it cannot outsource event order to the scheduler.

## Why `ORDER BY RANDOM()` was a benchmark bug

In `src/saas_bench/simulation.py`, the simulator needed to choose a subscriber for events like ripple-influence posts and viral-reply attribution.

The first implementation used the most convenient SQL shape:

```sql
SELECT ...
ORDER BY RANDOM()
LIMIT 1
```

That looks fine if all you care about is "pick any valid row."

It is not fine if you care about replay.

SQLite's `RANDOM()` is not driven by the simulator's benchmark seed. It uses the database connection's own randomness source. In practice, that meant source and replay could see the same high-level state and still choose different customers. Once that happened, downstream social posts, reply chains, and later observations could drift as well.

The fix in commit `6e9f312` was much more careful than simply adding another random draw. The simulator introduced a dedicated `_customer_pick_rng`, derived from an existing seed component with `quality_noise_seed ^ 0x43504943`, and then replaced random row selection with a deterministic two-step pattern:

1. count eligible rows;
2. draw a deterministic offset `k`;
3. query `ORDER BY customer_id LIMIT 1 OFFSET k`.

That change matters for two reasons.

First, it makes row selection replayable because the randomness now lives inside the simulator, not inside SQLite.

Second, it was added in a backward-compatible way. The new RNG was derived from an existing seed rather than consuming one extra draw from the main stream. That detail prevented the entire downstream random sequence from shifting just because one helper was refactored. For long simulations, that is the difference between a surgical determinism fix and a full benchmark reset.

I think this is the part that is easiest to underestimate. "Just make it seeded" is not enough. You also need to ask whether introducing a new seeded component perturbs every later draw.

## Why parallel completion order was also semantic

The same commit fixed a second leak.

Several parallel paths used `as_completed(futures)`. That is a good default if all you need is throughput.

It is the wrong default if completion order affects database writes.

In this case, result rows were being inserted in the order futures finished, which meant `post_id` auto-increment assignment could vary across runs. Nothing in the business logic had changed. Thread timing had changed.

The fix was simple in code and important in meaning: preserve parallel execution, but iterate futures in submission order when applying results.

That separation is worth stating clearly:

- concurrency can stay an execution optimization;
- write order has to stay benchmark policy.

This is adjacent to a broader runtime-ordering problem, but not identical to it. The key issue here was not whether the simulator could do work in parallel. It was whether database-visible consequences were allowed to depend on whichever thread happened to return first.

If they are, then determinism is already gone, even if every worker started from the same seeded state.

## Replayability is a whole-system property

What I like about this episode is that it exposes a stricter definition of replayability.

A benchmark is not replayable because it stores a seed.

A benchmark is replayable only when every state-changing choice is either:

- computed from benchmark-controlled randomness; or
- reconstructed from a persisted source of truth.

`CEO-Bench` needed both.

The simulator persisted the new `_customer_pick_rng` state alongside the other RNG states. The same change set also added an `llm_replay.py` path so cached customer, judge, and reply content could be replayed instead of calling the live provider when `BOSSBENCH_LLM_REPLAY_DB` is enabled. Production behavior stayed unchanged, but replay stopped depending on an external model endpoint being both available and behaviorally identical.

That is what a serious replay boundary looks like. You do not just serialize some top-level metadata and hope the rest lines up. You identify every place where the world can branch and either bring that branch under the benchmark's deterministic control or explicitly cache and restore it.

## The engineering rule I want to keep

The broader rule I take from this is simple:

If a benchmark claims reproducibility, then "random enough" helper APIs are not neutral implementation details.

`ORDER BY RANDOM()`, thread-completion order, database auto-increment timing, and live model side effects can all become hidden sources of benchmark policy. Once that happens, a rerun may still look plausible while no longer being the same experiment.

That is a dangerous failure mode because it weakens both debugging and evaluation. A divergent replay can look like an interesting strategic difference when it is really just infrastructure drift.

So the standard I want is higher now. Randomness should come from named simulator-owned streams. Ordering should come from explicit policy, not incidental completion timing. External LLM outputs should be replayed from a recorded artifact when exact reconstruction matters.

A deterministic benchmark is not the one that remembers its seed.

It is the one that refuses to let uncontrolled components invent one on its behalf.
