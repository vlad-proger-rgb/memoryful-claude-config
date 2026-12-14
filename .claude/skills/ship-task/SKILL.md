---
name: ship-task
description: Use when the maintainer hands over a TickTick task to actually build — a pasted ticktick.com task link, a task id, or "implement/fix this one". Covers the full lifecycle from pulling the task through committing on dev and writing the completion comment. Not for capturing new tasks (that is capture-task) and not for ad-hoc changes with no task behind them.
---

# Shipping a task

Two steps are **blocking**: 3 and 7. Everything else runs without asking.

## 0. Branch

`memoryful-backend` and `memoryful-frontend` both work on `dev`. Check every repo the change
will touch, before writing anything:

```bash
git -C memoryful-backend branch --show-current
```

Not on `dev`? Stop and ask — switching may mean stashing, and that is the maintainer's call.
The workspace-root repo is the exception: it only has `main`.

## 1. Pull the task

A board URL is `…/#p/<projectId>/tasks/<taskId>` — both halves go to
`mcp__ticktick__get_task_in_project`. Given only a bare id, `get_task_by_id` works.

Then `mcp__ticktick__get_comment` on the same pair. **Always.** Comments are where finished
work and corrections get written on this board, so the body alone can be stale or already
answered.

## 2. Confirm it is still live

Read the body as a *symptom report*, not a spec. Find the code it names, reproduce the
behavior, and confirm the problem still exists on `dev` today.

- **Still broken** — carry on to step 3.
- **Already fixed** — say so, point at the commit or code that fixed it, and ask before
  completing the task.
- **The body is wrong** — the described cause doesn't hold, or the real problem is
  elsewhere. Say so before planning. The correction goes in a *comment* at step 9, never
  over the body.

## 3. Plan — blocking

**At most 8 lines**, three things only:

- which files change
- what changes in each, in a phrase
- what will prove it works

No rationale, no alternatives, no restating the task. Then **stop and wait for a yes.**

If the task turns out to be two or three unrelated features, say so here and propose the
split, before any code exists.
If the parts depend on each other, make it an epic (`capture-task` skill, *Epics*).

## 4. Implement

| Work | Where |
|---|---|
| API route, schema, cache namespaces, vite proxy, MCP mirror | `backend-endpoint` skill |
| Model change → Alembic revision | `/migration` |
| Something out of scope noticed on the way | `capture-task` skill |

That last row is the scope valve: a finding filed costs nothing and survives; the same
finding fixed inline turns a reviewable diff into a mixed one. Finish the task at hand.

## 5. Prove it

Run `/verify` and report what it says. Fix what the change broke; a failure that predates
the change gets reported, not silently fixed.

Then exercise the actual path in the browser preview, at 1280 and at 375. For a frontend
change, the same run also checks:

- the console has no new errors
- the network panel shows no duplicate requests for one action (`memoryful-frontend/CLAUDE.md`
  § Data fetching)
- any `v-html` renders only sanitized or trusted content
- no token or personal data was put into `localStorage` / `sessionStorage`
- a new dependency's bundle size is worth what it adds

Exercise every path the change adds, including its error paths — a guard that stops a
request client-side does not prove what happens when the server rejects it. Report pass/fail
with the output. Never "should work".

## 6. Review the diff

Read the full diff before the maintainer does, and cut:

- comments that break the `comments-policy` skill
- anything nobody asked for: drive-by renames, reformatting, "while I was here" edits

Then look past the diff at the code it touches and calls. Anything that does something odd —
redundant work, a dead branch, two paths that disagree — gets a task (`capture-task` skill)
saying what is odd and where. Never code around it, and never wave it off as pre-existing.

Then two reviews, in this order:

1. **`/code-review high`** (the `code-review` skill). It runs in this conversation, so it
   knows the task; its value is the checklist — every hunk, every deleted guard, every
   caller. When it asks for outcomes after fixes, report them.
2. **The `fresh-eyes-reviewer` agent.** It sees the diff and the code, not the task, so it
   reads what the code does rather than what it was meant to do. Give it the repos to
   review and nothing else — no task, no plan, no summary of the change.

Check each finding before acting on it. Fix the real ones in this change, and carry the
rest to step 7.

## 7. Hand over — blocking

Say what changed and what was verified, in a few lines. Then wait.

**Anything left to watch gets a live home here.** List each leftover with where it should
go, and let the maintainer pick:

- small and in the same area — fix it in this change
- real work — a task of its own (`capture-task` skill), done next or left on the board
- a standing gotcha with nothing to fix — a `CLAUDE.md` line or a project memory
- a note or idea not worth keeping — say so, and drop it

A defect is never dropped: it is fixed here or it gets a task.

The maintainer reviews the diff and tests on a real phone. Feedback comes back to **step 4**
— fix and re-verify. Don't re-plan; the approach was agreed at step 3.

## 8. Commit

Only after an explicit yes. Write the message and commit, following the root `CLAUDE.md`
convention. **No diagnosis in the message** — why it broke and what was ruled out go in
step 9.

A change spanning both repos commits in the same pass, with mirrored messages. An isolated
change made along the way (dev tooling, docs) gets its own commit.

## 9. Comment on the task

Finished work goes in a *comment*, never over the task body. The body is the brief, and a
report written over it destroys what made the task worth keeping. A body that turned out
wrong is corrected here too, so the correction reads as one.

`mcp__ticktick__add_comment`, with the short sha first — that is the only link between the
board and the history:

```
a8745db — <what changed, a line or two>

<why it broke, or where the body was wrong, if either is worth a line>
```

Two repos means both shas, labeled. A follow-up task filed at step 7 is named by its title.

Keep it to a few lines; the diff holds the detail. No state claims like "not pushed yet" —
they are wrong within the day. The 1024-character cap truncates **silently**; it is a
backstop, not a target, and a comment trimmed to fit was already too long.

## 10. Complete the task

`mcp__ticktick__complete_task`, only after the comment exists.

Then re-read the task. Closing has backslash-escaped bodies written in the TickTick app
(`\(`, `\=`, `\{`); if that happened, tell the maintainer and offer to restore the body
from the step 1 copy with `update_task`.
