# Vault Management

## Lifecycle

| Command | Does |
|---|---|
| `rsenv vault init [DIR]` | creates the vault, moves `.envrc` into it as `dot.envrc` and symlinks it, creates default env files. `--absolute` for an absolute symlink |
| `rsenv info` | shows vault, guarded and swapped files, linked worktrees and any problems |
| `rsenv vault reconnect <vault>/dot.envrc` | re-creates the `.envrc` symlink after a fresh clone or after moving the project |
| `rsenv vault reset` | puts guarded files and a plain `.envrc` back into the project. Swap out first; the vault directory stays |
| `rsenv vault commit` | commits this vault to the vault repo ([Backup and Recovery](Backup-and-Recovery)) |

`rsenv info --check` prints nothing and exits 0 if the project has a vault, else 1: handy in
prompts and scripts.

The vault records the project's path (`state.sourceDir` in `dot.envrc`). If you move the
project, `info` reports `source-dir-mismatch`; fix it with `vault reconnect`.

## Guarding secrets

A guarded file lives in `<vault>/guarded/` for good; the project keeps a symlink at the same
path, so tools still find it and git only ever sees the symlink.

```bash
rsenv guard add config/secrets.yaml    # move into the vault, leave a symlink
rsenv guard list                       # vault-side names (dot-names, ciphertexts)
rsenv guard restore config/secrets.yaml
rsenv guard delete config/secrets.yaml # vault copy, ciphertexts and link; asks first
```

`guard add` works from any subdirectory: it finds the vault by searching upward for the
`.envrc` symlink.

`guard add` does not touch any `.gitignore`. A guarded file is encrypted and its plaintext
gitignored only if it matches the
[encryption patterns](SOPS-Encryption#which-files-the-patterns) (default `*.env`, `*.envrc`):
add its name to `sops.file_names_enc` unless its extension is already listed. Otherwise
`vault commit` refuses it, and a plain `git commit` in `~/.rsenv` would commit it as plaintext.
