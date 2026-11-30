# Git Learning — From Zero to Confident

A hands-on guide to Git, from your first commit to advanced recovery tricks.
Every lesson has: **what it is**, **the commands**, and **a try-it-yourself exercise**.

## How to use this repo

1. Read the lessons in order (each takes 15–30 minutes).
2. Type every command yourself — don't copy-paste.
3. Run the lab script to see every command working in a safe sandbox:
   ```bash
   bash labs/practice.sh
   ```
4. Keep [`cheatsheet.md`](cheatsheet.md) open while you work.

## Lessons

| # | Lesson | You will learn |
|---|--------|----------------|
| 01 | [Setup & Config](01-setup-and-config.md) | Install, `git config`, help |
| 02 | [Basics: init, add, commit](02-basics-init-add-commit.md) | The three areas, `status`, `add`, `commit`, `rm`, `mv` |
| 03 | [History & Diff](03-history-and-diff.md) | `log`, `show`, `diff`, `blame`, `shortlog` |
| 04 | [Undoing Changes](04-undo-changes.md) | `restore`, `reset`, `revert`, `commit --amend`, `clean` |
| 05 | [Branching & Merging](05-branching-merging.md) | `branch`, `switch`, `merge`, conflicts |
| 06 | [Remotes & GitHub](06-remote-github.md) | `clone`, `remote`, `fetch`, `pull`, `push` |
| 07 | [Rebase, Cherry-pick & Stash](07-rebase-cherry-pick-stash.md) | Rewriting history safely, parking work |
| 08 | [Tags & Releases](08-tags-and-releases.md) | Lightweight vs annotated tags |
| 09 | [Advanced Tools](09-advanced-tools.md) | `reflog`, `bisect`, `worktree`, `submodule`, `gc` |
| 10 | [.gitignore, Aliases & Workflow](10-gitignore-aliases-workflow.md) | Ignore rules, shortcuts, team workflow |

## The mental model (remember this one picture)

```
 Working Directory  --git add-->  Staging Area  --git commit-->  Local Repo  --git push-->  Remote (GitHub)
        ^                                                            |                          |
        |------------------------- git restore / checkout -----------|<------ git fetch/pull ---|
```

- **Working directory** — the files you edit.
- **Staging area (index)** — what will go into the next commit.
- **Local repository** — your saved history (`.git` folder).
- **Remote** — a shared copy, usually on GitHub/GitLab.

## Golden rules

1. Commit small, commit often, write clear messages.
2. Never rewrite history (`rebase`, `reset --hard`, `push --force`) on branches others use.
3. `git status` is your best friend — run it before and after every command.
4. Almost nothing is truly lost — `git reflog` can bring it back.
