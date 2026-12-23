# Swap: Your Version of a File

The repo has a `compose.yml` for everyone. You need a different one, today and for the next months.
Swap keeps your version in the vault, puts it in place while you work, and brings the team's version
back when you are done. It works the same for whole directories, and for files the repo does not have,
such as your notes.

## What happens to the files

![Before, while you work, and afterwards: where the team's and your version are](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/swap-states.svg)

Your edits always end up in the vault, and the team's version always comes back unchanged.

## From the first file to the daily routine

The demo starts with a local change to `compose.yml` and ends the next day, with the edit still there:

![Demo: create the vault, swap init, git restore, then swap in, edit, swap diff, swap out and swap in again](https://raw.githubusercontent.com/sysid/rs-env/main/doc/demo-details.gif)

## Set up a file, once

You have already changed the file:

```bash
rsenv swap init compose.yml          # your version moves into the vault
git restore compose.yml              # the team's version is back
```

You start from the team's version: run the same two commands, then edit
`$RSENV_VAULT/swap/compose.yml`.

The file is not in the repo at all: `rsenv swap init notes` is enough.

## Every day

```bash
rsenv swap in compose.yml notes      # start
rsenv swap status                    # what is swapped in?
rsenv swap diff                      # what have I changed since swap in?
rsenv swap out                       # stop: everything that is swapped in
```

> **Swap out before you commit.** While your version is in place, git reports `compose.yml` as
> modified, and `git add -A` would stage it.

You do not have to swap out for a backup: `rsenv vault commit -a` saves your current edits and leaves
the files in place.

Did the team change `compose.yml` in the meantime? Swap out before `git pull`, then swap in again.
Your version stays as it is; compare the two to see whether you want the team's change.

That is all you need for daily use. The rest of this page is for looking things up.

---

## All swap commands

| Command | Does |
|---|---|
| `swap in PATH...` | copies the variant into the project, moves the original to `<vault>/swap/PATH.rsenv_original` |
| `swap sync [PATH...] [--force]` | copies your edits into the vault copy, deletions included; stays swapped in |
| `swap out [PATH...]` | sync, then restore the original; no paths = everything swapped in; `--global` = every vault |
| `swap status [--global]` | what is swapped in, and on which host |
| `swap diff [PATH...]` | patch of your changes against the vault copy, through git's pager; `--stat` for a summary |
| `swap log [PATH...] [-p]` | the vault repo's history of this project's swap entries; `-p` for patches |
| `swap delete PATH...` | removes entries from the vault; asks first |

## Rules

Paths are relative to the project. Change a swap entry's structure (move, rename, delete) only
while it is swapped out. Entries nested in each other (`.github` and `.github/skills`) cannot
be swapped in at the same time, and `swap init` and `swap delete` refuse a path inside or
around a swapped-in entry. A name starting with `dot.` cannot become an entry: the vault
stores `.foo` as `dot.foo`, so swap commands would read it as `.foo`.

If `swap out` cannot delete part of the project copy (a file it may not unlink), it leaves that
rest at `PATH.rsenv_removing` and warns; the content is already safe in the vault copy.

## One host at a time

`swap in` writes a lock `<vault>/swap/PATH@@<host>@@rsenv_active`, a small text file that is
committed with the vault. Another machine sharing the vault is refused until that host swaps
out.

A lock that rsenv cannot read stops every swap command and `vault commit` for that vault, with
its path in the error. Resolve a merge conflict in it, or swap the entry out with the rsenv
version that swapped it in (rsenv 7 locks are not readable by later versions).

## Your edits and the vault repo

The vault copy stays in place while swapped in. `swap sync` copies your edits into it, and
`vault commit` syncs first, so committing while swapped in records your current work:

```bash
rsenv vault commit -a          # sync, encrypt, commit; thoughts stays swapped in
rsenv swap log thoughts        # its history in the vault repo
```

The lock records the vault copy's content hash at swap in and at every sync. If the vault copy
has changed since (you edited it, or a `git pull` brought another machine's version), syncing
would overwrite that change, so sync, swap out and vault commit refuse that entry:

```bash
rsenv swap diff thoughts       # warns, and shows the project against the vault copy
rsenv swap sync --force        # the project wins
```

To keep the vault's version instead, copy what you need from the vault copy into the project
first, then `--force`.

## Show it in your prompt, or check it in a hook

`rsenv swap status --silent` prints nothing; exit 0 = nothing swapped in, 1 = something is,
2 = no vault. Use it in a pre-commit hook (fail if 1), or to export a prompt marker at the end of `dot.envrc`:

```bash
rsenv swap status --silent >/dev/null 2>&1
[[ $? -eq 1 ]] && export RSENV_SWAPPED=1 || unset RSENV_SWAPPED
```

Every swap touches `dot.envrc`'s timestamp, so direnv re-evaluates this in every shell in the
project at the next prompt.

## Worktrees

A linked `git worktree` borrows main's swapped-in files instead of swapping itself; swap
commands are refused there. See [Git Worktrees](Git-Worktrees).
