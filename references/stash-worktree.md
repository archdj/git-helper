# Stash and Worktree

## git stash

Shelves uncommitted changes so you can work on something else, then restore them later. Useful when you need to switch branches mid-work, pull changes, or try something experimental.

### Basic stash commands

```bash
git stash                             # stash tracked changes (both staged and unstaged)
git stash -u                          # also include untracked files
git stash -a                          # include everything, even gitignored files
git stash push -m "WIP: login form"   # stash with a message
git stash push -p                     # interactively choose what to stash
git stash push <file>                 # stash specific file(s)
```

### Viewing and applying stashes

```bash
git stash list                        # list all stashes
git stash show                        # summary of most recent stash
git stash show -p                     # full diff of most recent stash
git stash show -p stash@{2}           # specific stash
git stash apply                       # apply most recent, keep it in stash list
git stash pop                         # apply most recent, remove from stash list
git stash apply stash@{1}             # apply specific stash
git stash drop stash@{0}              # delete a stash
git stash clear                       # delete all stashes
```

**`pop` vs `apply`**: `pop` deletes the stash after applying. If the apply might conflict, prefer `apply` — you can always `drop` it later once you've confirmed things worked.

### Stash on wrong branch

If you stashed on the wrong branch:
```bash
git switch correct-branch
git stash pop                         # stashes are global, not per-branch
```

### Stash to a branch

If a stash represents substantial work that should become its own branch:
```bash
git stash branch new-branch stash@{0}
```
This creates the branch from the commit the stash was made on, then applies and drops the stash.

### Common gotchas

- `git stash` doesn't stash untracked files by default — you need `-u`. Users often hit this when they've added new files but not yet `git add`-ed them.
- `git stash` doesn't save changes to files in `.gitignore` — you need `-a` for that (rarely needed).
- Stashes don't show up in `git log` or `git reflog` directly — `git stash list` is the only way to see them.

## git worktree

Worktrees let you have **multiple branches checked out in different directories at the same time** — sharing a single `.git` directory. Huge productivity boost when you need to jump between branches without losing state.

### Adding a worktree

```bash
git worktree add ../myrepo-hotfix hotfix-branch        # check out existing branch
git worktree add -b new-feature ../myrepo-feature main # new branch from main
```

Now the user has two directories — one for their main work, one for the hotfix — each on a different branch, with no stashing or committing needed to switch.

### Listing and removing

```bash
git worktree list                     # show all worktrees
git worktree remove ../myrepo-hotfix  # remove worktree (directory must be clean)
git worktree prune                    # clean up admin files for deleted worktrees
```

### When to suggest worktrees

- User is deep into a feature and gets a "fix this prod bug now" request
- Running long tests/builds while continuing to work on other branches
- Comparing behavior across branches side by side
- Reviewing someone else's PR without losing your current work

### Gotchas

- You can't check out the same branch in two worktrees simultaneously.
- Submodules and hooks can behave subtly differently in worktrees — most of the time fine, but worth knowing if something strange happens.
- Deleting a worktree's directory manually (instead of `git worktree remove`) leaves dangling admin files. Run `git worktree prune` to clean them up.
