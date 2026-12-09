# Git cheat sheet

Commands I use most often, with a short note on what each one does.

## Branches

| Command | What it does |
|---|---|
| `git switch -c <name>` | Create a branch and switch to it |
| `git branch -d <name>` | Delete a branch that has been merged |
| `git push -u origin <name>` | Push a new branch and track it |

## Undoing things

| Command | What it does |
|---|---|
| `git restore <file>` | Discard unstaged changes in a file |
| `git restore --staged <file>` | Unstage a file but keep the changes |
| `git commit --amend` | Change the last commit (only before pushing) |
| `git revert <commit>` | Make a new commit that undoes an old one; safe on shared branches |

## Co-authored commits

To credit someone who worked on a commit with you, end the commit message with a trailer:

```
Co-authored-by: Name <email@example.com>
```

GitHub shows both people as authors of the commit.