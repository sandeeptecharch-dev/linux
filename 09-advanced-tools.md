# 09 — Advanced Tools

## reflog — your safety net

Records every move of HEAD (commits, resets, rebases, checkouts) for ~90 days.

```bash
git reflog                       # HEAD@{0}, HEAD@{1}, ...
git reflog show feature          # for a branch
git reset --hard HEAD@{3}        # go back to that state
git branch recovered HEAD@{5}    # recover a "deleted" branch or lost commit
```

## bisect — find the commit that introduced a bug (binary search)

```bash
git bisect start
git bisect bad                   # current commit is broken
git bisect good v1.0             # this one worked
# Git checks out a middle commit → test it → tell Git:
git bisect good    # or: git bisect bad
# ...repeat until Git prints "<hash> is the first bad commit"
git bisect reset                 # back to where you started

# Automate with a test script (exit 0 = good, non-zero = bad):
git bisect run ./test.sh
```

## worktree — several branches checked out at once

```bash
git worktree add ../hotfix hotfix/prod-crash   # second folder on another branch
git worktree list
git worktree remove ../hotfix
```
No more stashing to switch context.

## submodule — a repo inside a repo

```bash
git submodule add https://github.com/user/lib.git libs/lib
git clone --recurse-submodules <url>
git submodule update --init --recursive        # after a normal clone
git submodule update --remote                  # pull latest of submodules
```

## Searching

```bash
git grep "TODO"                  # search tracked files
git grep -n "func main" v1.0     # in a specific version, with line numbers
```

## Inspecting internals (good for understanding Git)

```bash
git cat-file -t abc1234          # object type: commit / tree / blob / tag
git cat-file -p abc1234          # pretty-print the object
git ls-tree HEAD                 # files/folders in a commit
git rev-list --count HEAD        # number of commits
git count-objects -vH            # repo size
```
Git stores 4 object types: **blob** (file content), **tree** (folder), **commit**, **tag**.

## Maintenance

```bash
git gc                           # compress and clean up
git fsck                         # check repo integrity
git prune                        # remove unreachable objects
git maintenance start            # schedule background maintenance
```

## Patches (sharing changes without a remote)

```bash
git format-patch -3              # last 3 commits as .patch files
git am *.patch                   # apply them as commits
git diff > my.patch && git apply my.patch
```

## Sparse checkout & partial clone (huge repos)

```bash
git clone --filter=blob:none --sparse <url>
git sparse-checkout set src/app docs
```

## Notes & signing

```bash
git notes add -m "Reviewed by QA" abc1234
git commit -S -m "Signed commit"            # GPG/SSH-signed commit
git log --show-signature
```

## ✅ Try it

1. `reset --hard HEAD~2`, then recover with `git reflog`.
2. Make 8 commits where commit 5 adds the word "BUG"; find it with `git bisect run`
   using `! grep -q BUG app.txt` as the test.
3. Create a worktree for a second branch.
