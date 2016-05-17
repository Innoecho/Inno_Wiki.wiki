# About git pull

* Always use `git pull --rebase` 
* You usually have to do `git stash`, `git pull --rebase`, `git stash pop` when you have local changes.

# Commits

- Make a commit for each update, not a commit includes all the updates or tasks.
- Be careful what you add to the git repo, don't just do `git add .`. Use `git diff (filename)` or GUI to inspect the changes to be committed(another approach is using `git add -u`).

# When you work on something

- Fork the repo or the branch
- Push your commits
- Send a pull request

# When you need to do some change after a pull request is sent

- Just push your commits and the pull request will be auto-updated


# When others have done work on other branches and you want to include the changes

Rebase your fork:
- Pull the other branches.
- Rebase, for example including the changes from master, goto your branch and do `git rebase master`.
- In case there's conflicts, solve them (I usually use `git mergetool`) and `git rebase --continue`.
- Push to Github:
    - You'll need to force the push because the commits are replaced during the rebase process: `git push --force`.


# When one or some remote branches got deleted and you want to cleanup your local

- `git remote prune origin` (where the `origin` is the remote name)
