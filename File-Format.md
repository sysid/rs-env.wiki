# File Format

Environment files use standard shell syntax with special `# rsenv:` comments for linking.

## Basic Syntax

### Variable Declarations

Use `export` statements:

```bash
export VAR_NAME=value
export QUOTED="value with spaces"
export SINGLE='single quotes too'
export EMPTY=
```

### Comments

Standard shell comments are supported:

```bash
# This is a comment
export VAR=value  # Inline comment
```

### Whitespace

Whitespace is flexible:

```bash
export VAR=value
export  VAR  =  value  # Also valid
```

## Parent Linking

Link to parent files using the `# rsenv:` comment:

### Single Parent

```bash
# rsenv: parent.env

export MY_VAR=value
```

### Multiple Parents

```bash
# rsenv: base.env shared.env

export MY_VAR=value
```

Multiple parents are processed **left-to-right**, with rightmost winning conflicts.

### Flexible Spacing

All of these are valid:

```bash
# rsenv: parent.env      # Standard (recommended)
# rsenv:parent.env       # No space after colon
# rsenv:  parent.env     # Multiple spaces
# rsenv:   parent.env    # Even more spaces
```

### Comment Placement

The `# rsenv:` comment can appear anywhere in the file:

```bash
# Top of file (recommended)
# rsenv: parent.env

export VAR1=value

# Middle of file (valid but not recommended)
export VAR2=value
# rsenv: other.env
export VAR3=value
```

**Best practice**: Place `# rsenv:` comments at the top of the file for clarity.

## Path Resolution

### Relative Paths

Paths are relative to the child file's directory:

```bash
# In /project/env/production.env
# rsenv: ../base.env          # Resolves to /project/base.env
# rsenv: shared/common.env    # Resolves to /project/env/shared/common.env
```

### Absolute Paths

Full paths work too:

```bash
# rsenv: /etc/myapp/base.env
```

### Environment Variable Expansion

Use `$VAR` or `${VAR}` syntax:

```bash
# rsenv: $HOME/config/base.env
# rsenv: ${CONFIG_DIR}/shared.env
# rsenv: $HOME/.config/${APP_NAME}/base.env
```

**Supported variables**:
- Shell environment variables (`$HOME`, `$USER`, etc.)
- Previously exported variables in parent files
- Both `$VAR` and `${VAR}` syntax

**Example**:
```bash
# Set CONFIG_DIR before running rsenv
CONFIG_DIR=/etc/myapp rsenv build production.env
```

## Variable Syntax

### Simple Values

```bash
export DATABASE_HOST=localhost
export PORT=5432
```

### Quoted Values

**Double quotes** for values with spaces or special chars:

```bash
export MESSAGE="Hello, World!"
export PATH="/usr/local/bin:$PATH"
```

**Single quotes** for literal values:

```bash
export MESSAGE='Value with $VAR not expanded'
```

### Empty Values

```bash
export EMPTY=
export ALSO_EMPTY=""
```

### Special Characters

Escape special characters in double quotes:

```bash
export PASSWORD="pass\$word\"with\"quotes"
```

## What Gets Ignored

### Non-Export Lines

Lines without `export` are ignored:

```bash
VAR=value           # Ignored
MY_VAR=test        # Ignored
export VALID=yes   # Included
```

### Invalid Syntax

Malformed lines are silently ignored:

```bash
this is not valid  # Ignored
export            # Ignored
export =value     # Ignored
export VAR=value  # Valid
```

### Empty Lines

Empty lines and whitespace-only lines are ignored:

```bash
export VAR1=value

                   # Empty lines ignored

export VAR2=value
```

## Complete Example

```bash
# production.env
# rsenv: $CONFIG_DIR/base.env shared.env

# Database configuration
export DATABASE_HOST=prod-db.example.com
export DATABASE_PORT=5432
export DATABASE_NAME="production_db"

# Application settings
export APP_ENV=production
export LOG_LEVEL=error
export DEBUG=false

# Secrets (be careful with version control!)
export API_KEY="secret-key-12345"

# Feature flags
export ENABLE_CACHE=true
export ENABLE_MONITORING=true
```

## Best Practices

### File Organization

1. **Place `# rsenv:` at the top**
2. **Group related variables** with comments
3. **Use consistent naming** (SCREAMING_SNAKE_CASE)
4. **Document non-obvious values** with inline comments

**Example**:
```bash
# rsenv: base.env

# Database Configuration
export DATABASE_HOST=prod-db.example.com
export DATABASE_PORT=5432  # Non-standard port for security

# Application Settings
export APP_ENV=production
export LOG_LEVEL=error  # Reduce noise in production
```

### Naming Conventions

- **Use SCREAMING_SNAKE_CASE**: `DATABASE_HOST`, not `database_host`
- **Be specific**: `POSTGRES_HOST` better than `DB`
- **Avoid abbreviations**: `DATABASE` better than `DB`
- **Prefix related vars**: `AWS_REGION`, `AWS_KEY`, `AWS_SECRET`

### Security

**Don't commit secrets**:
```bash
# Bad: secrets in version control
export API_KEY=secret-123

# Better: reference external secrets
export API_KEY=$(cat /secrets/api-key)
# Or
export API_KEY=$VAULT_API_KEY
```

Use `.gitignore`:
```gitignore
# Ignore sensitive environments
production.env
secrets.env
*.secret.env
```

### Documentation

Add comments for context:

```bash
# Override timeout for production load
export REQUEST_TIMEOUT=60

# Must match the region of the S3 bucket
export AWS_REGION=us-east-1

# Temporary: remove after migration - 2024-12-31
export LEGACY_MODE=true
```

## Validation

### Check File Syntax

Build the environment and check for errors:

```bash
rsenv build production.env > /dev/null && echo "Valid" || echo "Invalid"
```

### Verify Variable Expansion

Use debug mode to see expansion:

```bash
rsenv -d build production.env
```

### Test Parent Linking

List files to verify hierarchy:

```bash
rsenv files production.env
```

## Next Steps

- **[Building Environments](Building-Environments)** - Compile files into environments
- **[Core Concepts](Core-Concepts)** - Understand override rules and linking
- **[Complex Hierarchies](Complex-Hierarchies)** - Advanced patterns and debugging
