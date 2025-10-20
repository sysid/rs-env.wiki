# Managing Links

The `link` command creates parent-child relationships between environment files programmatically.

## The `link` Command

Add `# rsenv:` comments to files automatically:

```bash
rsenv link <parent> <child1> [child2 ...]
```

## Basic Usage

### Link Single Child to Parent

```bash
rsenv link base.env production.env
```

**Result**: Adds `# rsenv: base.env` to `production.env`

### Link Multiple Children

```bash
rsenv link base.env staging.env production.env development.env
```

**Result**: All three children now inherit from `base.env`

## Use Cases

### Initialize New Project

Create environment hierarchy from scratch:

```bash
# Create base files
touch base.env cloud.env production.env

# Add some variables
echo "export LOG_LEVEL=info" > base.env
echo "export DATABASE_HOST=localhost" >> base.env

# Link them
rsenv link base.env cloud.env
rsenv link cloud.env production.env

# Verify structure
rsenv tree .
# Output:
# base.env
#   └── cloud.env
#        └── production.env
```

### Refactor Existing Hierarchy

Change parent relationships:

```bash
# Current: production.env → old-base.env
# Desired: production.env → new-base.env

# Remove old link
sed -i '/# rsenv: old-base.env/d' production.env

# Add new link
rsenv link new-base.env production.env
```

### Batch Link Files

Link many files at once:

```bash
# Link all prod-* files to prod-base.env
rsenv link prod-base.env prod-*.env

# Link all environments in a directory
rsenv link base.env environments/*.env
```

## How It Works

### Comment Insertion

The `link` command:
1. **Checks** if `# rsenv:` comment already exists
2. **Prepends** the comment to the top of the file if missing
3. **Preserves** existing content

### Example

**Before** (`production.env`):
```bash
export DATABASE_HOST=prod-db.example.com
export LOG_LEVEL=error
```

**After** running `rsenv link base.env production.env`:
```bash
# rsenv: base.env
export DATABASE_HOST=prod-db.example.com
export LOG_LEVEL=error
```

### Multiple Parents

Link to multiple parents:

```bash
rsenv link base.env production.env
rsenv link shared.env production.env
```

**Result** (`production.env`):
```bash
# rsenv: base.env shared.env
export DATABASE_HOST=prod-db.example.com
```

## Advanced Usage

### Relative Paths

Link using relative paths:

```bash
# From production/ directory
cd production/
rsenv link ../base.env production.env

# Result: # rsenv: ../base.env
```

### Absolute Paths

Use absolute paths for clarity:

```bash
rsenv link /etc/myapp/base.env /etc/myapp/production.env
```

### Environment Variable Paths

Link with variable expansion:

```bash
rsenv link '$HOME/config/base.env' production.env

# Result: # rsenv: $HOME/config/base.env
```

Note: Use single quotes to prevent shell expansion.

## Scripted Workflows

### Bulk Initialization

```bash
#!/bin/bash
# init-envs.sh

BASE="base.env"
ENVIRONMENTS="development staging production"

# Create base
cat > $BASE <<EOF
export APP_NAME=my-app
export LOG_LEVEL=info
export DATABASE_PORT=5432
EOF

# Create and link children
for env in $ENVIRONMENTS; do
  # Create file
  cat > "${env}.env" <<EOF
export ENVIRONMENT=$env
EOF

  # Link to base
  rsenv link $BASE "${env}.env"
done

# Verify
rsenv tree .
```

### Dynamic Hierarchy Creation

```bash
#!/bin/bash
# create-hierarchy.sh

# Read structure from file
# Format: child parent
while IFS=' ' read -r child parent; do
  touch "$child"
  rsenv link "$parent" "$child"
done < hierarchy.txt

# hierarchy.txt:
# cloud.env base.env
# production.env cloud.env
# staging.env cloud.env
```

## Verification

### Check Links Were Created

```bash
# Link files
rsenv link base.env production.env

# Verify with tree
rsenv tree .

# Verify with files
rsenv files production.env

# Verify by reading the file
head -n 1 production.env
```

### Validate Hierarchy

```bash
# After linking, test the build
rsenv build production.env

# Check for errors
rsenv -d build production.env 2>&1 | grep -i error
```

## Troubleshooting

### Link Not Created

**Issue**: `rsenv link` completes but comment not added

**Solutions**:
```bash
# Check file permissions
ls -la production.env

# Check file isn't read-only
chmod u+w production.env

# Try again
rsenv link base.env production.env
```

### Wrong Path in Comment

**Issue**: Comment has incorrect path

**Solution**: Remove and re-link

```bash
# Remove incorrect link
sed -i '/# rsenv:/d' production.env

# Add correct link
rsenv link correct-base.env production.env
```

### Duplicate Comments

**Issue**: Multiple `# rsenv:` comments

**Solution**: Clean and re-link

```bash
# Remove all rsenv comments
sed -i '/# rsenv:/d' production.env

# Re-link correctly
rsenv link base.env production.env
```

## Best Practices

1. **Link before adding content**: Create hierarchy first, then populate files
2. **Use consistent paths**: Stick to relative or absolute, don't mix
3. **Document the structure**: Keep a diagram or README of your hierarchy
4. **Version control**: Commit after linking to track hierarchy changes
5. **Verify after linking**: Always run `rsenv tree` to confirm structure

## Alternatives to `link`

### Manual Editing

Sometimes manual editing is clearer:

```bash
# Just edit the file directly
vim production.env

# Add at top:
# rsenv: base.env
```

### Template Files

Use templates with pre-defined links:

```bash
# template-production.env
# rsenv: base.env

export ENVIRONMENT=production
# Add your variables here
```

Copy and customize:
```bash
cp template-production.env production.env
vim production.env
```

## Next Steps

- **[Complex Hierarchies](Complex-Hierarchies)** - Advanced patterns and debugging
- **[File Format](File-Format)** - Understanding rsenv comment syntax
- **[Building Environments](Building-Environments)** - Using linked files
