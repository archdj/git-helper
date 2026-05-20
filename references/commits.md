# Commits and Staging

## The staging area mental model

Git has three "areas":
- **Working directory** — your actual files on disk
- **Staging area (index)** — changes queued for the next commit
- **Repository** — committed history

`git add` moves changes from working → staging. `git commit` moves changes from staging → repository.

## Staging

```bash
git add <file>             # stage a specific file
git add -p                 # interactively stage hunks (very useful for clean commits)
git add .                  # stage everything in current directory and below
git add -A                 # stage all changes in entire repo (including deletions)
```

**Prefer `git add -p`** when the user has multiple unrelated changes mixed together — it lets them pick which hunks go into which commit.

## Committing

```bash
git commit -m "Subject line"              # commit with inline message
git commit                                # opens editor for longer message
git commit -am "msg"                      # stage all tracked files AND commit (skips untracked)
git commit --allow-empty -m "msg"         # commit with no changes (useful for CI triggers)
```

## Amending the last commit

Use when the user just committed and realized something was wrong (typo in message, forgot a file, etc.). **Only safe if the commit hasn't been pushed**, or only pushed to a personal branch no one else is using.

```bash
git commit --amend                        # edit message of last commit
git commit --amend --no-edit              # add staged changes to last commit, keep message
git add forgotten-file.txt && git commit --amend --no-edit
```

If the commit was already pushed, amending changes its SHA, and a regular push will be rejected. The user will need `git push --force-with-lease`, and should only do this if no one else has pulled that branch.

## Splitting a commit

If the last commit bundled too many things together:

```bash
git reset HEAD~              # undo the commit, keep changes staged-unstaged
# now stage and commit in logical chunks
git add -p
git commit -m "First logical change"
git add -p
git commit -m "Second logical change"
```

## Squashing commits

Combining multiple commits into one. Use interactive rebase:

```bash
git rebase -i HEAD~3         # edit last 3 commits
```

In the editor, change `pick` to `squash` (or `s`) for commits you want to fold into the one above. Save and close. Git opens another editor for the combined commit message.

**Same warning as amend**: if those commits were pushed and others are using the branch, squashing rewrites history and causes problems.

## Commit message quality

Good subject lines answer "what does this commit do?" in imperative mood:
- ✅ "Add retry logic to payment webhook"
- ❌ "Added retry logic" (past tense)
- ❌ "Fixes stuff" (too vague)
- ❌ "WIP" (use a separate WIP branch or stash instead)

Good commit bodies explain *why*, not *what* — the diff shows what changed. Explain the reasoning, the alternatives considered, the context a future reader won't have.

## Signing commits

If the user works on a project that requires signed commits (some enterprise and open-source projects do):

```bash
git commit -S -m "message"               # sign this commit
git config --global commit.gpgsign true  # sign all commits by default
```

They'll need a GPG or SSH key configured. Point them to `git config user.signingkey` and the GitHub/GitLab docs for setting up verification.
