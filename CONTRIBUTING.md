# How we work

1. Get the latest `main`: `git checkout main && git pull`
2. Make a branch: `git checkout -b feature/login-page` (or `fix/...` for a bug)
3. Commit small changes with a message that says what changed
4. Push it: `git push -u origin feature/login-page`
5. Open a pull request and ask one teammate to review it
6. Merge once it's approved. The branch is deleted automatically

## Rules

- Don't push straight to `main`
- Keep `main` working
- Keep pull requests small so reviews are quick
- Put keys in `.env`, which git ignores. Never commit them
- If a key does get pushed, tell the team and replace the key right away. Deleting the file isn't enough

