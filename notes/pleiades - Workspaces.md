---
tags:
  - pleiades
status: built
---

# Workspaces

A workspace is a **git worktree**: another folder attached to the same
repository, each with its own branch. Orca lists them in its sidebar.

| Workspace | Branch | What happens there |
|---|---|---|
| `docs-planning` | `ellienanachi/docs/planning` | the plan (step 1) |
| `docs-study-guide` | `ellienanachi/docs/study-guide` | these notes |
| `feat-structure` | `ellienanachi/feat/structure` | HTML (step 2) |
| `feat-styling` | `ellienanachi/feat/styling` | CSS (steps 3, 4, 6) |
| `feat-interactivity` | `ellienanachi/feat/interactivity` | JS (steps 5, 7) |
| `feat-summary` | `ellienanachi/feat/summary` | my About me text |

> [!important] Key idea
> A new workspace starts from a **commit**. Uncommitted work stays behind
> in the folder it was made in.

- Make one: `git worktree add <folder> -b <branch>`
- See them all: `git worktree list`
- Finish `feat-structure` first: CSS and JS both need the HTML to exist.

**Related:** [[pleiades - Claude agents]], [[pleiades - Start here]]

**Read more:** [Git: git-worktree](https://git-scm.com/docs/git-worktree)
