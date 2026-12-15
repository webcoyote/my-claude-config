---
name: backlog-work
description: Implement Backlog To Do tasks by priority, each in its own worktrunk worktree, to their acceptance criteria. "/backlog-work" does the next task, "/backlog-work TASK-0042" does that task, "/backlog-work all" keeps going until no task qualifies. Use when the user says "work the next task", "work the backlog", "process all tasks", or "/backlog-work".
---

# Backlog work

Do Backlog tasks end to end, each in its own git worktree.

Use the `backlog` CLI for every Backlog change. Never edit files under `.backlog/` directly.

## Modes

- `/backlog-work` — the next task by priority (steps 1–5), then stop.
- `/backlog-work TASK-0042` — that task only.
- `/backlog-work all` — run **All tasks** below until none qualifies.

## Where things live

- **Backlog state** stays in the main checkout (the repository root, where `.backlog/` is). Run every `backlog` command there, so the next pick sees this task as taken at once. Do not run `backlog` inside the worktree.
- **Code** changes happen only in the worktree.
- Shell state does not carry between Bash calls: use absolute paths and `git -C "$WT"`, or start each command with `cd "$WT" &&`.

## 1. Pick the task

If the user named a task (`/backlog-work TASK-0042`), use it. Otherwise:

```bash
backlog task list --status "To Do" --sort priority --json
```

Take the first task that:

- has no label `needs-input`,
- has every dependency Done (check with `backlog task view <id> --plain`, `Dependency Graph` section),
- has no branch yet: `git branch --list '<id-lowercase>-*'` prints nothing (e.g. `task-0042-*`).

If none qualifies, say so and stop.

## 2. Read and claim

1. Read `backlog instructions task-execution` if not read in this conversation, and follow it.
2. `backlog task view <id> --plain`. Read the description, criteria, notes, references, and comments.
3. If the task cannot be done without a decision from the user, do not start. Record the questions:
   `backlog task edit <id> --comment "Questions before work: 1. ... 2. ..." --comment-author @claude --add-label needs-input`
   Report them and stop. (`/backlog-triage` style questioning is for when the user is present: if they are, ask with AskUserQuestion instead, record the answers in the task, and go on.)
4. Claim it: `backlog task edit <id> -s "In Progress" -a @claude`

## 3. Create the worktree

Branch name: the lowercase task ID plus a short kebab slug of the title, e.g. `task-0042-policy-show-expanded`.

```bash
git fetch origin main
wt switch --create <branch> --base origin/main --no-cd --yes
WT=$(git worktree list --porcelain | awk -v b="refs/heads/<branch>" '$1=="worktree"{p=$2} $1=="branch"&&$2==b{print p}')
```

Worktrees live under `.git/trees_/` (see `~/.config/worktrunk/config.toml`). If `wt switch` fails, report its error and stop; do not fall back to plain `git worktree`.

## 4. Do the work

- Research the current code; do not trust an approach proposed when the task was written.
- Record the plan before coding: `backlog task edit <id> --plan "1. ..."`. If it contains a material product or architecture decision the task did not settle, ask the user (or, unattended, follow step 2.3).
- Work in short loops: change, test, `backlog task edit <id> --append-notes "..."`.
- Follow AGENTS.md: `docs/review-guidelines.md` for the change, `docs/OBELUS.md` for any error message, and update `website/site/content/docs/` when behavior or flags change.
- Work outside the acceptance criteria: stop and ask whether to widen the task or make a follow-up. Do not create follow-up tasks without approval.

## 5. Finish

1. Read `backlog instructions task-finalization` and follow it: check only criteria you proved with tests or runs, write `--final-summary`, then `-s Done`.
2. Commit in the worktree on the task branch (never on `main`), following the commit rules in `.claude/commands/pr.md` step 3. Do not push or open a PR; the user does that with `/pr` from the worktree.
3. Report: task ID, branch, worktree path, what changed, what was verified and what was not.

If the work stalls (tests you cannot fix, a missing decision), leave the task In Progress, add `--comment` with what blocks it and `--add-label needs-input`, commit what you have on the branch, and report.

## All tasks

In `all` mode you coordinate and do not implement tasks yourself:

1. Find the next task with the step 1 rules. If none qualifies, go to the report.
2. Start one subagent (Agent tool, `general-purpose`) for it, so each task gets a fresh context:

   > Invoke the `backlog-work` skill with argument `<TASK-ID>` in the repository at `<repo root>`. The user is not watching: do not ask questions; when a decision is needed, record it as step 2.3 describes and stop. Reply with: task ID, outcome (done / needs-input / failed), branch, worktree path, a two-line summary, and checks you could not run.

3. Wait for it and record its reply.
4. Re-read this file (`.claude/skills/backlog-work/SKILL.md` in the main checkout) before going back to 1. A long run gets its context summarized, and the summary can lose these rules. Do not rely on memory of the list of started tasks either: a started task has a branch, which step 1 already excludes, and `git branch --list 'task-*'` rebuilds the list for the report.

Rules:

- One task at a time; tasks share the Backlog state in the main checkout.
- Never start a task twice. Its branch marks it as started even if the subagent died before claiming it; report such a task (branch exists, still To Do) as failed.
- If two tasks in a row fail for the same reason (broken build, missing tool), stop and report rather than burning through the backlog.
- Drafts are not touched; triage is `/backlog-triage`.

Report a table of every task started: ID, title, outcome, branch, and what the user must do (answer questions, run suites the sandbox could not, `/pr` from the worktree). Then list tasks left in To Do and why each was skipped.
