# 07 — Rebase, Cherry-pick & Stash

## Stash — park unfinished work

```bash
git stash                       # save tracked changes, clean working dir
git stash push -m "wip login"   # with a name
git stash -u                    # include untracked files
git stash list                  # stash@{0}, stash@{1}, ...
git stash show -p stash@{0}     # see what's inside
git stash pop                   # apply latest and remove it from the list
git stash apply stash@{1}       # apply but keep it in the list
git stash drop stash@{1}        # delete one
git stash clear                 # delete all ⚠
git stash branch new-branch     # create a branch from a stash
```
Use case: you're mid-change and need to switch branch for an urgent fix.

## Rebase — replay your commits on a new base

```bash
git switch feature
git rebase main                 # move feature commits on top of latest main
git rebase --continue           # after fixing a conflict + git add
git rebase --skip               # skip this commit
git rebase --abort              # go back to before the rebase
```
```
Before:   main: A──B──E            After:  main: A──B──E
                \                                    \
       feature:  C──D                       feature:  C'──D'
```
Result: linear history, no merge commit. Commits get **new hashes**.

### Interactive rebase — clean up before sharing

```bash
git rebase -i HEAD~4
```
In the editor, change `pick` to:
- `reword` (r) — change message
- `edit` (e) — stop to change the commit
- `squash` (s) — merge into previous, combine messages
- `fixup` (f) — merge into previous, drop this message
- `drop` (d) — delete the commit
- reorder lines to reorder commits

Shortcut for fixups:
```bash
git commit --fixup abc1234
git rebase -i --autosquash HEAD~5
```

⚠ **Golden rule:** never rebase commits that are already pushed to a shared branch.

## Merge vs Rebase

| | Merge | Rebase |
|--|-------|--------|
| History | True, with merge commits | Linear, clean |
| Rewrites commits | No | Yes |
| Safe on shared branches | Yes | No |

## Cherry-pick — copy specific commits

```bash
git cherry-pick abc1234             # apply that commit onto current branch
git cherry-pick abc1234 def5678     # several
git cherry-pick A..B                # range (excludes A)
git cherry-pick -n abc1234          # apply without committing
git cherry-pick --continue / --abort
```
Use case: a bug fix on `main` also needs to go to `release/1.0`.

## ✅ Try it

1. Make 3 messy commits, squash them into one with `rebase -i`.
2. Start editing, `git stash`, switch branches, come back, `git stash pop`.
3. Cherry-pick a commit from one branch to another.
