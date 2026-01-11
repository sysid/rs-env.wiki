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

**Note on `-C`**: For most commands, `-C` specifies the project directory. For vault-wide commands (`swap all-out`, `swap all-status`), it specifies the vault base directory to scan.

## Vault Requirements

Some commands require an initialized vault (`rsenv init vault`), while others work standalone with just `.env` files.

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
| `env leaves` | List leaf files |
| `env branches` | Show all branches |
| `env edit` | Edit environment file |
| `env edit-leaf` | Edit leaf and parents |
| `env tree-edit` | Side-by-side editing |
| `init vault` | Create new vault |
| `config show` | Show merged configuration |
| `config path` | Show config file paths |
| `config init --global` | Create global config |
| `config edit --global` | Edit global config |
| `sops * --global` | All sops commands with --global flag |
| `completion` | Generate shell completions |

### Commands Requiring Vault

| Command | Description |
|---------|-------------|
| `guard add` | Guard a file (move to vault) |
| `guard list` | List guarded files |
| `guard restore` | Restore guarded file |
| `swap init` | Initialize file for swapping |
| `swap in` | Swap files in |
| `swap out` | Swap files out |
| `swap delete` | Delete swap configuration |
| `sops encrypt` | Encrypt vault files (without --global) |
| `sops decrypt` | Decrypt vault files (without --global) |
| `sops clean` | Clean plaintext files (without --global) |
| `sops status` | Encryption status (without --global) |
| `config edit` | Edit vault config (without --global) |
| `info` | Show project/vault status |
| `init reset` | Reset (restore files, remove symlink) |
| `init reconnect` | Reconnect to existing vault |

**Note:** `swap status`, `swap vault-out`, `swap all-out`, and `swap all-status` gracefully return empty results if no vault is found.

## init

Initialize and manage vault for a project.

```bash
rsenv init <COMMAND>
```

| Command | Description |
|---------|-------------|
| `vault` | Create vault for project |
| `reset` | Undo init: restore files, remove .envrc symlink |
| `reconnect` | Reconnect project to existing vault |

### init vault

Create a vault for a project.

```bash
rsenv init vault [OPTIONS] [PROJECT]
```

| Argument | Description |
|----------|-------------|
| `PROJECT` | Project directory (defaults to current) |

| Option | Description |
|--------|-------------|
| `--absolute` | Use absolute paths for symlinks (default: relative) |

**Examples:**
```bash
rsenv init vault
rsenv init vault ~/myproject
rsenv init vault --absolute
```

### init reset

Undo initialization: restore guarded files, remove .envrc symlink.

```bash
rsenv init reset [PROJECT]
```

| Argument | Description |
|----------|-------------|
| `PROJECT` | Project directory (defaults to current) |

**Note:** The vault directory is NOT deleted.

### init reconnect

Reconnect a project to an existing vault (re-create .envrc symlink).

```bash
rsenv init reconnect <ENVRC_PATH>
```

| Argument | Description |
|----------|-------------|
| `ENVRC_PATH` | Path to the `dot.envrc` file in the vault |

**Example:**
```bash
rsenv init reconnect ~/.rsenv/vaults/myproject-abc123/dot.envrc
```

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

Show all branches (linear representation).

```bash
rsenv env branches [DIR]
```

### env edit

Edit an environment file (FZF select).

```bash
rsenv env edit [DIR]
```

### env edit-leaf

Edit a leaf file and all its parents.

```bash
rsenv env edit-leaf <FILE>
```

### env tree-edit

Edit all environment hierarchies side-by-side.

```bash
rsenv env tree-edit [DIR]
```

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

## swap

Swap files in/out between project and vault.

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
rsenv swap out <FILES>...
```

### swap status

Show swap status.

```bash
rsenv swap status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--absolute` | Show absolute paths (relative is default) |

### swap vault-out

Swap out all swapped-in files in the current project's vault.

```bash
rsenv swap vault-out
```

Use `-C` to specify a different project directory.

### swap all-out

Swap out all files across all vaults in the vault base directory.

```bash
rsenv swap all-out
```

By default, uses `settings.vault_base_dir`. Override with `-C`:

```bash
rsenv swap all-out -C /path/to/alternate/vaults
```

### swap all-status

Show swap status across all vaults.

```bash
rsenv swap all-status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-s, --silent` | Exit code only: 0=clean, 1=has active swaps |

By default, uses `settings.vault_base_dir`. Override with `-C`:

**Examples:**
```bash
rsenv swap all-status              # Check default vault_base_dir
rsenv swap all-status -C ~/.rsenv/vaults  # Check specific directory
rsenv swap all-status --silent     # For scripts
```

### swap delete

Delete swap files from vault (remove override + backup).

```bash
rsenv swap delete <FILES>...
```

| Argument | Description |
|----------|-------------|
| `FILES` | Files to delete from swap management |

**Safety**: Refuses if any file is currently swapped in. All-or-nothing validation prevents partial deletions.

## sops

SOPS encryption/decryption.

### sops encrypt

Encrypt files matching config patterns.

```bash
rsenv sops encrypt [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to encrypt |
| `-g, --global` | Encrypt all vaults (entire vault_base_dir) |

Without options: encrypts project's vault only.

### sops decrypt

Decrypt .enc files.

```bash
rsenv sops decrypt [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to decrypt |
| `-g, --global` | Decrypt all vaults (entire vault_base_dir) |

Without options: decrypts project's vault only.

### sops clean

Delete plaintext files matching encryption patterns.

```bash
rsenv sops clean [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to clean |
| `-g, --global` | Clean all vaults (entire vault_base_dir) |

Without options: cleans project's vault only.

### sops status

Show encryption status.

```bash
rsenv sops status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-d, --dir <PATH>` | Directory to check |
| `-g, --global` | Check all vaults (entire vault_base_dir) |

Without options: shows status for project's vault only.

### sops gitignore-sync

Sync .gitignore with configured encryption patterns.

```bash
rsenv sops gitignore-sync [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-y, --yes` | Skip confirmation prompt |
| `--global` | Only sync global gitignore (skip per-vault) |

### sops gitignore-status

Show gitignore sync status.

```bash
rsenv sops gitignore-status [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--global` | Only show global gitignore status |

### sops gitignore-clean

Remove rsenv-managed section from .gitignore.

```bash
rsenv sops gitignore-clean [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--global` | Only clean global gitignore |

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
| `RSENV_SWAPPED` | Set to `1` when files are swapped in (managed by rsenv) |
| `RSENV_VAULT_BASE_DIR` | Override vault base directory |
| `RSENV_EDITOR` | Override editor |
| `RSENV_SOPS_GPG_KEY` | Override SOPS GPG key |

See [Configuration](Configuration) for all environment variables.
