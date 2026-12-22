# opencode-skills

## 2.3.0

### Minor Changes

- [#14](https://github.com/sadman-bk/opencode-skills/pull/14) [`41b48fe`](https://github.com/sadman-bk/opencode-skills/commit/41b48fe015540210e01120af86442010d13ff381) Thanks [@sadman-bk](https://github.com/sadman-bk)! - Sync with upstream `mattpocock/skills`, rewritten for OpenCode v2:
  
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

## 2.2.0

### Minor Changes

- [`9d6e552`](https://github.com/sadman-bk/opencode-skills/commit/9d6e55230f8e25628485a5f980a7c98c5bda072a) Thanks [@sadman-bk](https://github.com/sadman-bk)! - `code-review` now asks its open questions with the `question` tool before it reports, instead of leaving them under "Questions for the author" in the review. Answers are folded back into the findings, and only questions that are still unanswered appear in the report's **Open questions** list. Dismissing the form leaves every question open and the review carries on. A new no-ask mode skips the `question` tool and lists the questions in the report instead. The review uses it when the caller asks for it, when the tool is unavailable, or when the session is non-interactive. `implement-spec` runs its closing review in no-ask mode and lists the open questions in its final report, and `implement` notes that its review may ask questions.

## 2.1.0

### Minor Changes

- [#8](https://github.com/sadman-bk/opencode-skills/pull/8) [`5754a1a`](https://github.com/sadman-bk/opencode-skills/commit/5754a1abde3102fe0428afbf49f457bb905499db) Thanks [@sadman-bk](https://github.com/sadman-bk)! - `code-review` now reviews on three axes: a new **Risk** axis (bugs, edge cases, regressions, security, missing tests) joins Standards and Spec. It writes a shared brief for the sub-agents, sizes the dispatch to the diff, verifies Blocker and Major findings before reporting, and ends with a verdict. With no spec, the Spec axis runs on inferred intent instead of being skipped. It also accepts a PR, uncommitted work, or no target at all (it falls back to the default branch). The `code-reviewer` agent is now fully read-only: it denies every tool except reads, glob, grep and an allowlist of read-only `git` and `gh` commands, with shell redirects blocked. Run `/setup-skills` again and accept the agent update when it shows the difference for `code-reviewer.md`.

## 2.0.1

### Patch Changes

- [#4](https://github.com/sadman-bk/opencode-skills/pull/4) [`22a5c01`](https://github.com/sadman-bk/opencode-skills/commit/22a5c017f07aeb3844d7d33d4f9896d3e282bae1) Thanks [@sadman-bk](https://github.com/sadman-bk)! - `setup-skills` and `setup-ts-deep-modules` now offer to rename a legacy `CLAUDE.md` to `AGENTS.md` instead of editing it, because OpenCode stops reading `CLAUDE.md` once an `AGENTS.md` exists. The in-progress `software-factory` skill is removed.

## 2.0.0

### Major Changes

- [#1](https://github.com/sadman-bk/opencode-skills/pull/1) [`cbdfeb9`](https://github.com/sadman-bk/opencode-skills/commit/cbdfeb9f9caee75a899f980ae0e1ec3875eb6a80) Thanks [@sadman-bk](https://github.com/sadman-bk)! - Ship as an OpenCode v2 plugin and drop every other harness. User-invoked skills use `metadata: { opencode/autoinvoke: false }` and every skill gets a slash command from the plugin. `agents/openai.yaml`, `.claude-plugin/` and `scripts/link-skills.sh` are removed. `setup-matt-pocock-skills` is now `setup-skills`, `ask-matt` is `ask-skills`, `git-guardrails-claude-code` is `git-guardrails` (OpenCode permission rules), and `claude-handoff` is `background-handoff`. Four subagent definitions ship in `agents/`, and `setup-skills` copies them into the user's agents directory.
