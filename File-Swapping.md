# File Swapping

Swap gives you a local version of a file or directory that the project commits (a patched
`docker-compose.yml`, a dev config, your `thoughts/` notes) without ever committing it.

![Demo: a dev docker-compose.yml swapped in and out](https://raw.githubusercontent.com/sysid/rs-env/main/doc/demo.gif)

![Swap in and swap out](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/swap-states.svg)

## Workflow

```bash
rsenv swap init docker-compose.yml   # once: moves the file into <vault>/swap/
git restore docker-compose.yml       # tracked file? bring the committed original back
# edit $RSENV_VAULT/swap/docker-compose.yml

rsenv swap in docker-compose.yml     # a copy of your variant in, original parked in the vault
rsenv swap diff                      # what you changed since swap in (or the last sync)
rsenv swap sync                      # edits into the vault copy; stays swapped in
rsenv swap out                       # sync, then the original restored
```

| Command | Does |
|---|---|
| `swap in PATH...` | copies the variant into the project, moves the original to `<vault>/swap/PATH.rsenv_original` |
| `swap sync [PATH...] [--force]` | copies your edits into the vault copy, deletions included; stays swapped in |
| `swap out [PATH...]` | sync, then restore the original; no paths = everything swapped in; `--global` = every vault |
| `swap status [--global]` | what is swapped in, and on which host |
| `swap diff [PATH...]` | patch of your changes against the vault copy, through git's pager; `--stat` for a summary |
| `swap log [PATH...] [-p]` | the vault repo's history of this project's swap entries; `-p` for patches |
| `swap delete PATH...` | removes entries from the vault; asks first |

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

## Scripts and prompts

`rsenv swap status --silent` prints nothing; exit 0 = nothing swapped in, 1 = something is,
2 = no vault. Use it in CI (fail if 1) or to export a prompt marker at the end of `dot.envrc`:

```bash
rsenv swap status --silent >/dev/null 2>&1
[[ $? -eq 1 ]] && export RSENV_SWAPPED=1 || unset RSENV_SWAPPED
```

Every swap touches `dot.envrc`'s timestamp, so direnv re-evaluates this in every shell in the
project at the next prompt.

## Worktrees

A linked `git worktree` borrows main's swapped-in files instead of swapping itself; swap
commands are refused there. See [Git Worktrees](Git-Worktrees).
