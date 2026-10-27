# Command Reference

Complete reference for all rsenv commands.

## Global Options

```bash
rsenv [OPTIONS] <COMMAND>
```

| Option | Description |
|--------|-------------|
| `-v, --verbose` | Enable verbose output |
| `-C, --project-dir <PATH>` | Context directory (see note below) |
| `--version` | Show version |
| `--help` | Show help |

**Note on `-C`**: `-C` always specifies the project directory. Use `--vault-base` for global operations to override the vaults directory.

## Vault Requirements

Some commands require an initialized vault (`rsenv vault init`), while others work standalone with just `.env` files.

### Standalone Commands (No Vault Required)

| Command | Description |
|---------|-------------|
| `env build` | Build environment from hierarchy |
| `env envrc` | Write to .envrc (requires rsenv section) |
| `env tree` | Show environment tree |
| `env select` | Interactive environment selection |
| `env files` | List files in hierarchy |
| `env link` | Link parent-child files |
| `env unlink` | Remove parent link |
| `env init` | Recreate the default env files (existing files swept to `<name>.bkp.<ext>`) |
| `env leaves` | List leaf files |
| `env branches` | List the root env file of each tree |
| `env edit` | Edit environment file |
| `env edit-leaf` | Edit leaf and parents |
| `env tree-edit` | Side-by-side editing |
| `vault init` | Create new vault |
| `config show` | Show merged configuration |
| `config path` | Show config file paths |
| `config init --global` | Create global config |
| `config edit --global` | Edit global config |
| `sops * --global` | All sops commands with --global flag |
| `sops * --dir PATH` | All sops commands on a plain directory ([patterns from the global config only](SOPS-Encryption#encrypting-a-plain-directory-no-vault)) |
| `hook * --dir PATH` | Pre-commit hook in any git repo |
| `completion` | Generate shell completions |

### Commands Requiring Vault

| Command | Description |
|---------|-------------|
| `guard add` | Guard a file (move to vault) |
| `guard list` | List guarded files |
| `guard restore` | Restore guarded file |
| `guard delete` | Delete guarded file for good (vault copy + link) |
| `swap init` | Initialize file for swapping |
| `swap in` | Swap files in |
| `swap out` | Swap files out |
| `swap diff` | Show changes since swap-in (patch by default) |
| `vault commit` | Commit this project's vault data (must be swapped out) |
| `swap delete` | Remove entries from the vault (project returns to swapped-out state) |
| `sops encrypt` | Encrypt vault files (without --global / --dir) |
| `sops decrypt` | Decrypt vault files (without --global / --dir) |
| `sops clean` | Clean plaintext files (without --global / --dir) |
| `sops status` | Encryption status (without --global / --dir) |
| `config edit` | Edit vault config (without --global) |
| `info` | Show project/vault status |
| `vault reset` | Reset (restore files, remove symlink) |
| `vault reconnect` | Reconnect to existing vault |

**Note:** `swap status` and `swap out --global` gracefully return empty results if no vault is found.

## vault

Create, connect and commit the project's vault.

```bash
rsenv vault <COMMAND>
```

| Command | Description |
|---------|-------------|
| `init` | Create vault for project |
| `reset` | Undo init: restore files, remove .envrc symlink (vault kept) |
| `reconnect` | Reconnect project to existing vault |
| `commit` | Commit this project's vault data to the vault repo |

### vault init

Create a vault for a project.

```bash
rsenv vault init [OPTIONS] [PROJECT]
```

| Argument | Description |
|----------|-------------|
| `PROJECT` | Project directory (defaults to current) |

| Option | Description |
|--------|-------------|
| `--absolute` | Use absolute paths for symlinks (default: relative) |

**Examples:**
```bash
rsenv vault init
rsenv vault init ~/myproject
rsenv vault init --absolute
```

### vault reset

Undo initialization: restore guarded files, remove .envrc symlink.

```bash
rsenv vault reset [PROJECT]
```

| Argument | Description |
|----------|-------------|
| `PROJECT` | Project directory (defaults to current) |

**Note:** The vault directory is NOT deleted.

### vault reconnect

Reconnect a project to an existing vault (re-create .envrc symlink).

```bash
rsenv vault reconnect <ENVRC_PATH>
```

| Argument | Description |
|----------|-------------|
| `ENVRC_PATH` | Path to the `dot.envrc` file in the vault |

**Example:**
```bash
rsenv vault reconnect ~/.rsenv/vaults/myproject-abc123/dot.envrc
```

### vault commit

Commit this project's vault data to the vault repo.

**Requires the project to be swapped out.** It does not swap anything itself — see
*Why it refuses* below.

```bash
rsenv vault commit [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-a, --auto` | Use the generated commit message instead of opening the editor |
| `--push` | Push the vault repo after a successful commit |
| `--no-encrypt` | Skip re-encryption for this run, overriding `sops.encrypt_on_commit` |

**Why it exists**: `cd ~/.rsenv && git add . && git commit` sweeps every vault on the machine
into a single commit. This makes **one** commit scoped to `vaults/<name>-<id>/`, so another
project's pending changes stay out of it even when it has some — and stamps the project's
HEAD into the message as the link back.

**What it does**, in order:

1. verifies the project is swapped out, refusing and naming the paths otherwise
2. reads the project's HEAD commit
3. re-encrypts the vault (`sops.encrypt_on_commit`, default `true`)
4. stages and commits **only** `vaults/<name>-<id>/`

**Why it refuses**: while a file is swapped in, `swap in` has *moved* the vault bytes into the
project and left a frozen sentinel behind. Committing then would record the sentinel, not your
work. Swapping out is left to you deliberately: it is your `swap out` that also lets direnv
refresh `RSENV_SWAPPED`, which this command — being a child process — cannot do.

```
$ rsenv vault commit -a
error: refusing to commit while the project is swapped in:
  thoughts
The vault holds frozen sentinels for these paths, so this commit would record stale
content. Run `rsenv swap out` first.
```

Sentinels belonging to **another host** do not block: they are that machine's baseline, and
`swap out` refuses to touch them, so there would be no way forward.

**The commit message** records the project's HEAD as the link between a vault state and the
project state it belongs to:

```
vault(myproject): checkpoint @ a3bddf6

project:        /home/you/dev/myproject
project-commit: a3bddf6028e11155c9f2bd66776d395a99a3ef83 (main)

 M swap/thoughts/notes.md
 A swap/thoughts/research/2026-09-13-ranking.md
```

Without `-a`, your editor opens with exactly this message prefilled; quitting without saving
aborts the commit, leaving the vault untouched. Variants of the `project-commit:` line:

| Project state | Recorded as |
|---|---|
| clean | `<sha> (main)` |
| uncommitted changes | `<sha> (main, dirty)` |
| repo without commits | `(no commits yet on main)` |
| not a git repo | `(not a git repository)` |

**Encryption**: step 3 runs before staging, so the `.enc` files committed in step 4 match the
plaintext they came from — which is already final, since the project is verified swapped out. Without it the commit stages whatever `.enc` happens to exist,
so a plaintext edit made while swapped in is committed as stale ciphertext. It encrypts only
what is pending or stale, so an unchanged vault produces no new blobs. Disable per vault or
globally:

```toml
[sops]
encrypt_on_commit = false
```

`--no-encrypt` skips step 3 for one run whatever the config says — for checkpointing when the
key is unavailable (no GPG agent, no YubiKey plugged in). There is no matching `--encrypt`:
run `rsenv sops encrypt` before committing instead.

If no `gpg_key` or `age_key` is configured and something needs encrypting, the commit fails
with that error rather than committing stale ciphertext. Nothing is staged.

**Safety**: refuses to commit anything under `envs/` or `guarded/` that is not `.enc`, and
likewise a plaintext `dot.envrc`. The rsenv-managed `.gitignore` files ignore only names matching
the encryption patterns, and `guard add` writes no ignore entry, so a guarded file with any other
name is visible to `git add` — this check keeps its plaintext out of a pushed repo. Nothing is committed when this fires.

**Examples:**
```bash
# Checkpoint with a generated message
rsenv vault commit -a

# Write your own message, prefilled with the project link
rsenv vault commit

# Checkpoint and push the vault repo
rsenv vault commit -a --push

# Checkpoint without re-encrypting (e.g. GPG key not available right now)
rsenv vault commit -a --no-encrypt
```

**Notes:**
- Requires the project to be **swapped out**; run `rsenv swap out` first. Nothing is staged
  and nothing is committed when it refuses.
- Leaves swap state untouched — it never swaps anything in or out.
- Exits without committing (and says so) when the vault has no changes.
- Unlike `swap status` and `swap diff`, `-s` is *not* an option here; `-a` selects the
  generated message, and `-s/--silent` keeps its "exit code only" meaning elsewhere.

## env

Environment variable hierarchy management.

### env build

Build hierarchical environment variables.

```bash
rsenv env build <FILE>
```

| Argument | Description |
|----------|-------------|
| `FILE` | Leaf env file to build from |

**Example:**
```bash
rsenv env build $RSENV_VAULT/envs/local.env
source <(rsenv env build local.env)
```

### env envrc

Write environment to .envrc file (direnv integration).

```bash
rsenv env envrc <FILE> [OPTIONS]
```

| Argument | Description |
|----------|-------------|
| `FILE` | Leaf env file to build from |

| Option | Description |
|--------|-------------|
| `-e, --envrc <PATH>` | Target .envrc file (default: ./.envrc) |

### env files

List all files in environment hierarchy.

```bash
rsenv env files <FILE>
```

### env select

Interactively select an environment (fuzzy finder).

```bash
rsenv env select [DIR]
```

| Argument | Description |
|----------|-------------|
| `DIR` | Directory to search for env files |

### env tree

Show environment hierarchy as tree.

```bash
rsenv env tree [DIR]
```

### env branches

List the root env file of each tree under DIR (scans recursively; every file may have at most
one parent).

```bash
rsenv env branches [DIR]
```

### env edit

Pick an env file directly in DIR (built-in fuzzy picker) and open it in the editor.

```bash
rsenv env edit [DIR]
```

### env edit-leaf

Edit a leaf file and all its parents, in a vertical split (`-O`).

```bash
rsenv env edit-leaf <FILE>
```

### env tree-edit

Edit all environment hierarchies side-by-side, arranged by a generated vimscript (`-S`).

```bash
rsenv env tree-edit [DIR]
```

Both use the `editor` setting (`rsenv config path`, default `$EDITOR`) and require a
vim-family editor, since they drive it with vim's own flags.

### env leaves

List all leaf environment files.

```bash
rsenv env leaves [DIR]
```

### env link

Link parent-child env files.

```bash
rsenv env link <FILES>...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Files to link (first is root, each subsequent links to previous) |

**Examples:**
```bash
# Link parent to child
rsenv env link base.env local.env

# Create chain: root <- middle <- leaf
rsenv env link base.env cloud.env prod.env
```

### env unlink

Remove parent link from env file.

```bash
rsenv env unlink <FILE>
```

### env init

Recreate the six default env files in the vault's `envs/` directory: `none.env`, `local.env`, `test.env`, `int.env`, `e2e.env`, `prod.env`. `none.env` is the hierarchy root; the other five declare it as their parent.

```bash
rsenv env init [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--clear` | Delete existing files instead of backing them up |

Requires a vault — fails with `No vault found. Run 'rsenv vault init' first.` otherwise. The `envs/` directory is created if it is missing, so this also repairs a vault whose `envs/` was deleted outright.

**The sweep.** Before writing the defaults, **every** file directly in `envs/` is moved aside — not just the six defaults, and not just `*.env`. The marker `.bkp` is inserted before the extension:

```
local.env    →  local.bkp.env
custom.env   →  custom.bkp.env
README.md    →  README.bkp.md
NOTES        →  NOTES.bkp        # no extension: marker appended
```

The marker goes *before* the extension so the backup keeps the extension of the original. Both the vault's `*.env` gitignore and `sops.file_extensions_enc` key off that extension, so a backup is still ignored by git and still encrypted by `rsenv sops encrypt` — a trailing `local.env.bkp` would be covered by neither and would wedge `rsenv vault commit`, which refuses any non-`.enc` file under `envs/`.

Files that are already backups are skipped by the sweep, so backups never cascade into `local.bkp.bkp.env`. **A backup therefore holds only the immediately previous version, and a second `env init` overwrites it.** For anything older, use the vault's git history — see [Backup and Recovery](Backup-and-Recovery#recovery).

**Examples:**
```bash
# Regenerate the defaults, keeping one generation of backups
rsenv env init

# Start from a clean envs/ with no backups kept
rsenv env init --clear

# Inspect what was swept aside
ls $RSENV_VAULT/envs/*.bkp.*
```

**Output:**
```
Backed up    6 files
Initialized  6 env files in /home/user/.rsenv/vaults/myproject-abc123/envs
```

With `--clear` the first line reads `Removed 6 files`; it is omitted entirely when there was nothing to sweep.

> **Note:** rsenv 6.0.0 wrote backups the other way round, as `local.env.bkp`. Those files are still recognised as backups, so a sweep leaves them alone rather than burying them deeper — but their `.bkp` extension is outside both the gitignore and the encryption patterns, so they sit in `envs/` as plaintext that `rsenv sops encrypt` will not touch and that makes `rsenv vault commit` refuse the whole commit. Salvage anything you need from them and delete them.

## guard

Guard sensitive files (symlink to vault).

### guard add

Add a file to guard (move to vault, create symlink).

```bash
rsenv guard add <FILE> [OPTIONS]
```

| Argument | Description |
|----------|-------------|
| `FILE` | File to guard |

| Option | Description |
|--------|-------------|
| `--absolute` | Use absolute paths for symlinks |

### guard list

List guarded files.

```bash
rsenv guard list
```

### guard restore

Restore a guarded file from vault.

```bash
rsenv guard restore <FILE>
```

| Argument | Description |
|----------|-------------|
| `FILE` | File to restore |

### guard delete

Delete guarded files for good: the vault copy, its ciphertexts (`<name>.<hash>.enc`)
and the project symlink. The vault holds the only copy, so this is recoverable only
from committed vault history. Use `guard restore` to keep the file instead.

```bash
rsenv guard delete [-y] <FILES>...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Project paths of guarded files (dotfiles matched automatically) |
| `-y, --yes` | Do not ask for confirmation |

Works even when the project link was removed or dangles (after `sops clean`), because
the vault path is derived from the project path. Refuses to touch a project path that
is not the guard link (a regular file or a foreign symlink).

**Exit codes**: `66` if any path is not guarded, `77` if refused for safety, `0` on
success or when the prompt is declined. All-or-nothing: on refusal nothing is deleted
and every offending path is listed.

## swap

Swap files in/out between project and vault.

### Scope Levels

| Scope | Command | Description |
|-------|---------|-------------|
| Vault | `swap out` | All files in current project's vault (default) |
| File | `swap out <files>` | Operate on specific files |
| Global | `swap out --global` | All vaults under base_dir/vaults |

### swap init

Initialize: move project files to vault (first-time setup).

```bash
rsenv swap init <FILES>...
```

### swap in

Swap files in (replace with vault versions).

```bash
rsenv swap in <FILES>...
```

### swap out

Swap files out (restore originals).

```bash
rsenv swap out [OPTIONS] [FILES]...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Files to swap out (if empty, swaps out all files in current vault) |

| Option | Description |
|--------|-------------|
| `-g, --global` | Swap out all vaults |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |

**Examples:**
```bash
# Vault-level (default, like sops)
rsenv swap out

# File-level
rsenv swap out config.yml docker-compose.yml

# Global (all vaults)
rsenv swap out --global

# Global with custom vault base
rsenv swap out --global --vault-base ~/my-rsenv/vaults
```

### swap status

Show swap status.

```bash
rsenv swap status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--absolute` | Show absolute paths (default: relative) |
| `-g, --global` | Show status across all vaults |
| `-s, --silent` | Exit code only (0=clean, 1=dirty, 2=unmanaged). With `--global`: 0=clean, 1=dirty |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |

**Examples:**
```bash
# Project status
rsenv swap status

# Global status
rsenv swap status --global

# Script-friendly project check (0=clean, 1=dirty, 2=unmanaged)
rsenv swap status --silent; echo $?

# Script-friendly global check
rsenv swap status --global --silent && echo "All clean"
```

### swap diff

Show what changed in swapped-in files since they were swapped in.

```bash
rsenv swap diff [OPTIONS] [FILES]...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Paths to diff (if empty, diffs all swapped-in entries in the current vault) |

Path arguments follow **git pathspec semantics**: an argument selects everything at or below
it. It may name a swapped entry (`thoughts`), a path *inside* one (`thoughts/concepts.md`),
a subdirectory (`thoughts/research`), or an ancestor of several (`.`).

| Option | Description |
|--------|-------------|
| `-p, --patch` | Show the patch — the default, as in `git diff`; accepted for explicitness |
| `--stat` | Show only the summary of changed files, without the patch |
| `--no-pager` | Do not pipe the patch through the pager |
| `--absolute` | Show absolute paths (default: relative) |
| `-s, --silent` | Exit code only (0=clean, 1=changes, 2=unmanaged) |

**Rendering**: output is git patch format, piped through the pager `git var GIT_PAGER`
reports (`$GIT_PAGER` → `core.pager` → `$PAGER`). A `core.pager = delta` setup renders these
diffs exactly as it renders git's. Paging is skipped when output is not a terminal, so pipes
and scripts stay plain. Patch headers are project-relative so a viewer can open them.

**Why it exists**: while a file is swapped in, its content lives in the project while the
vault holds only the sentinel, so neither `git diff` shows anything. `swap diff` compares the
live project content against the sentinel — the copy taken at swap-in, which is exactly what
`swap out` will write back into the vault.

**Baseline**: the swap-in snapshot. It resets on every swap out/in cycle, so this answers
*"what changed during this working period"*, not *"how does my override differ from the
committed original"*.

Change markers: `A` added, `D` deleted, `M` modified, `T` type changed (file/dir/symlink).

**Examples:**
```bash
# Summary of everything swapped in
rsenv swap diff

# Full unified diff for one entry
rsenv swap diff --patch thoughts

# A single file inside a swapped directory
rsenv swap diff thoughts/concepts.md

# A subdirectory of a swapped directory
rsenv swap diff --patch thoughts/research

# Script-friendly check (0=clean, 1=changes, 2=unmanaged)
rsenv swap diff --silent; echo $?

# Scoped to one path: exit 0 when that path is clean, even if others changed
rsenv swap diff --silent thoughts/concepts.md; echo $?
```

**Notes:**
- Dot-file names are reported as they appear in the project (`.gitignore`), not in their
  neutralized vault form (`dot.gitignore`).
- Symlinks are compared by target and never followed.
- Binary files are reported as changed but never rendered as a patch.
- Entries swapped in by a **different host** are skipped: their sentinel describes that
  machine's baseline, not yours.

### swap delete

Remove entries from the vault. Afterwards the entry is no longer swap-managed and the
project is in its swapped-out state.

```bash
rsenv swap delete [-y] <FILES>...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Project paths, as passed to `swap in`/`out` (dotfiles matched automatically) |
| `-y, --yes` | Do not ask for confirmation |

| State of the entry | Vault loses | Project ends as |
|--------------------|-------------|-----------------|
| swapped out | override, ciphertexts, stale backup | untouched |
| swapped in (this host) | sentinel, ciphertexts; backup moves back | original restored |
| swapped in (other host) | refused | untouched |
| not managed | refused | untouched |

Before deleting, the command lists what it will remove and asks `[y/N]`. Edits made
since swap-in are flagged, because they never reached the vault and are lost.

**Exit codes**: `66` if any path is not swap-managed, `77` if refused for safety (other
host), `0` on success or when the prompt is declined. All-or-nothing: on refusal
nothing is deleted and every offending path is listed.

## sops

SOPS encryption/decryption.

### Scope Levels

| Scope | Command | Description |
|-------|---------|-------------|
| File | `sops encrypt <file>` | Encrypt/decrypt single file |
| Vault | `sops encrypt` | All matching files in current vault |
| Global | `sops encrypt --global` | All vaults under base_dir/vaults |
| Directory | `sops encrypt --dir PATH` | Any directory, no vault needed; patterns from the global config only |

### sops encrypt

Encrypt files matching config patterns (or single file).

```bash
rsenv sops encrypt [OPTIONS] [FILE]
```

| Argument | Description |
|----------|-------------|
| `FILE` | Single file to encrypt (optional) |

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to encrypt |
| `-g, --global` | Encrypt all vaults |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |

With `--dir`, if `PATH/.gitignore` already has an rsenv-managed section, it is synced with the
global patterns **before** encrypting, so a newly configured secret is gitignored even if its
encryption fails. Without such a section the directory's `.gitignore` is never touched; opt in
once with `rsenv sops gitignore-sync --dir PATH`.

**Examples:**
```bash
# Single file
rsenv sops encrypt secrets.env

# Project vault (default)
rsenv sops encrypt

# All vaults
rsenv sops encrypt --global
```

### sops decrypt

Decrypt .enc files (or single file).

```bash
rsenv sops decrypt [OPTIONS] [FILE]
```

| Argument | Description |
|----------|-------------|
| `FILE` | Single file to decrypt (optional) |

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to decrypt |
| `-g, --global` | Decrypt all vaults |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |
| `--force` | Overwrite existing plaintext that differs from its ciphertext |

An existing plaintext is only overwritten when its hash matches the ciphertext name (then
nothing changes) or with `--force`. A directory run continues past every file and lists the
kept and failed files at the end; it exits 70 if sops failed on any file.

### sops clean

Delete plaintext files that have a current ciphertext (same hash). A plaintext edited since
the last encrypt is never deleted.

```bash
rsenv sops clean [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to clean |
| `-g, --global` | Clean all vaults |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |

Without options: cleans project's vault only.

### sops status

Show encryption status.

```bash
rsenv sops status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to check |
| `-g, --global` | Check all vaults |
| `--check` | Exit with code 1 if files need encryption (for scripting/hooks) |
| `--vault-base <PATH>` | Override vaults directory (requires --global) |

Without options: shows status for project's vault only.

Status categories: [SOPS Encryption](SOPS-Encryption#content-addressed-encryption).

### sops gitignore-sync

Write the encryption patterns into the rsenv-managed block of one of the three rsenv `.gitignore`
files. None of them is git's own global ignore file (`core.excludesFile`).

| Target | File | Patterns |
|--------|------|----------|
| default | **vault .gitignore**, `<vault>/.gitignore` | the vault config's own items (`!x` → git un-ignore); needs `<vault>/.rsenv.toml` |
| `--global` | **base-dir .gitignore**, `<base_dir>/.gitignore` | global config; covers every vault |
| `--dir DIR` | **directory .gitignore**, `DIR/.gitignore` | all global patterns, for a repo outside the base dir |

```bash
rsenv sops gitignore-sync [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-y, --yes` | Skip confirmation prompt |
| `--global` | Sync the base-dir .gitignore, `<base_dir>/.gitignore` |
| `-d, --dir <PATH>` | Sync `PATH/.gitignore` with **all** global patterns (a repo outside the base dir; conflicts with `--global`) |

Without options: syncs the vault .gitignore only (requires vault).

### sops gitignore-status

Show whether a `.gitignore`'s rsenv-managed block matches the config. Same targets as
`gitignore-sync`.

```bash
rsenv sops gitignore-status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--global` | Check the base-dir .gitignore, `<base_dir>/.gitignore` |
| `-d, --dir <PATH>` | Show status of `PATH/.gitignore` against all global patterns |

Without options: checks the vault .gitignore only (requires vault).

### sops gitignore-clean

Remove the rsenv-managed block from a `.gitignore`, keeping the rest. Same targets as
`gitignore-sync`.

```bash
rsenv sops gitignore-clean [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--global` | Clean the base-dir .gitignore, `<base_dir>/.gitignore` |
| `-d, --dir <PATH>` | Clean `PATH/.gitignore` |

Without options: cleans the vault .gitignore only (requires vault).

## hook

Git pre-commit hook management to prevent committing with unencrypted files.

### hook install

Install pre-commit hook in a git repository.

```bash
rsenv hook install [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--dir <PATH>` | Target git repo (default: base_dir) |
| `-f, --force` | Force overwrite if hook exists |

**Default location:** `base_dir` (typically `~/.rsenv`).

**What the hook checks:** installed in `base_dir`, it runs `rsenv sops status --global --check`
(all vaults). Installed in any other repo with `--dir`, it runs
`rsenv sops status --dir "$(git rev-parse --show-toplevel)" --check`, i.e. the repo being
committed.

### hook remove

Remove rsenv pre-commit hook.

```bash
rsenv hook remove [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--dir <PATH>` | Target git repo (default: base_dir) |

**Safety:** Only removes hooks installed by rsenv (checks for rsenv signature).

### hook status

Show hook installation status.

```bash
rsenv hook status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--dir <PATH>` | Target git repo (default: base_dir) |

## config

Configuration management.

### config show

Show effective configuration.

```bash
rsenv config show
```

### config init

Create template config file.

```bash
rsenv config init [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-g, --global` | Create global config (~/.config/rsenv/rsenv.toml) |

Without `--global`: creates config in project's vault directory.

### config edit

Edit configuration in editor.

```bash
rsenv config edit [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-g, --global` | Edit global config (~/.config/rsenv/rsenv.toml) |

Without `--global`: edits vault-local config (requires initialized vault). Creates template if config doesn't exist. After editing, automatically syncs gitignore patterns.

### config path

Show config file paths.

```bash
rsenv config path
```

## info

Show project and vault status.

```bash
rsenv info
```

### Options

| Option | Description |
|--------|-------------|
| `--check` | Silent mode: exit code only (0=valid vault, 1=no/invalid vault) |

### Scripting

Use `--check` for shell scripts and CI:

```bash
if rsenv info --check 2>/dev/null; then
    echo "Valid vault found"
else
    echo "No vault or invalid vault"
fi
```

## completion

Generate shell completions.

```bash
rsenv completion <SHELL>
```

| Argument | Values |
|----------|--------|
| `SHELL` | `bash`, `zsh`, `fish`, `powershell`, `elvish` |

**Examples:**
```bash
rsenv completion bash > ~/.local/share/bash-completion/completions/rsenv
rsenv completion zsh > ~/.zfunc/_rsenv
rsenv completion fish > ~/.config/fish/completions/rsenv.fish
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 64 | Usage error |
| 65 | Data error |
| 66 | No input |
| 74 | I/O error |
| 78 | Configuration error |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `RSENV_VAULT` | Path to current project's vault (set by rsenv) |
| `RSENV__BASE_DIR` | Override base directory |
| `RSENV__EDITOR` | Override editor |
| `RSENV__SOPS__GPG_KEY` | Override SOPS GPG key |

See [Configuration](Configuration) for all environment variables.
