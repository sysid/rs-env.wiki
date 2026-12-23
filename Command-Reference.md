# Commands

## The ones you use every day

| Command | Does |
|---|---|
| `rsenv swap in PATH...` | your version in place |
| `rsenv swap out` | the team's version back, your edits saved |
| `rsenv swap status` | what is swapped in |
| `rsenv env envrc FILE` | switch the environment, then `direnv allow` |
| `rsenv vault commit -a --push` | encrypt and back up |
| `rsenv info` | what rsenv manages in this project |

## All commands

An overview. `rsenv <command> --help` has every option and the exact behaviour; `rsenv --help`
explains the terms.

**Global options:** `-C DIR` works on project `DIR` instead of the current directory (`swap`
paths are relative to the project, other file arguments to the current directory). `-v` logs
debug output.

**Scopes** of `swap out`, `swap status`, `vault commit` and the `sops` commands: default = this project's vault,
`--global` = every vault (`--vault-base DIR` uses another directory of vaults), `--dir PATH`
(sops only) = any directory.

**Encryption** happens in `vault commit` (unless `--no-encrypt`) and `sops encrypt`, never on
its own; see [SOPS Encryption](SOPS-Encryption#when-encryption-happens).

## swap: [File Swapping](File-Swapping)

| Command | Does |
|---|---|
| `swap init PATH...` | move files into `<vault>/swap/` (once) |
| `swap in PATH...` | put your variants in, park the originals |
| `swap sync [PATH...] [--force]` | edits into the vault copy; stays swapped in |
| `swap out [PATH...] [--global] [--allow-borrowed]` | sync, then originals restored |
| `swap status [--global] [--silent] [--absolute]` | what is swapped in, by which host |
| `swap diff [PATH...] [--stat] [--silent] [--no-pager]` | your changes against the vault copy |
| `swap log [PATH...] [-p] [--no-pager]` | vault repo history of this project's swap entries |
| `swap delete PATH... [-y] [--allow-borrowed]` | remove entries from the vault; asks first |

## guard: [Guard](Guarding-Secrets)

| Command | Does |
|---|---|
| `guard add FILE [--absolute]` | move into `<vault>/guarded/`, leave a symlink |
| `guard list` | list guarded files by project path |
| `guard restore FILE` | move back, replacing the symlink |
| `guard delete FILE... [-y]` | delete vault copy, ciphertexts and link; asks first |

## env: [Environment Variables](Environment-Variables)

| Command | Does |
|---|---|
| `env build FILE` | print the merged vars of `FILE` and its parents |
| `env envrc FILE [-e ENVRC]` | write them into the rsenv section of `.envrc` |
| `env select [DIR]` | pick a file interactively, print like `build` |
| `env files FILE` | `FILE` and its ancestors, leaf first |
| `env tree / branches / leaves [DIR]` | show the hierarchy |
| `env edit [DIR]` / `edit-leaf FILE` / `tree-edit [DIR]` | open files in the editor (the last two need vim) |
| `env link A B C...` / `unlink FILE` | set or clear parents |
| `env init [--clear]` | recreate the default env files |

## vault: [Vault Management](Vault-Management)

| Command | Does |
|---|---|
| `vault init [DIR] [--absolute]` | create the vault, symlink `.envrc` into it |
| `vault reset [DIR]` | undo `init`: guarded files and `.envrc` back into the project; refused while anything is swapped in |
| `vault list [--check]` | every vault with its project, state and swap counts; `--check` exits 1 if any is not `ok` |
| `vault reconnect DOT_ENVRC` | re-create the `.envrc` symlink to an existing vault |
| `vault commit [-a] [--global] [--push] [--no-encrypt]` | sync swapped-in entries, encrypt, commit this vault to the vault repo; `--global` (needs `-a`) = every vault, one commit each |
| `info [--check]` | vault, guarded and swapped files, worktrees, problems |

## worktree: [Git Worktrees](Git-Worktrees)

| Command | Does |
|---|---|
| `worktree attach [DIR]` | link a linked worktree to main's vault and borrowed files |
| `worktree detach [DIR]` | remove those links again |

## sops: [SOPS Encryption](SOPS-Encryption)

| Command | Does |
|---|---|
| `sops encrypt [FILE]` | encrypt files matching the patterns |
| `sops decrypt [FILE] [--force]` | decrypt; keeps differing plaintext unless `--force` |
| `sops clean` | delete plaintext that has a current ciphertext |
| `sops status [--check]` | current / stale / pending / orphaned |
| `sops gitignore-sync [-y]` / `gitignore-status` / `gitignore-clean` | write, check or remove the `.gitignore` block |

## config, hook, completion

| Command | Does |
|---|---|
| `config show / path` | effective config, file locations |
| `config init / edit [--global]` | create or edit the vault or global config |
| `hook install / remove / status [--dir REPO] [--force]` | pre-commit hook against unencrypted files (default repo: base dir) |
| `completion SHELL` | print a completion script (`bash`, `zsh`, `fish`, ...) |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | `--check` / `--silent`: something found (no vault, pending files, swapped in, changes) |
| 2 | invalid arguments; for `swap status/diff --silent`: no vault |
| 64 | usage error (e.g. no files given) |
| 66 | path is not managed (`swap delete`, `guard delete`) |
| 70 | operation failed (e.g. sops failed, a `--global` run with failing vaults) |
| 74 | I/O error |
| 77 | refused for safety (linked worktree, borrowed entry, other host, conflict, vault copy changed since sync) |
