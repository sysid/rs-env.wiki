# Getting Started

You have joined a team that works on a project called `shop`. Its `compose.yml` points to a database
you cannot reach, so you have changed your copy. You also have a `.env` with an API token, and notes
that are nobody else's business. In ten minutes all of this has a safe place.

| Step | Result |
|---|---|
| [1. Create the vault](#1-create-the-vault) | a private place for this project |
| [2. Swap in your compose.yml](#2-swap-in-your-composeyml) | your version while you work, the team's when you commit |
| [3. Guard your .env](#3-guard-your-env) | the secret is out of the repo, and your tools still find it |
| [4. Load your environment](#4-load-your-environment) | `cd` into the project and the variables are set |
| [5. Encrypt and back up](#5-encrypt-and-back-up) | history and a backup, without plaintext secrets |

Each step is useful by itself. Stop after step 2 if swap is all you need.

## Install

```bash
brew install direnv sops age         # or your package manager
brew install sysid/rsenv/rsenv       # or: cargo install rsenv
```

**direnv is not optional.** It loads the project's environment when you `cd` into it, and rsenv is
built around that. Hook it into your shell once, for example `eval "$(direnv hook bash)"` at the end
of `~/.bashrc` ([other shells](https://direnv.net/docs/hook.html)). SOPS and Age are only needed for
step 5.

## 1. Create the vault

```bash
cd ~/shop
rsenv vault init
direnv allow
echo .envrc >> .git/info/exclude
```

Your vault is `~/.rsenv/vaults/shop-<id>/`. The project got one new thing: `.envrc`, a symlink into
the vault. If you already had an `.envrc`, its content moved into the vault and still works.

The last line hides the symlink from git in this clone only, so the shared `.gitignore` stays as it
is. To do this for every project, add `.envrc` to your global gitignore instead.

`rsenv info` shows at any time what rsenv manages here.

## 2. Swap in your compose.yml

Your changed `compose.yml` is still in the working directory. Put it into the vault, and bring the
team's version back:

```bash
rsenv swap init compose.yml          # once per file: your version moves into the vault
git restore compose.yml              # the team's version is back
```

From now on, this is your day:

```bash
rsenv swap in compose.yml            # your version is in place
docker compose up                    # run it, edit it
rsenv swap out                       # your edits are saved, the team's version is back
git status                           # nothing to commit
```

Files the repo does not have work the same way: `rsenv swap init notes`, then `rsenv swap in notes`.
More: [Swap](File-Swapping).

## 3. Guard your .env

```bash
rsenv guard add .env
ls -l .env                           # .env -> …/.rsenv/vaults/shop-<id>/guarded/dot.env
```

The file is in the vault now, and the symlink keeps every tool working. Unlike a swapped file, a
guarded file stays that way. More: [Guard](Guarding-Secrets).

## 4. Load your environment

The vault comes with env files in `$RSENV_VAULT/envs/`. Put what is common into `base.env`, and only
the differences into `local.env`:

```bash
cat > $RSENV_VAULT/envs/base.env <<'END'
export DB_PORT=5432
export LOG_LEVEL=info
END

cat > $RSENV_VAULT/envs/local.env <<'END'
# rsenv: base.env
export DB_HOST=localhost
export LOG_LEVEL=debug
END

rsenv env envrc $RSENV_VAULT/envs/local.env   # merge both into .envrc
direnv allow                                  # confirm the change
echo $DB_HOST $DB_PORT $LOG_LEVEL             # localhost 5432 debug
```

To switch environments, run `env envrc` with another file. More: [Env files](Environment-Variables).

## 5. Encrypt and back up

Do this once for all your projects. Create a key:

```bash
mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt     # prints your public key: age1…
export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt     # also add this to ~/.bashrc
rsenv config edit --global
```

In the editor, set the public key:

```toml
[sops]
age_key = "age1…"
```

Then make `~/.rsenv` a git repo, as described in
[Set up the vault repo](Backup-and-Recovery#set-up-the-vault-repo). After that, one command in any
project is your checkpoint:

```bash
rsenv vault commit -a --push
```

It saves swapped-in edits, encrypts what needs encrypting, and commits and pushes this project's
vault.

> **Keep a copy of `keys.txt` somewhere safe**, such as your password manager. Without it nobody can
> decrypt your backup, including you.

By default `*.env` and `*.envrc` files are encrypted. For other secrets, such as `secrets.yaml`, add a
pattern first ([how](Guarding-Secrets#make-sure-it-is-encrypted)).

## If you want to stop

```bash
rsenv swap out
rsenv vault reset
```

Guarded files and `.envrc` are regular files in the project again. The vault directory stays until you
delete it, so nothing is lost.

Next: [How It Works](Core-Concepts).
