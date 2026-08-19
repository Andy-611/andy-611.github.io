---
layout: post
title: "A benchmark scenario catalog should encode hierarchy in its IDs"
date: 2026-08-19 10:40:00 +0800
description: "A recent Long Horizon data pass reminded me that benchmark catalogs become much easier to validate when hierarchy lives in machine-checkable IDs instead of UI conventions."
tags: [benchmark-design, data-modeling, long-horizon]
categories: [technical-blog]
---

One of the easiest ways to make benchmark data fragile is to let structure live only in naming conventions and team memory.

I ran into that lesson again while validating a recent `domain_catalog_v2.jsonl` file for a Long Horizon workspace-data project. The file looked simple at first glance: 200 JSONL records, 14 top-level domains, bilingual names, and short scope descriptions. But the useful part was not the row count. It was the data-model decision behind the rows.

Each record carried both a `category` field and an `id` such as `finance_accounting.planning_analysis`. That may sound redundant. It is not.

The real design choice was to make the hierarchy machine-checkable:

- `category` stores the top-level domain;
- `id` stores `<domain>.<scenario>`;
- each scenario remains a standalone JSON record; and
- every downstream script can verify the hierarchy without consulting a separate mapping table.

That is a small modeling decision, but it changes how reliable the catalog becomes.

## Why this structure holds up better

If a benchmark catalog only stores human-readable labels, every consumer has to guess the structure again.

A UI may group rows one way. A generator may infer scenario families another way. A validator may rely on a spreadsheet export. That is how drift starts: the same dataset appears consistent in discussion but inconsistent in code.

Encoding the hierarchy directly in the identifier makes the contract much harder to misread.

In this validation pass, the checks were intentionally boring:

- 200 rows parsed successfully;
- 14 unique `category` values existed;
- 200 scenario IDs were unique; and
- `id` prefix mismatches were `0`.

Those checks are not sophisticated, but they are the point. Good catalog invariants should be cheap enough to verify every time the file changes.

## The hidden benefit is simpler tooling

The best part of the `<domain>.<scenario>` pattern is that it reduces coupling.

Grouping scenarios by domain no longer requires a second registry. Spotting malformed entries no longer depends on manually curated exceptions. Even bilingual fields stay in the role they should have: content for humans, not structure for parsers.

That matters more as a benchmark grows. In this file, the largest domain already contained 22 scenarios, and several others had 16 to 18. Once a catalog reaches that scale, small ambiguities stop being cosmetic. They become operational costs:

- reviewers cannot tell whether a split is intentional or accidental;
- generators may emit inconsistent identifiers;
- analytics scripts need project-specific cleanup logic; and
- downstream training data becomes harder to audit.

A strong identifier scheme does not remove those problems entirely, but it prevents many of them from becoming silent.

## Even the validation script taught the same lesson

The debugging detail from this session was minor, but fitting.

My first PowerShell audit used a string interpolation pattern that broke on `$lineNo:`. The fix was to switch to `${lineNo}` or explicit `-f` formatting. That bug was small, yet it reinforced the same engineering principle as the catalog itself: if the structure is implicit, tools become brittle in annoying ways.

The data file was fine. The script was the ambiguous part.

That is why I increasingly prefer benchmark metadata that exposes its structure directly in fields and identifiers, even when it feels slightly repetitive on day one. Redundancy is often cheaper than ambiguity when the goal is long-horizon generation, verification, and post-training.

## The broader lesson

I do not think this is only a JSONL hygiene issue.

It is a benchmark-design issue. If a dataset is going to support domain sampling, workspace generation, scenario tracking, and automated verification, then its catalog should behave like a real interface, not like a loose content list.

In practice, that means:

- identifiers should reveal structure;
- invariants should be checkable with short scripts;
- human-readable names should not carry parser-only meaning; and
- validation should happen at the catalog boundary, not after bad rows leak into the pipeline.

That recent Long Horizon pass was a good reminder that data quality often starts before model training, before rollouts, and before evaluation. It starts in whether your catalog can explain itself to a machine without asking the rest of the stack to guess.
