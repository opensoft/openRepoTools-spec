# Non-Lane Worktree and Branch Tracking — Pointer Note

Status: brainstorm
Kind: reference
Summary: A pointer to a codeXfactory brainstorm proposing that openRepoTools track and retire worktrees no lane owns, record branch ages and charters, and provide a split, on the SQL register's database after v1.3.0.
Topics: worktree-hygiene, branch-aging, foreign-trees, sql-register, lane-worktrees, watcher, charter, split
Repository context: openRepoTools as owner of the mechanics; codeXfactory as consumer and database host
Captured: 2026-12-29

## Where the full document is

`ideation/brainstorm/worktree-branch-tracking-and-charters.md` in the codeXfactory repository (`codeXfactory/codeXfactory`). On 2026-12-29 it was committed on the local branch `ideation/worktree-branch-tracking-and-charters` there, not yet pushed or merged.

## What it asks of openRepoTools

- **A repository entry point for the sweep**, `lane-worktrees sweep --repo <checkout>`, for registered worktrees no lane's inventory names. Today these are FOREIGN: listed, and left unless a lane sweeps them on a person's word.
- **An owner record for every worktree, whatever tool made it.** The current proposal is a watcher, one per workstation, that reads git every few minutes and records what is new, possibly hosted by v1.3.0's register service (`lanes-index serve`). A `post-checkout` hook was chosen first and is now optional in the proposal. Brett Heap has not decided between them. Unowned becomes a reported state, never read as abandoned.
- **A bulk `adopt`** for trees that already exist.
- **Branch ages** tracked across a repository, local and remote.
- **A charter for each branch and worktree**: its goal, what is in and out of scope, and each amendment, stored in the database by repository and branch. Agents are pointed to it through the instruction files (`AGENTS.md`, `CLAUDE.md` and the others), not session hooks, and a `charter check` command lets an engineer or agent test work against it.
- **A `split`** that executes an agreed plan: it builds each new branch and worktree with its charter first, keeps a backup ref, changes the original last, and never rewrites a pushed branch.
- **Storage in the SQL register's PostgreSQL database**, never the lanes file, so the feature adds no register lock and no git push. The sweep still confirms against git and the disk before any removal.
- **A report trigger that does not depend on `lane-start`**; codeXfactory would hold the schedule and each repository's policy.

codeXfactory's side, for context: an advisory drift check by its PM Forman, and a proposal that sorts off-topic work into ideas for `split` to move.

## Why it is only a note here

Brett Heap chose openRepoTools as the home on 2026-12-29 ("we should probably make this part of openRepoTools and then used in codeXfactory"). Feature 007, the SQL register, is in its v1.3.0 release work, and this idea builds on it without changing it. The intent is to bring it here as an OpenSpec change after v1.3.0 is tagged.

## Related material in this repository

- [Crash-Consistent Lane Worktree Recovery](lane-worktree-recovery-state-overview.md), which covers a lane's own worktrees.
- OpenSpec change `add-sql-register` and `opensoft/openRepoTools#165`.

## Open before any proposal

- Whether v1.3.0 moves the existing worktree inventory into the database or leaves it in files.
- Whether a standing word may authorize removing unowned trees that are merged, clean and quiet for 14 days.
- Whether a budget on open worktrees warns or refuses.
- Whether the watcher replaces the git hook, and whether the register service may host it.
