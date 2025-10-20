# Installation

Install rs-env on your system using one of the methods below.

## From crates.io (Recommended)

The easiest way to install rs-env is via cargo:

```bash
cargo install rs-env
```

This will download, compile, and install the latest stable version.

### Verify Installation

```bash
rsenv --version
```

## From Source

Build and install from the latest source code:

```bash
# Clone the repository
git clone https://github.com/sysid/rs-env
cd rs-env/rsenv

# Build and install
cargo install --path .
```

### Development Build

For development work with debug symbols:

```bash
cd rs-env/rsenv
cargo build --release

# Binary will be at: target/release/rsenv
```

## Requirements

- **Rust**: 1.70 or later
- **Cargo**: Comes with Rust installation

Install Rust via [rustup](https://rustup.rs/):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Shell Completion (Optional)

Generate completion scripts for your shell:

### Bash

```bash
rsenv --generate bash > ~/.bash_completion.d/rsenv
```

### Zsh

```bash
rsenv --generate zsh > ~/.zsh/completions/_rsenv
# Add to .zshrc if needed:
fpath=(~/.zsh/completions $fpath)
```

### Fish

```bash
rsenv --generate fish > ~/.config/fish/completions/rsenv.fish
```

### PowerShell

```powershell
rsenv --generate powershell > rsenv.ps1
```

See [Shell Completion](Shell-Completion) for more details.

## Troubleshooting

### Command Not Found

If `rsenv` is not found after installation:

1. **Check cargo bin directory is in PATH**:
   ```bash
   echo $PATH | grep -o "$HOME/.cargo/bin"
   ```

2. **Add to PATH** if missing (add to your shell rc file):
   ```bash
   export PATH="$HOME/.cargo/bin:$PATH"
   ```

3. **Restart your shell** or source your rc file:
   ```bash
   source ~/.bashrc  # or ~/.zshrc
   ```

### Compilation Errors

If you encounter compilation errors:

1. **Update Rust** to the latest version:
   ```bash
   rustup update
   ```

2. **Clean and rebuild**:
   ```bash
   cargo clean
   cargo build --release
   ```

3. **Check Rust version** meets minimum requirement:
   ```bash
   rustc --version  # Should be 1.70+
   ```

### Permission Denied

If you get permission errors during installation:

```bash
# Don't use sudo with cargo install
# Instead, ensure ~/.cargo/bin has proper permissions
chmod -R u+w ~/.cargo
```

## Updating

To update to the latest version:

```bash
# If installed from crates.io
cargo install rs-env --force

# If installed from source
cd rs-env/rsenv
git pull
cargo install --path . --force
```

## Uninstalling

Remove rs-env from your system:

```bash
cargo uninstall rs-env
```

## Next Steps

- **[Quick Start](Quick-Start)** - Get started with your first environment
- **[Core Concepts](Core-Concepts)** - Understand how rs-env works
- **[Shell Completion](Shell-Completion)** - Set up shell completions

## Getting Help

- 📖 [Troubleshooting](Troubleshooting) - Common issues and solutions
- 🐛 [Issue Tracker](https://github.com/sysid/rs-env/issues) - Report bugs
- 💬 [Discussions](https://github.com/sysid/rs-env/discussions) - Ask questions
