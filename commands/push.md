---
description: Generate a commit message, commit, and push to remote
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git commit:*), Bash(git push:*), Bash(git branch:*), Bash(git rev-parse:*)
argument-hint: [-y|-f]
---

Arguments: $ARGUMENTS

Perform the following steps:

1. Run `git status` and `git diff HEAD` to review all changes (including untracked files).
2. Run `git log -5 --oneline` to match this repo's commit message style.
3. Draft a concise commit message following Conventional Commits (e.g. `feat:`, `fix:`, `docs:`). Focus on the "why".
4. Stage all changes with `git add -A`, then create the commit (use a HEREDOC for multi-line messages).
5. Determine the current branch with `git rev-parse --abbrev-ref HEAD`.
6. If the branch is `master` or `main` AND the arguments above do NOT contain `-y`, `--yes`, or `-f`, STOP and ask me to confirm before pushing. If any of those flags is present, skip confirmation and push directly.
7. Check for an upstream with `git rev-parse --abbrev-ref --symbolic-full-name @{u}`. If none, push with `git push -u origin <branch>`; otherwise run `git push`.
8. Report the push result.

If there are no changes to commit, skip the commit step but still push any unpushed commits. Never use `--no-verify`, `--amend`, or `--force`.
