---
layout: post
title: "A renewal price is a contract, not a fresh lookup"
date: 2026-08-28 10:30:00 +0800
description: "A recent CEO-Bench billing fix turned into a clearer design rule: re-evaluation may lower a renewal price, but it should not silently rewrite a stored customer contract upward."
tags: [benchmark-design, billing-systems, agent-systems]
categories: [technical-blog]
---

One of the most useful engineering stories from recent CEO-Bench work had nothing to do with prompting. It came from a billing bug.

The benchmark simulates SaaS companies run by agents. Customers subscribe, renew, churn, negotiate, and react to price changes over time. That makes billing logic more than bookkeeping. It is part of the environment contract. If the environment charges the wrong amount, the benchmark is no longer measuring strategy. It is measuring a broken simulator.

The concrete issue was subtle. For small customers who stayed on the same plan, the renewal path evaluated the current plan against the latest configured list price. That is reasonable for decision-making. The mistake was to let that same lookup overwrite the amount the customer was actually billed.

At first glance, that behavior sounds tidy: evaluate at the current price, bill at the current price, keep everything aligned. In practice, it destroys an important invariant.

## The invariant was historical, not computational

A subscription already has state. It has a stored `listed_price`, an `effective_price`, a promotion snapshot, a billing cycle, and a customer history. Once a user is already subscribed, that stored price is not just a cache of configuration. It is the contract the simulator has been carrying forward.

That means a monthly renewal should answer two different questions:

1. What price should the customer use when re-evaluating whether to stay?
2. What price is the system allowed to charge if nothing else changed?

Those questions overlap, but they are not identical.

If the configured list price goes down, using the lower evaluated price for billing is consistent with both fairness and state. The simulator can persist that lower number and keep going.

If the configured list price goes up, silently replacing the stored subscription price is different. It is no longer "using fresh config." It is mutating an existing commercial relationship without any explicit state transition.

That is why the eventual rule became simple: for same-plan renewals, re-evaluation may lower the billed price, but it must not raise the stored renewal price automatically.

## The debugging trail made the design clearer

The interesting part was the path to that rule.

In `src/saas_bench/simulation.py`, the billing code was adjusted more than once in a short sequence of commits. One version capped renewal billing at the evaluated price. Another version pushed harder for exact alignment and updated the stored price after either a decrease or an increase. The final correction narrowed the rule again: take the minimum of the stored subscription price and the current evaluated list price, and only persist the change when the result is lower than the stored value.

That final version is more conservative, but it is also more honest about what the subscription row means.

The tests tell the story clearly:

- a customer with stored `listed_price = 100` and a new evaluated price of `10` should renew at `10`, and the stored `listed_price` should be updated to `10`;
- a customer with stored `listed_price = 10` and a new evaluated price of `100` should still be billed `10`, and the stored `listed_price` should remain `10`.

That second case is the important one. It rejects a tempting but wrong simplification: "the current config must always be the truth." For new leads, maybe. For existing subscriptions, not necessarily.

## Why this matters in agent benchmarks

Agent benchmarks often spend a lot of design energy on action spaces, long horizons, or evaluation metrics. They should. But environment economics deserve the same rigor.

If a simulator can silently raise renewal prices because a global config changed, several downstream signals become noisy:

- churn may increase for the wrong reason;
- retention policy may look weaker than it really is;
- pricing strategy may appear more aggressive than the agent intended;
- longitudinal comparisons between runs become harder to trust.

In other words, the bug is not just a billing bug. It contaminates benchmark causality.

This is the broader lesson I want to keep from the fix: when a benchmark models a continuing relationship, persisted state is part of the semantics, not an implementation detail. Recomputing from current configuration is attractive because it is simple. Preserving contractual state is harder, but it is usually what makes the simulation believable.

## The engineering habit behind the fix

I like this story because it was resolved the right way: not by patching the visible symptom, but by asking what invariant the row in the database is supposed to protect.

That question scales well beyond billing.

Whenever an agent system stores a price, permission, checkpoint, approval, or tool result, the next step should be to ask: is this field a derived convenience, or is it a historical commitment? If it is a commitment, blindly recomputing it from fresh config is usually a bug waiting to happen.

For AI systems, that distinction matters more than people expect. The model may look intelligent on the surface, but the environment still decides what previous actions mean. Good benchmarks are strict about that boundary.

This renewal-price fix was a small change in code. It was also a useful reminder that stateful systems stay trustworthy only when they remember which values are allowed to drift and which values are promises.
