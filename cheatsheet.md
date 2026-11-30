# Git Cheatsheet

## Setup
| Command | Does |
|---|---|
| `git config --global user.name "Name"` | Set name |
| `git config --global user.email "e@x.com"` | Set email |
| `git config --list` | Show config |

## Start
| `git init` | New repo |
|---|---|
| `git clone <url>` | Copy a remote repo |

## Everyday
| Command | Does |
|---|---|
| `git status` / `-s` | What changed |
| `git add <file>` / `.` / `-p` | Stage |
| `git commit -m "msg"` | Save snapshot |
| `git commit -am "msg"` | Stage tracked + commit |
| `git rm <file>` / `--cached` | Delete / untrack |
| `git mv a b` | Rename |

## History
| Command | Does |
|---|---|
| `git log --oneline --graph --all` | Visual history |
| `git log -p -- file` | Changes to a file |
| `git show <commit>` | One commit |
| `git diff` / `--staged` | Unstaged / staged changes |
| `git blame <file>` | Who changed each line |

## Undo
| Command | Does |
|---|---|
| `git restore <file>` | Discard edits ⚠ |
| `git restore --staged <file>` | Unstage |
| `git commit --amend` | Fix last commit |
| `git reset --soft HEAD~1` | Undo commit, keep staged |
| `git reset HEAD~1` | Undo commit, keep unstaged |
| `git reset --hard HEAD~1` | Undo commit + changes ⚠ |
| `git revert <commit>` | Undo via new commit (safe) |
| `git clean -n` / `-fd` | Preview / delete untracked |

## Branches
| Command | Does |
|---|---|
| `git branch` / `-a` | List |
| `git switch -c <name>` | Create + switch |
| `git switch <name>` / `-` | Switch / go back |
| `git merge <branch>` | Merge into current |
| `git branch -d <name>` / `-D` | Delete / force delete |
| `git merge --abort` | Cancel merge |

## Remote
| Command | Does |
|---|---|
| `git remote -v` | List remotes |
| `git remote add origin <url>` | Add remote |
| `git push -u origin main` | First push |
| `git push` / `git pull` | Send / get + merge |
| `git fetch --prune` | Get without merging |
| `git push --force-with-lease` | Safe force push ⚠ |

## Rewrite & move commits
| Command | Does |
|---|---|
| `git rebase main` | Replay branch on main |
| `git rebase -i HEAD~3` | Squash / edit / reorder |
| `git cherry-pick <commit>` | Copy a commit here |
| `git stash` / `pop` / `list` | Park work |

## Tags
| `git tag -a v1.0 -m "msg"` | Annotated tag |
|---|---|
| `git push --tags` | Push tags |

## Rescue & debug
| Command | Does |
|---|---|
| `git reflog` | Every HEAD move — recover anything |
| `git bisect start/good/bad/reset` | Find bad commit |
| `git grep "text"` | Search code |
| `git worktree add ../dir branch` | Second checkout |
