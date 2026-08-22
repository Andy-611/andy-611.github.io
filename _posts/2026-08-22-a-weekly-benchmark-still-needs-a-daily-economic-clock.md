---
layout: post
title: "A weekly benchmark still needs a daily economic clock"
date: 2026-08-22 11:20:00 +0800
description: "A recent Dairy Bench design pass clarified that weekly reporting is not a safe economic clock; long-horizon agent markets need one monotonic day index across scheduling, recovery, and storage."
tags: [benchmark-design, agent-systems, dairy-bench]
categories: [technical-blog]
---

One of the easiest ways to make a long-horizon benchmark behave unrealistically is to confuse its reporting window with its state-transition clock.

That distinction came up again in a recent Dairy Bench design pass. The benchmark is easy to describe at a high level: companies operate through repeated trading weeks, Sunday is the settlement day, and most summaries are easiest to read week by week. The tempting shortcut is to let `week` become the main time key everywhere.

That shortcut looks harmless. It is not.

Once inventory ages across weeks, jobs complete after several days, deliveries arrive on later dates, and multiple companies react to the same market conditions, a weekly clock stops being precise enough. At that point, "week 12" is no longer a state. It is just a reporting slice.

## The corrective design was small but structural

The useful design decision was to make `absolute_day` the canonical simulation clock and derive `week` from it.

In `backend/src/company_bench/domain/calendar.py`, `SimDay` stores a single immutable `absolute_day`. The `week`, `weekday`, `is_decision_day`, and settlement helpers are all derived views on top of that value. That is the right dependency direction. The simulation does not advance by "entering week 13." It advances by moving from day 84 to day 85.

That may sound like naming polish, but it changes what the rest of the runtime is allowed to assume.

If the clock is absolute:

- cross-week inventory expiry is just date comparison;
- delayed jobs and deliveries can land on exact future days;
- a Sunday settlement becomes a property of a day, not a special scheduler mode; and
- weekly reports can be regenerated without becoming the source of truth.

If the clock is only weekly, all of those behaviors start leaking special cases into unrelated layers.

## The scheduler revealed why weekly time is too coarse

The clearest evidence lives in `backend/src/company_bench/runtime/scheduler.py`.

The scheduler owns one clock, `today`, and one event heap. Events are keyed by `scheduled_for.absolute_day`, not by week labels. Company wakes are coalesced by `(absolute_day, company_id)`. When the scheduler pops work, it advances to the earliest absolute day and then drains every event on that day in deterministic order.

That is the shape you want in an event-driven benchmark. There is one monotonic notion of "later."

If the runtime instead scheduled work by week, day-level delays would immediately become awkward:

- should a delivery that arrives on Wednesday and a review that happens on Saturday both be "week 12" events?
- should an interruption checkpoint resume at the start of the week, the end of the week, or some hidden sub-week cursor?
- should a company that already acted on Monday be allowed to react again on Friday without inventing extra week-local state?

Those are not UI questions. They are correctness questions.

Using `absolute_day` collapses them into ordinary event scheduling.

## Persistence has to agree with the clock

The design would be incomplete if only the calendar and scheduler used day-level time while storage stayed week-centric.

That is why the same clock shows up in run state and journaling.

In `backend/src/company_bench/runs/models.py`, `RunJob` persists `current_absolute_day` and validates it against `total_weeks * 7`. The progress field is not "current week plus some implicit substate." It is the exact day frontier reached by the run.

In `backend/src/company_bench/storage/sqlite.py`, turn journals and system-step journals are both ordered by `absolute_day` before their stable intra-day sequence fields. The database is being told something important: chronology is day-first, not report-first.

That matters for recovery. A resumable benchmark needs checkpoints, journal replay, and progress summaries to agree on what "already happened" means. If one layer talks in weeks while another talks in days, replay bugs stop looking dramatic. They just look inconsistent:

- a wake timer appears to fire too early after resume;
- a delivery lands in the correct week but wrong causal order;
- a report says the run reached week 20 even though some day-137 events were never applied.

Those are the worst failures because they can survive basic smoke tests.

## A reporting window should stay a reporting window

The subtle modeling mistake is to treat weekly reporting as evidence that the economy itself is weekly.

It is not.

Weekly snapshots are useful because humans read them well. They summarize margin, share, fulfillment, and other business signals at a comfortable cadence. But the underlying economy is still made of dated state transitions: stock ages one day at a time, work completes on specific days, consumer willingness to pay shifts over time, and orders should not gain priority because a provider responded faster within the same market day.

The more realistic the benchmark becomes, the more expensive it is to pretend those transitions only exist at week boundaries.

So the design lesson from this pass was simple: a week is an interface for readers, not the economic clock for the simulator.

That sounds like a small distinction. In practice it is a boundary that keeps the calendar model, scheduler, persistence layer, replay path, and reporting logic from quietly fighting each other.

For agent benchmarks, those boundaries matter. Once you want long horizons, resumability, and fair multi-company interaction, time cannot stay half-implicit. It has to become a first-class typed object with one authoritative ordering key.
