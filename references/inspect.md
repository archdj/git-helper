# Inspecting History

## git log essentials

```bash
git log                               # full history, most recent first
git log --oneline                     # one line per commit, much more scannable
git log --oneline -10                 # limit to last 10
git log --graph --oneline --all       # visual branch graph
git log --stat                        # show files changed in each commit
git log -p                            # show full diffs
```

A useful default alias worth suggesting:
```bash
git config --global alias.lg "log --graph --oneline --decorate --all"
# then: git lg
```

## Filtering log

```bash
git log --author="Alice"              # by author
git log --since="2 weeks ago"         # by date
git log --until="2024-01-01"
git log --grep="fix bug"              # by commit message
git log -- path/to/file               # commits touching a file
git log -S"someFunction"              # commits that added/removed "someFunction"
git log main..feature                 # commits on feature not in main
git log feature..main                 # commits on main not in feature
```

The `-S` "pickaxe" search is especially useful — it finds when a specific string first appeared or disappeared.

## git diff

```bash
git diff                              # working dir vs. staged
git diff --staged                     # staged vs. last commit (a.k.a. --cached)
git diff HEAD                         # working dir vs. last commit (staged + unstaged)
git diff <sha1> <sha2>                # between two commits
git diff main..feature                # between two branches
git diff main...feature               # feature's changes since branching from main (note: three dots)
git diff --stat                       # summary of files changed
git diff -- <file>                    # limit to specific file
```

The difference between `..` and `...` in diff is subtle but important:
- `main..feature` — what's different between the tips of main and feature
- `main...feature` — what's on feature since it diverged from main (ignores main's new commits)

For PR-style review, `...` is usually what you want.

## git show

```bash
git show                              # show the last commit with full diff
git show <sha>                        # show specific commit
git show <sha> -- <file>              # only show changes to one file in that commit
git show <sha>:<file>                 # show a file's contents at that commit
git show HEAD~3                       # 3 commits back
```

## git blame

Find who last modified each line of a file:

```bash
git blame <file>
git blame -L 10,20 <file>             # only lines 10-20
git blame -w <file>                   # ignore whitespace changes
git blame -M <file>                   # detect moved lines within file
git blame -C <file>                   # also detect copy-paste from other files
```

`-w -M -C` together give the most useful blame output — they look past refactoring to find the real original author.

## git shortlog

Summary of commits grouped by author:

```bash
git shortlog                          # full messages, grouped
git shortlog -sn                      # just counts, sorted
git shortlog -sn --since="1 month ago"
```

Good for generating contributor lists or seeing who's been active.

## Finding when something broke (git bisect)

When the user knows the code worked at some point but is broken now, bisect finds the breaking commit by binary search:

```bash
git bisect start
git bisect bad                        # current commit is broken
git bisect good <sha>                 # this older commit worked
# Git checks out a commit in the middle; test it, then:
git bisect good                       # or: git bisect bad
# repeat until git identifies the breaking commit
git bisect reset                      # when done, return to original HEAD
```

Can be automated with a test script: `git bisect run ./test.sh`.

## Useful log format customizations

```bash
# Show hash, relative date, author, message
git log --pretty=format:"%h %ad | %an | %s" --date=relative

# Last week's commits by current user
git log --author="$(git config user.email)" --since="1 week ago" --oneline

# Commits not yet pushed
git log @{u}..HEAD                    # @{u} means "upstream of current branch"
```

## What's on my branch that isn't on main?

```bash
git log main..HEAD --oneline
git log main..HEAD --stat
```

Very useful before opening a PR.

## What changed between two tags/releases?

```bash
git log v1.0..v1.1 --oneline
git shortlog v1.0..v1.1               # grouped by author — good for release notes
```
