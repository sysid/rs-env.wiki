# Encryption in Detail

For daily use, [Guard](Guarding-Secrets) and `rsenv vault commit` are enough. This page explains what
happens underneath: when files are encrypted, which ones, and what keeps plaintext out of git.

rsenv encrypts vault files with [SOPS](https://github.com/getsops/sops) (GPG or Age) so the
vault repo can be pushed and shared. Plaintext stays on your disk and is gitignored; only
ciphertexts are committed.

> **The one rule.** A file is protected only if its name matches an **encryption pattern**.
> Then rsenv encrypts it *and* gitignores its plaintext. Every other file in the vault repo is
> committed as it is. Before you put a secret into a vault, make sure a pattern covers it.

## When encryption happens

Nothing encrypts in the background or on save. Encryption runs when you run one of two
commands:

| Command | Encrypts |
|---|---|
| `rsenv vault commit` | this vault, before committing it (`--global`: every vault). Automatic as long as `encrypt_on_commit = true`, the default |
| `rsenv sops encrypt` | this vault; `--global` every vault; `--dir PATH` any directory. Commits nothing |

`rsenv vault commit` is the normal way: it encrypts, stages and commits in one step, and checks
for plaintext secrets on the way:

![What rsenv vault commit does: sync, encrypt, stage, check, commit](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/encrypt-commit.svg)

1. **sync**: swapped-in entries are copied into their vault copies, so the commit records what
   is in the project now ([File Swapping](File-Swapping#your-edits-and-the-vault-repo)).
2. **encrypt**: every file that matches a pattern and has no current ciphertext goes through
   SOPS; unchanged files are skipped. If SOPS fails, the command stops before anything is
   staged.
3. **stage**: `git add -A` on this vault's directory. The `.gitignore` drops every matching
   plaintext, so git only sees the `.enc` next to it.
4. **check**: if a file in `envs/`, `guarded/` or `dot.envrc` is staged and is not a `.enc`, the
   commit is refused. That happens when a secret's name matches no pattern.
5. **commit**: one commit for this vault only, with the project's HEAD in the message
   ([Backup and Recovery](Backup-and-Recovery#checkpoint-a-project)).

`vault commit --no-encrypt` skips step 2 once; `encrypt_on_commit = false` skips it always.
Then the plaintext is still gitignored, but the committed ciphertext stays at its old version,
so your backup lags behind.

Running `git commit` in `~/.rsenv` yourself skips steps 1, 2 and 4. Then only the `.gitignore`
and the [pre-commit hook](#the-pre-commit-hook) stand between a plaintext and the remote.

When a swapped-in **directory** entry holds files that match a pattern, step 2 also copies
their new ciphertexts into the project copy, so you see `notes.env.<hash8>.enc` next to
`notes.env` there. Without that, the next sync would put the old ciphertext back.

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

Because of the hash, `encrypt` skips unchanged files (no new git blob) and deletes the old
ciphertext only after the new one is written, `clean` only deletes plaintext that has a current
ciphertext, and the pre-commit hook works without your key. The price: file names and the
8-character hash are visible to anyone with the repo, so keep the remote private.

## Which files: the patterns

```bash
rsenv config edit --global
```

```toml
[sops]
gpg_key = "60A4127E82E218297532FAB6D750B66AE08F3B90"   # or: age_key = "age1..."
file_extensions_enc = ["env", "envrc", "yaml"]         # *.env, *.envrc, *.yaml
file_names_enc = ["dot.pypirc", "kube_config"]          # exact names (vault dot-names)
```

A pattern matches the file name anywhere in the vault: `envs/`, `guarded/`, `swap/` and the
vault root alike. The defaults (`env`, `envrc`) cover `dot.envrc` and the env files in `envs/`.
Everything else needs a pattern of its own:

| You put into the vault | Covered by default? | Without a pattern |
|---|---|---|
| env files in `envs/` | yes (`*.env`) | |
| `.envrc` (stored as `dot.envrc`) | yes (`*.envrc`) | |
| `rsenv guard add secrets.yaml` | no: add `yaml` or `secrets.yaml` | `vault commit` refuses; a plain `git commit` commits it as plaintext |
| `rsenv guard add .pypirc` | no: add `dot.pypirc` (the vault name) | same |
| a swap variant, e.g. `swap/compose.yml` | no | committed as it is, by design: swap variants are not secrets. Give one a pattern if it holds a secret |

Use the vault-side name in `file_names_enc`: a leading dot becomes `dot.` in the vault.

A vault's `.rsenv.toml` adds patterns or removes them (`"!yaml"`):

```toml
# <vault>/.rsenv.toml
[sops]
file_extensions_enc = ["yaml"]     # this vault also encrypts *.yaml
```

Vault patterns apply to that vault only, wherever you run the command. A `--global` run (`sops
encrypt --global`, `sops status --global`, `vault commit --global`, and with it the pre-commit
hook) uses each vault's own config, and the global config for vaults without one. If a vault
config cannot be read, the run fails instead of guessing the patterns.

## How .gitignore keeps plaintext out

rsenv turns the patterns into `.gitignore` lines. Git then never stages a matching plaintext,
whoever runs `git add`:

![How encryption patterns become .gitignore lines and what git does with each file](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/gitignore-layers.svg)

rsenv only rewrites the block between its markers and keeps every other line:

```gitignore
# rsenv-managed start
# Source: global config
# Updated: 2026-12-21 14:40:30
*.env
*.envrc
# rsenv-managed end

# Encrypted files are safe to commit
!*.enc
```

| File | Patterns from | Applies to |
|---|---|---|
| `<base_dir>/.gitignore` | global config | every vault |
| `<vault>/.gitignore` | that vault's `.rsenv.toml` only (none: no file) | this vault, on top of the base-dir file |
| `PATH/.gitignore` | global config | a plain directory (`--dir PATH`) |

Git applies the base-dir and vault files together, so a vault's `"!env"` becomes the un-ignore
line `!*.env` in the vault file: leaving it out would not lift the base-dir rule. rsenv writes
`!*.enc` only when it creates a `.gitignore`; keep that line below any rule of your own that
could match a ciphertext (such as `envs/*`).

### When rsenv writes it

| Event | Writes |
|---|---|
| `rsenv vault init` | the base-dir block, and the vault's if it has a `.rsenv.toml` |
| `rsenv config edit --global` | the base-dir block |
| `rsenv config edit` (vault config) | the vault's block |
| `rsenv sops encrypt --dir PATH` | `PATH/.gitignore`, only if it already has an rsenv block |
| `rsenv sops gitignore-sync [--global \| --dir PATH]` | on demand; asks first, `-y` does not |

Editing a config file in another editor does **not** update the block. Then run
`rsenv sops gitignore-sync` (`--global` for the base dir). `gitignore-status` shows the
difference without writing, `gitignore-clean` removes the block.

### What .gitignore cannot do

| Gap | Consequence | What to do |
|---|---|---|
| A file is already tracked | git keeps committing its changes, ignored or not | `git rm --cached <file>`, then commit; the secret stays in history, so rotate it |
| A name matches no pattern | it is not ignored and not encrypted | add a pattern before the first commit |
| `RSENV__SOPS__*` environment overrides | they change what is encrypted, not the `.gitignore`: the block is always built from the config files | set patterns in the config file, not in the environment |
| A plain directory holds a dotfile named like a pattern (`.env`, `.envrc`) | git ignores it, but it is never encrypted, so it is not backed up | rename it (`app.env`), or keep it in a vault, where it is stored as `dot.env` |

## Check before you commit

```bash
rsenv sops gitignore-status --global     # base-dir block matches the config?
rsenv sops status                        # nothing pending or stale (run in the project)
cd ~/.rsenv
git status --short --untracked-files=all # new files: only *.enc, swap files, config
git check-ignore -v vaults/<vault>/guarded/secrets.yaml   # which rule ignores this file?
git ls-files | grep -v -e '\.enc$' -e '/swap/'            # tracked files that are not ciphertext
```

The last command should list only `.gitignore`, `.rsenv.toml` and other files you know are
harmless.

## Three safety nets, and what each misses

| Net | Runs | Stops | Does not stop |
|---|---|---|---|
| `.gitignore` | on every `git add` | plaintext whose name matches a pattern | other names; files already tracked |
| `vault commit` check | on `rsenv vault commit` | non-`.enc` files staged in `envs/`, `guarded/`, `dot.envrc` | anything in `swap/` or elsewhere; a plain `git commit` |
| pre-commit hook | on every `git commit` in that repo, once installed | a commit while a pattern-matching file is pending or stale | names without a pattern; `git commit --no-verify`; a shell where `rsenv` is not on `PATH` (the hook then warns and lets the commit pass) |

None of them can help a file without a pattern that you commit with `git commit`. The pattern
is the protection; the nets catch mistakes around it.

## The pre-commit hook

```bash
rsenv hook install            # in the base dir: checks every vault
rsenv hook install --dir REPO # in another repo: checks that repo
rsenv hook status             # installed?
```

The hook runs `rsenv sops status --global --check` (or `--dir <repo>`) and blocks the commit if
any file is pending or stale. It needs no key, because it compares hashes in file names. It
does not encrypt: run `rsenv sops encrypt` or `rsenv vault commit` and commit again. If the
repo already has a pre-commit hook, `install` refuses; `--force` replaces it.

## Commands

```bash
rsenv sops encrypt            # this vault; --global: all vaults; --dir PATH: any directory
rsenv sops status             # the table above; --check: exit 1 if anything is pending or stale
rsenv sops decrypt            # e.g. after cloning the vault repo
rsenv sops clean              # delete plaintext that has a current ciphertext
```

`decrypt` never overwrites a plaintext that differs from its ciphertext (it may hold unsaved
edits); it lists them, and `--force` overwrites. Every file is encrypted whole (SOPS binary
mode), so decrypting gives back exactly the original bytes. At most four decrypts run at once,
to keep gpg-agent from running out of memory.

## A plain directory, without a vault

Every sops command takes `--dir PATH`, for example for a git repo that only holds secrets:

```bash
rsenv sops gitignore-sync --dir ~/secrets     # once: write the managed .gitignore block
rsenv hook install --dir ~/secrets            # once: pre-commit check for that repo
rsenv sops encrypt --dir ~/secrets            # keeps the block in sync, then encrypts
```

A plain directory uses the patterns of the **global** config only; a `.rsenv.toml` inside it
is not read. Nothing commits for you here: encrypt, then `git commit` yourself, with the hook
as the check. `sops encrypt --dir` updates the `.gitignore` block before encrypting, so a new
pattern is ignored even if its encryption fails, but only once you created the block with
`gitignore-sync`: rsenv never touches a foreign `.gitignore` uninvited.
