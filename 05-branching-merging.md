# 05 — Branching & Merging

A branch is just a movable pointer to a commit. Creating one is instant and cheap.

## Branch commands

```bash
git branch                    # list local branches (* = current)
git branch -a                 # include remote branches
git branch -v                 # with last commit
git branch feature-login      # create (does not switch)
git branch -m old new         # rename
git branch -m new-name        # rename current branch
git branch -d feature-login   # delete (only if merged)
git branch -D feature-login   # force delete ⚠
git branch --merged           # branches already merged into current
git branch --no-merged
```

## Switch branches

```bash
git switch feature-login      # go to branch
git switch -c feature-login   # create and switch
git switch -                  # back to previous branch
git switch --detach abc1234   # look at an old commit (detached HEAD)
```
Older equivalent: `git checkout branch`, `git checkout -b branch`.

## Merge

```bash
git switch main
git merge feature-login              # bring feature into main
git merge --no-ff feature-login      # always create a merge commit
git merge --squash feature-login     # combine all feature commits into one staged change
git commit -m "Add login feature"    # (needed after --squash)
git merge --abort                    # cancel a merge with conflicts
```

### Fast-forward vs merge commit
```
Fast-forward (main had no new commits):
main: A──B                 main: A──B──C──D
           \        →
feature:    C──D

3-way merge (both moved):
main:    A──B──E           main: A──B──E──M
            \       →               \    /
feature:     C──D                    C──D
```

## Resolving conflicts

When both branches change the same lines:
```
<<<<<<< HEAD
color: blue
=======
color: green
>>>>>>> feature
```
1. Edit the file — keep what you want, delete the markers.
2. `git add file`
3. `git commit` (or `git merge --continue`)

Helpful:
```bash
git diff --name-only --diff-filter=U   # list conflicted files
git checkout --ours file               # take our version
git checkout --theirs file             # take their version
git mergetool                          # open a visual merge tool
```

## Branch naming conventions
`feature/login`, `bugfix/null-pointer`, `hotfix/prod-crash`, `release/1.2`

## ✅ Try it

1. Create `feature/greeting`, add a commit, merge into `main` (fast-forward).
2. Create a conflict on purpose: change the same line on `main` and on a branch, merge, resolve.
3. Try `merge --squash`.
