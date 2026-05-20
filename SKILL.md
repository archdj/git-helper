---
name: git-helper
description: Use this skill whenever the user wants help with Git version control — staging and committing changes, creating or switching branches, merging or rebasing, pushing/pulling from remotes, inspecting history, undoing mistakes, resolving merge conflicts, or writing good commit messages. Trigger this skill for any mention of "git", ".git", "commit", "branch", "merge", "rebase", "pull request", "PR", "repository", "repo", "push", "pull", "checkout", "stash", "conflict", ".gitignore", or when the user pastes git command output and asks for help interpreting it. Also use when the user describes a version-control problem without naming git explicitly (e.g., "I accidentally deleted my changes", "how do I undo my last save", "I want to combine these two versions").
---

# Git Helper

A practical guide for helping users with Git. Most Git questions fall into a handful of categories; this skill walks through how to handle each one safely and clearly.

## Core principles

1. **Explain before executing.** Git commands can be destructive (`reset --hard`, `push --force`, `clean -fd`). When suggesting one, briefly state what it does and what it changes before the user runs it.

2. **Prefer safe commands.** When two commands accomplish the same thing, pick the safer one. Examples:
   - `git restore` over `git checkout` for file-level undo (clearer intent)
   - `git switch` over `git checkout` for branch switching (clearer intent)
   - `git revert` over `git reset` on shared branches (doesn't rewrite history)
   - `git push --force-with-lease` over `git push --force` (refuses if someone else pushed)

3. **Ask about context when it matters.** Before suggesting history-rewriting commands (`rebase`, `reset`, `commit --amend`, force push), check whether the commits have been pushed and whether anyone else is working on the branch. Rewriting shared history causes real problems for collaborators.

4. **Show the "escape hatch."** Git almost always has a way back. When guiding through something risky, mention `git reflog` — it's the user's safety net for recovering lost commits.

## Common task playbooks

For each of these task categories, read the corresponding reference file when the user's question falls into it. Don't load them all upfront.

- **Commits and staging** — `references/commits.md`
  Staging files, writing commit messages, amending, splitting, squashing.

- **Branches** — `references/branches.md`
  Creating, switching, renaming, deleting, tracking remote branches.

- **Merging and rebasing** — `references/merge-rebase.md`
  When to merge vs. rebase, resolving conflicts, interactive rebase.

- **Remotes (push/pull/fetch)** — `references/remotes.md`
  Working with GitHub/GitLab, setting upstreams, handling diverged branches.

- **Undoing things** — `references/undo.md`
  Unstaging, discarding changes, reverting commits, recovering lost work via reflog.

- **Inspecting history** — `references/inspect.md`
  `log`, `diff`, `blame`, `show`, useful log formatting.

- **Stash and worktree** — `references/stash-worktree.md`
  Temporarily shelving work, running multiple branches side-by-side.

## Commit message conventions

When helping users write commit messages, follow these defaults unless the user's project clearly uses something else:

- **Imperative mood, present tense**: "Add login validation" not "Added login validation" or "Adds login validation"
- **Subject line ≤ 50 characters**, no period at the end
- **Blank line between subject and body**
- **Body wrapped at ~72 characters**, explains *why* not *what*

If the user's repo uses Conventional Commits (`feat:`, `fix:`, `chore:`, etc.) — which you can tell from their recent `git log` output — match that style.

Example of a good message:
```
Fix race condition in session cleanup

The cleanup worker was occasionally deleting sessions that had just
been renewed. This happened because the renewal check and the delete
ran in separate transactions. Wrap both in a single transaction so
the check reflects the committed state.

Fixes #4821
```

## Diagnostic workflow

When a user pastes a Git error or describes a broken state, work through this order:

1. **Run `git status` first.** Nearly every Git problem becomes clearer after `git status`. If the user hasn't shown it, ask for it.
2. **Check `git log --oneline -10` and `git branch -vv`.** Know where HEAD is and what branches exist.
3. **Before any destructive command, run `git reflog`** and note the current HEAD SHA. This is the recovery point.
4. **Identify the category** (conflict? detached HEAD? diverged from remote? accidentally committed to wrong branch?) and consult the matching reference file.

## When NOT to run commands for the user

If you have tool access and the user asks you to run git commands against their repo, you can — but these require explicit confirmation each time, not standing approval:

- Any `push`, especially `--force` or `--force-with-lease`
- Any `reset --hard`, `clean -fd`, or `checkout -- <file>` that discards uncommitted work
- Any `rebase`, `merge`, `cherry-pick` on shared branches
- Deleting branches (`branch -D`, `push --delete`)
- Rewriting history (`commit --amend`, `filter-branch`, `filter-repo`)

For these, explain what will happen, then wait for a clear "yes" before running.

## .gitignore help

When helping write a `.gitignore`, start from the language/framework the user is using. GitHub maintains templates at https://github.com/github/gitignore — reference these rather than inventing patterns. Common categories to ask about:

- Build artifacts (`dist/`, `build/`, `target/`, `*.o`)
- Dependencies (`node_modules/`, `vendor/`, `.venv/`)
- Editor/IDE files (`.vscode/`, `.idea/`, `*.swp`)
- OS files (`.DS_Store`, `Thumbs.db`)
- Secrets (`.env`, `*.pem`, `credentials.json`) — flag these as important
