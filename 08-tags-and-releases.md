# 08 — Tags & Releases

Tags mark important points in history — usually releases (`v1.0.0`).

## Two kinds

| Type | Command | Stores |
|------|---------|--------|
| Lightweight | `git tag v1.0` | Just a pointer |
| Annotated (recommended) | `git tag -a v1.0 -m "Release 1.0"` | Author, date, message (can be signed) |

## Commands

```bash
git tag                          # list
git tag -l "v1.*"                # filter
git tag -a v1.0.0 -m "First release"   # annotated tag on HEAD
git tag -a v0.9 abc1234 -m "Beta"      # tag an older commit
git show v1.0.0                  # tag details
git push origin v1.0.0           # push one tag (tags are NOT pushed by default)
git push --tags                  # push all tags
git tag -d v1.0.0                # delete locally
git push origin --delete v1.0.0  # delete on remote
git switch --detach v1.0.0       # look at the code at that release
git describe --tags              # e.g. v1.0.0-4-g2f3a1b9
```

## Semantic Versioning — `MAJOR.MINOR.PATCH`
- **MAJOR** — breaking changes (1.x → 2.0.0)
- **MINOR** — new features, backward compatible (1.2 → 1.3.0)
- **PATCH** — bug fixes (1.3.0 → 1.3.1)

## Archive a release

```bash
git archive --format=zip --output=release-v1.0.0.zip v1.0.0
```

## ✅ Try it

1. Create annotated tag `v0.1.0` on your repo and view it with `git show`.
2. Make a commit, run `git describe --tags`.
