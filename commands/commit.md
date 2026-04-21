---
description: Generate a commit message from current changes and commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git commit:*)
---

Perform the following steps:

1. Run `git status` and `git diff HEAD` to review all changes (including untracked files).
2. Run `git log -5 --oneline` to match this repo's commit message style.
3. Analyze the changes and draft a concise commit message following Conventional Commits (e.g. `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`). Focus on the "why" rather than the "what".
4. Stage all changes with `git add -A`.
5. Create the commit with the drafted message (use a HEREDOC for multi-line messages).
6. Run `git status` to confirm the commit succeeded.

Do NOT push to the remote. If there are no changes, report that and stop. Never use `--no-verify` or `--amend`.
