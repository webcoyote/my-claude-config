---
name: backlog-work
description: Implement Backlog To Do tasks by priority, each in its own worktrunk worktree, to their acceptance criteria, then land each branch on main through a pull request (rebase, push, PR, wait for CI, merge, next). "/backlog-work" does the next task, "/backlog-work K-0042" does that task, "/backlog-work all" keeps going until no task qualifies, "/backlog-work land" only merges finished branches. Use when the user says "work the next task", "work the backlog", "process all tasks", "merge the finished branches", or "/backlog-work".
---

# Backlog work

Do Backlog tasks end to end, each in its own git worktree, and land every finished branch on `main` through a pull request. A task is not finished until its branch is merged.

Use the `backlog` CLI for every Backlog change. Never edit files under `.backlog/` directly.

## Modes

- `/backlog-work` — the next task by priority (steps 1–5), then land it (step 6).
- `/backlog-work <ID>` — that task, then land it.
- `/backlog-work <ID> --no-land` — that task, steps 1–5 only. The `all` coordinator gives this to its subagents.
- `/backlog-work all` — run **All tasks** below: implement tasks one after another while landing finished ones.
- `/backlog-work land` — land every ready branch (step 6), start no new task.

## Where things live

- **Backlog state** stays in the main checkout (the repository root, where `.backlog/` is). Run every `backlog` command there, so the next pick sees this task as taken at once. Do not run `backlog` inside the worktree.
- **Code** changes happen only in the worktree.
- Shell state does not carry between Bash calls: use absolute paths and `git -C "$WT"`, or start each command with `cd "$WT" &&`.

## 1. Pick the task

If the user named a task, use it. Otherwise:

```bash
backlog task list --status "To Do" --sort priority --json
```

Take the first task that:

- has no label `needs-input`,
- has every dependency Done **and merged**: Done in `backlog task view <id> --plain` (`Dependency Graph` section), and no unmerged branch left for it (`git branch --list '<dep-id-lowercase>-*' --no-merged origin/main` prints nothing). A Done dependency still waiting to land is not on main yet, so its code would be missing from the new branch.
- has no branch yet: `git branch --list '<id-lowercase>-*'` prints nothing (e.g. `k-0042-*` for `K-0042`).

If none qualifies, say so and stop (in default mode, still run step 6 on any ready branches).

## 2. Read and claim

1. Read `backlog instructions task-execution` if not read in this conversation, and follow it.
2. `backlog task view <id> --plain`. Read the description, criteria, notes, references, and comments.
3. If the task cannot be done without a decision from the user, do not start. Record the questions:
   `backlog task edit <id> --comment "Questions before work: 1. ... 2. ..." --comment-author @claude --add-label needs-input`
   Report them and stop. (`/backlog-triage` style questioning is for when the user is present: if they are, ask with AskUserQuestion instead, record the answers in the task, and go on.)
4. Claim it: `backlog task edit <id> -s "In Progress" -a @claude`

## 3. Create the worktree

Branch name: the lowercase task ID plus a short kebab slug of the title, e.g. `k-0042-policy-show-expanded`.

Sync main (see **Where things live**), then:

```bash
wt switch --create <branch> --base origin/main --no-cd --yes
WT=$(git worktree list --porcelain | awk -v b="refs/heads/<branch>" '$1=="worktree"{p=$2} $1=="branch"&&$2==b{print p}')
```

Worktrees live under `.git/trees_/` (see `~/.config/worktrunk/config.toml`). If `wt switch` fails, report its error and stop; do not fall back to plain `git worktree`.

## 4. Do the work

- Research the current code; do not trust an approach proposed when the task was written.
- Record the plan before coding: `backlog task edit <id> --plan "1. ..."`. If it contains a material product or architecture decision the task did not settle, ask the user (or, unattended, follow step 2.3).
- Work in short loops: change, test, `backlog task edit <id> --append-notes "..."`.
- Follow the repository's CLAUDE.md / AGENTS.md and the docs they point to (review guidelines, error-message style, user docs to update when behavior or flags change).
- Work outside the acceptance criteria: stop and ask whether to widen the task or make a follow-up. Do not create follow-up tasks without approval.

## 5. Finish

1. Read `backlog instructions task-finalization` and follow it: check only criteria you proved with tests or runs, write `--final-summary`, then `-s Done`.
2. Commit in the worktree on the task branch (never on `main`), following the repository's commit conventions (`git log` on main shows them; messages start with the task ID, e.g. `K-0042: ...`). Leave the worktree clean.
3. Before landing, run the repository's full check locally (e.g. `scripts/build`, or what CLAUDE.md names) and fix what fails; CI runs the same check and a red PR blocks the queue.
4. Report: task ID, branch, worktree path, what changed, what was verified and what was not.

The branch is now **ready**: task Done, worktree clean, not merged into `origin/main`.

If the work stalls (tests you cannot fix, a missing decision), leave the task In Progress, add `--comment` with what blocks it and `--add-label needs-input`, commit what you have on the branch, and report. Such a branch is not ready and is never landed.

## 6. Land

GitHub's `main` accepts changes only through pull requests whose `build` check passed on a branch that is up to date with `main`, merged with a merge commit. There is no merge queue, so branches land **one at a time**: only one PR is in flight; the next branch is rebased after the previous one merges.

**Ready branches**, in landing order: every local branch matching a task ID (`git branch --list '<prefix>-*' --no-merged origin/main`) whose task is Done, has no `needs-input` label, and has a clean worktree. Order by the task's dependencies first, then by commit date of the branch tip (oldest first).

For each ready branch `<b>` (task `<id>`, worktree `$WT`):

1. **Sync main.**
2. **Check nobody else changed the branch.** `"${GH_GIT[@]}" ls-remote "$URL" refs/heads/<b>` gives the remote tip (empty if never pushed). If it is not empty and not an ancestor of the local branch (`git merge-base --is-ancestor <remote-sha> <b>`), someone else pushed: stop landing this branch, add a task comment, report it, go to the next.
3. **Rebase.** `git -C "$WT" rebase origin/main`.
   - Clean rebase: go on.
   - Conflicts: `git -C "$WT" rebase --abort`, then resolve them in a fresh context: start a subagent (Agent tool, `general-purpose`): "In worktree `<WT>`, rebase branch `<b>` onto `origin/main` and resolve the conflicts, keeping the intent of both sides (read `backlog task view <id> --plain` in `<root>` for this branch's intent and `git log` on main for the other side). Then run the full check (step 5.3). Do not push. Reply: resolved / failed, what you changed, check results." If it fails, add `--comment` and `--add-label needs-input` to the task, report, go to the next branch.
   - After any conflict resolution, the full check must pass locally before pushing.
4. **Push.** `"${GH_GIT[@]}" push --force-with-lease=refs/heads/<b>:<remote-sha from 2.> "$URL" <b>:refs/heads/<b>` (for a branch never pushed, drop `--force-with-lease`). Only task branches are ever force-pushed; never push to `main`.
5. **Pull request.** If `gh pr view <b> --json number,state` finds none open, create one:
   `gh pr create --base main --head <b> --title "<ID>: <task title>" --body "<final summary, what was verified, what was not>"`.
   Then `gh pr merge <b> --auto --merge`. (If the PR is already mergeable, this merges at once.)
6. **Wait** with a background Bash command (`run_in_background`), not a foreground sleep:

   ```bash
   b=<branch>; sha=$(git -C <root> rev-parse "$b"); end=$((SECONDS+3600))
   while ((SECONDS < end)); do
     read -r state mss < <(gh pr view "$b" --json state,mergeStateStatus -q '"\(.state) \(.mergeStateStatus)"')
     case "$state" in MERGED|CLOSED) echo "$state"; exit 0;; esac
     case "$mss" in BEHIND|DIRTY) echo "$mss"; exit 0;; esac
     run=$(gh run list --branch "$b" --workflow deploy.yml --json headSha,status,conclusion \
           -q "[.[] | select(.headSha==\"$sha\")][0] | \"\(.status) \(.conclusion)\"")
     case "$run" in "completed success"|"") ;; completed*) echo "CI_FAILED $run"; exit 0;; esac
     sleep 30
   done
   echo TIMEOUT
   ```

   (Use the workflow that holds the required check; `.github/workflows/` shows which.) In `all` mode, keep coordinating while it runs; you are notified when it exits.
7. **Act on the result.**
   - `MERGED`: sync main, then `backlog task edit <id> --append-notes "Merged: <PR URL>"`, then `wt step prune --min-age 0s --foreground` in the root (removes worktrees and branches already merged into main; the user's own post-merge hook can't do it from the sandbox). Next branch.
   - `BEHIND` (main moved, e.g. the user merged something) or `DIRTY`: back to 1 for this branch.
   - `CI_FAILED`: get the failure with `gh run view <run-id> --log-failed`, then have a subagent fix it in `$WT` (commit, full check, no push), and go back to 1. On a second failure for the same branch, add a task comment with the failure and `--add-label needs-input`, leave the PR open, report, and go to the next branch.
   - `CLOSED` (closed without merging) or `TIMEOUT`: do not reopen or retry; comment on the task, report, next branch.

Rules:

- Never merge into, commit on, or push to `main` yourself; GitHub merges the PR.
- Never use `--admin`, never disable checks, never edit the ruleset or workflows to get a branch through.
- If `push` or `gh pr create` is refused for permissions, stop landing and report: the sandbox's token needs Contents and Pull requests write access to this repository.

## All tasks

In `all` mode you coordinate and do not implement or resolve conflicts yourself. Two lines of work run at once:

- **Implement**: one subagent at a time works the next task (steps 1–5). Tasks share the Backlog state in the main checkout, so never run two implementers at once.
- **Land**: you land ready branches yourself, one at a time (step 6), while the implementer works.

Loop:

1. If no implementer is running, find the next task with the step 1 rules and start one subagent for it (Agent tool, `general-purpose`, in the background), so each task gets a fresh context:

   > Invoke the `backlog-work` skill with argument `<TASK-ID> --no-land` in the repository at `<repo root>`. The user is not watching: do not ask questions; when a decision is needed, record it as step 2.3 describes and stop. Reply with: task ID, outcome (done / needs-input / failed), branch, worktree path, a two-line summary, and checks you could not run.

2. If no PR is in flight and a branch is ready, start landing it (step 6 up to the background wait).
3. Wait for the next notification (implementer reply, or the PR wait exiting), record it, and act on it (step 6.7 for PRs). A finished implementer makes its branch ready; a merged PR can make tasks that depended on it qualify.
4. Re-read this file (`~/.claude/skills/backlog-work/SKILL.md`) before going back to 1. A long run gets its context summarized, and the summary can lose these rules. Do not rely on memory of what is started, ready, or in flight: rebuild it from Git and Backlog — started tasks have a branch, ready branches follow step 6's definition, and an open PR (`gh pr list --state open`) is the one in flight.

Stop when no task qualifies, no implementer is running, and no ready branch is left (or every one left is blocked with `needs-input`).

Rules:

- Never start a task twice. Its branch marks it as started even if the subagent died before claiming it; report such a task (branch exists, still To Do) as failed.
- If two tasks in a row fail for the same reason (broken build, missing tool), stop starting tasks and report rather than burning through the backlog. Keep landing what is ready.
- Drafts are not touched; triage is `/backlog-triage`.

Report a table of every task touched: ID, title, outcome (merged with PR link / waiting / needs-input / failed), branch, and what the user must do (answer questions, run suites the sandbox could not, look at a PR left open). Then list tasks left in To Do and why each was skipped.
