---
name: swarm
description: Use only when the user says "swarm" or "swarm this", or asks for parallel workers to cover, race, or explore something. Fans out parallel workers on the same model you are running, each at the reasoning effort its task needs, waits for all of them, and returns one report.
---

# Swarm

Every worker is another you: same model, own context, own slice. For a
different model's opinion use `review-loop` or `council`, not this.

Open a todo list with one entry per phase before launching anything: frame,
fan out, aggregate, report.

## 1. Frame

1. State what done means and what the swarm must return.
2. Choose the shape:
   - **Slices:** split the work into parts that don't depend on each other.
   - **Race:** several workers get the same brief. Declare the rule before
     launching: `first pass`, `rank all`, or `best of`.
   - **Mixed:** slices, with a race on the hard ones. Declare the rule too.
3. Launch the number of workers the user asked for. Otherwise one per real
   slice, or 3 for a race. Don't invent slices to fill seats; a job with one
   slice needs no swarm.
4. Set the model and each worker's effort (below).
5. A worker that writes gets its own output: a separate worktree for code, a
   separate file for anything else. When workers check or measure commits,
   the brief names the exact SHAs. A measurement brief also names the method
   (sample count, what one sample is, order). The worker records both.

## Model

Workers run on the exact model you are running, version included: Opus 5.6
swarms with Opus 5.6, Gemini 4 Neon with Gemini 4 Neon. Never pick a smaller
or cheaper model for easy slices; lower the effort instead.

If that exact model can't be launched, use the closest version in the same
family (another Opus for Opus) and say so in the report. Never switch to
another family. If none is available, tell the user and stop.

## Effort

Set effort per worker, from its own slice, not one level for the whole swarm:

| Effort | Slice |
| --- | --- |
| `low` | Mechanical, and a wrong result is obvious: searches, inventories, renames, running a command and reporting its output. |
| `medium` | Routine work with a clear brief: a normal edit, tests for known behavior, reading and summarizing a module. |
| `high` | Judgment, or mistakes that are hard to spot: debugging, design, security, concurrency, data loss, verifying someone else's claim. |

- Between two levels, take the higher one.
- Never `xhigh`, `max`, or anything above `high`, even if you run there.
- Gemini 4 Neon workers always run at `high`, never lower.
- Race workers share one level, so the race compares answers, not effort.

## 2. Fan out

Launch all workers together, in the background.

- **T3 Code:** `orchestrator_capabilities` once; `inheritedModel` and
  `inheritedProviderInstanceId` are your model and provider. Then one async
  `delegate_task` per worker with both set in `target`, and the level in
  `target.options` under the effort option listed for that model (`effort`
  for Claude, `thought_level` for Gemini 4 Neon). Always set it: a worker
  otherwise gets your level or the default. Use `isolation: "worktree"` for
  workers that change code; it starts from your commit, so uncommitted edits
  are missing. Follow the `next` instruction each result returns; do not
  poll `task_status`.
- **Claude Code:** all `Agent` calls in one message, with
  `subagent_type: "general-purpose"`, `effort` set, and `model` omitted so
  the worker inherits yours (`opus` and the like name a family, not your
  version). Don't use `Explore` or `fork`: one may run another model, the
  other ignores `effort`. Use `isolation: "worktree"` for workers that change
  code.
- **Elsewhere:** the harness's own subagents with your model and the effort
  set. If it can't set effort per worker, workers inherit yours; say so in
  the report.

Workers have no history, so each brief stands alone:

```
Worker <n> of <N> in a swarm. Do only your slice. No subagents.
Goal: <what the whole job is for>
Repo: <abs path>  Commit: <sha, when it matters>
Your slice: <exact files, question, or race brief>  Out of scope: <...>
May write: <worktree, exact output path, or "nothing; read-only">
Verify by: <command or check>  Method: <for measurements>
Reply:
RESULT: PASS | ISSUES | BLOCKED
EVIDENCE: <commands and output, file:line, SHAs and method used>
ISSUES: <every issue you can prove, not only the first>
```

Don't do a worker's slice yourself while it runs.

## 3. Aggregate

- Read every result. Check that the evidence supports the claim before you
  repeat it.
- Drop a result that is missing the SHAs or method its brief named, and send
  the same brief to one fresh worker. After a second miss, record a gap.
- A worker that dies is noted, and the swarm goes on without it. Its slice is
  a gap.
- A gap is never a pass. For slices, every required slice needs a result.
- For a race, apply the rule you declared, not one that fits the results. On
  `first pass`, cancel the rest once one passes and you have checked it.
- Slices that changed code: you own merging them, and you run the checks on
  the combined result.

## 4. Report

One report, never raw worker output:

- The answer or outcome first.
- A table: worker, slice, effort, result.
- Issues, one line each, with `file:line`.
- Gaps, dropouts, and any model or effort you could not set as planned.
- For a race: the rule, the winner, and why.
