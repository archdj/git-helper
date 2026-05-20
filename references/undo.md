# Undoing Things

The most important thing to know: **Git almost never loses committed work**, even when it looks like it did. `git reflog` is the safety net.

## The undo decision tree

Ask what state the changes are in:

| State | Command |
|---|---|
| Changed in working directory, not staged | `git restore <file>` |
| Staged but not committed | `git restore --staged <file>` (then optionally `git restore <file>` to also discard) |
| Committed, not pushed, want to edit the commit | `git commit --amend` |
| Committed, not pushed, want to undo the commit but keep changes | `git reset HEAD~` (soft/mixed) |
| Committed, not pushed, want to throw changes away entirely | `git reset --hard HEAD~` |
| Committed AND pushed, on a shared branch | `git revert <sha>` (makes a new commit that undoes the old one) |
| Accidentally deleted a branch or made bad reset | `git reflog` then `git reset --hard <sha>` |

## Unstaging

```bash
git restore --staged <file>           # unstage, keep changes in working directory
git reset HEAD <file>                 # older equivalent
```

## Discarding uncommitted changes

```bash
git restore <file>                    # discard working-dir changes to one file
git restore .                         # discard all working-dir changes
git checkout -- <file>                # older equivalent
```

**This is destructive** — the user loses uncommitted work. Confirm before running.

For untracked files (never been added to git):
```bash
git clean -n                          # dry run — shows what would be deleted
git clean -f                          # actually delete untracked files
git clean -fd                         # also untracked directories
```

Always suggest `-n` first so the user sees what will disappear.

## Undoing commits

### Reset modes

```bash
git reset --soft HEAD~                # undo commit, keep changes staged
git reset --mixed HEAD~               # undo commit, keep changes unstaged (default)
git reset --hard HEAD~                # undo commit AND throw away the changes
```

`HEAD~` means "one commit before HEAD." `HEAD~3` means three commits before. You can also reset to a specific SHA: `git reset --hard abc1234`.

### Revert

If the commit is already pushed and others may have pulled it, **don't reset** — that rewrites history. Use revert instead, which creates a *new* commit that undoes the bad one:

```bash
git revert <sha>                      # creates new commit undoing <sha>
git revert HEAD                       # undo the most recent commit
git revert -n <sha>                   # revert changes to working directory, don't commit yet
```

## Recovering "lost" work with reflog

`git reflog` shows everywhere HEAD has been — commits are kept for ~90 days by default, even if no branch points to them.

```bash
git reflog                            # show recent HEAD movements
```

Example output:
```
abc1234 HEAD@{0}: reset: moving to HEAD~
def5678 HEAD@{1}: commit: That good commit I just nuked
9999aaa HEAD@{2}: commit: Previous work
```

To recover the "lost" commit:
```bash
git reset --hard def5678              # or git reset --hard HEAD@{1}
# or, safer: put it on a new branch
git branch recovered def5678
```

Situations where reflog is a lifesaver:
- Accidentally ran `git reset --hard` and lost commits
- Deleted a branch that had unmerged work
- Bad rebase left things scrambled
- Amended a commit and wanted the old version back

## Recovering a deleted file from history

```bash
git log --all --full-history -- <path>    # find commits that touched this file
git show <sha>:<path>                     # view file content at that commit
git checkout <sha> -- <path>              # restore file from that commit into working dir
```

## Common "I messed up" scenarios

**"I committed to the wrong branch":**
```bash
git log -1                            # note the commit SHA
git reset HEAD~                       # undo the commit on current branch
git stash                             # save the uncommitted changes
git switch correct-branch
git stash pop
git commit -m "..."
```

Or, more directly:
```bash
git switch correct-branch
git cherry-pick <sha-of-the-commit>
git switch wrong-branch
git reset --hard HEAD~
```

**"I pushed sensitive data (password, API key)":**
1. **Rotate the credential immediately** — assume it's compromised.
2. Then remove from history with `git filter-repo` (preferred) or BFG Repo-Cleaner. This rewrites history and requires force-pushing and coordinating with all collaborators.
3. Just deleting the file in a new commit is **not enough** — the old commit still contains the secret.

**"I ran `git reset --hard` and lost uncommitted work":**
Uncommitted work is the one thing reflog can't recover — reflog tracks commits, not uncommitted changes. Check editor history, IDE local history (VSCode, JetBrains), or OS-level backups.

If the user had run `git stash` or `git add` beforehand, there may still be dangling objects recoverable via `git fsck --lost-found`, but it's a long shot.
