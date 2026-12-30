# Non-Lane Worktree and Branch Tracking — Pointer Note

Status: brainstorm
Kind: reference
Summary: A pointer to a codeXfactory brainstorm proposing that openRepoTools track and retire worktrees no lane owns, and branch ages, on the SQL register's database after v1.3.0.
Topics: worktree-hygiene, branch-aging, foreign-trees, sql-register, lane-worktrees
Repository context: openRepoTools as owner of the mechanics; codeXfactory as consumer and database host
Captured: 2026-12-29

## Where the full document is

`ideation/brainstorm/worktree-branch-tracking-and-charters.md` in the codeXfactory repository (`codeXfactory/codeXfactory`). On 2026-12-29 it was written to that repository's main checkout and not yet committed.

## What it asks of openRepoTools

- **A repository entry point for the sweep**, `lane-worktrees sweep --repo <checkout>`, for registered worktrees no lane's inventory names. Today these are FOREIGN: listed, and left unless a lane sweeps them on a person's word.
- **An owner record stamped by a `post-checkout` hook** when a worktree is new, so a tree made by any tool has an owner. Unowned becomes a reported state, never read as abandoned.
- **A bulk `adopt`** for trees that already exist.
- **Branch ages** tracked across a repository, local and remote.
- **Storage in the SQL register's PostgreSQL database**, never the lanes file, so the feature adds no register lock and no git push. The sweep still confirms against git and the disk before any removal.
- **A charter for each branch and worktree**: its goal, what is in and out of scope, and each amendment, extending the owner record; and a split that moves named commits or files to a new branch with its own charter. codeXfactory would run an advisory drift check against it.
- **A report trigger that does not depend on `lane-start`**; codeXfactory would hold the schedule and each repository's policy.

## Why it is only a note here

Brett Heap chose openRepoTools as the home on 2026-12-29 ("we should probably make this part of openRepoTools and then used in codeXfactory"). Feature 007, the SQL register, is in its v1.3.0 release work, and this idea builds on it without changing it. The intent is to bring it here as an OpenSpec change after v1.3.0 is tagged.

## Related material in this repository

- [Crash-Consistent Lane Worktree Recovery](lane-worktree-recovery-state-overview.md), which covers a lane's own worktrees.
- OpenSpec change `add-sql-register` and `opensoft/openRepoTools#165`.

## Open before any proposal

- Whether v1.3.0 moves the existing worktree inventory into the database or leaves it in files.
- Whether a standing word may authorize removing unowned trees that are merged, clean and quiet for 14 days.
- Whether a budget on open worktrees warns or refuses.
