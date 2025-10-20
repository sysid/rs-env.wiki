# Interactive Selection

rs-env provides fuzzy-finding capabilities for quick environment selection and editing.

## The `select` Command

Interactively select an environment and update direnv:

```bash
rsenv select <directory>
```

### Demo

<a href="https://asciinema.org/a/605951?autoplay=1&speed=1.5" target="_blank"><img src="https://asciinema.org/a/605951.svg" /></a>

### What It Does

1. **Fuzzy search** through all `.env` files in the directory
2. **Preview** the selected environment's content
3. **Build** the selected environment
4. **Update .envrc** automatically (if using direnv)
5. **Reload** direnv environment

### Usage

```bash
# Select from current directory
rsenv select .

# Select from specific directory
rsenv select environments/

# Select from nested directories
rsenv select ~/config/environments/
```

### Interactive Interface

The fuzzy finder shows:
- **File names** in the selection list
- **Preview pane** showing file content
- **Search bar** for filtering files

**Keyboard shortcuts**:
- **Type** to filter files
- **Arrow keys** to navigate
- **Enter** to select
- **Esc** or **Ctrl+C** to cancel

## The `edit` Command

Interactively select and edit an environment file:

```bash
rsenv edit <directory>
```

### What It Does

1. **Fuzzy search** through `.env` files
2. **Open selected file** in your editor
3. **Set editor** via `$EDITOR` environment variable

### Usage

```bash
# Edit file in current directory
rsenv edit .

# Edit with specific editor
EDITOR=vim rsenv edit environments/

# Edit with VS Code
EDITOR=code rsenv edit .
```

### Editor Configuration

Set your preferred editor:

```bash
# In your shell rc file (~/.bashrc, ~/.zshrc)
export EDITOR=vim     # or nano, code, emacs, etc.
```

**Fallback**: If `$EDITOR` is not set, rsenv uses `vim`.

## Combining with direnv

The `select` command is direnv-aware:

### Automatic .envrc Update

When you select an environment, rs-env:
1. Builds the environment
2. Updates `.envrc` in the current directory
3. Triggers direnv reload

**Example workflow**:
```bash
cd ~/project

# Select environment
rsenv select environments/

# Fuzzy-find and select "production.env"
# → .envrc is updated
# → direnv reloads automatically

# Verify
echo $DATABASE_HOST  # Shows value from production.env
```

See [direnv Integration](direnv-Integration) for details.

## Filtering Results

### By Pattern

The fuzzy finder supports patterns:

```bash
# Type "prod" to filter
# Shows: production.env, prod-staging.env, etc.

# Type "test dev"
# Shows files matching both "test" AND "dev"
```

### By Directory

Limit search to specific directories:

```bash
# Only search in cloud/
rsenv select environments/cloud/

# Search recursively
rsenv select ~/config/
```

## Use Cases

### Quick Environment Switching

```bash
# Rapidly switch between environments
rsenv select .

# Select "development.env"
# Work on feature...

# Switch again
rsenv select .

# Select "staging.env"
# Test on staging...
```

### Exploring Unknown Projects

```bash
# New project, don't know structure yet
cd new-project/
rsenv tree .              # See the structure
rsenv select environments/  # Fuzzy-find and choose
```

### Editing Configuration

```bash
# Quick edit workflow
rsenv edit .
# → Select "production.env"
# → Edit values
# → Save and exit

# Build updated environment
rsenv build production.env
```

## Advanced Usage

### Programmatic Selection

You can build on top of `select` for custom workflows:

```bash
# Custom selection script
#!/bin/bash
SELECTED=$(rsenv leaves . | fzf --preview 'rsenv build {}')
if [ -n "$SELECTED" ]; then
  source <(rsenv build "$SELECTED")
  echo "Loaded: $SELECTED"
fi
```

### Pre-filtering Environments

```bash
# Only show production environments
find . -name "*prod*.env" | fzf | xargs rsenv build
```

## Troubleshooting

### Fuzzy Finder Not Working

**Issue**: `select` command fails with "skim not available"

**Solution**: This usually means the binary wasn't built with fuzzy-finding support. Rebuild from source:

```bash
cd rs-env/rsenv
cargo build --release --features skim
```

### Editor Not Found

**Issue**: `edit` command fails to open editor

**Solutions**:
```bash
# Set EDITOR environment variable
export EDITOR=vim

# Or specify inline
EDITOR=nano rsenv edit .

# Verify editor is in PATH
which vim
```

### No Files Found

**Issue**: Fuzzy finder shows no results

**Reasons**:
1. **No .env files** in the directory
2. **Wrong directory** specified
3. **Permission issues** reading files

**Solutions**:
```bash
# Check for .env files
find . -name "*.env"

# Try parent directory
rsenv select ..

# Check permissions
ls -la *.env
```

## Tips & Tricks

### Muscle Memory

Create shell aliases:

```bash
# In your shell rc file
alias rse='rsenv select .'
alias red='rsenv edit .'
```

Usage:
```bash
rse   # Quick select
red   # Quick edit
```

### Multi-Step Workflows

Combine commands:

```bash
# Select, then view tree
rsenv select . && rsenv tree .

# Edit, then build
rsenv edit . && rsenv build production.env
```

### Visual Confirmation

Preview before building:

```bash
# Use select to preview
rsenv select .

# Manually verify
cat production.env

# Then build
rsenv build production.env
```

## Next Steps

- **[Tree Editing](Tree-Editing)** - Edit entire hierarchies side-by-side
- **[direnv Integration](direnv-Integration)** - Automatic environment activation
- **[Building Environments](Building-Environments)** - Compile environments
