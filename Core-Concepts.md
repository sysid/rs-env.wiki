# Core Concepts

Understanding the hierarchical environment model is key to using rs-env effectively.

## The Problem: Environment Variable Duplication

In complex projects, you often have:
- **Shared configuration**: Database connection, logging, app name
- **Environment-specific overrides**: Different hosts for dev/staging/prod
- **Feature-specific settings**: Region, monitoring flags, API keys

Traditional approaches lead to **massive duplication** when you copy-paste `.env` files.

## The rs-env Solution: Hierarchical Inheritance

Instead of duplicating variables, rs-env lets you:
1. **Define shared variables** in parent files
2. **Link child files** to parents via `# rsenv:` comments
3. **Override selectively** - only specify what changes
4. **Build complete environments** by compiling the hierarchy

## Visualization

![Concept Diagram](https://raw.githubusercontent.com/sysid/rs-env/main/doc/concept.png)

This diagram shows:
- **Left**: Filesystem layout with linked files
- **Center**: Logical dependency tree with override relationships
- **Right**: Resulting compiled variable set

## How Linking Works

### Parent-Child Relationships

Link a child file to its parent using the `# rsenv:` comment:

```bash
# production.env
# rsenv: base.env

export DATABASE_HOST=prod-db.example.com
```

**Rules**:
- The comment must start with `# rsenv:`
- Whitespace around the colon is flexible
- Path can be relative or absolute
- Environment variables are expanded (see below)

### Flexible Spacing

All of these are valid:

```bash
# rsenv: parent.env      # Standard
# rsenv:parent.env       # No space
# rsenv:   parent.env    # Multiple spaces
```

### Multiple Parents (DAG Structure)

A file can inherit from multiple parents:

```bash
# production.env
# rsenv: base.env shared.env

export ENVIRONMENT=production
```

Variables are merged **left-to-right**, with the rightmost parent taking precedence for conflicts.

## Environment Variable Expansion

Paths in `# rsenv:` comments support variable expansion:

```bash
# Use $VAR syntax
# rsenv: $HOME/config/base.env

# Or ${VAR} syntax
# rsenv: ${CONFIG_DIR}/base.env
```

This works for:
- **Shell environment variables**: `$HOME`, `$USER`, `$CONFIG_DIR`
- **Previously defined variables** in parent files
- Both `$VAR` and `${VAR}` syntax

## Override Rules

When building an environment, variables are resolved using **child-wins logic**:

### Example Hierarchy

```
base.env:        DATABASE_HOST=localhost, LOG_LEVEL=info
  └── cloud.env: DATABASE_HOST=cloud-db, REGION=us-east-1
       └── prod.env: DATABASE_HOST=prod-db, LOG_LEVEL=error
```

### Resolution Process

1. Start with base.env variables
2. Apply cloud.env (DATABASE_HOST overridden, REGION added)
3. Apply prod.env (DATABASE_HOST overridden again, LOG_LEVEL overridden)

**Result**:
```bash
export DATABASE_HOST=prod-db    # from prod.env (last wins)
export LOG_LEVEL=error          # from prod.env (overrides base.env)
export REGION=us-east-1         # from cloud.env (inherited)
```

### Key Principle: **Last Defined Wins**

Child variables always override parent variables, regardless of tree depth.

## Standalone Files

Files without `# rsenv:` comments are **standalone** - they form single-node trees:

```bash
# dev.env (no parent)
export DATABASE_HOST=localhost
export LOG_LEVEL=debug
export ENVIRONMENT=development
```

Standalone files are useful for:
- Local development environments
- Quick testing configurations
- Independent setups that don't need inheritance

## Tree Structure

Environments form **directed acyclic graphs (DAGs)**:

### Simple Chain
```
base.env → cloud.env → production.env
```

### Multiple Branches
```
        base.env
       /         \
  cloud.env    local.env
      |
production.env
```

### Diamond (Multiple Parents)
```
    base.env    shared.env
         \      /
       production.env
```

## Leaf Nodes

**Leaf nodes** are files with no children - they represent complete, usable environments:

```bash
# Find all leaf environments
rsenv leaves .
```

In the example above:
- **Leaves**: production.env, local.env
- **Non-leaves**: base.env, cloud.env (have children)

## File Format

Environment files use standard shell syntax:

```bash
# Comments are allowed
export VAR_NAME=value
export QUOTED="value with spaces"
export SINGLE='single quotes work too'

# rsenv comment for parent linking
# rsenv: parent.env
```

See [File Format](File-Format) for complete syntax details.

## Path Resolution

Paths in `# rsenv:` comments are resolved:

1. **Relative to the child file's directory**
2. **Environment variables expanded** first
3. **Canonical paths computed** (symlinks resolved)

Example:
```bash
# In /project/env/production.env
# rsenv: ../base.env          # Resolves to /project/base.env
# rsenv: $HOME/config/base.env  # Resolves to /Users/you/config/base.env
```

## Next Steps

- **[File Format](File-Format)** - Detailed syntax and linking rules
- **[Building Environments](Building-Environments)** - Using the `build` command
- **[Viewing Hierarchies](Viewing-Hierarchies)** - Visualizing your environment trees
- **[Complex Hierarchies](Complex-Hierarchies)** - Advanced patterns and debugging
