# Development

Guide for building, testing, and contributing to rs-env.

## Building from Source

### Prerequisites

- **Rust** 1.70 or later
- **Cargo** (comes with Rust)
- **Git**

Install Rust via [rustup](https://rustup.rs/):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/sysid/rs-env
cd rs-env/rsenv

# Build debug version
cargo build

# Build release version
cargo build --release

# Binary location
# Debug: target/debug/rsenv
# Release: target/release/rsenv
```

### Install Locally

```bash
# Install from local source
cargo install --path .

# Or use Makefile
make install
```

## Project Structure

```
rs-env/
├── rsenv/                  # Main Rust project
│   ├── src/
│   │   ├── main.rs        # CLI entry point
│   │   ├── lib.rs         # Core library
│   │   ├── builder.rs     # Environment building logic
│   │   ├── arena.rs       # Tree data structures
│   │   ├── cli/           # CLI commands
│   │   └── errors.rs      # Error types
│   ├── tests/             # Integration tests
│   │   └── resources/     # Test fixtures
│   └── Cargo.toml         # Rust dependencies
├── doc/                   # Documentation assets
│   ├── example/           # Example environments
│   └── concept.png        # Concept diagram
├── Makefile               # Development tasks
└── README.md              # Project README
```

## Running Tests

### All Tests

Tests must run **single-threaded** to prevent file system conflicts:

```bash
# Using cargo
cd rsenv
cargo test -- --test-threads=1

# Using Makefile
make test
```

### With Debug Output

```bash
RUST_LOG=debug cargo test -- --test-threads=1
```

### Specific Test

```bash
cargo test test_name -- --test-threads=1
```

### Test Organization

- **Unit tests**: In source files (e.g., `src/lib.rs`)
- **Integration tests**: In `tests/` directory
- **Test fixtures**: In `tests/resources/environments/`

### Test Resources

The `tests/resources/environments/` directory contains:
- **Complex hierarchies**: Multi-level inheritance
- **Parallel branches**: Multiple inheritance paths
- **Edge cases**: Circular deps, missing files, etc.

## Development Workflow

### Using Makefile

The Makefile provides convenient development tasks:

```bash
# Run all tests
make test

# Format code
make style

# Lint code
make lint

# Build release
make build

# Clean artifacts
make clean

# Install locally
make install
```

### Manual Workflow

```bash
# 1. Make changes
vim src/lib.rs

# 2. Format code
cargo fmt

# 3. Lint
cargo clippy

# 4. Test
cargo test -- --test-threads=1

# 5. Build
cargo build --release

# 6. Test manually
./target/release/rsenv build test.env
```

## Code Style

### Formatting

Use `rustfmt`:

```bash
cargo fmt
```

Configuration in `rustfmt.toml` (if present).

### Linting

Use `clippy`:

```bash
cargo clippy
```

Fix warnings:

```bash
cargo clippy --fix
```

### Conventions

- **Error handling**: Use `anyhow::Result` with `.context()`
- **Naming**: Snake_case for functions, PascalCase for types
- **Documentation**: Doc comments (`///`) for public APIs
- **Tests**: Use descriptive names like `test_build_with_single_parent`

## Testing Guidelines

### Writing Tests

Use the `rstest` framework for parameterized tests:

```rust
#[rstest]
#[case("simple.env", 3)]
#[case("complex.env", 7)]
fn test_variable_count(#[case] file: &str, #[case] expected: usize) {
    // Test implementation
}
```

### Test Naming

Follow the pattern: `given_<setup>_when_<action>_then_<result>`

Examples:
- `test_given_single_parent_when_building_then_inherits_variables`
- `test_given_circular_dep_when_building_then_returns_error`

### Test Resources

Create test fixtures in `tests/resources/environments/`:

```bash
tests/resources/environments/
├── simple/
│   ├── base.env
│   └── child.env
├── complex/
│   ├── level1.env
│   ├── level2.env
│   └── level3.env
```

Use in tests:

```rust
let path = "tests/resources/environments/simple/child.env";
let result = build_environment(path)?;
```

## Contributing

### Contribution Process

1. **Fork** the repository
2. **Create branch**: `git checkout -b feature/my-feature`
3. **Make changes** following code style
4. **Add tests** for new functionality
5. **Run tests**: `cargo test -- --test-threads=1`
6. **Format**: `cargo fmt`
7. **Lint**: `cargo clippy`
8. **Commit**: `git commit -m "feat: add my feature"`
9. **Push**: `git push origin feature/my-feature`
10. **Create Pull Request** on GitHub

### Commit Message Format

Follow semantic commit conventions:

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `test:` - Test additions/changes
- `refactor:` - Code refactoring
- `chore:` - Maintenance tasks

Examples:
```
feat: add support for multiple parents
fix: resolve circular dependency detection
docs: update README with new examples
test: add tests for environment variable expansion
```

### Pull Request Guidelines

- **Describe the change**: What and why
- **Reference issues**: Fixes #123
- **Include tests**: All new features need tests
- **Update docs**: Update README or wiki if needed
- **Keep focused**: One feature/fix per PR

## Debugging

### Enable Logging

Use `RUST_LOG` environment variable:

```bash
# Basic logging
RUST_LOG=info cargo run -- build production.env

# Debug logging
RUST_LOG=debug cargo run -- build production.env

# Trace logging (very verbose)
RUST_LOG=trace cargo run -- build production.env

# Specific module
RUST_LOG=rs_env::builder=debug cargo run -- build production.env
```

### Using Debugger

With `lldb` (macOS/Linux):

```bash
# Build with debug symbols
cargo build

# Run with debugger
rust-lldb target/debug/rsenv
(lldb) run build production.env
```

With `gdb` (Linux):

```bash
cargo build
rust-gdb target/debug/rsenv
(gdb) run build production.env
```

### Print Debugging

Add temporary debug prints:

```rust
eprintln!("DEBUG: variable = {:?}", variable);
```

Or use `dbg!` macro:

```rust
let result = dbg!(some_function());
```

## Profiling

### Build Time

```bash
time cargo build --release
```

### Runtime Performance

```bash
# Profile a command
time ./target/release/rsenv build production.env

# With multiple runs
for i in {1..100}; do
  ./target/release/rsenv build production.env > /dev/null
done
```

### Memory Usage

Using `valgrind` (Linux):

```bash
valgrind --tool=massif ./target/release/rsenv build production.env
```

## Release Process

### Version Bumping

1. **Update version** in `Cargo.toml`:
   ```toml
   [package]
   version = "X.Y.Z"
   ```

2. **Update CHANGELOG.md** (if present)

3. **Commit**: `git commit -m "chore: bump version to X.Y.Z"`

4. **Tag**: `git tag vX.Y.Z`

5. **Push**: `git push && git push --tags`

### Publishing to crates.io

```bash
# Login (first time)
cargo login

# Publish
cargo publish
```

## Documentation

### Code Documentation

Use doc comments:

```rust
/// Builds an environment from a hierarchy of .env files.
///
/// # Arguments
///
/// * `file_path` - Path to the environment file
///
/// # Returns
///
/// A `Result` containing the built environment or an error
///
/// # Examples
///
/// ```
/// let env = build_environment("production.env")?;
/// ```
pub fn build_environment(file_path: &str) -> Result<Environment> {
    // Implementation
}
```

### Generate Documentation

```bash
cargo doc --open
```

### Wiki Updates

When adding features:
1. Update relevant wiki pages
2. Add examples to documentation
3. Update Command Reference if new commands added

## Common Tasks

### Adding a New Command

1. **Create command module**: `src/cli/my_command.rs`
2. **Implement command logic**
3. **Add to CLI**: Update `src/cli/mod.rs`
4. **Add tests**: `tests/test_my_command.rs`
5. **Update docs**: Wiki + README
6. **Update completions**: Regenerate if needed

### Adding a New Feature

1. **Design the API**: Plan function signatures
2. **Write tests first**: TDD approach
3. **Implement feature**: Make tests pass
4. **Add integration tests**: End-to-end scenarios
5. **Document**: Update wiki pages
6. **Update examples**: Add to `doc/example/`

### Fixing a Bug

1. **Write failing test**: Reproduce the bug
2. **Fix the bug**: Make test pass
3. **Add regression test**: Ensure it doesn't come back
4. **Update docs**: If behavior changed

## Useful Resources

- **Rust Book**: https://doc.rust-lang.org/book/
- **Cargo Book**: https://doc.rust-lang.org/cargo/
- **Rust by Example**: https://doc.rust-lang.org/rust-by-example/
- **Clippy Lints**: https://rust-lang.github.io/rust-clippy/

## Getting Help

- 📖 [Wiki](https://github.com/sysid/rs-env/wiki)
- 💬 [Discussions](https://github.com/sysid/rs-env/discussions)
- 🐛 [Issues](https://github.com/sysid/rs-env/issues)

## Next Steps

- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Command Reference](Command-Reference)** - Full API documentation
- **[Core Concepts](Core-Concepts)** - Understanding the architecture
