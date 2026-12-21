# Getting Started

The whole flow at a glance; the sections below walk through it.

![rsenv workflow: vault init, env envrc, guard add, swap in, work, vault commit, swap out](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/workflow.svg)

## Install

```bash
brew install sysid/rsenv/rsenv                # macOS: taps, trusts, installs, with completions
cargo install rsenv                           # anywhere else
```

You also need [direnv](https://direnv.net), hooked into your shell
(`eval "$(direnv hook bash)"` in `~/.bashrc`), and for encryption [SOPS](https://github.com/getsops/sops)
with a GPG or Age key.

## 1. Create the vault

```bash
cd ~/myproject
rsenv vault init
direnv allow
rsenv info
```

The vault is `~/.rsenv/vaults/myproject-<id>/`. Your `.envrc` (or a new one) moved there as
`dot.envrc`, and the project's `.envrc` is now a symlink to it; direnv exports `RSENV_VAULT`. The vault already holds env files in `envs/`.

## 2. Load an environment

```bash
cat > $RSENV_VAULT/envs/base.env <<'EOF'
export DB_PORT=5432
export LOG_LEVEL=info
EOF

cat > $RSENV_VAULT/envs/local.env <<'EOF'
# rsenv: base.env
export DB_HOST=localhost
export LOG_LEVEL=debug
EOF

rsenv env build $RSENV_VAULT/envs/local.env   # print the merge: local wins over base
rsenv env envrc $RSENV_VAULT/envs/local.env   # write it into .envrc
direnv allow                                   # load it
```

Switch environments by running `env envrc` with another file.

## 3. Guard a secret

```bash
rsenv guard add config/secrets.yaml
ls -l config/secrets.yaml      # -> symlink into $RSENV_VAULT/guarded/
```

Only `*.env` and `*.envrc` are encrypted by default. Add `yaml` (or the file name) to the
encryption patterns before step 5, or `vault commit` refuses the plaintext
([which files](SOPS-Encryption#which-files-the-patterns)).

## 4. Keep a local version of a committed file

```bash
rsenv swap init docker-compose.yml   # once: the file moves into the vault
git restore docker-compose.yml       # bring the committed original back
# edit $RSENV_VAULT/swap/docker-compose.yml into your variant
rsenv swap in docker-compose.yml     # work with your variant
rsenv swap out                       # original back, your edits saved in the vault
```

## 5. Encrypt and back up

Set your key once (`rsenv config edit --global`, then `[sops] gpg_key = "<fingerprint>"`), and
make the base dir a git repo once ([Backup and Recovery](Backup-and-Recovery#set-up-the-vault-repo)).
Then, whenever you want a checkpoint:

```bash
rsenv vault commit -a      # syncs swapped-in files, encrypts, commits this project's vault only
```

Encryption is part of `vault commit`; nothing encrypts on its own. Plaintext that matches a
pattern stays gitignored, only its `*.enc` reaches the vault repo
([how](SOPS-Encryption#when-encryption-happens)).

## Undo

`rsenv vault reset` puts guarded files and `.envrc` back into the project. The vault directory
stays until you delete it.

Next: [Core Concepts](Core-Concepts).
