# Git Tutorial Notes

Beginner-to-working-level notes on Git and GitHub, written as 15 short, numbered Markdown files. They cover everything from `git init` to forks and pull requests, with the errors I actually ran into along the way (403 errors, `origin` not found, config mix-ups) and how each one was fixed.

Based on **Corey Schafer's Git tutorial series on YouTube**, plus extra notes and corrections. All commands are for **Git Bash on Windows**, but most work the same on Linux and macOS.

## Who This Is For

- Beginners who want one clear path through Git, in order.
- Anyone who wants a quick reference to look commands up later.

## How to Use It

1. Read the notes **in order**, from 01 to 15. Each file ends with a "Previous / Next" line.
2. Try every command in a **test repo**, not in a project you care about.
3. Use the checklist in note 09 to track what you have practised.

## Contents

| # | Note | What it covers |
|---|---|---|
| 01 | [Fundamentals](01-git-fundamentals.md) | Version control, centralized vs distributed, command structure, shell vs Git commands, chaining commands |
| 02 | [Config and Identity](02-git-config-and-identity.md) | `git config`, name and email, three config levels, changing or removing an email, Vim basics |
| 03 | [Init, Status and .gitignore](03-git-init-status-and-gitignore.md) | `git init`, `git status`, the three areas, `.gitignore` rules and mistakes |
| 04 | [Add, Commit, Log and Diff](04-git-add-commit-log-and-diff.md) | Staging, `git diff`, committing, `git log`, where commits live |
| 05 | [Cloning a Remote Repo](05-git-scenario-2-cloning.md) | `git clone`, `origin`, `git remote -v`, `git branch -a` |
| 06 | [Remotes, Push and Pull](06-git-remotes-push-and-pull.md) | Connecting to GitHub, first push, `fetch` vs `pull`, the 403 error, changing a username |
| 07 | [Branching](07-git-branching.md) | Create, switch, push, merge and delete branches, merge conflicts, `cherry-pick` |
| 08 | [Stash](08-git-tutorial-using-the-stash-command.md) | Saving unfinished work with `git stash` |
| 09 | [Completion Checklist](09-git-completion-checklist.md) | What is covered and what to practise |
| 10 | [Diff and Merge Tools](10-git-diff-and-merge-tools.md) | `git difftool` and `git mergetool` with VS Code |
| 11 | [`git add` Options](11-git-add-options.md) | `-A`, `.`, `-u`, and why `git add *` is a bad idea |
| 12 | [GitHub Pages and github.dev](12-git-github-pages-and-github-dev.md) | Free portfolio site, force push, editing in the browser |
| 13 | [Undo and Recovery](13-git-undo-and-recovery.md) | `amend`, `reset`, `clean`, `revert`, `reflog`, which undo tool to use |
| 14 | [History and Tags](14-git-history-and-tags.md) | `git log` options, `git show`, `git blame`, tags |
| 15 | [Forks and Pull Requests](15-git-forks-and-pull-requests.md) | Contributing to other people's projects |

## A Quick Path

New to Git and short on time? Read these first:

1. **03**: make a repo and ignore files
2. **04**: stage, commit and read the history
3. **06**: connect to GitHub and push
4. **07**: work with branches
5. **13**: fix mistakes safely

## Command Cheat Sheet

```bash
git init                        # start a repo
git status                      # what changed?
git add -A                      # stage everything
git commit -m "message"         # save a snapshot
git log --oneline --graph --all # see history
git clone <url>                 # copy a remote repo
git push -u origin main         # first push
git pull origin main            # get new commits
git checkout -b <branch>        # new branch
git merge <branch>              # merge it
git stash                       # park unfinished work
git revert <hash>               # undo a commit safely
```

## Notes on Accuracy

- Notes 01 to 12 are my study notes from the video series, cleaned up and checked.
- Notes 13 to 15 contain extra material that is **not from the videos** (undo and recovery details, history tools, tags, forks and pull requests). Test those commands in a practice repo.
- Git and GitHub change over time. If a command or menu differs, check `git <command> --help` or GitHub's documentation.
- These notes were organised and extended with help from an AI assistant (Claude, by Anthropic), then reviewed by me.

## Credits

- Video series: **Corey Schafer**, Git tutorials on YouTube.
- Notes by **Raj Sekhar**.

## License

Add a license of your choice if you want others to reuse these notes (for example MIT or CC BY 4.0), or leave this section out.
