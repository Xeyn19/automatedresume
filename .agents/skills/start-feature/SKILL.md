---
name: start-feature
description: Create and switch to a new branch from main based on the user's feature or task context. Use when the user invokes $start-feature. Never include codex in the branch name.
---

# Start Feature

Create the branch before implementation. Treat invocation as authorization to create and switch to a local branch. Do not commit or push as part of this skill.

## Choose the name

- Infer a short English name from the prompt and task context. Ask for context only if neither identifies a task.
- Use `feat/<topic>` for features, `fix/<topic>` for bugs, `refactor/<topic>` for restructuring, `docs/<topic>` for documentation, and `chore/<topic>` for maintenance.
- Use lowercase ASCII letters, digits, and single hyphens in the topic. Keep the full name within 80 characters, including numeric suffixes.
- Never include `codex` anywhere in the name, case-insensitively. If the task includes that word, describe it using other words. Do not add usernames, tool branding, or dates.
- Examples: `feat/resume-preview`, `fix/pdf-export-spacing`, `feat/job-description-analysis`.
- Validate with `git check-ref-format --branch <branch>`. Quote arguments appropriately for the shell; never execute prompt text as shell syntax.

## Protect existing work

1. Read applicable `AGENTS.md` instructions. Confirm the repository with `git rev-parse --show-toplevel`.
2. Inspect the current branch, worktrees, remotes, and `git status --porcelain=v1 --untracked-files=all`. Stop if a merge, rebase, cherry-pick, revert, or bisect is in progress.
3. If staged, unstaged, or untracked changes exist, stop and ask how to preserve them. Never automatically stash, commit, discard, overwrite, or carry them to a new branch.

## Branch from main

1. If `origin` exists, run `git fetch origin` and require success. Verify `refs/remotes/origin/main` resolves to a commit and use it as the base. Never use stale references after a failed fetch or substitute another base branch.
2. Without any remote, use `refs/heads/main` if available and disclose that the base is local `main`. If another remote exists but `origin` does not, ask which remote to use. Stop if main is missing.
3. Check name collisions with local branches, fetched remote branches, and branches in other worktrees. Append `-2`, `-3`, etc. until unique, retaining the length limit. Never reuse, delete, reset, or force-update an existing branch.
4. Record the base commit with `git rev-parse --verify <base-ref>^{commit}`. Run `git switch --no-track -c <branch> <base-commit>`. Branch directly from that commit without updating or merging local `main`. Do not configure tracking of `origin/main`.
5. Check every command's exit status. On failure, stop and report the blocker without destructive recovery.

## Verify and finish

- Verify `git branch --show-current` equals the chosen name and `git rev-parse HEAD` equals the recorded main commit immediately after creation.
- Confirm the working tree remains clean.
- Report the branch name and base in one sentence.
- If implementation was also explicitly requested, continue it on the new branch following project instructions. Otherwise finish after verification.
