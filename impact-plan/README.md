# impact-plan

Turns a vague, large task into a brief with a measurable outcome, then runs it
as a tree of coordinator and executor agents.

The point is to settle *who benefits and how you'd see it* before any work is
split up. A coordinator optimizes whatever it's told success is; if that's
"finish the task as written", it can finish and move nothing.

## Files

- `SKILL.md` — the interview and the brief template. This is what Claude loads.
- `coordinator.md` — the protocol every node in the run follows: contracts,
  decomposition, stuck/blocked handling, reporting.

## Install

Copy the directory into a skills folder:

```bash
# per project
cp -r impact-plan <repo>/.claude/skills/

# or for all projects
cp -r impact-plan ~/.claude/skills/
```

## Use

Invoke it with `/impact-plan <the task>`, or say "plan this" / "set up a run
for ..." on a large task. Claude will:

1. Read whatever the task cites (code, issues, dashboards) and draft answers.
2. Ask you, in 2–3 short rounds, to confirm or correct:
   - the outcome: *after this ships, X is different for Y*
   - one primary beneficiary
   - the primary metric, a leading indicator, and guardrails that must not move
   - the baseline: the instrument, its current value and noise, and where the
     cost sits (cheap baselines are measured on the spot; expensive ones
     become a gated phase 0)
   - scope changes: what to cut, what to add, a better framing if there is one
   - done, stop-early, and budget (wall time, max depth, spawn cap)
3. Write the brief to `plans/<run>.md`, where `<run>` is
   `<yyyy-mm-dd>-<slug>`.
4. Show you the outcome, budget and models, and **wait for an explicit go**.
5. Copy `coordinator.md` into `plans/<run>/`, commit it with the brief to a
   branch, and launch the root coordinator.

Say "just do it" at any point to skip the rest of the interview; remaining
fields are filled with best guesses marked `ASSUMED`. You can also stop after
step 3 and use the brief by hand.

While it runs, check on the root's branch:

- `plans/<run>/tree.md` — every node's goal, status, branch and last report
- `plans/<run>/BLOCKED.md` — decisions and access that need you, most
  impactful first

Every node also keeps `plans/<run>/nodes/<id>.md`: its heartbeat and, for a
coordinator, its children.

## Limitations

- **Not for small tasks.** The interview is overhead that only pays off when
  success isn't already obvious. For a well-specified change, skip it.
- **The brief is only as good as the metric.** If nothing measurable exists,
  it records that as `ASSUMED` and carries on; the run will then report
  against a guess.
- **Cost.** Each node is a separate, paid session. Depth 3 at branching 5 is
  up to 125 executors plus coordinators. Coordinators use the smarter model.
  Set the spawn cap and wall time deliberately.
- **Local runs live and die with the session.** With only the Agent tool,
  nodes are subagents of your conversation; close it and the run stops.
  Subagents usually can't spawn their own children, so the skill probes once
  and falls back to **flat mode**, where the root plans the whole tree and does
  all spawning. Structure is the same, but every node's planning runs through
  one context.
- **Recursive, long-lived runs need cloud sessions.** That path assumes
  `create_session` and `send_message` tools are available. Without them, the
  local/flat path is the only option.
- **It writes to your repo.** Briefs, `tree.md`, block reports and each node's
  work land on git branches. Nodes merge their children's branches; you still
  review and merge the result to your main branch.
- **Hang detection costs wakes and commits.** Every node commits a heartbeat
  to its branch at least every 10 minutes. While children run, coordinators
  wake every ~20 minutes to read those heartbeats. A hung child is
  noticed within ~35 minutes of its last heartbeat (longer during a step it
  declared as long) and restarted once; if it hangs again it's reported as
  blocked. Each wake is a short smart-model turn, and heartbeats add small
  commits to every branch.
- **Stuck detection is heuristic:** ~3 hours without progress or 5 identical
  failures. A node will escalate rather than redefine its goal, so expect
  `BLOCKED.md` entries rather than quiet workarounds.
