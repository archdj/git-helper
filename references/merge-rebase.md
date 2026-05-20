# Merging and Rebasing

## Merge vs. rebase: when to use each

**Merge** combines two branch histories with a merge commit, preserving the actual history of how work happened.
**Rebase** replays your commits on top of another branch, making it look like you started from there.

Rules of thumb:
- **Use merge for integrating shared branches** (feature into main, hotfix into release). The merge commit documents that integration happened.
- **Use rebase to clean up your own local work** before sharing it. Makes history linear and easy to read.
- **Never rebase commits that others have pulled.** It rewrites SHAs and forces everyone else to untangle their work.

Some teams prefer "always rebase, never merge" for a linear history; others prefer "merge with --no-ff" for explicit branch records. Match the user's project style — check their `git log --graph --oneline` to see what they normally do.

## Merging

```bash
git switch main
git merge feature-branch              # fast-forward if possible, otherwise merge commit
git merge --no-ff feature-branch      # always create a merge commit (explicit record)
git merge --squash feature-branch     # combine all changes into a single commit on main
```

`--squash` is a common pattern for PR workflows: one commit per feature on main, even if the feature branch had 20 messy commits.

## Rebasing

```bash
git switch feature-branch
git rebase main                       # move feature-branch to start from current main
```

If there are conflicts, rebase pauses at each conflicting commit. Resolve conflicts, then:

```bash
git add <resolved-files>
git rebase --continue                 # move on to next commit
git rebase --skip                     # skip this commit (rare — only if you're sure)
git rebase --abort                    # give up, restore original state
```

## Interactive rebase

Used for reshaping local history — squashing, reordering, editing messages, dropping commits.

```bash
git rebase -i HEAD~5                  # edit last 5 commits
git rebase -i main                    # edit all commits since branching from main
```

In the editor, each commit has a command. The most useful ones:
- `pick` — keep as is
- `reword` (r) — keep commit, but edit message
- `squash` (s) — fold into previous commit, combine messages
- `fixup` (f) — like squash but discards this commit's message
- `drop` (d) — remove commit entirely
- `edit` (e) — pause here so you can modify the commit

Reordering commits is as simple as reordering the lines.

## Resolving merge conflicts

When Git reports conflicts, `git status` shows conflicted files. Each conflicted file contains markers:

```
<<<<<<< HEAD
code from the branch you're merging INTO
=======
code from the branch you're merging FROM
>>>>>>> feature-branch
```

Edit the file to the final desired state — keeping either side, combining them, or writing something new. Remove all the `<<<`, `===`, `>>>` marker lines. Then:

```bash
git add <resolved-file>
git merge --continue      # or `git rebase --continue` if rebasing
```

If overwhelmed, `git merge --abort` (or `git rebase --abort`) always takes the user back to before the merge started.

**Useful tools for complex conflicts:**
```bash
git mergetool                         # launches configured merge tool (vimdiff, meld, etc.)
git checkout --ours <file>            # take our version entirely
git checkout --theirs <file>          # take their version entirely
git diff --check                      # catch accidentally leftover conflict markers
```

Meaning of "ours" and "theirs" flips depending on merge vs. rebase:
- In a **merge**, "ours" = the branch you're on, "theirs" = the branch you're merging in.
- In a **rebase**, "ours" = the branch you're rebasing onto (usually main), "theirs" = the branch being rebased (your feature). This is counter-intuitive — mention it to the user.

## Pulling with rebase

```bash
git pull --rebase                     # fetch and rebase instead of merge
git config --global pull.rebase true  # make this the default
```

Useful when you and a collaborator both committed to the same branch — rebase avoids an unnecessary merge commit for trivial integrations.
