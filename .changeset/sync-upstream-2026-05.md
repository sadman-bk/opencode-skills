---
"opencode-skills": minor
---

Sync with upstream `mattpocock/skills`, rewritten for OpenCode v2:

- `code-review` diffs a fixed point with `git diff --merge-base`, so uncommitted work is reviewed too, lists untracked files with `git ls-files --others --exclude-standard`, and no longer caps sub-agent reports at a word count.
- `implement` fetches a ticket's spec along with the ticket, commits before calling `code-review`, and reviews every commit made in the session.
- `implement-spec` delegates all hands-on work to subagents, including debugging. Before marking a draft PR ready, it rewrites the PR body and comments the review's reports on it.
- `grilling` waits for its `explore` subagent before asking the next round, and is done only when every fact has been looked up.
- `wayfinder`: research tickets always block a grilling ticket, the map isn't done until **Not yet specified** is empty, and resolutions go under the map's `## Decisions so far` heading. The GitHub frontier query reads the map's sub-issues.
- `domain-modeling` bolds related glossary terms inside definitions, links to the bounded context definition, and says what happens to an ADR when the code moves on.
- `setup-skills` detects bounded contexts instead of monorepo signals, leaves a `CONTEXT.md` that is an agent context file alone, and points GitLab repos at `pr` for merge requests. The GitLab template uses `glab mr note create`.
- `to-tickets` names the parent issue's title, and the Parent section is optional.
- `tdd` adds the mock drift anti-pattern. `handoff` dates the document and warns that its claims may be stale. `teach` only cites URLs opened in the session. `prototype`, `retro`, `improve-codebase-architecture`, `wizard` and `setup-ts-deep-modules` get small fixes.
- In-progress: `chief-of-staff` is renamed to `ea`, and `perfect-docs` is new. Misc: `setup-pre-commit` is removed.
