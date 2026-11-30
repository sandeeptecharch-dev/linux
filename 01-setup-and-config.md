# 01 — Setup & Config

## Install

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install git -y
# RHEL / Fedora
sudo dnf install git -y
# macOS
brew install git
# Check
git --version
```

## Tell Git who you are (once per machine)

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main      # new repos start on 'main'
git config --global core.editor "nano"           # or vim / "code --wait"
git config --global color.ui auto
git config --global pull.rebase false            # pull = fetch + merge (default behaviour)
```

## Config levels

| Level | Flag | File | Applies to |
|-------|------|------|-----------|
| System | `--system` | `/etc/gitconfig` | All users |
| Global | `--global` | `~/.gitconfig` | You, all repos |
| Local | `--local` (default) | `.git/config` | This repo only |

Local overrides global, global overrides system.

```bash
git config --list                     # all settings
git config --list --show-origin       # and which file each comes from
git config user.email                 # read one value
git config --global --unset core.editor   # remove a setting
git config --global --edit            # open the file in your editor
```

## Getting help

```bash
git help <command>        # full manual, e.g. git help commit
git <command> --help      # same
git <command> -h          # short summary of options
```

## SSH key for GitHub (recommended)

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub        # copy this into GitHub → Settings → SSH keys
ssh -T git@github.com            # test
```

## ✅ Try it

1. Set your name and email globally.
2. Run `git config --list --show-origin` and find where your email is stored.
