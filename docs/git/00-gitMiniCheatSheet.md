<!-- TOC BEGIN -->
## Table Of Contents
- [← Back : git](git.md)
- [📘 Git Mini Cheat Sheet](#📘-git-mini-cheat-sheet)
<!-- TOC END -->

# 📘 Git Mini Cheat Sheet

## Commit

```bash
# Commit all tracked changes
git commit -a -m "your message"

# Add everything (including untracked) and commit
git add .
git commit -m "your message"

# Amend last commit message
git commit --amend -m "new message"
```

---
## Origin

_note_: see also [Multi-Account GitHub SSH Setup (Clean and Safe)](30-multiAccount.md#multi-account-github-ssh-setup-(clean-and-safe)) if you want to setup properly multiple accounts on the same machine

```bash
git remote add origin git@github.com:USER/REPO.git
git remote add origin https://github.com/USER/REPO.git
```

---

## Push

```bash
# Push current branch
git push

# Push current branch explicitly to origin
git push origin HEAD

# Push specific branch
git push origin branch-name

# Safe force push (recommended)
git push --force-with-lease origin branch-name
```

---

## Pull

```bash
# Pull current branch
git pull

# Pull specific branch
git pull origin branch-name

# Pull using rebase instead of merge
git pull --rebase
```

---

## Fetch

```bash
# Fetch from origin
git fetch origin

# Fetch and prune deleted remote branches
git fetch --prune
```

---

## Clone

```bash
# Clone repository
git clone <repository-url>

# Clone specific branch only
git clone --branch branch-name --single-branch <repository-url>
```

---

## Branch

```bash
# List branches
git branch
git branch -a

# Create new branch
git branch new-branch

# Switch branch
git checkout branch-name
git checkout -b new-branch

# Modern alternative
git switch branch-name
git switch -c new-branch

# Delete local branch
git branch -d branch-name

# Force delete local branch
git branch -D branch-name

# Delete remote branch
git push origin --delete branch-name
```

---

## Rebase

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase last 3 commits
git rebase -i HEAD~3

# Interactive rebase from specific base branch
git rebase -i main
```

Common interactive options inside editor:

```
pick    use commit
reword  edit commit message
edit    amend commit
squash  combine commits
fixup   squash without keeping message
drop    remove commit
```

If something goes wrong:

```bash
# Abort rebase
git rebase --abort

# Continue after resolving conflicts
git rebase --continue
```

---

## Tags

Reusable Variable

```bash
# Define reusable tag variable
TAG="v1.0.0"
```
---

```bash
# Create lightweight tag
git tag $TAG

# Create annotated tag (recommended)
git tag -a $TAG -m "Release $TAG"

# Push single tag
git push origin $TAG

# Push all tags
git push origin --tags

# Delete local tag
git tag -d $TAG

# Delete remote tag
git push origin --delete $TAG
```

Quick command to delete a tag locally and remote, and add the same tag to current location
```
git tag -d $TAG; git push origin --delete $TAG; git tag $TAG; git push origin $TAG
```

---

## Log & Status

```bash
# Status
git status

# Compact log view
git log --oneline --graph --decorate --all
```

---

## Revert A File To Previous Commit

Restore from previous commit
```bash
git checkout HEAD~1 -- <file_path>
```

Restores from a branch or tag
```bash
git checkout branch_or_tag -- <file_path>
```

Restores from the commit before the tip of main.
```bash
git checkout main~1 -- <file_path>
```

Restores from a commit via SHA
```bash
git checkout abc1234 -- <file_path>
```

---

## Reset

```bash
# Soft reset: undo last commit, keep changes staged
git reset --soft HEAD~1

# Mixed reset (default): undo last commit, keep changes unstaged
git reset --mixed HEAD~1
# same as:
git reset HEAD~1

# Hard reset (Risk!): undo last commit and discard changes
git reset --hard HEAD~1
```
