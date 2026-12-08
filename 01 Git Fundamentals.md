# GIT

## Command Line Basics

- Git is a distributed version control system.

### Version control system (VCS)

A version control system is software that records every change you make to your files over time, so you can:

- go back to any earlier version
- see who changed what, and when
- let many people work on the same project without overwriting each other's work

### Centralized VCS (CVCS)

- There is **one central server** that holds the full history.
- Developers only have the **latest files** on their computer.
- They must **connect to the server** to commit or see history.
- **Examples:**
  - SVN (Subversion)
  - CVS
  - Perforce
- **Good:**
  - Simple to understand
  - Easy for admins to control access
- **Bad:**
  - If the server goes down, nobody can commit or view history.
  - If the server's disk is lost without a backup, the whole history is gone.
  - Most actions need internet.

### Distributed VCS (DVCS)

- **Every developer has a full copy** of the whole repository, including the complete history, on their own computer.
- A server (like GitHub) is just another copy that people agree to treat as the shared one.
- **Examples:**
  - Git
  - Mercurial
- **Good:**
  - You can commit, branch, and view history **offline**.
  - It's fast, because most actions happen locally.
  - Every clone is a backup.
  - Branching and merging are cheap.
- **Bad:**
  - A bit more to learn at first.
  - The full history takes more disk space.

### Quick Comparison

| | Centralized | Distributed |
|---|---|---|
| History stored | Only on the server | On every computer |
| Work offline | Mostly no | Yes |
| Single point of failure | Yes (server) | No |
| Example | SVN | Git |

### Checking the Installed Version

- `git --version` shows which version of Git is installed.

### Structure of a Git Command

```text
git <command> [options]
```

- Every command starts with `git`.
- Then comes the **command** (also called a subcommand or "verb"): `add`, `commit`, `push`, `merge`, `diff`, `stash`, `cherry-pick`, and more.
- Then optional **flags**: `-` for a short form, `--` for a long form, e.g. `-a` or `--all`.
- **A flag's meaning depends on the command.** `-u` means "update" in `git add -u` but "upstream" in `git push -u`. Check each one with `git <command> --help`.

### Stopping a Running Command

- `Ctrl + C` terminates a program that is running or stuck in the terminal.

### Need Help?

- `git help <verb>`
- `git <verb> --help`
- Verbs like `commit`, `add`, `config`, etc.

### Getting Help in Git Bash

- `git reset --help` opens the manual page in your **web browser** on Windows. Nothing prints in the terminal.
- For a short summary in the terminal, use `git reset -h`.

### Git Commands vs Shell Commands

- Git Bash runs two kinds of commands:
  - **Git commands** start with `git`: `git status`, `git add`, `git commit`, `git ls-files`, `git ls-remote origin`
  - **Shell commands** do **not** start with `git`: `ls`, `cd`, `pwd`, `touch`, `rm`, `cat`, `mkdir`
- Putting `git` in front of a shell command gives:
  - `git: 'ls' is not a git command.`
- Example:
  - Wrong: `git ls -la`
  - Right: `ls -la`
- Git does have its own commands that start with `ls`. They are **one word, with a hyphen**:
  - `git ls-files` → lists the files Git is tracking
  - `git ls-remote origin` → asks the remote (GitHub) which branches and commits it has
- A space instead of the hyphen (`git ls remote origin`) makes Git read `ls` as the command, which gives the same error.

### Quick Reference

| Command | Kind | Purpose |
|---|---|---|
| `ls -la` | Shell | List all files, including hidden ones |
| `git ls-files` | Git | List the files Git tracks |
| `git ls-remote origin` | Git | Show what the remote has |

### Running Multiple Commands Together (Git Bash)

- Git Bash is a shell, so the same operators work for any commands, Git or not.

#### The Main Operators

| Operator | Meaning | Runs the next command... |
|---|---|---|
| `;` | Sequence | Always, even if the first one failed |
| `&&` | AND | Only if the first one **succeeded** |
| `\|\|` | OR | Only if the first one **failed** |
| `\|` | Pipe | Takes the output of the first as the input of the second |

#### Examples

- Run both, no matter what:
  - `git config user.name ; git config user.email`
- Run the second only if the first succeeds (**most useful for Git**):
  - `git add . && git commit -m "First commit"`
- Run the second only if the first fails:
  - `git config user.name || echo "Name is not set"`
- Filter output with a pipe:
  - `git config --list | grep user`
  - This shows only the lines containing `user`, such as `user.name` and `user.email`.

#### Chaining Many Commands

- Join more than two in one line:
  - `git add . && git commit -m "Add notes" && git status`
- If any command in an `&&` chain fails, the rest are **skipped**.

#### Other Ways

- **Multiple lines:** press `Enter` after each command, and run them one by one.
- **Long command over several lines:** end the line with `\` and continue on the next line.
- **Paste several lines** into the terminal: Git Bash runs them one after another.

#### Important Notes

- Prefer `&&` over `;` when the second command depends on the first. For example, do not commit if `git add` failed.
- `||` inside a table needs escaping as `\|\|` in Markdown, but in the terminal you type it as `||`.

### Quick Reference

| Command | Purpose |
|---|---|
| `cmd1 ; cmd2` | Run both, always |
| `cmd1 && cmd2` | Run `cmd2` only if `cmd1` succeeds |
| `cmd1 \|\| cmd2` | Run `cmd2` only if `cmd1` fails |
| `cmd1 \| cmd2` | Pass the output of `cmd1` into `cmd2` |

---
*Next: Part 2 (config and identity).*
