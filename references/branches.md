# Branches

## The basics

```bash
git branch                       # list local branches, marks current with *
git branch -a                    # list all branches including remote
git branch -vv                   # list branches with tracking info (very useful)

git switch <branch>              # switch to an existing branch
git switch -c <new-branch>       # create and switch to new branch
git switch -c <new> <start>      # create branch starting from <start> (commit/branch/tag)

# older syntax, still works, still common:
git checkout <branch>
git checkout -b <new-branch>
```

**Prefer `git switch` over `git checkout`** for branch operations. It was introduced specifically to disambiguate branch-switching from file-restoring, which `checkout` awkwardly handles both of.

## Naming

Common conventions (pick one and stick with it per repo):
- `feature/add-login`, `fix/session-timeout`, `chore/update-deps`
- `tlee/add-login` (initials prefix — good for personal work on shared repos)
- `issue-1234-add-login`

Avoid spaces, uppercase, and special characters. Slashes are fine and render as folders in most Git UIs.

## Deleting branches

```bash
git branch -d <branch>           # safe delete — refuses if branch has unmerged commits
git branch -D <branch>           # force delete — even if unmerged
git push origin --delete <branch>  # delete branch on remote
```

If the user wants to clean up branches that were already merged on the remote (common after PR merges):

```bash
git fetch --prune                # remove remote-tracking refs for deleted branches
# then locally:
git branch --merged main | grep -v '^\*\|main\|master' | xargs -n 1 git branch -d
```

That one-liner deletes local branches that are merged into main. Explain it before running.

## Renaming

```bash
git branch -m old-name new-name          # rename local branch
git branch -m new-name                   # rename current branch

# to rename on remote, you delete old and push new:
git push origin :old-name new-name
git push origin -u new-name
```

## Tracking remote branches

A "tracking" relationship tells Git which remote branch your local branch pairs with, so `git push` and `git pull` know where to go.

```bash
git branch -vv                                  # shows tracking relationships
git branch --set-upstream-to=origin/main main   # set tracking explicitly
git push -u origin <branch>                     # push and set tracking in one step
```

The `-u` (or `--set-upstream`) flag on push is the typical way to publish a new branch.

## Checking out a PR branch

If the user wants to check out someone's pull request locally:

```bash
git fetch origin pull/<PR-number>/head:<local-branch-name>
git switch <local-branch-name>
```

(For GitLab, replace `pull` with `merge-requests`.)

## Detached HEAD

If the user ends up "detached" — usually from `git checkout <commit-sha>` — they're viewing history but not on any branch. Any commits they make will be orphaned when they switch away.

To fix:
```bash
git switch -c new-branch-name    # turn current state into a new branch
# or
git switch main                  # just go back to a branch (loses any new commits made while detached)
```

If they made commits while detached and already switched away, those commits are recoverable via `git reflog` — see `undo.md`.
