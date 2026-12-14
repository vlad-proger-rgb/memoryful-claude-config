---
name: capture-task
description: Files work into the Memoryful TickTick board, and is the reference for its structure. Use when the maintainer reports a bug or idea to do later, when Claude spots out-of-scope work (dead code, a missing guard, a refactor) during another task, or when work is big enough to become an epic with several linked tasks.
allowed-tools: mcp__ticktick__create_task, mcp__ticktick__batch_add_tasks, mcp__ticktick__list_projects, mcp__ticktick__get_project_with_undone_tasks, mcp__ticktick__search_task, mcp__ticktick__list_tags, Read, Grep, Glob
---

# Capturing a task

TickTick is the single source of truth for what to build.

## Board reference

Project **Memoryful** — `67076bd2657043bee4ed683a`

| Column | id | For |
| --- | --- | --- |
| Backlog | `67076be4657043bee4ed685f` | Someday-maybe: integrations, big speculative features |
| General | `67601a0b6570db0e3969a4a4` | Cross-cutting, product-level, or spans both repos |
| FastAPI BE | `67c357f6ebbd7d0000000389` | Backend work |
| Vue.js FE | `67c35918ebbd7d0000000392` | Frontend work |
| Admin Dashboard | `69c64fa4657062cfd9f384a4` | The admin/analytics surface — not built yet, shape undecided |
| Claude Backlog | `6a71069d8f08cc64fe195c59` | Findings Claude hasn't confirmed, or can't place |
| AI & Agents Workflow Automation | `6a8593c8ebbd7d0000000069` | Claude Code tooling: skills, hooks, agents |

Pick by where the work happens, not by who noticed it. Real bugs never go to Backlog.

**Priority**: `0` none · `1` low · `3` medium · `5` high. Default `0`.

**Tags** — call `list_tags` every time and copy the `name` field, emoji included. A retyped or
missing emoji silently creates a second tag. If no existing tag fits, ask.

- `mobile` — anything that only misbehaves at a narrow width, on touch, or in the planned store
  wrapper
- `auth` — anything about getting in and staying in: login, sessions, tokens, the users table,
  account linking
- `claude` — everything Claude files

## Before creating

`search_task` on a keyword from the title. If a near-match exists, ask whether to extend it.

## The two flows

**The maintainer reports it**, usually via `/task`. The report is the symptom: find the code and
confirm the behavior before writing.

**Claude noticed it mid-task.** Finish the task at hand first, then file it without asking, and
say in the reply what was filed and where.

## Writing the task

`title` — what needs to happen, not what's wrong. "Redirect unauthenticated users to login"
beats "auth is broken".

`content` — what makes it actionable in six months: what was observed and how to reproduce it,
where it lives, why it matters, and what was already ruled out.

**Anchor on code, not line numbers**, which go stale. Name the file and the symbol, and quote the
lines that matter:

> In `app/routers/auth.py`, `verify_code`:
>
> ```python
> if code_form.email not in TRUSTED_EMAILS:
> ```

## Epics

An epic is for work that needs several tasks, each shippable on its own and linked to the epic:

- **Epic** — in General, unless all the work is in one column
- **Each task** — in the column where its work happens. Both repos means General
- **Link** — `[task title](https://ticktick.com/webapp/#p/<projectId>/tasks/<taskId>)`

The epic holds the goal and why, the tasks in order as links, the decisions made and what was
rejected, what is out of scope, and how to tell it is done. Each task opens with
`Step N of [epic title](link)` and names the steps it needs.

1. `search_task` for tasks that already cover a step, and link those.
2. Show the epic and every task in chat, with their columns, and wait for an ok.
3. Create them in their final columns: the epic first, then all tasks in one
   `batch_add_tasks` with the epic's link, then one update to the epic with the task links.

Keep the bodies short, since an epic is usually finished in the chat that created it. Write
plainly: "two tabs open on the same chat", not "concurrent replies". Don't add work for a
problem the app doesn't have.
