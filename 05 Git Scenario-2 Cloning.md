# GIT (Part 5): Cloning a Remote Repo

### Scenario 2: Cloning an Existing Remote Repo (Import)

- **Scenario 1** is exporting: a local project, tracked with Git, that later goes up to GitHub.
- **Scenario 2** is importing: an existing GitHub repo is copied to my computer.
- The repo can be:
  - Someone else's public repo
  - My own repo from my GitHub profile (e.g. something I committed and pushed earlier and want back on my drive)
- The command is `git clone` followed by the repo's URL:
  - `git clone <url>`

#### What `git clone` Does

- Downloads the **complete repo**: all files **and** the full commit history.
- Creates a new folder named after the repo, inside the folder where I ran the command.
- Creates the hidden `.git` folder, so the new folder is already a working repo (no `git init` needed).
- Automatically connects the clone to the original repo under the name `origin`.
- Checks out the default branch (usually `main`).

#### Getting the URL

- Open the repo on GitHub → click the green **Code** button → copy the URL.
- Two common types:
  - HTTPS: `https://github.com/<user>/<repo>.git`
  - SSH: `git@github.com:<user>/<repo>.git`
- HTTPS is the simplest to start with.

#### Steps

1. `cd` to the folder where the project should be created (the **parent** folder, not inside another repo).
2. `git clone <url>`
3. `cd <repo-name>` to enter the new folder.
4. Check it: `ls -la` (shows `.git/`) and `git log` (shows the imported history).

- Clone into a **custom folder name**:
  - `git clone <url> <my-folder-name>`

#### Checking the Connection to GitHub

- `git remote -v` → lists the remote connections and their URLs.
  - Example output:

```text
origin  https://github.com/<user>/<repo>.git (fetch)
origin  https://github.com/<user>/<repo>.git (push)
```

  - `origin` = the default name for the repo I cloned from.
  - `fetch` = the URL I **download** changes from. It is the address of the **remote** repo (e.g. on GitHub), not a location on my own computer.
  - `push` = the URL I **upload** changes to. It is usually the same URL as fetch.
  - Empty output = no remote connected (a repo made with `git init` has none).
- `git branch -a` → lists **all** branches: local ones and the ones on the remote.
  - Example output:

```text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

  - `*` marks the branch I am on.
  - `remotes/origin/...` are the remote's branches, as last seen on my computer.
  - `remotes/origin/HEAD -> origin/main` shows which branch is the remote's **default** branch. `HEAD` is a pointer, not a tag.
  - Branch names like `main` and `master`:
    - `master` was Git's old default branch name, so older repos may still use it.
    - `main` is the newer default (GitHub uses it for new repos), and is the one most active work happens on.
  - The remote branches shown are as of my last clone, `git fetch` or `git pull`, so they can be out of date.
- `git branch` (without `-a`) shows only local branches.
- `git branch -v` → local branches, each with its latest commit ID and message.
- `git branch -a -v` → the same, including the remote branches.
- `git branch -vv` → also shows which remote branch each local branch tracks.

#### The Work Cycle After Cloning

1. **Clone** the repo (once).
2. **Change** the files on my computer.
3. `git add` and `git commit` → save the changes locally, with history.
4. `git push` → send the commits back to the GitHub repo, so others can see them.
5. Others get my changes with `git pull`, edit, commit, and push again.
- This is why companies use Git and GitHub:
  - All files stay under control in one shared place.
  - Every change and commit is recorded: who made it, when, and why.
  - Many people can work on the same project and merge their work.

#### Important Notes

- **Cloning does not mean I can push.** I can clone any public repo and commit locally, but I can only `git push` to a repo I own or have been given write access to.
  - For someone else's repo, the usual way is a **fork** and a **pull request** (covered later).
- Private repos need me to be logged in with an account that has access.
- Do not clone inside another Git repo. Nested repos get confusing.
- **Clone vs Download ZIP:** a ZIP has only the files, with no history and no `.git` folder. A clone has everything.

#### Scenario 1 vs Scenario 2

| | Scenario 1 | Scenario 2 |
|---|---|---|
| Starting point | A local folder | A repo already on GitHub |
| Command | `git init` | `git clone <url>` |
| `.git` folder | Created empty | Comes with full history |
| Remote connection | None yet (must be added) | `origin`, set automatically |
| Direction | Local → GitHub (export) | GitHub → local (import) |

### Quick Reference

| Command | Purpose |
|---|---|
| `git clone <url>` | Copy a remote repo, with full history, to my computer |
| `git clone <url> <folder>` | Same, into a custom folder name |
| `git remote -v` | Show remote connections and their URLs |
| `git branch` | List local branches |
| `git branch -a` | List local and remote branches |
| `git branch -v` | List local branches with their latest commit |
| `git branch -a -v` | Same, including remote branches |
| `git branch -vv` | Also show which remote branch each one tracks |

---
*Previous: Part 4. Next: Part 6 (remotes, push and pull).*
