---
name: clickup-task
description: Create and manage my ClickUp tasks in any project — asks which project/space and list to use (picks the active sprint when the project has one), then creates one or many tasks (assigned to me, In Progress, start today, due tomorrow, estimate confirmed first) with optional priority, tags, subtasks, checklist, time tracking and related-task links; also update, finish, or list my tasks. Use when I say "create a ClickUp task", "add a task", "log this in ClickUp", "mark task done", "what's on my sprint", or invoke /clickup-task.
argument-hint: <task title> [proj:<name>] [options] | done <task> | update <task> ... | list [proj:<name>]
---

# ClickUp task assistant

Input: `$ARGUMENTS`. If empty, ask what I want to do.

## 1. Pick the mode

| I say… | Mode |
|---|---|
| A title, or several titles (one per line / `;`-separated / bullet list) | **Create** (§3) |
| `done <task>`, "mark … complete", "close …" | **Finish** (§4) |
| `update <task> …`, "change due date of …", "add 2h to …" | **Update** (§4) |
| `list`, "what's on my sprint", "my tasks" | **List** (§5) |
| `start <task>` / `stop` | **Time tracking** (§4) |

## 2. Shared setup (do once per run)

1. **Dates** – call `clickup_get_user`; compute *today* / *tomorrow* from its `current_time` in my ClickUp timezone (never the local clock). Resolve relative dates ("Friday", "next week", "in 3 days") the same way. If *tomorrow* falls on Saturday/Sunday, propose the next Monday as due date and mention it.
2. **Choose the project** – unless I named one (`proj:<name>`, or clearly in my text like "for SLUDI" / "in sludi-devops"):
   - Call `clickup_get_workspace_hierarchy` and list the spaces (and their main folders) as a short numbered menu.
   - Put a **suggested** project first, guessed from the task title keywords (e.g. "pre-registration" → SLUDI, "router/firmware" → the matching space), marked *(suggested)*.
   - Ask: *"Which project? (number / name)"* — and wait. Ask this together with the estimate confirmation in §3 when possible, so I answer only once.
   - When creating several tasks, one project applies to all unless I assign different ones per task (`proj:` on a line).
3. **Choose the list** inside that project:
   - If the project has a sprint folder → use the list whose sprint dates include today (the active sprint). Several/none match → show candidates and ask.
   - No sprints → if there is only one list, use it; otherwise show the lists as a numbered menu and ask.
   - `list:<name>` overrides this.
4. **Me** – `clickup_resolve_assignees` / `clickup_find_member_by_name` for "lahiru sandaruwan" → user id.
5. **Statuses** – `clickup_get_list` on the chosen list; map "In Progress" / "Done/Complete" to the list's exact status names (if "In Progress" doesn't exist, pick the closest active status and say so).

## 3. Create mode

### Defaults

| Field | Default |
|---|---|
| Name | The title, cleaned up (capitalised, no trailing punctuation, typos fixed) |
| Description | **One line** summarising the task |
| Project / List | **Asked** (§2) — active sprint list if the project has sprints |
| Assignee | Me |
| Time estimate | Your guess — **confirm with me first** |
| Start date | Today |
| Due date | Tomorrow |
| Status | In Progress |
| Priority | None (unless inferred — see below) |

### Inline overrides (parse from my text, any order)

- `proj:<name>` → project/space (skips the project question)
- `list:<name>` → specific list (e.g. backlog)
- `due:fri` / `due:2026-12-10` / "due next week" → due date
- `start:mon` → start date
- `est:3h` / `est:30m` → estimate (then skip the estimate question for that task)
- `p:urgent|high|normal|low` or words like "urgent", "ASAP", "blocker" → priority
- `#tag` → tags (use existing space tags when they match; ask before creating new ones)
- `status:todo` → status
- `sub: a, b, c` → create subtasks under the task
- `check: a, b, c` → checklist items (add as subtasks if checklist isn't supported, and say so)
- `rel:<task name or id>` → link to that existing task (`clickup_add_task_link`)
- `track` → start time tracking on the new task after creating it
- `note: …` → add as a comment after creation

### Smart behaviour

- **Estimate guess** – base it on the task's nature: quick fix/config ≈ 0.5–1h, investigation/bug ≈ 2–3h, feature/integration ≈ 4–8h, doc/report ≈ 1–2h. If the title suggests more than ~8h, suggest splitting it into subtasks.
- **Duplicate check** – before creating, `clickup_search` / `clickup_filter_tasks` in the chosen list for a similar open task name. If one exists, show it and ask: *create anyway, update that one, or skip?*
- **Auto-tags** – suggest tags from keywords when they match existing tags in the chosen space (e.g. `devops`, `api`, `bug`, `qa`, `infra`, `docs`), but only apply after I confirm.
- **Multiple tasks** – handle them all in one go: one confirmation table, then create with `clickup_execute_operator` → `task.create_many` (call `clickup_get_operators` first for its parameters) instead of one call per task.

### Confirm before creating

Show a compact table (one row per task): **Title · Description · Project / List · Estimate · Priority · Tags · Start · Due · Status**, plus any subtasks/links. If the project still needs choosing, show the project menu right above the table. Ask once:

> *Project? Estimates OK? Reply e.g. "1, ok" or "2, task 2: 4h, due fri".*

Do **not** create anything until I confirm. Apply my edits, then create.

### After creating

1. Add subtasks, checklist, links, comment, tags as requested.
2. Start time tracking if `track` was given.
3. Reply with each task as `[Task name](url)` — project/list · estimate · due date · priority — and nothing more.

## 4. Update / Finish / Time tracking

- Find the task by name (fuzzy match) among my open tasks across the workspace (or in `proj:` if given). If several match, show them with their project and ask which.
- **Finish** – set status to the list's Done/Complete status. If the task has a time estimate but no tracked time, ask whether to log the estimated time (or a time I give) with `clickup_add_time_entry`. Stop any running timer on it.
- **Update** – change only the fields I mention (dates, estimate, priority, status, tags, description, assignee, list via `move`). Show "before → after" and apply without extra confirmation unless the change is a delete or a move to another project.
- **Start / stop** – `clickup_start_time_tracking` / `clickup_stop_time_tracking`; on stop, report the duration.
- Never delete a task unless I explicitly say "delete", and confirm first.

## 5. List mode

Use `clickup_filter_tasks` for open tasks assigned to me — across all projects by default, or only `proj:<name>` if given. Group by project. Show a short table: **Task (link) · Project/List · Status · Due · Estimate · Tracked**. Flag overdue and due-today tasks at the top, and give totals (estimated vs tracked hours).

## Rules

- Always use ClickUp's current time for dates.
- Never assume a project — ask unless I named it (a suggestion is fine, a silent default is not).
- Write task links as `[Task name](url)`, never bare URLs.
- Keep descriptions one line unless I ask for more.
- If any ClickUp call fails, say exactly which step failed and what was/wasn't created — never leave me guessing about partial results.
