# Env Files

`local.env`, `test.env`, `staging.env`, `prod.env`: most of their lines are the same, and sooner or
later one copy is out of date. With rsenv an env file names a parent and contains only what differs.
direnv then loads the merged result when you enter the project.

```bash
rsenv env envrc $RSENV_VAULT/envs/local.env    # switch this project to local
direnv allow                                   # confirm the change
```

![Demo: entering the project loads its variables, env envrc switches the environment, leaving unloads them](https://raw.githubusercontent.com/sysid/rs-env/main/doc/demo-env.gif)

## The idea

The first line of a file, `# rsenv: base.env`, names its parent:

![Environment hierarchy: base.env with children local, test, cloud; cloud with staging and prod](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/env-tree.svg)

Building `prod.env` merges `base.env`, then `cloud.env`, then `prod.env`: the child wins.

![rsenv env build prod.env merges prod, cloud and base; the child wins](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/env-merge.svg)

## File format

```bash
# rsenv: cloud.env                  parents: relative to this file, $VARS and ~ expanded
export DB_HOST=prod-db.internal
export PGPASSWORD='0$s7-e|ZK'       single quotes: kept literal when sourced
export BIN="$HOME/bin"              double quotes: $HOME expands when sourced
```

Only `export KEY=value` lines count. Several parents are allowed
(`# rsenv: base.env shared.env`, merged left to right). Quote style is preserved, so put any
value containing `$` or backticks in **single quotes**, or direnv will expand it.

## Use it

| Task | Command |
|---|---|
| See the merged result | `rsenv env build prod.env` |
| Load it via direnv | `rsenv env envrc prod.env`, then `direnv allow` |
| Load it in a shell without direnv | `eval "$(rsenv env build prod.env)"` |
| Pick one interactively | `rsenv env select [DIR]` (prints like `build`) |
| See the hierarchy | `rsenv env tree [DIR]`, `env leaves`, `env files prod.env` |
| Link files | `rsenv env link base.env cloud.env prod.env` (each the parent of the next) |
| Edit a file with its ancestors | `rsenv env edit-leaf prod.env` (vim-family editor) |
| Recreate the default files | `rsenv env init` (existing ones become `<name>.bkp.env`) |

`env tree`, `branches`, `leaves` and `tree-edit` need one parent per file; `build` and `files`
handle several.

`rsenv env tree-edit DIR` opens every hierarchy side by side in vim, one column per branch
(recorded with v1.5, where the command was `rsenv tree-edit`):

<a href="https://asciinema.org/a/605950?autoplay=1&speed=1.5" target="_blank"><img src="https://asciinema.org/a/605950.svg" alt="env tree-edit demo" /></a>

## How `env envrc` writes `.envrc`

`dot.envrc` has an rsenv section; `env envrc` replaces only its vars part:

```bash
your own lines stay here
#------------------------------- rsenv start --------------------------------
# state.sourceDir = '$HOME/myproject'          header: written by vault init
export RSENV_VAULT=$HOME/.rsenv/vaults/myproject-a1b2c3d4
#-------------------------------- rsenv vars --------------------------------
export DB_HOST=localhost                        vars: replaced by env envrc
#-------------------------------- rsenv end ---------------------------------
your own lines stay here
```

In a linked git worktree `.envrc` is main's, so `env envrc` must run in main
([Git Worktrees](Git-Worktrees)).
