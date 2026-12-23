# Managing Vaults

You need this page when you create, move, rename or remove a project, or want an overview of all
vaults.

## Lifecycle

| Command | Does |
|---|---|
| `rsenv vault init [DIR]` | creates the vault, moves `.envrc` into it as `dot.envrc` and symlinks it, creates default env files. `--absolute` for an absolute symlink |
| `rsenv info` | shows vault, guarded and swapped files, linked worktrees and any problems |
| `rsenv vault list` | lists every vault with its project, state and swap counts |
| `rsenv vault reconnect <vault>/dot.envrc` | re-creates the `.envrc` symlink after a fresh clone or after moving the project |
| `rsenv vault reset` | puts guarded files and a plain `.envrc` back into the project. Refused while anything is swapped in; the vault directory stays |
| `rsenv vault commit` | commits this vault to the vault repo ([Backup and Recovery](Backup-and-Recovery)) |

`rsenv info --check` prints nothing and exits 0 if the project has a vault, else 1: handy in
prompts and scripts.

The vault records the project's path (`state.sourceDir` in `dot.envrc`). If you move the
project, `info` reports `source-dir-mismatch`; fix it with `vault reconnect`. To find such vaults
from anywhere, run `rsenv vault list`:

| State | Means |
|---|---|
| `ok` | the project exists and its `.envrc` leads to the vault |
| `moved` | nothing exists at the recorded project path: moved or deleted |
| `unlinked` | the project exists, but its `.envrc` does not lead to the vault |
| `unknown` | no project recorded: no `dot.envrc`, as after `vault reset` |

`rsenv vault list --check` prints nothing and exits 1 if any vault is not `ok`.

To move secrets into the vault, see [Guard](Guarding-Secrets).
