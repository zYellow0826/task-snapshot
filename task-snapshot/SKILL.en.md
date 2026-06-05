---
name: task-snapshot
description: For large tasks (refactors, batch migrations, multi-file rewrites, repo-wide scans, long debugging chains), force all intermediate work down into subagents so the main agent keeps only a "task-start" and a "task-end" snapshot. Prevents the main context from being blown out by intermediate artifacts and crashing the editor / OS via OOM. Triggers when the user says things like "refactor the whole project / batch change / repo-wide X / run a big task / memory usage is too high / my machine is laggy / don't dump everything into context".
---

# Task Snapshot — Memory-Safe Mode for Large Tasks

## Why this exists

The main agent's context lives in memory. If during a large refactor it tries to:

- `Read` dozens or hundreds of files in full
- run `Grep` and keep thousands of matching lines
- log every step as "changed A, then B, then C…"
- keep every diff, every error, every thought in the conversation

…all of those tokens pile up **simultaneously** inside both the editor process and the model context. On a real project, best case is a laggy IDE; worst case the dev machine runs out of RAM and the IDE / OS reboots. **The author's machine restarted three times before this skill existed** — that is the only reason this skill is here.

## The core rule (non-negotiable)

> **The main agent holds only: a task-start snapshot and a task-end snapshot. All intermediate work is 100% pushed down into subagents.**

Concretely:

1. **At the moment the task begins**, dispatch one or more subagents (via the `Agent` tool) to do the work. **Do not** `Read` lots of files, run wide `Grep`s, or pile up `TodoWrite` entries in the main context.
2. Subagents read files, edit code, run tests, and iterate **in their own isolated contexts** — the main agent never sees this.
3. When a subagent returns, it returns **only** a structured end-summary. The main agent does not re-narrate every step the subagent took.
4. The main agent presents the user with the "start snapshot + end snapshot" — **30 lines max** — and stops.

## Workflow when triggered

### Step 1 — Task-start snapshot (shown to user, ≤15 lines)

Before dispatching, **first run Bash to capture a real timestamp**, then emit the shortest possible start snapshot:

```bash
# Required. Captures wall-clock time + current git HEAD.
date '+%Y-%m-%d %H:%M:%S %z' && git rev-parse --short HEAD
```

```
## Task Start
- Time:       <timestamp from Bash>
- Start HEAD: <git short hash>
- Goal:       <one sentence>
- Scope:      <files / modules / dirs — give counts, not lists>
- Strategy:   dispatch N subagents in parallel/sequence
- Main-context promise: no source reads, no diff dumps, no step-by-step logs
```

**Forbidden** in this section: file listings, source snippets, "current state" analysis. If the work needs that info, let the subagents look it up themselves.

> The timestamp and start HEAD are this skill's safety net. Even if every subagent log is discarded later, the user can still pinpoint exactly what happened during this window via `git log --since=… --until=…` or `git diff <start-hash>..HEAD` — usable for rollback or audit.

### Step 2 — Dispatch subagents

- Prefer the `Agent` tool; pick `subagent_type` per task (`general-purpose` / `Explore` / `Plan` / …).
- For big work, **fan out in parallel** (multiple `Agent` calls in one message), partitioning by module / directory / file batch.
- **Explicitly require** in the prompt that the subagent return a structured summary only, with **no** dumps of source / full diffs / step logs. Suggested template:

  > Complete <X>. When done, return only: 1) changed-file list (path + one-sentence note); 2) risks / unfinished items; 3) verification results (command + pass/fail); 4) **the commits you created (short hash + title)**. Do **not** quote source code, do **not** paste full diffs, do **not** narrate steps. Total reply under 200 words.

- **Require subagents to commit incrementally**: every meaningful unit of work gets its own `git commit`, with a uniform prefix in the message (e.g. `[task-snapshot/<task-name>]`). This makes `git log` between start/end hashes readable per-unit instead of one giant lump — much easier for future rollback or review.

- For code-mutating work, add `isolation: "worktree"` so parallel subagents don't collide.

### Step 3 — Task-end snapshot (shown to user, ≤30 lines)

Once all subagents return, **capture timestamp + HEAD again**, then emit the end snapshot:

```bash
date '+%Y-%m-%d %H:%M:%S %z' && git rev-parse --short HEAD
```

```
## Task End
- Start:   <start timestamp>  HEAD: <start-hash>
- End:     <end timestamp>    HEAD: <end-hash>
- Elapsed: <approx minutes>
- Status:  done / partial / blocked
- Changes: <N files, grouped by module, one line per group>
- Verify:  <test/build command + result>
- Risks / follow-ups: <if any>

# Rollback / audit commands
git log <start-hash>..<end-hash> --oneline
git diff <start-hash>..<end-hash>
git reset --hard <start-hash>   # full rollback to pre-task state
```

If the user wants detail, read individual files on demand or dispatch another subagent — **do not** proactively pour all diffs into the main context. Even with zero intermediate state retained, the start/end timestamps + start/end hashes let the user retrieve everything that happened in this window from git history.

## What the main agent must NOT do in this mode

- ❌ `Read` multiple large files "just to get oriented"
- ❌ `Grep` broadly and leave thousands of lines in context
- ❌ Write 20+ `TodoWrite` items spelling out every step (this is equivalent to keeping the whole process in memory)
- ❌ After each subagent returns, recap "what it did, I agree, next step…"
- ❌ Run long `Bash` (build, full test) and keep complete output in context — push it into a subagent that returns only pass/fail

## When **not** to use this mode

- Single-file edits, Q&A, looking up one symbol — direct work is faster; subagents are pure overhead.
- The user explicitly says "walk me through every step" — honor that, but mention the memory cost once.
- Multi-turn tasks that depend tightly on the main agent's reasoning between steps. Subagents are a poor fit here, but you can still offload reads / searches / verification.

Threshold (trigger if **any** are true):

- Expected to touch **>10 files** (changes or checks)
- Expected to require **>5 rounds** of `Read` / `Grep` / `Bash`
- User uses words like *"the whole project / the whole repo / batch / big refactor / migration"*
- User complains about **memory / lag / reboot / performance / RAM usage**

## One-line summary

**The main agent is the director, not the actor. The director only logs "scene start" and "scene end" — the actors do the scene and digest it themselves.**
