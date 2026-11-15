# Configuration

Without a config file the defaults apply. `rsenv config show` prints the effective config,
`rsenv config path` where the files are, `rsenv config edit [--global]` opens one (creating a
commented template first).

## Layers

| Layer | Where | Lists |
|---|---|---|
| defaults | compiled in | |
| global | `~/Library/Application Support/rsenv/rsenv.toml` (macOS), `~/.config/rsenv/rsenv.toml` (Linux) | **replace** the defaults |
| vault | `<vault>/.rsenv.toml`, read only for that vault's project | **add** to the global lists; `"!x"` removes `x` |
| environment | `RSENV__<KEY>`, nested with `__`: `RSENV__SOPS__GPG_KEY` | replace; comma-separated, empty clears |

Note the double underscore: `RSENV_EDITOR` is ignored.

## Settings

```toml
base_dir = "~/.rsenv"          # vaults live in <base_dir>/vaults; ~ and $VARS expand
editor = "nvim"                # default: $VISUAL, else $EDITOR, else vim

[sops]
gpg_key = "60A4..."            # or age_key = "age1..."
file_extensions_enc = ["env", "envrc"]   # default; encrypt *.env, *.envrc
file_names_enc = []                      # exact names, e.g. "dot.pypirc"
file_extensions_dec = ["enc"]
file_names_dec = []
encrypt_on_commit = true       # vault commit encrypts first; --no-encrypt skips once

[worktree]
borrow = []                    # extra paths worktree attach links, e.g. ["CLAUDE.md", ".claude"]
```

## Example: one vault encrypts YAML too, but not .env

```toml
# <vault>/.rsenv.toml
[sops]
file_extensions_enc = ["yaml", "!env"]   # global ["env", "envrc"] → ["envrc", "yaml"]
```

Adding is the default because encrypting too much is harmless, too little is not.
