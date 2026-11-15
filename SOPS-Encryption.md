# SOPS Encryption

rsenv encrypts vault files with [SOPS](https://github.com/getsops/sops) (GPG or Age) so the
vault repo can be pushed and shared. Plaintext stays on your disk and is gitignored; only
ciphertexts are committed.

## The hash in the file name

![Content-addressed encryption: the plaintext hash is part of the .enc name](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/sops-hash.svg)

`local.env` encrypts to `local.env.a1b2c3d4.enc`, where `a1b2c3d4` starts the SHA-256 of the
plaintext. SOPS output differs on every run, so this name is the only cheap way to tell whether
a ciphertext is up to date, and it needs no key:

| State | Meaning | Fix |
|---|---|---|
| current | hash matches the plaintext | nothing |
| stale | plaintext changed since encrypting | `encrypt` |
| pending | plaintext without ciphertext | `encrypt` |
| orphaned | ciphertext without plaintext | `decrypt`, or delete it |

Because of the hash, `encrypt` skips unchanged files (no new git blob), `clean` only deletes
plaintext that has a current ciphertext, and the pre-commit hook works without your key. The
price: file names and the 8-character hash are visible to anyone with the repo, so keep the
remote private.

## Configure

```bash
rsenv config edit --global
```

```toml
[sops]
gpg_key = "60A4127E82E218297532FAB6D750B66AE08F3B90"   # or: age_key = "age1..."
file_extensions_enc = ["env", "envrc", "yaml"]         # *.env, *.envrc, *.yaml
file_names_enc = ["dot.pypirc", "kube_config"]          # exact names (vault dot-names)
```

A vault's `.rsenv.toml` can add patterns or remove them (`"!yaml"`). Saving the config syncs
the matching `.gitignore` block, so plaintext of every pattern is ignored.

## Use

```bash
rsenv sops encrypt            # this vault; --global: all vaults; --dir PATH: any directory
rsenv sops status             # the table above; --check: exit 1 if anything is pending or stale
rsenv sops decrypt            # e.g. after cloning the vault repo
rsenv sops clean              # delete plaintext that has a current ciphertext
rsenv hook install            # pre-commit hook in the vault repo: blocks stale or pending files
```

`decrypt` never overwrites a plaintext that differs from its ciphertext (it may hold unsaved
edits); it lists them, and `--force` overwrites. Every file is encrypted whole (SOPS binary
mode), so decrypting gives back exactly the original bytes.

## A plain directory, without a vault

Every sops command takes `--dir PATH`, for example for a git repo that only holds secrets:

```bash
rsenv sops gitignore-sync --dir ~/secrets     # once: write the managed .gitignore block
rsenv hook install --dir ~/secrets            # once: pre-commit check for that repo
rsenv sops encrypt --dir ~/secrets
```

A plain directory uses the patterns of the **global** config only; a `.rsenv.toml` inside it
is not read.

## The .gitignore blocks

rsenv only rewrites the block between `# rsenv-managed start` and `end`:

| File | Patterns | Command |
|---|---|---|
| `<base_dir>/.gitignore` | global config | `sops gitignore-sync --global` |
| `<vault>/.gitignore` | that vault's `.rsenv.toml` only | `sops gitignore-sync` |
| `PATH/.gitignore` | global config | `sops gitignore-sync --dir PATH` |

Git applies the base-dir and vault files together, so a vault's `"!env"` becomes an
un-ignore line `!*.env`. `gitignore-status` shows the difference without writing.
