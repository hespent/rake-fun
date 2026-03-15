# Git & GitHub Cheat Sheet

A quick reference for the commands you'll actually use day-to-day.

---

## 1. Setup (one-time stuff)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 2. Starting a Project

```bash
# Start a brand new repo
git init

# Or clone an existing one from GitHub
git clone https://github.com/username/repo-name.git
```

## 3. The Basic Workflow (you'll use this 90% of the time)

```bash
# 1. Check what's changed
git status

# 2. Stage files you want to commit
git add filename.py          # add one file
git add file1.py file2.py    # add specific files
git add .                    # add everything (use with caution)

# 3. Commit with a message
git commit -m "Describe what you changed and why"

# 4. Push to GitHub
git push origin branch-name
```

**Think of it like saving a document:**
- `git add` = selecting what to save
- `git commit` = actually saving it (locally)
- `git push` = uploading it to the cloud (GitHub)

## 4. Checking History

```bash
# See commit history
git log                  # full details
git log --oneline        # compact view (great for quick looks)

# See what's changed but not yet staged
git diff

# See what's staged and ready to commit
git diff --staged
```

## 5. Branches (working on features without breaking things)

```bash
# See all branches
git branch               # local only
git branch -a            # local + remote

# Create and switch to a new branch
git checkout -b my-new-feature

# Switch to an existing branch
git checkout branch-name
# or the newer syntax:
git switch branch-name

# Merge a branch into your current branch
git merge branch-name

# Delete a branch you're done with
git branch -d branch-name
```

**Why branches?** They let you work on something new without messing up
the main code. When you're done, you merge it back in.

## 6. Working with GitHub (remotes)

```bash
# See your remotes
git remote -v

# Pull latest changes from GitHub
git pull origin main

# Push your branch and set it to track the remote
git push -u origin my-branch

# Fetch updates without merging (just download, don't apply)
git fetch origin
```

## 7. Undoing Mistakes

```bash
# Unstage a file (undo git add)
git restore --staged filename.py

# Discard changes to a file (go back to last commit)
git restore filename.py

# Undo the last commit but keep your changes
git reset --soft HEAD~1

# See what a file looked like at a previous commit
git show commit-hash:filename.py
```

## 8. GitHub Pull Requests (PR) Workflow

This is how teams collaborate:

1. Create a branch: `git checkout -b my-feature`
2. Make changes, add, and commit
3. Push: `git push -u origin my-feature`
4. Go to GitHub and click "New Pull Request"
5. Team reviews your code
6. Merge when approved

You can also create PRs from the command line with the `gh` CLI:
```bash
gh pr create --title "Add new feature" --body "Description here"
```

## 9. Common Gotchas

| Problem | Fix |
|---|---|
| "I committed to the wrong branch" | `git reset --soft HEAD~1`, switch branches, re-commit |
| "I need to update my branch with main" | `git pull origin main` (while on your branch) |
| "What branch am I on?" | `git branch` (the starred one is current) |
| "I want to see a file from another branch" | `git show other-branch:path/to/file` |

## 10. The Mental Model

```
Working Directory  -->  Staging Area  -->  Local Repo  -->  Remote (GitHub)
    (your files)        (git add)        (git commit)       (git push)
```

Changes flow left to right. You edit files, stage them, commit them, then push.

---

*Keep this handy. You don't need to memorize everything — just know where to look.*
