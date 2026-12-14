# Git Operations Reference (PowerShell)

## 1. Setup (once)
```
git config --global user.name "joshuapalero"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true      # Windows line endings; removes the LF/CRLF warning
git config --list                           # verify
```

## 2. Start a repository
```
git init                    # new repo in this folder
git clone <url>             # copy an existing repo
```

## 3. Daily workflow: edit, stage, commit
```
git status                  # what changed
git diff                    # unstaged changes
git diff --staged           # staged changes
git add <file>              # stage one file
git add .                   # stage everything
git commit -m "message"     # save a snapshot
git commit -am "message"    # stage tracked files and commit (skips new files)
```
**Message style:** start with a verb and keep it short, like `Add projects section` or `Fix closing h2 tag`.

## 4. History
```
git log --oneline                 # one line per commit, newest first
git log                           # full detail: author, date, message
git log --oneline -5              # only the last 5 commits
git log --oneline --graph --all   # branches drawn as a graph
git log --stat                    # which files each commit changed
git show <hash>                   # one commit's changes
git blame <file>                  # who changed each line
```
Press `q` to exit the log view and `Space` to scroll down.

## 5. Undo (match the situation)
| Situation | Command |
|---|---|
| Discard unsaved edits to a file | `git restore <file>` |
| Unstage a file (keep the edits) | `git restore --staged <file>` |
| Fix the last commit message or add files | `git commit --amend -m "new message"` |
| Undo a commit safely (makes a new commit) | `git revert <hash>` |
| Undo the last commit, keep the changes | `git reset --soft HEAD~1` |
| Undo the last commit and delete the changes | `git reset --hard HEAD~1` (**destroys work**) |

- Use `--amend` and `reset` only on commits you have not pushed.
- On pushed commits, use `revert`.

## 6. Branches
```
git branch                      # list
git switch -c feature-name      # create and switch
git switch main                 # switch back
git merge feature-name          # merge into the current branch
git branch -d feature-name      # delete after merging
git branch -M main              # rename current branch to main
```

**Merge conflicts:**
1. Open the file and find the `<<<<<<<`, `=======` and `>>>>>>>` markers.
2. Keep the correct lines and delete the markers.
3. Run `git add <file>`, then `git commit`.

## 7. Remotes (GitHub)
1. Create an empty repo on github.com (no README).
2. Then run:
```
git remote add origin https://github.com/<user>/<repo>.git
git remote -v
git push -u origin main         # first push
git push                        # later pushes
git pull                        # fetch and merge
git fetch                       # fetch only
```
GitHub no longer accepts account passwords. Sign in through the browser prompt or use a personal access token.

## 8. Ignore files
Create `.gitignore`:
```
node_modules/
.env
*.log
.DS_Store
```
If a file is already tracked, run `git rm --cached <file>` first.

## 9. Useful extras
```
git stash                 # shelve uncommitted work
git stash pop             # restore it
git tag v1.0              # label a commit
git restore --source=<hash> <file>   # get an old version of a file
git reflog                # find "lost" commits
```

## 10. Troubleshooting

### Push rejected: GH007 "would publish a private email address"
**Error:**
```
remote: error: GH007: Your push would publish a private email address.
! [remote rejected] main -> main (push declined due to email privacy restrictions)
```
**Cause:** GitHub email privacy is on, and the commits use your real email.

**Fix (use the GitHub noreply address, recommended):**
1. Find your noreply email at https://github.com/settings/emails. Format: `ID+username@users.noreply.github.com`.
2. Set it:
   ```
   git config --global user.email "ID+username@users.noreply.github.com"
   ```
3. Rewrite the author on commits that are **not pushed yet**. If a merge commit is on top, drop it first (`git status` must be clean):
   ```
   git reset --hard <last-local-commit-hash>
   git rebase --root --exec "git commit --amend --reset-author --no-edit"
   git log --format="%h %ae %s"        # verify the email
   ```
4. Re-merge the remote work, then push:
   ```
   git pull origin main --allow-unrelated-histories --no-edit
   git push -u origin main
   ```

**Alternative:** at https://github.com/settings/emails, uncheck "Block command line pushes that expose my email". This leaves your real email public in the history.

Only rewrite commits that have not been pushed.

### Push rejected: "fetch first" or "non-fast-forward"
**Cause:** the remote has commits you don't have (for example a README that GitHub created).

**Fix:** pull first, then push. Never use `--force` here, because it deletes the remote commits.
```
git pull origin main
git push -u origin main
```
If Git says `refusing to merge unrelated histories` (the repo was created separately), add `--allow-unrelated-histories`:
```
git pull origin main --allow-unrelated-histories --no-edit
```

### "Repository not found" or "'origin' does not appear to be a git repository"
**Cause:** no remote is set, the URL has a typo, the repo doesn't exist, or you are signed in to the wrong account.

**Fix:**
```
git remote -v                                   # check the URL
git remote set-url origin https://github.com/USERNAME/REPO.git
```
- Do not type `<` or `>` placeholders in the URL.
- Create the repo on GitHub first (no README, if you plan to push an existing project).

### "Author identity unknown"
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### "nothing added to commit" or "no changes added to commit"
Files were changed but not staged. Run `git status`, then `git add <file>`, then `git commit -m "message"`.

### Edits "disappeared" after `git stash`
`git stash` shelves uncommitted changes. Restore them with:
```
git stash list
git stash pop
```

### Quick pre-push checklist
1. `git status` is clean.
2. `git log --oneline` shows the commits you expect.
3. `git remote -v` shows the correct URL.
4. `git pull` first if the remote has changes.
5. `git push -u origin main`.
