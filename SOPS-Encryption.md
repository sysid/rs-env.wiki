# SOPS Encryption

rsenv integrates with [SOPS](https://github.com/getsops/sops) to encrypt sensitive files in your vault. This enables secure backup, version control, and sharing of encrypted vaults.

## Overview

| Command | Purpose |
|---------|---------|
| `rsenv sops encrypt` | Encrypt files matching configured patterns |
| `rsenv sops decrypt` | Decrypt `.enc` files |
| `rsenv sops clean` | Delete plaintext files that have a current ciphertext |
| `rsenv sops status` | Show encryption state |
| `rsenv sops gitignore-sync` | Write the encryption patterns into a `.gitignore` |
| `rsenv sops gitignore-status` | Show whether a `.gitignore` matches the config |
| `rsenv sops gitignore-clean` | Remove the rsenv-managed `.gitignore` section |
| `rsenv hook install` / `remove` / `status` | Manage the pre-commit hook |

Every batch command works on one of three scopes: the current project's vault (default),
all vaults (`--global`), or any directory (`--dir PATH`, no vault needed; see
[Encrypting a Plain Directory](#encrypting-a-plain-directory-no-vault)). Options per command:
[Command Reference](Command-Reference#sops).

## Content-Addressed Encryption

The hash of the plaintext is part of the encrypted filename:

```
{name}.{hash8}.enc

  secrets.env      → secrets.env.a1b2c3d4.enc
  guarded/dot.env  → guarded/dot.env.b9c0d1e2.enc
```

- **Hash**: first 4 bytes of the SHA-256 of the plaintext, as 8 lowercase hex characters.
  Only 8 hex digits count as a hash; any other name is treated as the legacy `{name}.enc`
  format.
- **Collision space**: 4 billion values. This is a change-detection identifier, not a
  security primitive: a collision would only make a stale `.enc` look current.

Why the hash lives in the filename rather than in a manifest:
[Backup and Recovery](Backup-and-Recovery#why-the-hash-is-part-of-the-filename).

Comparing the name with the plaintext gives each file a state, without needing the key:

| State | Meaning | Action |
|-------|---------|--------|
| `current` | Ciphertext hash matches the plaintext | none (safe to `clean`) |
| `stale` | Plaintext changed since encryption | `encrypt` |
| `pending_encrypt` | Plaintext without ciphertext | `encrypt` |
| `orphaned` | Ciphertext without plaintext | `decrypt`, or delete |

This is what makes `clean` safe and what the pre-commit hook checks.

## Setup

### 1. Install SOPS

```bash
# macOS
brew install sops

# Linux
curl -LO https://github.com/getsops/sops/releases/download/v3.8.1/sops-v3.8.1.linux.amd64
chmod +x sops-v3.8.1.linux.amd64
sudo mv sops-v3.8.1.linux.amd64 /usr/local/bin/sops
```

### 2. Create a key (if needed)

```bash
# GPG: generate, then note the fingerprint
gpg --gen-key
gpg --list-keys --keyid-format long

# or Age: simpler, less widely supported
age-keygen -o key.txt
```

### 3. Configure rsenv

```bash
rsenv config init --global
rsenv config path        # where the global config lives on this platform
```

```toml
[sops]
gpg_key = "60A4127E82E218297532FAB6D750B66AE08F3B90"  # or: age_key = "age1..."

# Encrypt files with these extensions (*.ext) ...
file_extensions_enc = ["env", "envrc", "yaml", "yml", "json"]
# ... and files with exactly these names
file_names_enc = ["dot_pypirc", "dot_pgpass", "kube_config"]

# Decrypt files with these extensions
file_extensions_dec = ["enc"]
```

Defaults, the vault-level `.rsenv.toml`, `!` removal and `RSENV__SOPS__*` overrides:
[Configuration](Configuration#sops-settings).

## Commands

### Encrypt

```bash
rsenv sops encrypt secrets.env      # single file
rsenv sops encrypt                  # project's vault (default)
rsenv sops encrypt --global         # all vaults
rsenv sops encrypt --dir /path      # any directory
```

For each file matching `file_extensions_enc` / `file_names_enc`:

1. Skip it if a ciphertext with the current hash already exists.
2. Encrypt it to `file.env.{hash8}.enc`.
3. Only then remove older `file.env.*.enc` (and a legacy `file.env.enc`). If sops fails,
   the old ciphertext stays, so there is always one encrypted copy.

The plaintext remains; `clean` removes it. With `--dir`, see
[Encrypting a Plain Directory](#encrypting-a-plain-directory-no-vault).

Files are processed in parallel (rayon, one thread per CPU core).

### Decrypt

```bash
rsenv sops decrypt secrets.env.a1b2c3d4.enc   # single file
rsenv sops decrypt                            # project's vault (default)
rsenv sops decrypt --global                   # all vaults
rsenv sops decrypt --dir /path                # any directory
```

For each file matching `file_extensions_dec`, the output name is the name without
`.{hash8}.enc`:

| Plaintext | Result |
|-----------|--------|
| missing | decrypted |
| exists, hash equals `{hash8}` | left untouched (identical) |
| exists, differs | **not decrypted**: it may hold edits made since the last encrypt, which decrypting would revert. Same for a legacy `file.env.enc`, which has no hash to compare. `--force` overwrites. |

A directory run never stops at one file. At the end it lists the files it did not
decrypt, then the files sops failed on, with sops' message. It exits 0, or 70 if sops
failed on any file. A single `FILE` whose plaintext differs is refused with an error.

At most 4 files are decrypted at once: every decrypt is a private-key operation in the one
gpg-agent, and one per CPU core exhausts its secure memory.

Integrity comes from SOPS's own MAC: a tampered ciphertext fails to decrypt. The filename
hash is not re-checked on decrypt.

### Clean

```bash
rsenv sops clean            # project's vault
rsenv sops clean --global   # all vaults
```

Deletes a plaintext only if a ciphertext with the **same** hash exists. A file edited
since the last encrypt (`stale`) is never deleted; run `encrypt` first.

### Status

```bash
rsenv sops status            # project's vault
rsenv sops status --global   # all vaults
rsenv sops status --check    # exit 1 if anything is pending or stale (hooks, CI)
```

```
SOPS Status for: /home/user/.rsenv/vaults/myproject-abc123

Current (up-to-date) (2):
  /home/user/.rsenv/vaults/myproject-abc123/envs/prod.env
  /home/user/.rsenv/vaults/myproject-abc123/envs/staging.env

Orphaned .enc files (1):
  /home/user/.rsenv/vaults/myproject-abc123/envs/old-config.env.deadbeef.enc

Pending encryption (1):
  /home/user/.rsenv/vaults/myproject-abc123/envs/new-secrets.env

Stale (needs re-encryption) (1):
  /home/user/.rsenv/vaults/myproject-abc123/envs/local.env (hash: a1b2c3d4 → e5f6a7b8)

Summary: 2 current, 1 orphaned, 1 pending, 1 stale
```

The last line repeats the counts, so they are visible after a long list.

## Workflow

```bash
rsenv sops decrypt                 # get plaintext to work on
vim $RSENV_VAULT/envs/local.env
rsenv sops encrypt                 # re-encrypt what changed
rsenv sops clean                   # optional: drop plaintext; refuses stale files

cd $RSENV_VAULT && git add *.enc && git commit -m "Update encrypted configs"
                                   # the pre-commit hook blocks the commit if you forgot to encrypt
```

## .gitignore Management

Plaintext must never reach git. rsenv writes the encryption patterns into a managed
section of a `.gitignore`; lines outside the section are kept:

```gitignore
# rsenv-managed start
# Source: global config
# Updated: 2026-10-24 10:30:45
*.env
*.envrc
dot_pgpass
# rsenv-managed end
```

`file_extensions_enc` becomes `*.{ext}`, `file_names_enc` stays an exact name. A newly
created file also gets `!*.enc`, so the ciphertext can be committed.

`gitignore-sync` writes the section (it shows the diff and asks; `-y` skips the prompt).
`rsenv config edit` syncs the scope it edited, `rsenv vault init` syncs both the global and
the vault file. Encrypting a vault does not touch them, so after editing a config file by
other means run `gitignore-sync`. `gitignore-status` shows the diff without writing,
`gitignore-clean` removes the section.

| Command | File | Patterns |
|---------|------|----------|
| `gitignore-sync --global` | `~/.rsenv/.gitignore` | global config |
| `gitignore-sync` | `<vault>/.gitignore` | only the vault's `.rsenv.toml` (no file without one) |
| `gitignore-sync --dir PATH` | `PATH/.gitignore` | all global patterns |

`RSENV__*` environment variables never affect a `.gitignore`, so the committed file does
not depend on your shell.

### How the vault and global files combine

Vaults live inside the `~/.rsenv` git repo, so git applies both files: the effective
ignore set of a vault is the global file plus the vault file. The vault file never repeats
global patterns, so a change to the global config never makes vault files stale. Without
`--global`, `gitignore-sync` only writes the vault file; run it once more with `--global`
for the other.

A removal in the vault config (`!env`) becomes a git un-ignore line (`!*.env`). Leaving the
pattern out would not be enough, because the global file still ignores it.

```toml
# <vault>/.rsenv.toml
[sops]
file_extensions_enc = ["yaml", "!env"]
file_names_enc = ["secrets.txt"]
```

```gitignore
# <vault>/.gitignore (managed section)
!*.env
*.yaml
secrets.txt
```

To see which rule decides for a file, ask git:

```bash
git -C ~/.rsenv check-ignore -v vaults/myproject-abc123/app.env
```

## Encrypting a Plain Directory (No Vault)

rsenv also manages a directory that has nothing to do with a project or vault, for example
a git repo that only stores secrets. Every sops command takes `--dir PATH` and works there
without `rsenv vault init`:

```
vault mode (default)                     plain-directory mode (--dir PATH)
────────────────────                     ─────────────────────────────────
project/.envrc ──► ~/.rsenv/vaults/x     PATH/   (any directory, own git repo)
patterns: global ∪ <vault>/.rsenv.toml   patterns: global config ONLY
.gitignore: base-dir + vault file        .gitignore: PATH/.gitignore, all global patterns
```

> **Constraint: a plain directory takes its patterns from the global config only.**
> A `.rsenv.toml` inside `PATH` is not read (it is vault config), and there is no
> per-directory config. Every plain directory therefore encrypts the same set of names;
> two directories needing different patterns are not supported. `RSENV__SOPS__*` variables
> change what `encrypt` selects but never the `.gitignore`, so do not set them for a
> plain directory.

Setup, once:

```bash
rsenv config edit --global                  # add the directory's names to file_names_enc
rsenv sops gitignore-sync --dir ~/secrets   # opt in: write the managed .gitignore section
rsenv sops encrypt --dir ~/secrets
rsenv hook install --dir ~/secrets          # block commits with stale/unencrypted files
```

Day to day: `encrypt`, `decrypt`, `clean` and `status --check` with `--dir ~/secrets`.

Verify:

```bash
rsenv sops status --dir ~/secrets --check     # exit 0: nothing pending or stale
rsenv sops decrypt --dir ~/secrets            # every file "up to date"
sops -d ~/secrets/x.<hash8>.enc | head        # no flags: ".enc" selects the binary store
```

Once `PATH/.gitignore` has a managed section, `encrypt --dir PATH` syncs it **before**
encrypting, so a newly configured secret is ignored even if its encryption fails. Without
a managed section, rsenv never creates or changes that `.gitignore`.

Coming from confguard: [MIGRATION](MIGRATION#migrating-from-confguard).

## File Format Handling

rsenv encrypts and decrypts **every** file with SOPS' binary store
(`--input-type binary --output-type binary`): the whole file becomes one encrypted value.

SOPS would otherwise choose a store from the file suffix. The json, yaml and dotenv stores
reformat the plaintext (re-indentation, dropped blank lines), so a decrypted file would no
longer match the content hash in its `.enc` name. On decrypt, the `.enc` suffix would select
the binary store anyway, which cannot read a structured ciphertext.

The price: key names are not visible in git diffs of `.enc` files.

## Pre-commit Hook

```bash
rsenv hook install                 # in base_dir (typically ~/.rsenv)
rsenv hook install --dir /repo     # in another git repo
rsenv hook install --force         # overwrite an existing hook
rsenv hook status [--dir /repo]
rsenv hook remove [--dir /repo]    # only removes a hook rsenv installed
```

What the hook checks depends on where it is installed:

| Installed in | Runs |
|--------------|------|
| `base_dir` | `rsenv sops status --global --check` (all vaults) |
| any other repo | `rsenv sops status --dir "$(git rev-parse --show-toplevel)" --check` (that repo) |

Exit 0 allows the commit; pending or stale files block it:

```
ERROR: Unencrypted or stale files in vault(s).
       Run 'rsenv sops encrypt --global' to update encryption.
       Use 'rsenv sops status --global' to see details.
```

If `rsenv` is not in `PATH`, the hook warns and allows the commit. In an emergency,
`git commit --no-verify` skips it, which defeats the check.

## Security Model

### Defense in Depth

1. **Vault location**: Outside git repository
2. **Symlinks**: Git only sees symlinks, not actual secrets
3. **Encryption**: Vault contents encrypted at rest
4. **gitignore**: Plaintext patterns excluded from git
5. **Content-addressed filenames**: Hash in filename detects stale encryption
6. **Pre-commit hook**: Blocks commits with unencrypted changes

### What Is Not Protected

Encryption covers file *contents*. It does not cover metadata, and two things are visible to anyone holding the vault repo:

- **Filenames.** `envs/prod.env.a1b2c3d4.enc` announces that a `prod` environment exists. Names are not encrypted.
- **The plaintext hash.** The 8 hex characters are a 32-bit fingerprint of the plaintext, so a guessed content can be confirmed offline — enough to answer "does this vault still hold the stock config?", not enough to reveal the content itself.

This is the deliberate price of keyless staleness detection ([why](Backup-and-Recovery#why-the-hash-is-part-of-the-filename)). Treat a pushed vault remote as private even though its contents are encrypted.

## Troubleshooting

See [Troubleshooting: SOPS Issues](Troubleshooting#sops-issues).

## Related

- **[Backup and Recovery](Backup-and-Recovery)** - Vault repo setup, why the hash is in the filename, restoring earlier versions
- **[Configuration](Configuration)** - Full rsenv configuration options
- **[Vault Management](Vault-Management)** - Vault structure and guarding
- **[Core Concepts](Core-Concepts)** - Security philosophy
