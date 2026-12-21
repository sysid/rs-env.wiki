# Core Concepts

## The vault

A vault is one project's private directory, `<base_dir>/vaults/<project>-<id>/`
(`base_dir` defaults to `~/.rsenv`):

```
~/.rsenv/                          the base dir: one git repo for all vaults
└── vaults/myproject-a1b2c3d4/
    ├── dot.envrc      the project's real .envrc
    ├── envs/          env files (local.env, prod.env, ...)
    ├── guarded/       secrets moved out of the project
    ├── swap/          your variants of project files, plus swap state
    └── .rsenv.toml    vault config (optional)
```

## The link

![The project's .envrc is a symlink to the vault's dot.envrc, which exports RSENV_VAULT](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/vault-concept.svg)

The project finds its vault through that symlink; scripts find it through `RSENV_VAULT`. The
symlink is the only change to your repo besides guarded files becoming symlinks. rsenv looks
at `<project>/.envrc` only, not at parent directories, so run commands from the project root
or pass `-C DIR` (`guard add` is the exception: it searches upward from the file).

Inside a vault a leading dot becomes `dot.` (`.envrc` → `dot.envrc`), so a vault's own
`.gitignore` or `.envrc` never takes effect by accident. Commands always take project paths.

## Guard vs. swap

| | Guard | Swap |
|---|---|---|
| For | secrets the project needs on disk | local versions of committed files |
| Lasts | for good | while swapped in |
| Project holds | a symlink into the vault | the real file (yours or the original) |
| Undo | `guard restore` | `swap out` |

Swapped-in state belongs to one **host**: a vault shared across machines refuses a swap on
host B while host A has it swapped in.

## The vault repo

The base dir is meant to be a git repo you create once. Files whose names match the
encryption patterns (default `*.env`, `*.envrc`) are gitignored as plaintext; their SOPS
ciphertexts (`<name>.<hash8>.enc`) are committed. `rsenv vault commit` syncs swapped-in files,
encrypts and commits one project's vault. Any other file in the vault is committed as it is.
See [SOPS Encryption](SOPS-Encryption) and [Backup and Recovery](Backup-and-Recovery).

## Config layers

Each layer overrides the one above:

1. compiled defaults
2. global config (`rsenv config path` shows where); its lists **replace** the defaults
3. vault config `<vault>/.rsenv.toml`; its lists **add** to the global ones, `"!x"` removes `x`
4. `RSENV__<KEY>` environment variables (e.g. `RSENV__BASE_DIR`)

Details: [Configuration](Configuration).

## Everything can be undone

`vault init` ↔ `vault reset`, `guard add` ↔ `guard restore`, `swap in` ↔ `swap out`,
`worktree attach` ↔ `worktree detach`. Only `guard delete` and `swap delete` destroy data, and
both ask first.
