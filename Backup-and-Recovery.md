# Backup and Recovery

Your vaults hold things that by design are in no project repo. They become durable through
one git repo at the base dir (`~/.rsenv`) that you create once and push to a private remote.

## Set up the vault repo

```bash
cd ~/.rsenv
git init
rsenv sops gitignore-sync --global   # plaintext of every encryption pattern is ignored
rsenv sops encrypt --global
git add -A && git commit -m "Initial vault"
git remote add origin git@github.com:you/rsenv-vault.git && git push -u origin main
rsenv hook install                   # optional: block commits with stale ciphertexts
```

## Checkpoint a project

```bash
rsenv swap out
rsenv vault commit -a          # -a: generated message; without it your editor opens
rsenv vault commit -a --push
```

`vault commit` encrypts first, then commits **only this project's vault** (other vaults' pending
changes stay out) and records the project's HEAD in the message:

```
vault(myproject): checkpoint @ a3bddf6

project:        /home/you/dev/myproject
project-commit: a3bddf6028e11155c9f2bd66776d395a99a3ef83 (main)
```

It refuses while anything is swapped in, because the vault then holds a frozen copy, not your
edits, and it refuses plaintext secrets in `envs/` or `guarded/`.

## What is backed up

| Item | Backed up as |
|---|---|
| env files, guarded files, `dot.envrc` | their ciphertext, once encrypted |
| swap variants | the files themselves (not secrets) |
| files currently swapped in | nothing: swap out first |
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
