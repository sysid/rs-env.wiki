# Environment Variables

rsenv's environment hierarchy system eliminates duplication by letting child configurations inherit
from parents.

## The Hierarchy Concept

Environment files form **directed acyclic graphs (DAGs)** where:
1. Child files link to parents via `# rsenv: parent.env` comments
2. Variables are inherited and merged from parent to child
3. Child values override parent values
4. Multiple parents are supported for complex setups

Only `.env` files take part in the hierarchy. A `# rsenv:`-shaped line anywhere else -
a comment in `dot.envrc`, a swapped-in document - is not a parent declaration and is
ignored.

The tree commands (`env tree`, `branches`, `leaves`, `tree-edit`) render a parent chain,
so they need one parent per file. Point them at a directory with a multi-parent file and
they name the files and their parents, so you can decide whether to reduce them or reach
for `env build` / `env files`, which merge a DAG.

```
base.env                    # Shared settings
   ├── local.env           # Local dev (inherits base)
   ├── test.env            # Testing (inherits base)
   └── cloud.env           # Cloud base (inherits base)
          ├── staging.env  # Staging (inherits cloud)
          └── prod.env     # Production (inherits cloud)
```

## File Format

### Parent Link Syntax

Use `# rsenv:` to specify parent files:

```bash
# Single parent
# rsenv: base.env

# Multiple parents (space-separated)
# rsenv: base.env shared.env

# Path with variables
# rsenv: $RSENV_VAULT/envs/base.env
```

### Variable Syntax

rsenv parses `export VAR=value` lines:

```bash
# Standard export
export DATABASE_HOST=localhost

# With quotes
export MESSAGE="Hello World"

# Comments are preserved
# This is a comment
export DEBUG=true  # inline comments work too
```

### Quoting: literal vs. expansion

rsenv **preserves the quote style** of each value, matching shell semantics. The
distinction controls what happens when the generated `.envrc` is later sourced by
`direnv`/bash:

| Source value            | Emitted as          | When sourced        |
|-------------------------|---------------------|---------------------|
| `export PW='p@$$w0rd'`  | `export PW='p@$$w0rd'` (single) | literal — **no** expansion |
| `export DIR="$HOME/bin"`| `export DIR="$HOME/bin"` (double) | `$HOME` is expanded |
| `export PORT=8080`      | `export PORT=8080` (bare)       | literal |

```bash
# Single quotes → literal. Use this for secrets containing $, backticks,
# or other shell metacharacters so they survive sourcing verbatim.
export PGPASSWORD='0$s7-e|ZKi~DMz3eYqH'

# Double quotes → the shell expands $VARs / command substitution on source.
export PATH_VAR="$HOME/bin"
```

> **Why it matters:** a password like `'0$s7...'` stored in **double** quotes
> would have `$s7` expanded to nothing when direnv sources the file, silently
> corrupting the value (`0-e|...`). Single-quote any value that must stay literal.

When a child overrides a parent's variable, the **child's quote style wins** along
with its value.

## Commands

### Build Environment

Compile a complete environment from a hierarchy:

```bash
rsenv env build path/to/leaf.env
```

This traverses all parents (breadth-first), merging variables. Child values override parents.

**Example:**
```bash
# base.env
export DATABASE_PORT=5432
export LOG_LEVEL=info

# local.env
# rsenv: base.env
export DATABASE_HOST=localhost
export LOG_LEVEL=debug

# Build
rsenv env build local.env
# Output:
# export DATABASE_PORT=5432    <- from base
# export DATABASE_HOST=localhost
# export LOG_LEVEL=debug       <- overridden by local
```

### View Hierarchy

```bash
# Show tree structure
rsenv env tree [directory]

# Show all branches (linear)
rsenv env branches [directory]

# List leaf files only
rsenv env leaves [directory]

# List all files in a hierarchy
rsenv env files leaf.env
```

### Interactive Selection

```bash
# Fuzzy-select and update .envrc
rsenv env select [directory]

# Fuzzy-select and edit
rsenv env edit [directory]
```

#### Demo

> **Note:** This demo shows v1.5 syntax (`rsenv select`). In v2, use `rsenv env select` instead.

<a href="https://asciinema.org/a/605951?autoplay=1&speed=1.5" target="_blank"><img src="https://asciinema.org/a/605951.svg" /></a>

### Create Hierarchy between files

```bash
# Link parent to child
rsenv env link parent.env child.env

# Link chain: root <- middle <- leaf
rsenv env link root.env middle.env leaf.env

# Remove parent link
rsenv env unlink file.env
```

### Write to .envrc

```bash
# Build hierarchy and update .envrc vars section
rsenv env envrc leaf.env

# Write to specific file
rsenv env envrc leaf.env --envrc /path/to/.envrc
```

This command:
1. Builds the environment hierarchy (same as `rsenv env build`)
2. Updates **only the vars section** of the rsenv block (see [Vault Management](Vault-Management#the-dotenvrc-file))
3. Preserves header metadata and any content outside the rsenv section

**Note:** Requires an initialized project. Run `rsenv vault init` first.

### The `tree-edit` Command

Edit entire environment hierarchies in your vim editor:

```bash
rsenv env tree-edit <directory>
```

The editor is `editor` from the config (`rsenv config path`), which defaults to
`$EDITOR`. It must be vim-family: the grid layout is a generated vimscript sourced with
`-S`, and `env edit-leaf` likewise opens its files with `-O`. Anything else is refused
with a message rather than handed a flag it would read as a filename.

<a href="https://asciinema.org/a/605950?autoplay=1&speed=1.5" target="_blank"><img src="https://asciinema.org/a/605950.svg" /></a>

#### What It Does

1. **Discovers** all `.env` files in the directory
2. **Builds** the hierarchy tree
3. **Opens** all files simultaneously in your editor
4. **Arranges** files hierarchically (parent-to-child)


## Variable Resolution

### Override Order

When the same variable appears in multiple files, the **last definition wins**:

```bash
# base.env
export LOG_LEVEL=info

# middle.env
# rsenv: base.env
export LOG_LEVEL=warn

# leaf.env
# rsenv: middle.env
export LOG_LEVEL=debug

# rsenv env build leaf.env
# LOG_LEVEL=debug (leaf wins)
```

### Multiple Parents

With multiple parents, they're processed left-to-right:

```bash
# leaf.env
# rsenv: base.env overrides.env

# Processing order:
# 1. base.env (and its parents)
# 2. overrides.env (and its parents)
# 3. leaf.env itself
```

### Path Expansion

Paths in `# rsenv:` directives support:
- `$VAR` and `${VAR}` - environment variables
- `~` - home directory

```bash
# rsenv: $RSENV_VAULT/envs/base.env
# rsenv: ~/configs/shared.env
```

## direnv Integration

### Automatic Loading

After `rsenv vault init`, your vault's `dot.envrc` contains:

```bash
#------------------------------- rsenv start --------------------------------
# config.relative = true
# config.version = 2
# state.sentinel = 'myproject-abc12345'
# state.sourceDir = '$HOME/myproject'
export RSENV_VAULT=$HOME/.rsenv/vaults/myproject-abc12345
#-------------------------------- rsenv vars --------------------------------
export RUN_ENV=local
#-------------------------------- rsenv end ---------------------------------
```

Use `rsenv env envrc` to update the vars section with your environment hierarchy:

```bash
rsenv env envrc $RSENV_VAULT/envs/local.env
```

For dynamic environment loading, add this **after** the rsenv section:

```bash
# After rsenv end - load hierarchy dynamically
eval "$(rsenv env build $RSENV_VAULT/envs/${RUN_ENV:-local}.env)"
```

### Switching Environments

Set `RUN_ENV` to switch:

```bash
# Use local environment
export RUN_ENV=local

# Use production environment
export RUN_ENV=prod

# Reload
direnv allow
```

### Selection Helper

Use interactive selection to update `.envrc`:

```bash
rsenv env select
# 1. Shows fuzzy finder with available environments
# 2. Updates .envrc with selection
# 3. Triggers direnv reload
```

## Best Practices

### Organize by Purpose

```
vault/envs/
├── base.env           # Truly shared settings
├── local.env          # Local development
├── test.env           # Test environment
├── ci.env             # CI/CD pipelines
└── cloud/
    ├── base.env       # Cloud-specific base
    ├── staging.env    # Staging
    └── prod.env       # Production
```

### Keep Hierarchies Shallow

Deep hierarchies (3+ levels) become hard to debug. Prefer:
- 2-3 levels for most projects
- Use multiple parents instead of deep chains

### Use Explicit Paths

For clarity, use `$RSENV_VAULT` in directives:

```bash
# rsenv: $RSENV_VAULT/envs/base.env
```

## Troubleshooting

### "File not found" errors

```bash
# Check if parent exists
ls -la $(dirname leaf.env)/parent.env

# Check path expansion
echo $RSENV_VAULT
```

### Variables not overriding

Build order is breadth-first, then left-to-right for parents. Verify hierarchy:

```bash
rsenv env tree
rsenv env files leaf.env  # Shows processing order
```



### Circular dependencies

rsenv detects cycles and errors. Check your `# rsenv:` directives for loops.

## Related

- **[Core Concepts](Core-Concepts)** - Understanding the vault model
- **[Quick Start](Quick-Start)** - Basic setup
- **[Vault Management](Vault-Management)** - Managing vault structure
