# direnv Integration

[direnv](https://direnv.net/) automatically loads environment variables when you enter a directory. rs-env integrates seamlessly with direnv through the `envrc` command.

## What is direnv?

direnv is a shell extension that:
- **Automatically loads** `.envrc` when entering directories
- **Automatically unloads** when leaving directories
- **Works with** bash, zsh, fish, and other shells

## Setup

### Install direnv

```bash
# macOS
brew install direnv

# Ubuntu/Debian
apt install direnv

# From source
curl -sfL https://direnv.net/install.sh | bash
```

### Configure Your Shell

Add to your shell rc file:

**Bash** (`~/.bashrc`):
```bash
eval "$(direnv hook bash)"
```

**Zsh** (`~/.zshrc`):
```bash
eval "$(direnv hook zsh)"
```

**Fish** (`~/.config/fish/config.fish`):
```fish
direnv hook fish | source
```

Restart your shell or source the rc file.

## The `envrc` Command

Generate `.envrc` files from rs-env hierarchies:

```bash
rsenv envrc <environment-file> [output-file]
```

### Basic Usage

```bash
# Generate .envrc in current directory
rsenv envrc production.env

# Generate to specific file
rsenv envrc production.env .envrc

# Generate to custom location
rsenv envrc production.env ~/project/.envrc
```

### What It Does

1. **Builds** the environment from the hierarchy
2. **Generates** `.envrc` with proper direnv syntax
3. **Writes** to the specified location (default: `./.envrc`)

### Example

```bash
$ rsenv envrc production.env

# Creates .envrc:
export DATABASE_HOST=prod-db.cloud.internal
export DATABASE_PORT=5432
export LOG_LEVEL=error
export APP_NAME=my-cloud-app
export CLOUD_PROVIDER=aws
export REGION=us-east-1
export ENVIRONMENT=production
export API_KEY=prod-secret-key-12345
export ENABLE_MONITORING=true
```

## Automatic Activation Workflow

### Initial Setup

```bash
cd ~/project

# Generate .envrc
rsenv envrc production.env

# Allow direnv to load it
direnv allow
```

### Automatic Loading

Now, whenever you enter the directory:

```bash
$ cd ~/project
direnv: loading ~/project/.envrc
direnv: export +DATABASE_HOST +LOG_LEVEL +ENVIRONMENT ...

$ echo $DATABASE_HOST
prod-db.cloud.internal

$ cd ..
direnv: unloading
```

## Interactive Selection with direnv

The `select` command combines fuzzy finding with direnv updates:

```bash
rsenv select environments/
```

**What happens**:
1. Interactive fuzzy finder shows `.env` files
2. You select an environment
3. `.envrc` is generated automatically
4. direnv reloads the environment

### Example Workflow

```bash
$ cd ~/project

# Interactively select environment
$ rsenv select environments/

# Fuzzy-find and select "production.env"
# → .envrc updated
# → direnv reloaded automatically

$ echo $ENVIRONMENT
production
```

See [Interactive Selection](Interactive-Selection) for details.

## Environment Switching

Switch between environments quickly:

```bash
# Switch to staging
rsenv envrc staging.env && direnv reload

# Switch to production
rsenv envrc production.env && direnv reload

# Or use select
rsenv select environments/
```

## Advanced Usage

### Per-Directory Environments

Set up different environments in different directories:

```bash
~/project/
  ├── .envrc              # Uses production.env
  └── dev/
       └── .envrc         # Uses development.env
```

**Setup**:
```bash
# Main directory - production
cd ~/project
rsenv envrc production.env

# Dev directory - development
cd ~/project/dev
rsenv envrc development.env

# Now directories load different environments automatically
```

### Conditional Loading

Use direnv's features for conditional loading:

```bash
# .envrc
if [ "$USER" = "alice" ]; then
  source_env "$(rsenv build production.env)"
else
  source_env "$(rsenv build development.env)"
fi
```

### Combining with Other Tools

**Use with `source_env`**:
```bash
# .envrc
source_env "$(rsenv build production.env)"

# Add custom overrides
export LOCAL_OVERRIDE=value
```

**Use with `dotenv`**:
```bash
# .envrc
# Load base environment
rsenv envrc base.env .env
dotenv

# Override specific values
export DATABASE_HOST=localhost
```

## Troubleshooting

### `.envrc` Not Loading

**Issue**: Environment not loaded when entering directory

**Solutions**:
```bash
# 1. Check if direnv is allowed
direnv allow

# 2. Verify direnv is installed
which direnv

# 3. Check shell hook is configured
echo $DIRENV_DIR  # Should be set if hook is active

# 4. Restart shell
exec $SHELL
```

### Variables Not Exported

**Issue**: Variables exist in `.envrc` but not in shell

**Solutions**:
```bash
# 1. Verify .envrc syntax
cat .envrc

# 2. Manually reload
direnv reload

# 3. Check for errors
direnv status

# 4. Regenerate .envrc
rsenv envrc production.env
direnv allow
```

### Permission Denied

**Issue**: `direnv: error .envrc is blocked. Run direnv allow to approve its content.`

**Solution**:
```bash
# direnv blocks .envrc for security
# Review the .envrc content first
cat .envrc

# If it looks safe, allow it
direnv allow
```

### Old Environment Persists

**Issue**: Changes to `.env` files don't appear

**Solutions**:
```bash
# 1. Regenerate .envrc
rsenv envrc production.env

# 2. Reload direnv
direnv reload

# 3. Or use select (does both)
rsenv select .
```

## Security Considerations

### Review Before Allowing

Always review `.envrc` before running `direnv allow`:

```bash
# Generate .envrc
rsenv envrc production.env

# Review content
cat .envrc

# Only allow if it looks safe
direnv allow
```

### Don't Commit Secrets

Use `.gitignore` to prevent committing sensitive `.envrc` files:

```gitignore
# .gitignore
.envrc
*.secret.env
production.env
```

### Use Environment-Specific `.envrc`

Keep production credentials separate:

```bash
# development.env - safe to commit
export DATABASE_HOST=localhost
export API_KEY=dev-key

# production.env - in .gitignore
export DATABASE_HOST=prod-db.example.com
export API_KEY=secret-prod-key
```

## Best Practices

1. **Use select for switching**: `rsenv select .` is faster than manual `envrc` + `direnv allow`
2. **Review before allowing**: Always check `.envrc` content before `direnv allow`
3. **Version control .env files**: Commit environment templates, not secrets
4. **Use separate directories**: Per-environment directories for isolation
5. **Document your setup**: Add README explaining which `.env` files to use

## Tips & Tricks

### Quick Reload Alias

```bash
# In your shell rc file
alias der='direnv reload'
```

### Auto-Allow Script

For trusted projects, auto-allow on generation:

```bash
#!/bin/bash
# gen-envrc.sh
rsenv envrc "$1" && direnv allow
```

Usage:
```bash
./gen-envrc.sh production.env
```

### Status Checking

Check current direnv status:

```bash
direnv status
```

See what's loaded:

```bash
direnv export json | jq
```

## Next Steps

- **[Interactive Selection](Interactive-Selection)** - Use `select` for quick switching
- **[JetBrains IDEs](JetBrains-IDEs)** - IDE integration
- **[Shell Completion](Shell-Completion)** - Command completion
- **[Building Environments](Building-Environments)** - Understanding the build process
