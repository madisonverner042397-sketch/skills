---
name: "using-git-worktrees"
description: "Use when starting feature work that needs isolation from the current workspace, or before executing an implementation plan: make sure an isolated workspace exists."
---

# Using Git Worktrees

Adapted from obra/superpowers (MIT).

A worktree is a second checkout of the same repository in its own folder, on its own branch, so feature work never disturbs the main copy. Say in one line that you're using this skill.

## Step 0: are you already isolated?

```sh
git rev-parse --git-dir --git-common-dir
```
If the two paths differ, you're already in a linked worktree, so carry on. Guard against submodules, which also make them differ: check `git rev-parse --show-superproject-working-tree`, and if it prints a path you're in a submodule, not a worktree.

If you're in a normal checkout, ask before creating a worktree, unless the user has already said what they prefer.

## Step 1: create the workspace

**1a. Prefer native tools.** If the harness has its own worktree or isolation feature, use it. Bypassing it leaves state the harness can't manage.

**1b. Fallback: plain git.** Pick the folder in this order:
1. Wherever the user said
2. An existing `.worktrees/` or `worktrees/` folder
3. Default: `.worktrees/`

Check that the folder is git-ignored (`git check-ignore .worktrees`) and add it to `.gitignore` if not, so the worktree never gets committed. Then:
```sh
git worktree add .worktrees/<branch> -b <branch>
```
If the sandbox blocks this, work in place on a new branch and say so.

## Step 2: set up the project

Detect the project type and install dependencies: `package.json` (npm/pnpm/yarn install), `Cargo.toml` (cargo build), `pyproject.toml` or `requirements.txt` (pip/uv), `go.mod` (go mod download).

## Step 3: check the baseline

Run the test suite before changing anything. If tests fail, report it and ask how to proceed; otherwise you can't tell your breakage from what was already broken. If they pass, report the workspace as ready.

## Rationalizations

| Thought | Rebuttal |
|---|---|
| "It's a small change, I'll work in main" | Small changes grow; isolation costs one command |
| "Tests were passing yesterday" | Run them; yesterday isn't a baseline |
| "I'll add it to .gitignore later" | Later is after it's been committed |