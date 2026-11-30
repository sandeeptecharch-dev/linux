# 04 — Undoing Changes

Pick the right tool for **where** the mistake is.

| Situation | Command | Safe on shared branch? |
|-----------|---------|------------------------|
| Discard edits in a file (not staged) | `git restore file` | ✅ (local only) |
| Unstage a file | `git restore --staged file` | ✅ |
| Fix last commit message / add forgotten file | `git commit --amend` | ❌ if already pushed |
| Undo commits, keep changes | `git reset --soft` / `--mixed` | ❌ if pushed |
| Undo commits, throw away changes | `git reset --hard` | ❌ if pushed |
| Undo a pushed commit | `git revert` | ✅ |
| Delete untracked files | `git clean` | ✅ (but irreversible!) |

## restore — working directory & staging

```bash
git restore file.txt                 # discard unstaged edits (⚠ edits are lost)
git restore .                        # discard all unstaged edits
git restore --staged file.txt        # unstage
git restore --source=HEAD~2 file.txt # bring back file as it was 2 commits ago
```
Older equivalent: `git checkout -- file.txt`, `git reset HEAD file.txt`.

## amend — fix the last commit

```bash
git commit --amend -m "Better message"
git add forgotten.txt && git commit --amend --no-edit
```

## reset — move the branch pointer back

```bash
git reset --soft HEAD~1    # undo commit, changes stay STAGED
git reset HEAD~1           # (--mixed, default) undo commit, changes stay UNSTAGED
git reset --hard HEAD~1    # undo commit AND delete the changes ⚠
git reset --hard origin/main   # make local branch match remote exactly ⚠
```

```
           --soft     --mixed    --hard
Commit      undone     undone     undone
Staging     kept       cleared    cleared
Work dir    kept       kept       cleared ⚠
```

## revert — undo by adding a new commit (safe for shared history)

```bash
git revert abc1234             # new commit that reverses abc1234
git revert HEAD                # reverse the latest commit
git revert --no-edit HEAD~2..HEAD   # reverse a range
git revert -m 1 <merge-commit> # revert a merge (keep parent 1)
```

## clean — remove untracked files

```bash
git clean -n      # DRY RUN — always do this first
git clean -f      # delete untracked files
git clean -fd     # + untracked folders
git clean -fdx    # + ignored files too (build output, node_modules…)
```

## Oops, I reset too far!
`git reflog` shows every place HEAD has been — see lesson 09.
```bash
git reflog
git reset --hard HEAD@{2}
```

## ✅ Try it

1. Commit a typo, fix it with `--amend`.
2. Make 2 commits, `reset --soft HEAD~2`, look at `git status`, recommit as one.
3. Commit something bad, then `git revert` it. Check `git log`.
