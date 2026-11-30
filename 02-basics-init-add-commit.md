# 02 — Basics: init, add, commit

## Create a repository

```bash
mkdir my-project && cd my-project
git init                    # creates the hidden .git folder
git init -b main            # same, with branch name 'main'
```

## Check status — use it constantly

```bash
git status                  # full view
git status -s               # short view: ?? untracked, A added, M modified, D deleted
```

## File states

```
Untracked → (git add) → Staged → (git commit) → Committed/Unmodified
                          ↑                          |
                          └──── (edit file) ── Modified
```

## Stage changes — `git add`

```bash
git add file.txt            # one file
git add file1 file2         # several
git add src/                # a folder
git add .                   # everything in current folder (new + modified + deleted)
git add -A                  # everything in the whole repo
git add -u                  # only already-tracked files (no new files)
git add -p                  # interactively pick pieces (hunks) to stage
```

## Unstage

```bash
git restore --staged file.txt      # keep the edit, just unstage it
```

## Commit — `git commit`

```bash
git commit -m "Add login page"           # commit with a message
git commit                               # opens editor for a longer message
git commit -am "Fix typo"                # add tracked modified files + commit (skips new files!)
git commit --allow-empty -m "Trigger CI" # commit with no changes
```

### Good commit messages

```
Short summary in imperative mood (≤ 50 chars)

Optional body: explain WHY, not what. Wrap at 72 chars.
```
✅ `Add health check endpoint` ❌ `changes` / `fixed stuff`

## Remove and rename files

```bash
git rm file.txt             # delete file and stage the deletion
git rm --cached file.txt    # stop tracking, but keep the file on disk
git rm -r folder/           # remove a folder
git mv old.txt new.txt      # rename/move and stage it
```

## ✅ Try it

1. `git init` a new folder, create `notes.txt`, check `git status -s`.
2. Stage and commit it.
3. Edit it, use `git add -p` to stage only part of the change, commit.
4. Rename it with `git mv` and commit.
