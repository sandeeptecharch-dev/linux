# 06 — Remotes & GitHub

A **remote** is another copy of the repo (usually on GitHub). `origin` is the default name.

## Clone

```bash
git clone https://github.com/user/repo.git
git clone git@github.com:user/repo.git          # via SSH
git clone <url> my-folder                       # into a custom folder
git clone --depth 1 <url>                       # only latest snapshot (fast)
git clone -b dev <url>                          # specific branch
```

## Manage remotes

```bash
git remote -v                                   # list remotes with URLs
git remote add origin git@github.com:user/repo.git
git remote add upstream <original-repo-url>     # for forks
git remote set-url origin <new-url>
git remote rename origin old-origin
git remote remove upstream
git remote show origin                          # detailed info
```

## Push your work

```bash
git push -u origin main         # first push: set upstream tracking
git push                        # after that
git push origin feature-login   # push a branch
git push origin --delete feature-login   # delete remote branch
git push --tags                 # push all tags
git push --force-with-lease     # safe force push (fails if someone else pushed) ⚠
```
Never use plain `--force` on shared branches.

## Get others' work

```bash
git fetch                  # download changes, DON'T touch your files
git fetch --all --prune    # all remotes, remove deleted branches
git pull                   # fetch + merge
git pull --rebase          # fetch + rebase (cleaner history)
```

**fetch vs pull:** `fetch` is safe and only updates `origin/*`. `pull` also changes your branch.

## Tracking branches

```bash
git branch -vv                              # see which remote branch each tracks
git branch --set-upstream-to=origin/main    # set tracking
git switch feature-x                        # auto-tracks origin/feature-x if it exists
git status                                  # shows "ahead 2, behind 1"
```

## Push an existing local project to a new GitHub repo

```bash
# 1. Create an empty repo on GitHub (no README)
git remote add origin git@github.com:YOUR_USER/git-learning.git
git branch -M main
git push -u origin main
```

## Fork workflow (contributing to open source)

```bash
git clone git@github.com:YOU/project.git
git remote add upstream git@github.com:ORIGINAL/project.git
git fetch upstream
git switch -c fix/typo upstream/main
# ...commit...
git push -u origin fix/typo      # then open a Pull Request on GitHub
```

## ✅ Try it

1. Create an empty repo on GitHub and push this `git-learning` repo to it.
2. Edit a file on GitHub's website, then `git fetch`, `git status`, `git pull`.
