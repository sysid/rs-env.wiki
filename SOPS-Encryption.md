# SOPS Encryption

rsenv integrates with [SOPS](https://github.com/getsops/sops) to encrypt sensitive files in your vault. This enables secure backup, version control, and sharing of encrypted vaults.

## Overview

SOPS (Secrets OPerationS) encrypts file contents while preserving structure. rsenv provides batch operations:

| Command | Purpose |
|---------|---------|
| `rsenv sops encrypt` | Encrypt files matching configured patterns |
| `rsenv sops decrypt` | Decrypt `.enc` files |
| `rsenv sops clean` | Delete plaintext files (after encryption) |
| `rsenv sops status` | Show encryption state |
| `rsenv sops gitignore-sync` | Sync .gitignore with encryption patterns |
| `rsenv sops gitignore-status` | Show gitignore sync status |
| `rsenv sops gitignore-clean` | Remove rsenv-managed gitignore section |

## Setup

### 1. Install SOPS

```bash
# macOS
brew install sops

# Linux
curl -LO https://github.com/getsops/sops/releases/download/v3.8.1/sops-v3.8.1.linux.amd64
chmod +x sops-v3.8.1.linux.amd64
sudo mv sops-v3.8.1.linux.amd64 /usr/local/bin/sops
```

### 2. Create GPG Key (if needed)

```bash
# Generate key
gpg --gen-key

# List keys (note the fingerprint)
gpg --list-keys --keyid-format long
```

### 3. Configure rsenv

```bash
# Create global config
rsenv config init --global
```

Edit `~/.config/rsenv/rsenv.toml`:

```toml
[sops]
gpg_key = "60A4127E82E218297532FAB6D750B66AE08F3B90"  # Your GPG fingerprint

# File extensions to encrypt
file_extensions_enc = ["env", "envrc", "yaml", "yml", "json"]

# Specific filenames to encrypt
file_names_enc = ["dot_pypirc", "dot_pgpass", "kube_config"]

# Extensions to decrypt (encrypted files)
file_extensions_dec = ["enc"]
```

## Commands

### Encrypt Files

```bash
# Encrypt single file
rsenv sops encrypt secrets.env

# Encrypt files in project's vault (default)
rsenv sops encrypt

# Encrypt all vaults
rsenv sops encrypt --global

# Encrypt files in specific directory
rsenv sops encrypt --dir /path/to/dir
```

**Arguments:**
- `FILE`: Single file to encrypt (optional)

**Options:**
- `--global` / `-g`: Encrypt all vaults (entire `vault_base_dir`)
- `--dir` / `-d`: Encrypt specific directory
- `--vault-base`: Override vault_base_dir (requires --global)

Without arguments or options, encrypts all matching files in the current project's vault.

**What happens:**
1. Finds files matching `file_extensions_enc` and `file_names_enc`
2. Encrypts each: `file.env` → `file.env.enc`
3. Original files remain (use `clean` to remove)

### Decrypt Files

```bash
# Decrypt single file
rsenv sops decrypt secrets.env.enc

# Decrypt .enc files in project's vault (default)
rsenv sops decrypt

# Decrypt all vaults
rsenv sops decrypt --global

# Decrypt in specific directory
rsenv sops decrypt --dir /path/to/dir
```

**Arguments:**
- `FILE`: Single file to decrypt (optional)

**What happens:**
1. Finds files matching `file_extensions_dec` (default: `.enc`)
2. Decrypts each: `file.env.enc` → `file.env`
3. Encrypted files remain

### Clean Plaintext

```bash
# Remove plaintext files in project's vault
rsenv sops clean

# Clean all vaults
rsenv sops clean --global
```

**What happens:**
1. Finds files matching encryption patterns (that have `.enc` counterparts)
2. Deletes the plaintext versions
3. Only encrypted files remain

### Check Status

```bash
# Status for project's vault
rsenv sops status

# Status for all vaults
rsenv sops status --global
```

Output:
```
SOPS Status for /home/user/.rsenv/vaults/myproject-abc123:

Pending encryption (2):
  envs/local.env
  envs/prod.env

Already encrypted (2):
  envs/local.env.enc
  envs/prod.env.enc

Pending clean (2):
  envs/local.env
  envs/prod.env
```

## Workflow

### Standard Encryption Workflow

```bash
# 1. Work on plaintext files
vim $RSENV_VAULT/envs/local.env

# 2. Encrypt when done
rsenv sops encrypt

# 3. Remove plaintext (optional, for sharing)
rsenv sops clean

# 4. Commit only encrypted files
cd $RSENV_VAULT
git add *.enc
git commit -m "Update encrypted configs"
```

### Standard Decryption Workflow

```bash
# 1. Decrypt to work on files
rsenv sops decrypt

# 2. Edit plaintext
vim $RSENV_VAULT/envs/local.env

# 3. Re-encrypt
rsenv sops encrypt

# 4. Clean up
rsenv sops clean
```

## .gitignore Management

When you run `rsenv sops encrypt` on the vault directory, rsenv automatically updates `.gitignore`:

```gitignore
# ---------------------------------- rsenv-sops-start -----------------------------------
*.env  # sops-managed 2024-01-15 10:30:45
*.envrc  # sops-managed 2024-01-15 10:30:45
*.yaml  # sops-managed 2024-01-15 10:30:45
dot_pgpass  # sops-managed 2024-01-15 10:30:45
# ---------------------------------- rsenv-sops-end -----------------------------------
```

**Patterns come from:**
- `file_extensions_enc` → `*.{ext}` patterns
- `file_names_enc` → exact filename patterns

**Benefits:**
- Prevents accidental commit of plaintext secrets
- Updated automatically during encryption
- Preserved across encrypt/decrypt cycles

### gitignore Commands

Manage the rsenv-managed section explicitly:

```bash
# Show status for current vault's gitignore
rsenv sops gitignore-status

# Show status for global gitignore only
rsenv sops gitignore-status --global

# Sync patterns to current vault's .gitignore
rsenv sops gitignore-sync

# Sync patterns to global gitignore only
rsenv sops gitignore-sync --global

# Remove rsenv section from vault's .gitignore
rsenv sops gitignore-clean

# Remove rsenv section from global gitignore only
rsenv sops gitignore-clean --global
```

**Options:**
- `--global`: Operate on global gitignore only (not per-vault)
- `-y, --yes`: Skip confirmation prompt (gitignore-sync only)

**Note:** Without `--global`, these commands only affect the current vault's gitignore. To sync both vault and global, run the command twice (with and without `--global`).

## File Format Handling

SOPS auto-detects file formats:

| Extension | Handling |
|-----------|----------|
| `.json` | Structured (keys encrypted, structure visible) |
| `.yaml`, `.yml` | Structured |
| `.env` | dotenv format (`--input-type dotenv`) |
| `.envrc` | Default SOPS format (shell scripts, not dotenv) |
| Other | Binary (entire file encrypted) |

### dotenv Files

For `.env` files only, rsenv tells SOPS to preserve the dotenv format:

```bash
# Plaintext
DATABASE_URL=postgres://localhost/mydb
API_KEY=sk-secret-123

# Encrypted (structure preserved)
DATABASE_URL=ENC[AES256_GCM,data:...,tag:...]
API_KEY=ENC[AES256_GCM,data:...,tag:...]
```

## Configuration Reference

### Full SOPS Configuration

```toml
# ~/.config/rsenv/rsenv.toml

[sops]
# GPG key fingerprint (required for GPG encryption)
gpg_key = "60A4127E82E218297532FAB6D750B66AE08F3B90"

# Age public key (alternative to GPG)
# age_key = "age1..."

# Extensions to encrypt
file_extensions_enc = [
    "env",
    "envrc",
    "yaml",
    "yml",
    "json",
    "p12",       # PKCS#12 certificates
    "keystore",  # Java keystores
]

# Specific filenames to encrypt
file_names_enc = [
    "dot_pypirc",
    "dot_pgpass",
    "kube_config",
]

# Extensions to decrypt (typically just "enc")
file_extensions_dec = ["enc"]

# Specific filenames to decrypt (usually empty)
file_names_dec = []
```

### Environment Variables

Override config via environment:

```bash
export RSENV_SOPS_GPG_KEY="fingerprint"
export RSENV_SOPS_FILE_EXTENSIONS_ENC="env,yaml,json"
```

## Parallel Processing

rsenv uses parallel execution (via rayon) for batch operations:
- Default: 8 parallel threads
- Speeds up encryption/decryption of many files

## Age Backend (Alternative to GPG)

SOPS also supports [Age](https://github.com/FiloSottile/age) encryption:

```bash
# Generate Age key
age-keygen -o key.txt

# Configure
[sops]
age_key = "age1..."
```

Age is simpler than GPG but less widely supported.

## Security Model

### Defense in Depth

1. **Vault location**: Outside git repository
2. **Symlinks**: Git only sees symlinks, not actual secrets
3. **Encryption**: Vault contents encrypted at rest
4. **gitignore**: Auto-excludes plaintext files

### Typical Security Flow

```bash
# Work locally (plaintext)
rsenv sops decrypt
vim $RSENV_VAULT/envs/prod.env

# Before backup/share (encrypted)
rsenv sops encrypt
rsenv sops clean

# Vault now contains only *.enc files
```

## Troubleshooting

### "gpg: decryption failed: No secret key"

Your GPG key isn't available:

```bash
# List available keys
gpg --list-secret-keys

# Import if needed
gpg --import key.asc
```

### "Could not find SOPS configuration"

Ensure config is set:

```bash
rsenv config show | grep sops
```

### "No files match patterns"

Check your patterns:

```bash
# Show what would be encrypted
rsenv sops status

# Verify config
rsenv config show
```

### Encrypted file won't decrypt

SOPS stores key info in the encrypted file. Verify you have the right key:

```bash
# Check what key was used
sops --decrypt --verbose file.enc 2>&1 | grep -i key
```

## Related

- **[Configuration](Configuration)** - Full rsenv configuration options
- **[Vault Management](Vault-Management)** - Vault structure and guarding
- **[Core Concepts](Core-Concepts)** - Security philosophy
