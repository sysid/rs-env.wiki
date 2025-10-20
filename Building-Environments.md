# Building Environments

The `build` command compiles a complete environment from hierarchical `.env` files.

## Basic Usage

```bash
rsenv build <file>
```

This traverses the parent chain and merges all variables into a single output.

## Example Walkthrough

Using the example from [Quick Start](Quick-Start):

```
base.env (shared config)
  └── cloud.env (cloud overrides)
       └── production.env (prod overrides)
```

### Build Production Environment

```bash
rsenv build production.env
```

**Output**:
```bash
export APP_NAME=my-cloud-app
export API_KEY=prod-secret-key-12345
export CLOUD_PROVIDER=aws
export DATABASE_HOST=prod-db.cloud.internal
export DATABASE_PORT=5432
export ENABLE_MONITORING=true
export ENVIRONMENT=production
export LOG_LEVEL=error
export REGION=us-east-1
```

**What happened**:
1. Loaded `base.env` (4 variables)
2. Loaded `cloud.env`, overriding 2 and adding 2
3. Loaded `production.env`, overriding 3 and adding 3
4. Alphabetically sorted output

## Loading Into Your Shell

### Using `source`

The most common pattern is sourcing the output:

```bash
source <(rsenv build production.env)

# Verify
echo $DATABASE_HOST  # prod-db.cloud.internal
```

### Saving to File

Save the built environment to a file:

```bash
rsenv build production.env > .env

# Then source it
source .env
```

### One-Time Command Execution

Run a command with the environment:

```bash
env $(rsenv build production.env | xargs) your-command
```

## The `files` Command

List all files in the hierarchy (parent chain):

```bash
rsenv files production.env
```

**Output**:
```
base.env
cloud.env
production.env
```

This shows the **resolution order** from parent to child.

## Building from Directories

You can build from a directory containing `.env` files:

```bash
# Build from all leaf environments in directory
rsenv build environments/
```

When given a directory, rs-env will:
1. Find all `.env` files
2. Build trees from the files
3. Identify leaf nodes
4. Build each leaf environment

## Debugging Build Output

### Verbose Mode

Use `-d` flag for debug output:

```bash
rsenv -d build production.env
```

This shows:
- File discovery process
- Parent linking resolution
- Variable override tracking
- Final merge results

### Multiple Debug Levels

Increase verbosity with multiple `-d` flags:

```bash
rsenv -dd build production.env   # More detailed
rsenv -ddd build production.env  # Very detailed
```

## Handling Errors

### Missing Parent File

```bash
# production.env contains: # rsenv: missing.env
rsenv build production.env
```

**Error**:
```
Error: Failed to read parent file: missing.env
```

**Solution**: Ensure all parent files exist and paths are correct.

### Circular Dependencies

```bash
# a.env: # rsenv: b.env
# b.env: # rsenv: a.env
rsenv build a.env
```

**Error**:
```
Error: Circular dependency detected: a.env → b.env → a.env
```

**Solution**: Remove the circular reference.

### Invalid Syntax

```bash
# Invalid line in .env file
INVALID LINE WITHOUT EXPORT
```

**Behavior**: Non-export lines are ignored (treated as comments).

## Integration Patterns

### With direnv

Automatically load environments when entering directories:

```bash
# Generate .envrc
rsenv envrc production.env

# Allow direnv
direnv allow
```

See [direnv Integration](direnv-Integration) for details.

### With Docker

Build environment for Docker containers:

```bash
rsenv build production.env > .env
docker-compose up
```

### With CI/CD

Build environments in CI pipelines:

```bash
# In your CI script
rsenv build ci.env > .env
source .env
./run-tests.sh
```

## Advanced Usage

### Building with Variable Expansion

When parent paths use variables:

```bash
# production.env
# rsenv: $CONFIG_HOME/base.env

export ENVIRONMENT=production
```

Build with the variable set:

```bash
CONFIG_HOME=/etc/myapp rsenv build production.env
```

### Building Specific Branches

Use `branches` to identify chains, then build specific ones:

```bash
# See all branches
rsenv branches environments/

# Build specific branch
rsenv build environments/complex/level4.env
```

See [Viewing Hierarchies](Viewing-Hierarchies) for visualization commands.

## Example Files

The `doc/example-walkthrough/` directory contains a complete working example:

```bash
# Navigate to example
cd doc/example-walkthrough/

# Build production
rsenv build production.env

# Build dev (standalone)
rsenv build dev.env

# View structure
rsenv tree .
```

## Performance Considerations

- **File caching**: rs-env reads files once during build
- **Variable merging**: O(n) complexity where n = total variables
- **Path resolution**: Canonical paths computed once per file

For large hierarchies (100+ files), build times are typically <100ms.

## Next Steps

- **[Viewing Hierarchies](Viewing-Hierarchies)** - Visualize your environment trees
- **[Interactive Selection](Interactive-Selection)** - Quick selection with fuzzy finder
- **[File Format](File-Format)** - Detailed .env syntax
- **[direnv Integration](direnv-Integration)** - Automatic environment loading
