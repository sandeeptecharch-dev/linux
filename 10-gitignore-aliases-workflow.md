# 10 — .gitignore, Aliases & Team Workflow

## .gitignore

Tells Git which files never to track.

```gitignore
# comments start with #
*.log            # all .log files
build/           # a folder anywhere
/secret.env      # only in repo root
!keep.log        # exception: DO track this one
**/temp          # 'temp' in any folder
node_modules/
.env
*.pem
```

```bash
git check-ignore -v file.log         # which rule ignores this file?
git rm -r --cached . && git add .    # re-apply .gitignore to already-tracked files
git config --global core.excludesFile ~/.gitignore_global   # personal ignores (.DS_Store, .vscode)
```
Templates: https://github.com/github/gitignore

⚠ Never commit secrets (passwords, keys, `.env`). If you did, rotate the secret — removing it from history is not enough.

## Aliases — your own shortcuts

```bash
git config --global alias.st "status -s"
git config --global alias.co switch
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
```
Now `git lg` shows a nice graph.

## Line endings (Windows + Linux teams)

```bash
git config --global core.autocrlf input   # Linux/macOS
git config --global core.autocrlf true    # Windows
```
Or add a `.gitattributes`: `* text=auto`

## Hooks — run scripts on Git events

Located in `.git/hooks/`. Example `pre-commit` that blocks committing `.env`:
```bash
#!/bin/sh
if git diff --cached --name-only | grep -q '\.env$'; then
  echo "❌ Don't commit .env files"; exit 1
fi
```
`chmod +x .git/hooks/pre-commit`. Teams often use tools like `pre-commit` or `husky`.

## A typical team workflow (GitHub Flow)

```bash
git switch main && git pull                 # 1. start from latest main
git switch -c feature/add-health-check      # 2. branch
# ...edit, git add, git commit (small commits)...
git fetch origin && git rebase origin/main  # 3. stay up to date (before sharing)
git push -u origin feature/add-health-check # 4. push
# 5. Open a Pull Request → code review → CI checks → merge
git switch main && git pull                 # 6. update
git branch -d feature/add-health-check      # 7. clean up
```

Other models: **Git Flow** (main, develop, feature/, release/, hotfix/) and
**Trunk-based** (short-lived branches, merge to main daily — common in DevOps/CI-CD).

## ✅ Try it

1. Add a `.gitignore`, create `debug.log`, confirm `git status` ignores it.
2. Set up the `lg` alias and run it.
3. Do the full GitHub Flow once on your own GitHub repo with a Pull Request.
