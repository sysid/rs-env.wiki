# Git Worktrees

You only need this page if you use `git worktree`.

`git worktree add` gives you a second checkout of the same repo. Its vault is still main's: a
vault holds one swapped-in copy per host, and that copy lives in the main checkout. So a
worktree **borrows** main's files through symlinks and never swaps itself.

```
~/.rsenv/vaults/proj-xxxx/                 proj/  (main checkout, swapped in)
├── dot.envrc  ◄──────── symlink ───────── ├── .envrc
└── guarded/secret.txt ◄──── symlink ───── ├── secret.txt
                                           └── thoughts/   (real files)
                                                  ▲
proj__worktrees/feat/  (linked worktree)          │
├── .envrc     -> ~/.rsenv/vaults/proj-xxxx/dot.envrc
├── secret.txt -> proj/secret.txt ────────────────┤
└── thoughts   -> proj/thoughts ──────────────────┘
```

Edits in either checkout land in the same files.

## Workflow

```bash
git worktree add ../proj__worktrees/feat -b feat
rsenv worktree attach ../proj__worktrees/feat     # or run it inside the worktree
direnv allow ../proj__worktrees/feat
...
rsenv worktree detach ../proj__worktrees/feat
git worktree remove ../proj__worktrees/feat       # no --force needed
```

`attach` links `.envrc` (absolute, unlike main's relative one) plus every swap entry, every
guarded file and the paths in `[worktree] borrow`:

```toml
[worktree]
borrow = ["CLAUDE.md", ".claude"]   # extras, e.g. in the global config
```

It requires main to be fully swapped in, skips paths tracked in git (the worktree keeps the
committed version), and writes nothing if the worktree already has its own version of a
borrowed path. It is safe to repeat: it only adds what is missing. `detach` removes exactly
those links and keeps everything else.

## What rsenv refuses, and why

| Where | Refused | Because |
|---|---|---|
| in a worktree | `swap`, `guard` and `vault` commands that change the vault, `env envrc` | run there, `swap in` was a silent no-op and `swap out` moved the borrowed symlinks into the vault |
| in main | `swap out` / `swap delete` of an entry a worktree borrows | the worktree's link would point at the committed original, or nothing |

Each refusal (exit 77) prints the command to run instead. In main, `--allow-borrowed` overrides:
the worktree's links dangle until the next `swap in`. `swap out --global` only warns.

## Checking

`rsenv info` in main lists each worktree and what it borrows. In a worktree it reports
`not-attached`, dangling links, a borrowed entry that main swapped out, or an `.envrc` that
points at the wrong vault, each with the command that fixes it.
