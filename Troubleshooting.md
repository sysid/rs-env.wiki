# Troubleshooting

Common issues and solutions when using rs-env.

## Installation Issues

### Command Not Found

**Issue**: `rsenv: command not found`

**Solutions**:

1. **Check cargo bin in PATH**:
   ```bash
   echo $PATH | grep -o "$HOME/.cargo/bin"
   ```

2. **Add to PATH** if missing:
   ```bash
   export PATH="$HOME/.cargo/bin:$PATH"
   ```

   Add to your shell rc file (`~/.bashrc`, `~/.zshrc`):
   ```bash
   echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
   ```

3. **Restart shell**:
   ```bash
   exec $SHELL
   ```

4. **Verify installation**:
   ```bash
   which rsenv
   ls -la ~/.cargo/bin/rsenv
   ```

### Compilation Errors

**Issue**: Build fails during `cargo install rs-env`

**Solutions**:

1. **Update Rust**:
   ```bash
   rustup update
   ```

2. **Check Rust version**:
   ```bash
   rustc --version  # Should be 1.70+
   ```

3. **Clean and retry**:
   ```bash
   cargo clean
   cargo install rs-env
   ```

4. **Install from source** as alternative:
   ```bash
   git clone https://github.com/sysid/rs-env
   cd rs-env/rsenv
   cargo install --path .
   ```

## File Resolution Issues

### Parent File Not Found

**Issue**: `Error: Failed to read parent file: parent.env`

**Solutions**:

1. **Check file exists**:
   ```bash
   ls -la parent.env
   ```

2. **Check path in rsenv comment**:
   ```bash
   head -n 5 child.env | grep rsenv
   ```

3. **Use absolute path**:
   ```bash
   # In child.env
   # rsenv: /full/path/to/parent.env
   ```

4. **Fix relative path**:
   ```bash
   # If parent.env is in parent directory
   # rsenv: ../parent.env
   ```

5. **Debug with verbose mode**:
   ```bash
   rsenv -d build child.env
   ```

### Circular Dependency Detected

**Issue**: `Error: Circular dependency detected: a.env → b.env → a.env`

**Solutions**:

1. **Identify the cycle**:
   ```bash
   rsenv tree .
   ```

2. **Remove circular reference**:
   ```bash
   # In a.env, remove: # rsenv: b.env
   # OR in b.env, remove: # rsenv: a.env
   ```

3. **Restructure hierarchy**:
   ```
   # Instead of:
   a.env → b.env → a.env

   # Use:
   base.env → a.env
   base.env → b.env
   ```

### Environment Variable Not Expanded

**Issue**: Path contains literal `$VAR` instead of expansion

**Solutions**:

1. **Set variable before running**:
   ```bash
   export CONFIG_DIR=/etc/myapp
   rsenv build production.env
   ```

2. **Check variable is exported**:
   ```bash
   echo $CONFIG_DIR
   ```

3. **Use shell default** if variable might not exist:
   ```bash
   # In .env file
   # rsenv: ${CONFIG_DIR:-/etc/default}/base.env
   ```

4. **Debug expansion**:
   ```bash
   rsenv -d build production.env 2>&1 | grep -i expand
   ```

## Build Issues

### Variables Not Appearing

**Issue**: Expected variables missing from build output

**Solutions**:

1. **Check parent chain**:
   ```bash
   rsenv files production.env
   ```

2. **Verify variable exists in parents**:
   ```bash
   grep DATABASE_HOST $(rsenv files production.env)
   ```

3. **Check for typos**:
   ```bash
   # Look for slight variations
   grep -i database $(rsenv files production.env)
   ```

4. **Verify override behavior**:
   ```bash
   # Debug which file provides each variable
   rsenv -d build production.env 2>&1 | grep DATABASE_HOST
   ```

### Variables Have Wrong Values

**Issue**: Variables have unexpected values

**Explanation**: Child values override parents (last defined wins)

**Solutions**:

1. **Trace variable origin**:
   ```bash
   # Find which file sets the variable
   grep "export VAR_NAME=" $(rsenv files production.env)
   ```

2. **Check parent order**:
   ```bash
   # Multiple parents: # rsenv: base.env shared.env
   # shared.env wins over base.env for conflicts
   cat production.env | head -n 1
   ```

3. **Verify hierarchy**:
   ```bash
   rsenv tree .
   ```

### Syntax Errors Ignored

**Issue**: Malformed lines don't cause errors

**Explanation**: rs-env ignores non-`export` lines by design

**Solutions**:

1. **Check line format**:
   ```bash
   # Invalid (ignored)
   VAR=value

   # Valid (included)
   export VAR=value
   ```

2. **Validate syntax**:
   ```bash
   # Check for lines without export
   grep -v "^export" production.env | grep "="
   ```

3. **Use shell to validate**:
   ```bash
   bash -n <(rsenv build production.env)
   ```

## Interactive Command Issues

### Fuzzy Finder Not Working

**Issue**: `select` or `edit` command fails

**Solutions**:

1. **Check TTY support**:
   ```bash
   tty
   # Should output a device path like /dev/pts/0
   ```

2. **Run in terminal** (not in scripts):
   ```bash
   # Won't work:
   echo "" | rsenv select .

   # Will work:
   rsenv select .  # In interactive terminal
   ```

3. **Rebuild with skim support**:
   ```bash
   cd rs-env/rsenv
   cargo build --release --features skim
   cargo install --path .
   ```

### Editor Not Opening

**Issue**: `edit` or `tree-edit` doesn't open editor

**Solutions**:

1. **Set EDITOR variable**:
   ```bash
   export EDITOR=vim
   rsenv edit .
   ```

2. **Verify editor exists**:
   ```bash
   which vim
   which $EDITOR
   ```

3. **Use inline**:
   ```bash
   EDITOR=nano rsenv edit .
   ```

4. **Check editor is executable**:
   ```bash
   ls -la $(which vim)
   ```

## direnv Issues

### .envrc Not Loading

**Issue**: Variables not loaded when entering directory

**Solutions**:

1. **Allow direnv**:
   ```bash
   direnv allow
   ```

2. **Check direnv is installed**:
   ```bash
   which direnv
   direnv version
   ```

3. **Verify shell hook**:
   ```bash
   # Should be in your shell rc file
   grep direnv ~/.bashrc  # or ~/.zshrc
   ```

4. **Reload direnv**:
   ```bash
   direnv reload
   ```

5. **Check .envrc syntax**:
   ```bash
   cat .envrc
   bash -n .envrc
   ```

### Permission Denied

**Issue**: `direnv: error .envrc is blocked`

**Solution**:
```bash
# Review first
cat .envrc

# Allow if safe
direnv allow
```

### Variables Not Updating

**Issue**: Changes to .env files don't appear

**Solutions**:

1. **Regenerate .envrc**:
   ```bash
   rsenv envrc production.env
   direnv allow
   ```

2. **Force reload**:
   ```bash
   direnv reload
   ```

3. **Use select** (does both):
   ```bash
   rsenv select .
   ```

## Performance Issues

### Slow Build Times

**Issue**: `build` command takes too long

**Solutions**:

1. **Check file count**:
   ```bash
   find . -name "*.env" | wc -l
   ```

2. **Limit search scope**:
   ```bash
   # Instead of:
   rsenv build $(find . -name "production.env")

   # Use specific path:
   rsenv build environments/production.env
   ```

3. **Profile with debug**:
   ```bash
   time rsenv -d build production.env
   ```

4. **Check for large files**:
   ```bash
   find . -name "*.env" -exec du -h {} \; | sort -hr | head
   ```

## Debug Techniques

### Enable Debug Logging

```bash
# Basic debug
rsenv -d build production.env

# More verbose
rsenv -dd build production.env

# Very verbose
rsenv -ddd build production.env
```

### Trace Specific Issues

**File resolution**:
```bash
rsenv -d build production.env 2>&1 | grep -i "file"
```

**Variable resolution**:
```bash
rsenv -d build production.env 2>&1 | grep "VAR_NAME"
```

**Parent linking**:
```bash
rsenv -d tree . 2>&1 | grep -i "parent"
```

### Validate Hierarchy

```bash
# Check structure
rsenv tree .

# Verify all files
rsenv files production.env

# Test build
rsenv build production.env > /dev/null && echo "OK" || echo "FAIL"
```

## Getting Help

### Check Version

```bash
rsenv --version
rsenv --info
```

### Search Documentation

- 📖 [Quick Start](Quick-Start)
- 📖 [Core Concepts](Core-Concepts)
- 📖 [Building Environments](Building-Environments)
- 📖 [Command Reference](Command-Reference)

### Report Issues

1. **Gather information**:
   ```bash
   rsenv --version
   rsenv --info
   rsenv -ddd build production.env 2>&1 > debug.log
   ```

2. **Create minimal reproduction**:
   ```bash
   # Simplest .env files that show the issue
   ```

3. **Report at**: https://github.com/sysid/rs-env/issues

### Community Help

- 💬 [GitHub Discussions](https://github.com/sysid/rs-env/discussions)
- 🐛 [Issue Tracker](https://github.com/sysid/rs-env/issues)

## Next Steps

- **[Command Reference](Command-Reference)** - Full command documentation
- **[Development](Development)** - Contributing and building from source
- **[Core Concepts](Core-Concepts)** - Understanding how rs-env works
