---
name: commit
description: Stage all changes, commit with a descriptive message, and push. Use when the user types /commit.
disable-model-invocation: true
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git add:*), Bash(git commit:*), Bash(git push:*), Bash(git branch:*)
---

Stage, commit, and push the current changes.

1. Run `git status` and `git diff HEAD` to see what changed, and `git log -5 --oneline` to match the repo's message style.
2. If there is nothing to commit, say so and stop.
3. Don't stage files that likely contain secrets (`.env`, credentials, keys). Warn the user and skip them.
4. Stage with `git add -A`.
5. Write a descriptive commit message: an imperative subject line under ~72 characters, then a short body explaining the *why* if the change isn't trivial.
6. Commit, then `git push` (use `git push -u origin <branch>` if the branch has no upstream).
7. If the current branch is the default branch (`main`/`master`), say so in the report, but proceed unless the user said otherwise.
8. Report the commit hash, message, and branch pushed to. If the push fails, show the error and stop; never force-push.
