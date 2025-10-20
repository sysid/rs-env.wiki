# Complex Hierarchies

Advanced patterns for managing complex environment structures.

## Multiple Parents (DAG)

Files can inherit from multiple parents:

```bash
# production.env
# rsenv: base.env shared.env

export ENVIRONMENT=production
```

### Resolution Order

Parents are processed **left-to-right**:

1. Load `base.env`
2. Load `shared.env` (overrides any conflicts from base.env)
3. Load `production.env` (overrides both parents)

### Example

**base.env**:
```bash
export DATABASE_HOST=localhost
export LOG_LEVEL=info
export APP_NAME=my-app
```

**shared.env**:
```bash
export LOG_LEVEL=warn  # Overrides base.env
export CACHE_ENABLED=true
```

**production.env**:
```bash
# rsenv: base.env shared.env
export LOG_LEVEL=error  # Overrides both parents
export ENVIRONMENT=production
```

**Result** when building `production.env`:
```bash
export APP_NAME=my-app          # from base.env
export DATABASE_HOST=localhost  # from base.env
export LOG_LEVEL=error          # from production.env (last wins)
export CACHE_ENABLED=true       # from shared.env
export ENVIRONMENT=production   # from production.env
```

## Diamond Dependencies

Complex inheritance patterns:

```
    base.env
    /      \
cloud.env  security.env
    \      /
  production.env
```

**Setup**:
```bash
# base.env
export APP_NAME=my-app

# cloud.env
# rsenv: base.env
export CLOUD_PROVIDER=aws

# security.env
# rsenv: base.env
export TLS_ENABLED=true

# production.env
# rsenv: cloud.env security.env
export ENVIRONMENT=production
```

**Resolution**:
1. `cloud.env` chain: base.env → cloud.env
2. `security.env` chain: base.env → security.env
3. Merge at production.env

## Deep Hierarchies

Multiple levels of inheritance:

```
global.env
  └── regional.env
       └── cloud.env
            └── production.env
                 └── production-us-east-1.env
```

**Best Practices**:
- **Keep depth reasonable**: 3-5 levels maximum
- **Use meaningful names**: Each level should represent a concept
- **Avoid over-abstraction**: Don't create levels just for one variable

## Mixing Patterns

Combine multiple inheritance with deep hierarchies:

```
         global.env
         /        \
    cloud.env    security.env
         \        /
      production.env
            |
   production-region-a.env
```

## Debugging Complex Hierarchies

### View the Full Chain

```bash
# See all files in order
rsenv files production.env

# See the tree structure
rsenv tree .

# See all branches
rsenv branches .
```

### Debug Build Process

Use verbose mode:

```bash
rsenv -d build production.env   # Basic debug
rsenv -dd build production.env  # More detailed
rsenv -ddd build production.env # Very detailed
```

### Trace Variable Origin

Find where a variable is defined:

```bash
# Build with debug and grep for the variable
rsenv -d build production.env 2>&1 | grep DATABASE_HOST
```

### Validate Structure

```bash
# Check for circular dependencies
rsenv tree .

# Check all branches resolve
rsenv branches .

# Build all leaves
for env in $(rsenv leaves .); do
  rsenv build "$env" > /dev/null || echo "Failed: $env"
done
```

## Common Patterns

### Environment Matrix

Base + environment + region:

```
base.env
  ├── development.env
  ├── staging.env
  └── production.env
       ├── production-us-east-1.env
       ├── production-us-west-2.env
       └── production-eu-west-1.env
```

### Feature Flags

Base + features:

```
base.env
  ├── feature-auth.env
  ├── feature-cache.env
  └── all-features.env (inherits from both)
```

**all-features.env**:
```bash
# rsenv: base.env feature-auth.env feature-cache.env
```

### Service-Specific

Base + service:

```
base.env
shared/
  ├── database.env (rsenv: base.env)
  ├── redis.env (rsenv: base.env)
  └── api.env (rsenv: base.env)
services/
  ├── service-a.env (rsenv: ../shared/database.env ../shared/api.env)
  └── service-b.env (rsenv: ../shared/redis.env ../shared/api.env)
```

## Performance Considerations

### File Count

rs-env handles large hierarchies efficiently:
- **<100 files**: Instant (<10ms)
- **100-1000 files**: Very fast (<100ms)
- **>1000 files**: Fast (<1s)

### Deep Hierarchies

Depth has minimal impact:
- **3 levels**: ~5ms overhead
- **10 levels**: ~20ms overhead
- **20+ levels**: Consider refactoring for maintainability

### Caching

rs-env reads files once per build:
- Files are cached in memory during build
- Repeated builds of the same file are fast
- No persistent cache needed

## Error Handling

### Circular Dependencies

**Example**:
```bash
# a.env
# rsenv: b.env

# b.env
# rsenv: a.env
```

**Error**:
```
Error: Circular dependency detected: a.env → b.env → a.env
```

**Solution**: Remove the circular reference.

### Missing Parent

**Example**:
```bash
# production.env
# rsenv: missing.env
```

**Error**:
```
Error: Failed to read parent file: missing.env
```

**Solutions**:
1. Create the missing file
2. Fix the path in the rsenv comment
3. Remove the rsenv comment if not needed

### Conflicting Variables

Not an error, but worth noting:

```bash
# parent.env
export LOG_LEVEL=info

# child.env
# rsenv: parent.env
export LOG_LEVEL=warn
```

**Behavior**: Child wins (LOG_LEVEL=warn). This is intentional.

## Testing Complex Hierarchies

### Validate All Leaves

```bash
#!/bin/bash
# test-all-envs.sh

echo "Testing all leaf environments..."
for env in $(rsenv leaves .); do
  echo -n "Testing $env... "
  if rsenv build "$env" > /dev/null 2>&1; then
    echo "✓"
  else
    echo "✗"
    rsenv build "$env" 2>&1 | tail -5
  fi
done
```

### Compare Environments

```bash
# Compare two environments
diff <(rsenv build staging.env) <(rsenv build production.env)
```

### Verify Expected Variables

```bash
# Check production has required variables
required_vars="DATABASE_HOST API_KEY LOG_LEVEL"
env_output=$(rsenv build production.env)

for var in $required_vars; do
  if echo "$env_output" | grep -q "export $var="; then
    echo "✓ $var"
  else
    echo "✗ $var missing!"
  fi
done
```

## Best Practices

1. **Document the structure**: Keep a diagram or README
2. **Limit depth**: 3-5 levels maximum
3. **Use meaningful names**: Each file should represent a clear concept
4. **Test all leaves**: Ensure all complete environments build
5. **Version control**: Track hierarchy changes with git
6. **Avoid duplication**: Use inheritance instead of copying
7. **Keep it simple**: Complex doesn't mean complicated

## Tools for Visualization

### Generate Tree Diagram

```bash
# Text-based tree
rsenv tree . > hierarchy.txt

# Graphviz (if you have dot installed)
rsenv tree . | graph-easy --as=boxart
```

### Export to JSON

```bash
# Custom script to export structure
#!/bin/bash
for env in $(rsenv leaves .); do
  echo "\"$env\": ["
  rsenv files "$env" | sed 's/^/  "/' | sed 's/$/",/'
  echo "],"
done
```

## Next Steps

- **[Building Environments](Building-Environments)** - Understanding the build process
- **[Viewing Hierarchies](Viewing-Hierarchies)** - Visualization commands
- **[Managing Links](Managing-Links)** - Programmatic linking
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
