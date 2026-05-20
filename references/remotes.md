# Remotes (push, pull, fetch)

## Listing and configuring remotes

```bash
git remote -v                                    # list remotes with URLs
git remote add origin git@github.com:user/repo.git
git remote set-url origin <new-url>              # change remote URL
git remote rename origin upstream                # rename remote
git remote remove <name>                         # remove remote
```

"origin" is a convention, not a requirement — it's just the default name for the remote you cloned from. When working with forks, the convention is:
- `origin` = your fork
- `upstream` = the original repository

## Fetch vs. pull

- **`git fetch`** downloads remote changes but doesn't modify your working branch. Safe, always.
- **`git pull`** = `git fetch` + `git merge` (or `rebase`, depending on config). Modifies your current branch.

When in doubt, **fetch first**, then inspect with `git log origin/main..HEAD` and `git log HEAD..origin/main` to see what's ahead and what's behind before deciding whether to merge or rebase.

## Pushing

```bash
git push                              # push current branch to its upstream
git push origin main                  # push main to origin
git push -u origin feature-branch     # push and set upstream (for new branches)
git push --tags                       # push local tags
git push origin --delete <branch>     # delete branch on remote
```

## Handling rejected pushes

When a push is rejected with "non-fast-forward" or "failed to push some refs":

```
! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'origin'
hint: Updates were rejected because the tip of your current branch is behind
```

This means someone else pushed to that branch after you last pulled. **Don't reach for `--force` first.** The correct response is usually:

```bash
git pull --rebase          # or plain `git pull` for merge-based workflow
git push
```

## Force pushing safely

If the user genuinely needs to force push (after an amend, rebase, or squash of their own branch):

```bash
git push --force-with-lease           # refuses if remote has commits you haven't seen
```

**Always prefer `--force-with-lease` over `--force`.** The lease check prevents you from silently overwriting a collaborator's pushed work. If `--force-with-lease` fails, it's telling you something changed on the remote that you should look at first.

Never force push to shared branches (`main`, `develop`, release branches). Most repos should have branch protection preventing this.

## Diverged branches

Sometimes `git status` reports "Your branch and 'origin/main' have diverged, and have N and M different commits each." This means both sides have new commits that the other doesn't.

Options:
1. **Rebase local onto remote** (makes history linear, rewrites your local SHAs):
   ```bash
   git pull --rebase
   ```
2. **Merge remote into local** (creates a merge commit):
   ```bash
   git pull        # with pull.rebase=false (default if not configured)
   ```
3. **Hard reset to remote** (throws away your local commits — only do this if they're not needed):
   ```bash
   git reset --hard origin/main
   ```

Option 3 is destructive. Confirm with the user which commits they'll lose by running `git log origin/main..HEAD` first.

## Cloning

```bash
git clone <url>                       # full clone
git clone --depth 1 <url>             # shallow clone, latest commit only (fast, smaller)
git clone --branch <branch> <url>     # clone and check out specific branch
git clone --recurse-submodules <url>  # also init submodules
```

Shallow clones can be "unshallowed" later: `git fetch --unshallow`.

## Changing a push URL without changing the fetch URL

Sometimes you want to fetch from a public HTTPS URL but push via SSH:

```bash
git remote set-url --push origin git@github.com:user/repo.git
```

## Authentication troubles

Common issues:
- **HTTPS asking for password repeatedly**: Set up a credential helper (`git config --global credential.helper store` on Linux, `osxkeychain` on macOS, `manager` on Windows). Better: switch to SSH or use a personal access token.
- **SSH "Permission denied (publickey)"**: User's SSH key isn't added to GitHub/GitLab, or isn't loaded in ssh-agent. Check with `ssh -T git@github.com`.
- **GitHub removed password auth in 2021**: Users with old setups need to switch to PAT (personal access token) or SSH.
