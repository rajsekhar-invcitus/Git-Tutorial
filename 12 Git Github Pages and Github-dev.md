# GIT (Part 12): GitHub Pages and github.dev

Notes from the last video of Corey Schafer's Git tutorial, checked against GitHub's documentation.

### What GitHub Pages Is

- GitHub Pages hosts a **static website** for free, straight from a GitHub repo.
- Static means plain HTML, CSS, JavaScript and images. It does **not** run server-side languages such as PHP, Ruby or Python.
- Good use: a **portfolio site** that recruiters and hiring managers can open from a link.

### Creating a User Site (Your Main Portfolio)

1. On GitHub, click the **+** button (top right) → **New repository**.
2. Repository name: `<your-username>.github.io`
   - It must use **your own GitHub username**, not any name I like.
   - If the username has capital letters, write them in lowercase.
   - Example: username `octocat` → repo `octocat.github.io`.
3. Visibility: **Public**. Pages on a free account works with public repos.
4. Turn **Add README** on, then click **Create repository**.
5. In the repo: **Settings → Pages**.
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
7. Under **Branch**, choose `main` (and the root folder), then save.
8. Open `https://<your-username>.github.io`.
- Changes can take **up to 10 minutes** to appear after a push.

### Adding the Portfolio Files

- GitHub Pages looks for an entry file at the top level of the publishing source: `index.html`, `index.md` or `README.md`.
- With a portfolio generator:
  1. Generate the site and download its files.
  2. Make sure `index.html` is at the **top level** of the repo, not inside another folder.
  3. Clone the repo, copy the files in, then:
     - `git add -A`
     - `git commit -m "Add portfolio"`
     - `git push`
  4. Wait a few minutes and refresh the site.
- When publishing from a branch, GitHub builds the site with **Jekyll** by default. For plain HTML files, an empty file named `.nojekyll` in the root turns that off.

### Force Push: Overwriting the Remote with My Local Repo

Situation: the GitHub repo already has files (for example a README) that my local repo does not have in its history, and I want my local version to win.

- Command:
  - `git push --force -u origin main`
- What it does:
  - `--force` makes GitHub's `main` match my local `main`. It **replaces** the remote history. It does **not** merge the two.
  - `-u` (`--set-upstream`) links local `main` to `origin/main`, so later a plain `git push` / `git pull` works.
- Warning: anything that exists only on the remote is **lost**. Use it only when I am sure the remote content is not needed, such as a fresh repo or a solo practice repo.
- Safer version: `git push --force-with-lease -u origin main` refuses if someone pushed something I have not seen.
- If the push asks for authorization:
  - Corey uses **Git Credential Manager**, which stores his GitHub credentials on his PC and signs him in when Git needs it.
  - So: log in once through the prompt, and it is remembered.

### Keeping Some Files from Both Sides (Not Covered by Corey)

Corey does not show how to combine selected files from local and remote. Force push cannot do this. The usual route, to look up later:

- Bring the remote in first: `git pull origin main --allow-unrelated-histories` (needed when the two histories started separately).
- Fix any conflicts by choosing which version of each file to keep, then commit.
- Push normally: `git push -u origin main`

### Username and URL

- The site address contains the username. If I **change my GitHub username later**, the address changes too.
- So decide on the final username **before** creating the portfolio repo.
- A repo with any other name becomes a **project site**, at `https://<username>.github.io/<repo-name>`.

### Editing with github.dev

- `github.dev` is a **web editor that looks like VS Code**, running in the browser.
- Open it by:
  - changing `github.com` to `github.dev` in a repo's address, keeping the rest of the link the same, **or**
  - pressing the `.` key on a repo page.
- Edit files, then use the **Source Control** panel to commit.
- It is good for quick edits on several files. It has **no terminal**, so it cannot run code.
- Commits made online exist only on GitHub. Before working locally again, run:
  - `git pull`

### Practice Plan

- Treat the portfolio repo as a practice project for every command learned so far:
  - make a branch for each change, commit, push, and merge it
  - view history with `git log --oneline --graph --all`
  - use `git stash` when switching branches with unfinished work
- Understanding a command matters first. Speed at typing it comes with repetition.

### Quick Reference

| Item | Value |
|---|---|
| User site repo name | `<username>.github.io` (lowercase) |
| Site address | `https://<username>.github.io` |
| Project site address | `https://<username>.github.io/<repo-name>` |
| Free account | Pages works with **public** repos |
| Publish delay | Up to about 10 minutes |
| Source setting | Settings → Pages → Deploy from a branch |
| Web editor | Replace `github.com` with `github.dev`, or press `.` |
| Force push | `git push --force -u origin main` (overwrites remote history) |
| Safer force push | `git push --force-with-lease -u origin main` |

---
*Previous: Part 11. Next: Part 13 (undo and recovery).*
