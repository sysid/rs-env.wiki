# Shell Completion

rs-env provides command completion for bash, zsh, fish, and PowerShell.

## Generating Completion Scripts

Use the `--generate` flag to create completion scripts:

```bash
rsenv --generate <shell>
```

## Bash

### Installation

```bash
# Generate completion script
rsenv --generate bash > ~/.bash_completion.d/rsenv

# Or system-wide (requires sudo)
sudo rsenv --generate bash > /etc/bash_completion.d/rsenv
```

### Activate

```bash
# Reload bash or source manually
source ~/.bash_completion.d/rsenv

# Or restart your terminal
```

### Usage

```bash
rsenv <TAB>          # Show all commands
rsenv b<TAB>         # Complete to 'build'
rsenv build <TAB>    # Show .env files
```

## Zsh

### Installation

```bash
# Create completions directory if it doesn't exist
mkdir -p ~/.zsh/completions

# Generate completion script
rsenv --generate zsh > ~/.zsh/completions/_rsenv
```

### Configuration

Add to your `~/.zshrc`:

```bash
# Add completion directory to fpath
fpath=(~/.zsh/completions $fpath)

# Initialize completion system
autoload -Uz compinit && compinit
```

### Activate

```bash
# Reload zsh
exec zsh

# Or source .zshrc
source ~/.zshrc
```

### Usage

```bash
rsenv <TAB>          # Show all commands
rsenv bui<TAB>       # Complete to 'build'
rsenv build <TAB>    # Show .env files
```

## Fish

### Installation

```bash
# Generate completion script
rsenv --generate fish > ~/.config/fish/completions/rsenv.fish
```

### Activate

Completions are automatically loaded in fish. Restart fish:

```bash
exec fish
```

### Usage

```fish
rsenv <TAB>          # Show all commands
rsenv b<TAB>         # Complete to 'build'
rsenv build <TAB>    # Show .env files
```

## PowerShell

### Installation

```powershell
# Generate completion script
rsenv --generate powershell > rsenv.ps1

# Move to profile directory
Move-Item rsenv.ps1 $PROFILE\..\Completions\
```

### Configuration

Add to your PowerShell profile:

```powershell
# Load rsenv completion
. $PROFILE\..\Completions\rsenv.ps1
```

### Activate

```powershell
# Reload profile
. $PROFILE
```

## Features

All completion scripts provide:

### Command Completion

```bash
rsenv b<TAB>    → rsenv build
rsenv s<TAB>    → rsenv select
rsenv t<TAB>    → rsenv tree
```

### File Completion

```bash
rsenv build <TAB>      → Shows .env files
rsenv select <TAB>     → Shows directories
rsenv envrc <TAB>      → Shows .env files
```

### Option Completion

```bash
rsenv --<TAB>          → Shows global options
rsenv -<TAB>           → Shows short options
rsenv build --<TAB>    → Shows command-specific options
```

## Troubleshooting

### Completion Not Working

**Bash**:
```bash
# Check if completion is loaded
complete -p rsenv

# Manually reload
source ~/.bash_completion.d/rsenv

# Check bash-completion is installed
dpkg -l | grep bash-completion  # Debian/Ubuntu
brew list | grep bash-completion  # macOS
```

**Zsh**:
```bash
# Check fpath includes completion directory
echo $fpath | grep .zsh/completions

# Rebuild completion cache
rm -f ~/.zcompdump && compinit

# Check completion function exists
which _rsenv
```

**Fish**:
```fish
# Check completion file exists
ls ~/.config/fish/completions/rsenv.fish

# Reload completions
fish_update_completions
```

### Completions Out of Date

**Issue**: New commands don't appear in completion

**Solution**: Regenerate completion scripts

```bash
# For bash
rsenv --generate bash > ~/.bash_completion.d/rsenv
source ~/.bash_completion.d/rsenv

# For zsh
rsenv --generate zsh > ~/.zsh/completions/_rsenv
rm -f ~/.zcompdump && compinit

# For fish
rsenv --generate fish > ~/.config/fish/completions/rsenv.fish
exec fish
```

### Permission Denied

**Issue**: Can't write to completion directory

**Solution**: Use user-local directories

```bash
# Bash - use user directory
mkdir -p ~/.bash_completion.d
rsenv --generate bash > ~/.bash_completion.d/rsenv

# Zsh - use user directory (already shown above)
mkdir -p ~/.zsh/completions

# System-wide requires sudo
sudo rsenv --generate bash > /etc/bash_completion.d/rsenv
```

## Advanced Configuration

### Custom Completion Directory (Zsh)

```bash
# In ~/.zshrc
# Use custom directory
fpath=(~/my-completions $fpath)
autoload -Uz compinit && compinit

# Generate to custom location
rsenv --generate zsh > ~/my-completions/_rsenv
```

### Lazy Loading (Zsh)

Speed up shell startup by lazy-loading completions:

```bash
# In ~/.zshrc
# Only load when first used
autoload -Uz compinit
compinit -C  # Skip verification for speed

# Or use zinit/zplug for lazy loading
```

### Oh-My-Zsh Integration

```bash
# Create custom plugin
mkdir -p ~/.oh-my-zsh/custom/plugins/rsenv

# Generate completion
rsenv --generate zsh > ~/.oh-my-zsh/custom/plugins/rsenv/_rsenv

# In ~/.zshrc
plugins=(... rsenv)
```

## Next Steps

- **[Installation](Installation)** - Installing rs-env
- **[Quick Start](Quick-Start)** - Getting started guide
- **[Command Reference](Command-Reference)** - Full command documentation
