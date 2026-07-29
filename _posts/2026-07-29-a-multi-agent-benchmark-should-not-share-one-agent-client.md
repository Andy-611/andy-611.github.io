---
layout: post
title: "A multi-agent benchmark should not share one agent client"
date: 2026-07-29 10:00:00 +0800
description: "A concrete design lesson from Dairy Bench: per-company isolation belongs in the runtime boundary, not just in the prompt."
tags: [agent-systems, benchmarking, architecture]
categories: [technical-blog]
---

One of the most important design corrections I made recently in `Dairy Bench` looked inefficient at first: six companies, six gateways, six private memories, and for Codex six separate local runtimes.

The tempting shortcut was obvious. If every company uses the same model and the same backend process, why not share one client and stamp different prompts onto it?

Because that would make the benchmark easier to run and harder to trust.

## The benchmark boundary is the company boundary

`Dairy Bench` models six firms in one dairy supply chain. Each company acts independently, sees only its own observation, and accumulates its own private operating history. In the V2 runtime that is no longer a daily planning loop. It is an event-driven loop:

`Wake -> AgentTurn -> one atomic CompanyCommand -> Engine outcome -> Journal`

That execution model immediately creates a design requirement: the runtime has to preserve company boundaries even when all companies are powered by the same provider.

The decisive line appears in `PolicyFactory`. The factory does not create one model gateway for the whole episode and multiplex company ids through it. It creates a fresh gateway per company, for every run. The code even states the rule directly: each call must return a fresh gateway owned by exactly one company.

That sounds like a small implementation detail. It is actually the integrity rule for the whole benchmark.

## Why prompt-only isolation is not enough

A prompt can tell a model, "you are processor A, ignore retailer B." That is not the same thing as a real system boundary.

If multiple companies share one long-lived client or thread, several things become ambiguous very quickly:

- where the private memory of one company ends and another begins;
- whether retries or reconnections can accidentally reuse the wrong conversation state;
- whether exported artifacts and token accounting still belong to one company-turn;
- whether a resumed run can prove that it is continuing the same company policy rather than a mixed session.

Those are benchmark problems, not just software-style problems. Once the benchmark is meant to compare policies, providers, or runs, you need auditability stronger than "we think the prompts stayed separate."

That is why `LlmCompanyAgent` owns its own `ConversationMemory`, why checkpoints are stored per company, and why recovery validates company identity instead of assuming a shared conversation can be partitioned after the fact.

## The Codex path made the rule even clearer

The Codex adapter in `codex_gateway.py` makes the boundary explicit. A `CodexModelGateway` creates a temporary workspace for one company, starts one local `AsyncCodex` runtime against that workspace, and runs structured turns in isolated threads with `deny_all` approvals and a read-only sandbox.

That is more than a provider wrapper. It is a statement about what counts as a comparable company Agent:

- one company-owned runtime;
- one company-owned workspace;
- one company-owned artifact trail;
- one company-owned failure surface.

If a company turn fails, the audit record points to that company, that invocation, that thread, and that exported reasoning summary. If the process resumes, the checkpoint logic can reject configuration drift per company. If the run is replayed, the replay Agent verifies observation hashes instead of trusting a reused shared session.

In other words, the system can explain what happened without relying on hidden provider state.

## The cost of isolation is real, and worth paying

This design is more expensive than sharing a single client. It means more runtime objects, more thread setup, more exported artifacts, and more cleanup logic.

But the alternative saves the wrong thing.

Benchmarks are supposed to answer questions like:

- did company A perform better because of its policy, or because it inherited stale context?
- did this retry repeat the same turn, or continue from a contaminated session?
- does this token log correspond to one economic action, or to a blurred multi-company conversation?

Once those questions matter, a shared client is a false economy. It reduces infrastructure cost by increasing epistemic cost.

That tradeoff is especially bad in agent benchmarks because the whole point is to compare behavior under controlled information boundaries. If the runtime boundary is weaker than the benchmark boundary, the benchmark is already compromised before scoring begins.

## The engineering lesson I want to keep

Multi-agent systems often look like orchestration problems, but the harder part is deciding which identities must be real in the runtime rather than merely described in text.

In `Dairy Bench`, the correct answer was: company identity must be real all the way down. Not just in the prompt, but in the gateway, memory, checkpoint, audit log, artifacts, and recovery semantics.

That choice made the code a little heavier. It also made the benchmark believable.

For agent systems, that is usually the better trade: spend more effort on isolation up front, so you do not spend the rest of the project wondering whether your comparison was contaminated by your own infrastructure.
