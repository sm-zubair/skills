---
name: jira-ticket-loop
description: 'Pull Jira tickets in "To Do" and implement them end to end: read description, comments and subtasks, rank by epic and due date, branch per ticket, move each to In Progress, code, verify, comment, then transition forward. User-invoked only (@jira-ticket-loop) — deliberately not advertised to the model.'
license: MIT
disable-model-invocation: true
---

# Jira ticket loop

Take the selected To Do tickets, implement each on its own branch, keep Jira in sync: **To Do → In Progress → (next status)**.

## 1. Connect once

- `getAccessibleAtlassianResources` -> `cloudId`. Pass `cloudId` as a **top-level** argument on every call; reuse it for the whole run.
- Nothing gets coded before the ticket is fully read (step 3).

## 2. Pick the space/project and tickets

1. **List spaces first.** Call `listJiraProjects` (paged) and show every available Jira space/project (key, name). Do not guess.
2. **Ask the user to select one space/project** whose tickets need to be done. Wait for the answer; if only one exists, confirm it.
3. **Fetch the backlog** for the selected project:
   ```
   project = <KEY> AND status = "To Do" ORDER BY duedate ASC
   ```
   Add `assignee = currentUser()` only if the user says "mine". `searchJiraIssuesUsingJql` first for keys, then `getJiraIssue` per key.
4. **Ask what to do.** Show the found tickets (key, summary, due/epic). Ask if they want to do all tickets or only selected ones. If selected, present an interactive multi-select (use the `question` tool, `multiple: true`) listing each ticket as an option; proceed with only the chosen tickets. If none chosen or no tickets, stop.
## 3. Read before you rank

For each candidate ticket collect:

- Description and acceptance criteria.
- **All comments, oldest → newest.** A To Do ticket is often a QA bounce-back. Look for the previous branch/PR, what QA rejected, and follow-ups added after the first pass. Never start over — continue the existing branch.
- Subtasks and their statuses.
- Parent epic (and its due date), the ticket's own due date, blocks / blocked-by links, attachments and screenshots.

## 4. Rank the work

In order:

1. Tickets that block others; QA bounce-backs that already have a promised date.
2. Epic: finish an epic already in flight before opening a new one — a feature ships together.
3. Earliest due date.

Write the resulting order down before starting. If a ticket needs information you do not have (credentials, design, product decision), skip it and say so instead of guessing.

## 5. Execute

**Always work in a git worktree — never in the main working directory.** One worktree per ticket, all of them under `.worktrees/` at the repo root.

```
git check-ignore -q .worktrees || echo ".worktrees/" >> .gitignore   # keep it ignored
git worktree add .worktrees/PROJ-123 -b <type>/PROJ-123-short-slug <base>
```

- If `.worktrees/` was missing from `.gitignore`, add it and commit that change on the base branch before branching.
- Use `opencode.worktree_create` for the same layout when available; otherwise `git worktree add` as above.
- **Ticket has subtasks** → one worktree, one branch, subtasks one at a time in order. Commit per subtask, close each when its piece is done.
- **No subtasks** → one subagent per ticket, in parallel, each in its own `.worktrees/PROJ-123` worktree so they don't overwrite each other. No worktree support → serialize tickets that touch the same files.
- Keep concurrency around 3–4.

## 6. Per-ticket checklist

1. **Move to In Progress before the first edit.** List the issue's available transitions, pick the one whose target is "In Progress" — names are per workflow, so match the target status, never a hardcoded id.
2. **Branch in a worktree:** reuse the `PROJ-123` branch if it exists (`git branch -a` plus any branch/PR linked in comments) and check it out into `.worktrees/PROJ-123`; otherwise `git worktree add .worktrees/PROJ-123 -b <type>/PROJ-123-short-slug <base>`.
3. **Implement** following the patterns already in the touched package — read its `AGENTS.md` / `README` first.
4. **Verify** with what the repo actually has: lint, typecheck, its test or selfcheck harness. Do not invent build steps.
5. **Commit** with the ticket key in the message.
6. **Comment on the ticket:** what changed, areas/files touched, branch, commit sha, how it was verified, anything QA must know.
7. **Move forward** only when the work is genuinely done (acceptance criteria met, verification green): list transitions again and pick the workflow's next state after In Progress (usually In Review / QA).
8. Close the subtasks you finished; when a parent's subtasks are all done, transition the parent too.
9. **Clean up the worktree once the ticket is done** (transitioned forward, verification green): `git worktree remove .worktrees/PROJ-123` and `git worktree prune`. Delete the leftover folder if any. The branch stays in the repo, checked out nowhere, so `git switch <branch>` in the main directory works like a normal branch.

## 7. Never

- Move a ticket forward while build/lint/typecheck fail or a criterion is unverified. Comment the blocker and leave it In Progress.
- Force-push, rewrite someone else's branch, or touch tickets outside the batch.
- Hardcode status or transition names — always read the issue's transitions.
- Code in the main working directory or in a worktree outside `.worktrees/`.

## 8. Report

One table: key · summary · branch · status now · commit · blocker. Then confirm every worktree under `.worktrees/` was removed, and state what you skipped and why, plus any question that needs a human.
