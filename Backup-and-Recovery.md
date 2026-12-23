# Backup and New Machines

What is in your vaults is in no project repo, so nobody else has a copy. One git repo at `~/.rsenv`,
pushed to a private remote, gives you history, a backup and a way to set up the next machine.

After the one-time setup below, this is the only command you need:

```bash
rsenv vault commit -a --push
```

## Set up the vault repo

![~/.rsenv is one git repo: ciphertexts and swap files are committed, plaintext is gitignored](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/backup.svg)

You need an encryption key in the global config first
([Getting Started, step 5](Getting-Started#5-encrypt-and-back-up)).

```bash
cd ~/.rsenv
git init -b main
rsenv sops gitignore-sync --global   # plaintext of every encryption pattern is ignored
rsenv hook install                   # block commits while a ciphertext is stale or missing
rsenv sops encrypt --global
git add -A
git status --short                   # look before the first commit: no plaintext secrets
git commit -m "Initial vault"
git remote add origin git@github.com:you/rsenv-vault.git && git push -u origin main
```

Look at `git status` before the first commit: the `.gitignore` only covers names that match an
encryption pattern ([which files](SOPS-Encryption#which-files-the-patterns)). A secret that was
committed once stays in the history even after you remove it.

## Checkpoint a project

```bash
rsenv vault commit -a          # -a: generated message; without it your editor opens
rsenv vault commit -a --push
rsenv vault commit --global -a # every vault, one commit each, from any directory
```

`vault commit` syncs swapped-in entries into their vault copies (they stay swapped in), encrypts,
then commits **only this project's vault** (other vaults' pending changes stay out) and records
the project's HEAD in the message:

```
vault(myproject): checkpoint @ a3bddf6

project:        /home/you/dev/myproject
project-commit: a3bddf6028e11155c9f2bd66776d395a99a3ef83 (main)
```

It encrypts first ([how](SOPS-Encryption#when-encryption-happens)), and refuses plaintext
secrets in `envs/`, `guarded/` or `dot.envrc`, and an entry whose vault copy changed since its
last sync (see [File Swapping](File-Swapping)).

`--global` does the same for every vault under `<base_dir>/vaults`, one commit per vault with
changes, which suits a scheduled sweep. A vault whose project is gone is skipped with a warning.
A failing vault is left uncommitted while the others proceed; the command then exits non-zero,
and `--push` pushes nothing.

## What is backed up

| Item | Backed up as |
|---|---|
| env files, `dot.envrc` | their ciphertext, once encrypted |
| guarded files | their ciphertext, if their name matches a pattern; otherwise `vault commit` refuses them |
| swap variants | the files themselves, as they are; a variant whose name matches a pattern as ciphertext |
| files currently swapped in | their state at the last `swap sync` or `vault commit` |
| your GPG/Age private key | nothing: back it up yourself |

## Recover

New machine:

```bash
git clone git@github.com:you/rsenv-vault.git ~/.rsenv
rsenv sops decrypt --global        # needs your private key
cd ~/dev/myproject && rsenv vault reconnect ~/.rsenv/vaults/myproject-<id>/dot.envrc
```

An earlier version of one file: each version is a differently named ciphertext, so find it by
glob, not by following a path:

```bash
cd ~/.rsenv
git log --diff-filter=A --name-only --format='%h %ad' --date=short \
    -- 'vaults/myproject-*/envs/local.env.*.enc'
git show <sha>:vaults/myproject-<id>/envs/local.env.<hash>.enc > /tmp/old.enc
sops -d --input-type binary --output-type binary /tmp/old.enc > /tmp/local.env
```

To keep it, copy it over the plaintext and run `rsenv sops encrypt`.
