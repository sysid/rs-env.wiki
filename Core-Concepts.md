# How It Works

Three ideas are enough to use rsenv with confidence: the vault, the link, and the difference between
swap and guard.

## 1. The vault: one private directory per project

```
~/.rsenv/                    one git repo for all your vaults
└── vaults/shop-a1b2c3d4/
    ├── dot.envrc            the project's real .envrc
    ├── swap/                your versions of project files
    ├── guarded/             secrets moved out of the project
    ├── envs/                env files: local.env, prod.env, ...
    └── .rsenv.toml          settings for this vault (optional)
```

In a vault, a leading dot is written as `dot.`: `.envrc` is stored as `dot.envrc`. That way a stored
`.gitignore` or `.envrc` cannot take effect inside the vault. In commands you always use the project's
path, such as `.env`.

## 2. The link: direnv connects project and vault

[direnv](https://direnv.net) loads a file called `.envrc` whenever you enter a directory. rsenv makes
that file a symlink into the vault:

![direnv loads .envrc, a symlink to dot.envrc in the vault, which exports your variables into the shell](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/vault-link.svg)

This one link does two jobs. Your shell gets the project's variables, plus `RSENV_VAULT` with the path
of the vault. And rsenv finds the vault by following it.

What follows from that:

- **Run commands from the project root**, or pass `-C DIR`. rsenv looks at `.envrc` in that directory
  only, not in its parents. `guard add` is the exception and works from any subdirectory.
- **`direnv allow` is your confirmation.** direnv asks for it whenever the content of `.envrc` has
  changed, for example after `rsenv env envrc`.
- **The link should stay out of git.** Put `.envrc` into `.git/info/exclude` or your global gitignore.

## 3. Swap or guard?

| | Swap | Guard |
|---|---|---|
| Use it for | your version of a committed file; your own notes and scripts | secrets |
| How long | while you work: in, then out | permanently |
| What the project holds | a real file, yours or the team's | a symlink into the vault |
| Set up | `swap init` | `guard add` |
| Undo | `swap out` | `guard restore` |

Rule of thumb: if the team has a version of the file too, swap it. If it is a secret, guard it.

## The choices behind it

| Choice | Why |
|---|---|
| direnv loads the environment | It is reliable, works in every common shell, and only runs what you have allowed |
| Vaults live outside the project | `git add -A` or `git clean` in the project cannot reach them |
| Swapped files are real files, not symlinks | Containers and build tools see a normal file |
| One git repo for all vaults | One remote to set up, one clone on a new machine |
| Encryption happens on `vault commit` | You work with plaintext on your own disk; only ciphertext leaves it |

## What can be undone

| Do | Undo |
|---|---|
| `vault init` | `vault reset` |
| `swap in` | `swap out` |
| `guard add` | `guard restore` |
| `worktree attach` | `worktree detach` |

Only `guard delete` and `swap delete` destroy data. Both ask first.

Next: [Swap](File-Swapping), the feature you will use most.
