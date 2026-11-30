# 03 — History & Diff

## `git log` — see the history

```bash
git log                          # full log
git log --oneline                # one line per commit
git log --oneline --graph --all  # branch graph of all branches (very useful!)
git log -n 5                     # last 5 commits
git log -p                       # with the actual changes (patches)
git log --stat                   # files changed + line counts
git log --author="Sandeep"       # by author
git log --since="2 weeks ago" --until="yesterday"
git log --grep="fix"             # commit message contains "fix"
git log -S "password"            # commits that added/removed the text "password"
git log -- path/to/file          # history of one file
git log --follow file.txt        # history across renames
git log main..feature            # commits in feature but not in main
git log --pretty=format:"%h %an %ar %s"   # custom format
```

## `git show` — inspect one object

```bash
git show                 # latest commit
git show abc1234         # a specific commit
git show HEAD~2          # two commits before HEAD
git show v1.0            # a tag
git show HEAD:file.txt   # file content as it was at HEAD
```

### Referring to commits
- `HEAD` = where you are now
- `HEAD~1` (or `HEAD~`) = parent, `HEAD~3` = 3 commits back
- `HEAD^2` = second parent of a merge commit
- `abc1234` = short hash, `main` = branch tip, `v1.0` = tag

## `git diff` — compare

```bash
git diff                   # working dir vs staging   (unstaged changes)
git diff --staged          # staging vs last commit    (what will be committed)
git diff HEAD              # working dir vs last commit (everything)
git diff abc123 def456     # between two commits
git diff main feature      # between two branches
git diff main...feature    # changes on feature since it split from main
git diff --stat            # summary only
git diff --name-only       # just file names
git diff -- file.txt       # one file
git diff --word-diff       # word-level changes
```

## Who wrote this line? — `git blame`

```bash
git blame file.txt
git blame -L 10,20 file.txt     # only lines 10–20
```

## Summaries

```bash
git shortlog -sn           # commit count per author
git describe --tags        # nearest tag + commits since, e.g. v1.0-3-gabc123
git rev-parse HEAD         # full hash of HEAD
git ls-files               # files Git is tracking
```

## ✅ Try it

1. Make 4 commits. View them with `git log --oneline --graph`.
2. Edit a file, compare `git diff` vs `git diff --staged` before and after `git add`.
3. Run `git blame` on a file and `git show HEAD~1`.
