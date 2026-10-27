# Troubleshooting

Solutions to common rsenv issues.

## Installation Issues

### "command not found: rsenv"

rsenv isn't in your PATH:

```bash
# If installed via cargo, add to PATH
export PATH="$HOME/.cargo/bin:$PATH"

# Add to shell config for persistence
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Cargo install fails

```bash
# Update Rust
rustup update

# Clean and retry
cargo clean
cargo install rsenv
```

## Vault Issues

### "Vault not initialized"

Project doesn't have a vault:

```bash
# Initialize
rsenv vault init

# Or check if you're in the right directory
pwd
ls -la .envrc
```

### Broken .envrc symlink

```bash
# Check symlink target
ls -la .envrc

# If vault exists but symlink is broken
rsenv vault init  # Will detect existing vault

# If vault was deleted
rsenv vault init  # Creates new vault
```

### "Cannot find vault" after directory move

If you moved your project directory:

```bash
# Symlinks may be broken if relative
# Reinitialize with absolute paths
rsenv vault reset
rsenv vault init --absolute
```

### Wrong vault connected

```bash
# Check current vault
rsenv info

# Reset and reinitialize
rsenv vault reset
rsenv vault init
```

## Environment Issues

### "File not found" for parent

Parent env file doesn't exist or path is wrong:

```bash
# Check the rsenv directive
cat problematic.env | grep "# rsenv:"

# Verify parent exists
ls -la $(dirname problematic.env)/

# Check path expansion
echo $RSENV_VAULT
```

### Variables not inheriting

```bash
# Check hierarchy order
rsenv env files leaf.env

# View tree
rsenv env tree

# Build and inspect
rsenv env build leaf.env
```

### Circular dependency error

Your environment files have a cycle:

```bash
# Check for cycles manually
# a.env: # rsenv: b.env
# b.env: # rsenv: a.env  <- cycle!

# Remove circular reference
vim offending.env
```

### Value with `$` gets mangled after sourcing

A value loses the `$...` part (e.g. a password `0$s7-e|...` becomes `0-e|...`):

```bash
env | grep PGPASSWORD
# PGPASSWORD=0-e|ZKi~DMz3eYqH   <- $s7 was expanded to nothing
```

**Cause:** the value was stored in **double** quotes, so the shell expands `$s7`
when it sources `.envrc`. Fix it by storing the value in **single** quotes in the
source env file:

```bash
# Wrong - $s7 expands on source
export PGPASSWORD="0$s7-e|ZKi~DMz3eYqH"

# Right - single quotes keep it literal
export PGPASSWORD='0$s7-e|ZKi~DMz3eYqH'
```

Then regenerate `.envrc` (`rsenv env envrc <leaf>` or `rsenv env select`) and
`direnv reload`. rsenv preserves the quote style, so a single-quoted source value
is emitted literally. See [Environment Variables → Quoting](Environment-Variables#quoting-literal-vs-expansion).

> Quote-style preservation was added after v5.2.4. Earlier versions re-emitted
> every value in double quotes, expanding `$` even when the source used single
> quotes — upgrade if you see this.

### Environment not loading

direnv might need to be allowed:

```bash
# Allow direnv
direnv allow

# Check if .envrc is executable/readable
ls -la .envrc

# Force reload
direnv reload
```

## Guarding Issues

### "File already guarded"

File is already a symlink to vault:

```bash
# Check file status
ls -la path/to/file

# If you need to re-guard, restore first
rsenv guard restore path/to/file
rsenv guard add path/to/file
```

### "File not within project"

Can only guard files inside the project directory:

```bash
# Check project root
rsenv info

# File must be under this directory
pwd
ls -la file-to-guard
```

### Guarded file missing from vault

```bash
# Check vault location
ls -la $RSENV_VAULT/guarded/

# The path mirrors project structure
ls -la $RSENV_VAULT/guarded/config/secrets.yaml
```

### Can't restore guarded file

```bash
# Check if file is actually a symlink
ls -la path/to/file

# Check vault file exists
ls -la $(readlink path/to/file)

# Manual restore if needed
cp $RSENV_VAULT/guarded/path/to/file ./path/to/file
rm path/to/file  # Remove symlink first
mv vault-file ./path/to/file
```

## Swap Issues

### New File created while parent directory swapped out
- if a file accidentally has been created at a location which is currently swapped out, just `init`
  the file/directory. It will be added to the vault at the swapped-out parent directory.

```bash
rsenv swap init <file-path|dir-path>
```


### "File already swapped on host X"

Another host has the file swapped in:

```bash
# Check status
rsenv swap status

# Swap out on the other host first, or manually remove the marker file
rm file.yml@@otherhost@@rsenv_active
rsenv swap in file.yml
```

### Swap file not in vault

Initialize it first:

```bash
rsenv swap init path/to/file
```

### Duplicate entries in swap status

If `rsenv swap status` shows duplicate entries (e.g., `file` and `file ` with trailing space),
this is caused by paths containing invisible whitespace characters (often non-breaking spaces
from copy-paste).

**Fixed in v5.1.0**: rsenv now automatically sanitizes paths by stripping trailing whitespace.

To clean up existing duplicates:

```bash
# List vault swap directory to identify duplicates
ls -la $RSENV_VAULT/swap/ | cat -A  # Shows special chars as M-BM-

# Delete the spurious directories (with NBSP shown as \xc2\xa0)
rm -rf $RSENV_VAULT/swap/$'dirname\xc2\xa0'
```

## SOPS Issues

### "gpg: decryption failed: No secret key"

Your GPG key isn't available:

```bash
# List your keys
gpg --list-secret-keys

# Import if needed
gpg --import /path/to/key.asc

# Check configured key matches
rsenv config show | grep gpg_key
```

### "SOPS could not find configuration"

No GPG key configured:

```bash
# Edit config
vim ~/.config/rsenv/rsenv.toml

# Add:
[sops]
gpg_key = "YOUR_FINGERPRINT"
```

### "No files match patterns"

Check your encryption patterns:

```bash
# Show config
rsenv config show

# Check what would be encrypted
rsenv sops status

# List files manually
ls -la $RSENV_VAULT/*.env
```

### Encrypted file won't decrypt

```bash
# Check key used to encrypt
sops --decrypt --verbose file.enc 2>&1 | grep key

# Verify you have that key
gpg --list-secret-keys | grep FINGERPRINT
```

### Decrypt lists files as "not decrypted"

The plaintext already exists and differs from the ciphertext, so decrypting would revert
edits made since the last encrypt (a legacy `name.enc` always counts as differing).

```bash
rsenv sops status            # stale = the plaintext is newer: encrypt instead
rsenv sops encrypt
rsenv sops decrypt --force   # only if the ciphertext should win
```

### Decrypt fails with "no binary data found in tree"

The ciphertext was not written in SOPS' binary format, which rsenv always uses
([why](SOPS-Encryption#file-format-handling)): it comes from confguard or an older rsenv,
which let SOPS pick dotenv/json from the file name. Decrypt it once with the matching
format, delete the old `.enc`, and re-encrypt (whole vaults:
[Upgrading to 7.0](MIGRATION#v6x-to-v70-sops-binary-format)):

```bash
sops -d --input-type json --output-type json --output X.json X.json.enc   # or dotenv
rm X.json.enc
rsenv sops encrypt
```

### Decrypt fails with "Cannot allocate memory"

gpg-agent ran out of secure memory because too many decrypts ran in parallel. rsenv caps
its own decrypts at 4; other gpg users running at the same time still count. Re-run
`rsenv sops decrypt` (finished files are skipped), or let the agent grow its pool:

```bash
echo 'auto-expand-secmem 0x30000' >> ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
```

### Plaintext shows up in `git status`

The `.gitignore` is out of sync with the encryption patterns:

```bash
rsenv sops gitignore-status            # vault; add --global or --dir PATH
rsenv sops gitignore-sync              # likewise
git check-ignore -v path/to/file       # which rule decides
```

## direnv Issues

### "direnv: error .envrc"

Syntax error in .envrc:

```bash
# Check .envrc content
cat .envrc

# Remember: it's a symlink
cat $RSENV_VAULT/dot.envrc

# Fix and reload
vim $RSENV_VAULT/dot.envrc
direnv allow
```

### "direnv: error blocked"

```bash
# Allow the .envrc
direnv allow

# If still blocked, check direnv config
cat ~/.config/direnv/direnv.toml
```

### Environment not updating

```bash
# Force reload
direnv reload

# Or leave and re-enter directory
cd .. && cd -
```

### `RSENV_SWAPPED` shows the wrong state

A swap bumps the mtime of the vault's `dot.envrc`, which makes direnv re-evaluate in every
shell sitting in the project at its next prompt. If a shell disagrees with `rsenv swap
status`:

```bash
# Did the bump land? The timestamp must be from the last swap, not older
stat -f '%Sm' "$RSENV_VAULT/dot.envrc"    # BSD/macOS
stat -c '%y'  "$RSENV_VAULT/dot.envrc"    # GNU

# Does this shell actually watch it? Look for the .envrc entry
direnv status
```

`rsenv swap` prints a warning when it cannot bump the file (read-only vault, foreign
owner); the swap itself still succeeded, so `direnv reload` fixes the display. Shells that
never reach a prompt — a long-running process, a script that already captured the
environment — keep the old value by design: derive state with `rsenv swap status --silent`
where correctness matters.

## Configuration Issues

### Config file not found

```bash
# Check paths
rsenv config path

# Create if missing
rsenv config init --global
```

### Environment variable not applied

```bash
# Verify export
echo $RSENV_VAULT_BASE_DIR

# Must be exported, not just set
export RSENV_VAULT_BASE_DIR=~/my-vaults
```

### TOML parse error

```bash
# Check syntax
cat ~/.config/rsenv/rsenv.toml

# Common issues:
# - Missing quotes around values with special chars
# - Incorrect array syntax (use ["a", "b"])
# - Tabs instead of spaces
```

## General Debugging

### Enable verbose output

```bash
rsenv --verbose <command>
```

### Check versions

```bash
rsenv --version
sops --version
gpg --version
direnv --version
```

### Reset everything

If all else fails:

```bash
# Checkpoint the vault first, so this is recoverable (see Backup and Recovery)
rsenv swap out && rsenv vault commit -a

# Belt and braces: a plain copy as well
cp -r $RSENV_VAULT ~/vault-backup

# Reset project
rsenv vault reset

# Delete vault
rm -rf $RSENV_VAULT

# Start fresh
rsenv vault init
```

## Getting Help

### Check Documentation

- [Core Concepts](Core-Concepts) - Understanding how rsenv works
- [Configuration](Configuration) - Config options and precedence

### File an Issue

If you've found a bug:

1. Check existing issues: https://github.com/sysid/rsenv/issues
2. Include:
   - rsenv version (`rsenv --version`)
   - OS and version
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant config (redact secrets!)

### Debug Information

Collect for bug reports:

```bash
rsenv --version
rsenv info
rsenv config show
rsenv config path
ls -la .envrc
echo $RSENV_VAULT
```
