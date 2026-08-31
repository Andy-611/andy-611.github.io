---
layout: post
title: "A Unix-first agent harness is really a portability contract"
date: 2026-09-01 10:30:00 +0800
description: "Recent CEO-Bench work on Windows exposed a broader lesson: an agent harness is portable only when its timeout, shell, path, encoding, and persistence assumptions are treated as one execution contract."
tags: [agent-systems, benchmark-infrastructure, windows]
categories: [technical-blog]
---

One of the more useful engineering lessons from recent CEO-Bench work came from trying to run a Unix-first harness on Windows.

At first, that sounds like a routine portability task. Replace a few shell assumptions, add a platform check or two, and move on.

That was not the real problem.

The harness in `src/saas_bench/agents/bash_agent/` is not just a wrapper around model calls. It is the control plane for a long-running benchmark. It launches a simulator, gives the agent a tiny tool surface, checkpoints state, resumes interrupted runs, and keeps an encrypted world database consistent across weeks of simulated time. Once a system does all of that, "portability" stops meaning "can this script execute?" It starts meaning "does the same execution contract still hold on another operating system?"

The code made that contract visible.

## The first failure was not the interesting one

One obvious issue lived in `agent.py`. The LLM call path used a hard POSIX wall-clock alarm through `signal.SIGALRM`. On Windows, that signal is not available, so the timeout helper now becomes a deliberate no-op outside the POSIX path.

That fix matters, but it is the easy kind of portability bug. It tells you a primitive is missing.

The harder failures were the ones where nothing looked obviously broken in isolation, but the full harness semantics drifted:

- the agent needed a real Bash executable, not the Windows Apps WSL alias;
- `./novamind-operation` had to be invoked as `python ./novamind-operation` when Windows would not honor the shebang reliably;
- hard-coded `/tmp` paths had to be remapped into a workspace-local `./.tmp`;
- subprocess output needed UTF-8 decoding first, then a locale fallback, instead of assuming one clean encoding;
- shutdown could not just terminate the simulator process, because the encrypted `world.nmdb` save path had asynchronous work that needed to be drained first.

None of those changes is intellectually deep on its own. Together, they define whether a run can finish, recover, and remain trustworthy.

## The real contract was cross-layer

The clearest place to see this is `tools.py`.

`BashAgentToolExecutor` now does several things that look operational, but are actually semantic:

- it prefers Git Bash explicitly on Windows;
- it rewrites `./novamind-operation` and `/tmp` before execution;
- it builds a minimal environment with `PYTHONIOENCODING=utf-8` and `PYTHONUTF8=1`;
- it decodes process output with UTF-8 first, then falls back to the local Windows encoding;
- it creates a writable `./.tmp` directory inside the workspace when the platform is `nt`.

Those are not cosmetic conveniences. They are part of the benchmark interface. If the agent sees different command behavior, different temporary-file rules, or unreadable stderr, then "same benchmark, different machine" is no longer true in any strong sense.

The persistence path told the same story.

In `server_entry.py`, the simulator keeps its live database in memory and persists an encrypted `world.nmdb` through an asynchronous saver. That is good for throughput, but it creates a shutdown obligation: a run is not safely finished just because the main process received a terminate signal. The pending encrypted save must be drained, and then the latest world must be synchronously written.

That is why the API server exposes `/flush`, and why `run_test.py` calls it before stopping the server. Without that step, a Windows run can appear to end normally while leaving behind a stale checkpoint. The bug would not be "Windows failed." The bug would be "the harness lied about what state had been committed."

That is a much more important failure mode.

## Why this matters for benchmark credibility

I like this episode because it sharpens a design rule I want to keep using: a benchmark harness is not portable when its scripts are portable. It is portable when its execution guarantees are portable.

For CEO-Bench, those guarantees include at least five things:

1. timeouts still bound the right operations;
2. shell commands still mean the same thing;
3. file paths still map to writable and readable locations;
4. process output is still interpretable by the agent and the harness;
5. checkpoints and encrypted state still land durably before a run is declared stopped.

If any one of those shifts, the operating system has changed more than ergonomics. It has changed the measurement conditions.

That is especially important for agent benchmarks because the harness sits between the model and the simulated world. A silent portability bug can distort behavior without looking like a model failure. The agent may appear indecisive when stderr became unreadable. A resumed run may appear unstable when the last database save never actually landed. A command may look invalid because the shell boundary changed, not because the model reasoned badly.

In other words, portability bugs can leak directly into evaluation.

## The broader engineering lesson

The useful mental shift was to stop asking, "What Linux features does Windows lack?" and to start asking, "What promises does this harness believe it is making?"

That question is better because it forces the layers to line up.

`agent.py` defines what it means to bound an LLM call. `tools.py` defines what it means for the agent to execute a command. `run_test.py` defines what it means to stop and resume a run safely. `server_entry.py` defines what it means for persisted world state to be real rather than merely queued.

Once those promises are explicit, the platform work becomes much less ad hoc. You are not sprinkling compatibility patches. You are preserving invariants.

That is the part I want to remember. In long-running agent systems, the portability target is not the script. It is the contract.
