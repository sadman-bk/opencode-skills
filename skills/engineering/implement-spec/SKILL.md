---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
metadata:
  opencode/autoinvoke: false
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Use the `subagent` tool, and delegate all hands-on work to subagents, including debugging. Every subagent runs in the background and cannot start subagents of its own (OpenCode's default nesting depth is 1).

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

Use the `implementer` agent for implementer subagents and the `merger` agent for merger subagents; make as many `subagent` calls as the frontier allows in one turn for maximum concurrency. If those agents are not installed, run `/setup-skills`, or use `general`.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch and keep it checked out in your own (main) worktree: merges land there. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - creates its worktree with `worktree_create` (named after the ticket), then moves its own session into it with `session_move`, both from OpenCode's `opencode` Code Mode namespace (called through `execute`), doing no repo work until a later call;
   - creates its ticket branch from the integration branch tip (a new worktree can start on a detached HEAD), or resets onto that tip if the branch exists;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch, in its no-ask mode so the run doesn't stall on a question. Fix all issues raised by the code review in a single fresh **implementer subagent**. Don't guess answers to the review's open questions; carry them to step 8.

8. If a draft PR exists, rewrite its body (keeping the closing references and listing the review's open questions), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch. Either way, list the review's open questions in the final report.

9. Clean up all **implementer subagent** worktrees with `worktree_remove` from the same `opencode` namespace (find them with `worktree_list`).
