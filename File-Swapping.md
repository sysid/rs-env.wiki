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

rsenv swap in docker-compose.yml     # your variant in, original parked in the vault
rsenv swap diff                      # what you changed since swap in
rsenv swap out                       # edits back into the vault, original restored
```

| Command | Does |
|---|---|
| `swap in PATH...` | moves the variant into the project, the original to `<vault>/swap/PATH.rsenv_original` |
| `swap out [PATH...]` | the reverse; no paths = everything swapped in; `--global` = every vault |
| `swap status [--global]` | what is swapped in, and on which host |
| `swap diff [PATH...]` | patch of your changes since swap in, through git's pager; `--stat` for a summary |
| `swap delete PATH...` | removes entries from the vault; asks first |

Paths are relative to the project. Change a swap entry's structure (move, rename, delete) only
while it is swapped out.

## One host at a time

`swap in` writes a sentinel `<vault>/swap/PATH@@<host>@@rsenv_active`. Another machine sharing
the vault is refused until that host swaps out. The sentinel also holds the content as of swap
in, which is what `swap diff` compares against.

## Your edits and the vault repo

While swapped in, the live content is in the project, which git ignores, and the vault holds
only the sentinel. Your work is in no repo until you swap out. So:

```bash
rsenv swap out && rsenv vault commit -a && rsenv swap in thoughts
```

`vault commit` refuses while anything is swapped in, so it never commits stale content.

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
