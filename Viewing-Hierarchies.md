# Viewing Hierarchies

rs-env provides several commands to visualize and explore environment hierarchies.

## The `tree` Command

Display the hierarchical structure of environment files:

```bash
rsenv tree <directory>
```

### Example Output

```bash
$ rsenv tree doc/example-walkthrough/

base.env
  └── cloud.env
       └── production.env
dev.env (standalone)
```

This shows:
- **Hierarchy relationships**: Parent-child connections via indentation
- **Standalone files**: Files without parents marked as "(standalone)"
- **Leaf nodes**: Files at the end of chains (production.env, dev.env)

### Tree for Specific File

View the tree containing a specific file:

```bash
rsenv tree production.env
```

## The `branches` Command

Show all environment chains as linear paths:

```bash
rsenv branches <directory>
```

### Example Output

```bash
$ rsenv branches doc/example-walkthrough/

base.env → cloud.env → production.env
dev.env
```

This provides:
- **Chain visualization**: Complete path from root to leaf
- **Multiple branches**: Each line is an independent chain
- **Quick overview**: Easier to scan than tree for many branches

### When to Use `branches` vs `tree`

| Use Case | Command |
|----------|---------|
| See overall structure | `tree` |
| Identify leaf chains | `branches` |
| Complex multi-parent DAGs | `branches` |
| Visual hierarchy | `tree` |

## The `leaves` Command

List only the leaf environments (files with no children):

```bash
rsenv leaves <directory>
```

### Example Output

```bash
$ rsenv leaves doc/example-walkthrough/

production.env
dev.env
```

**Why leaves matter**:
- Leaves represent **complete, usable environments**
- They're the files you actually build and deploy
- Parents are just building blocks

### Use Cases

**Find all deployable environments**:
```bash
rsenv leaves environments/
```

**Build all leaf environments**:
```bash
for env in $(rsenv leaves environments/); do
  echo "Building $env..."
  rsenv build "$env" > "built-$env"
done
```

**Interactive selection of leaves only**:
```bash
# Select from leaf environments only
selected=$(rsenv leaves . | fzf)
rsenv build "$selected"
```

## The `files` Command

List all files in a specific environment's hierarchy:

```bash
rsenv files <file>
```

### Example Output

```bash
$ rsenv files production.env

base.env
cloud.env
production.env
```

This shows the **resolution order** used by `build` command.

### Use Cases

**Verify parent chain**:
```bash
# Check what production.env inherits from
rsenv files production.env
```

**Edit all files in hierarchy**:
```bash
# Open all files for editing
vim $(rsenv files production.env)
```

**Track which files affect an environment**:
```bash
# See all dependencies
rsenv files production.env
```

## Complex Hierarchy Examples

### Multi-Level Hierarchy

```
global/
  ├── global.env
  └── cloud.env (parent: global.env)
       ├── staging.env (parent: cloud.env)
       └── production.env (parent: cloud.env)
local.env (standalone)
```

**Commands**:
```bash
# View structure
rsenv tree global/

# Output:
# global.env
#   └── cloud.env
#        ├── staging.env
#        └── production.env

# View all branches
rsenv branches global/

# Output:
# global.env → cloud.env → staging.env
# global.env → cloud.env → production.env

# Find leaves
rsenv leaves global/

# Output:
# staging.env
# production.env
```

### DAG with Multiple Parents

```
base.env
shared.env
production.env (parents: base.env, shared.env)
```

**Commands**:
```bash
# View files
rsenv files production.env

# Output:
# base.env
# shared.env
# production.env

# The tree command shows both parents
rsenv tree .

# Output:
# base.env
#   └── production.env
# shared.env
#   └── production.env
```

## Visualization Tips

### Color Output

Many terminals support colored output for better readability:

```bash
# Tree output with color (if terminal supports it)
rsenv tree . | less -R
```

### Combining Commands

**Find and build all leaves**:
```bash
rsenv leaves . | while read -r env; do
  echo "=== Building $env ==="
  rsenv build "$env"
done
```

**Show tree then select**:
```bash
# First, view the structure
rsenv tree .

# Then interactively select
rsenv select .
```

## Debugging Hierarchies

### Check Parent Linking

Use `-d` for debug output:

```bash
rsenv -d tree .
```

Shows:
- File discovery process
- Parent link resolution
- Environment variable expansion in paths

### Verify Leaf Detection

```bash
# Compare leaves vs all files
echo "All files:"
find . -name "*.env"

echo "Leaves only:"
rsenv leaves .
```

### Trace File Resolution

```bash
# See exactly which files are included
rsenv files production.env

# Build with debug to see variable sources
rsenv -d build production.env
```

## Next Steps

- **[Building Environments](Building-Environments)** - Compile hierarchies into environments
- **[Interactive Selection](Interactive-Selection)** - Quick selection with fuzzy finder
- **[Tree Editing](Tree-Editing)** - Edit hierarchies side-by-side
- **[Complex Hierarchies](Complex-Hierarchies)** - Advanced patterns and debugging
