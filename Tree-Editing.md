# Tree Editing

The `tree-edit` command opens all files in a hierarchy side-by-side for efficient editing.

## The `tree-edit` Command

Edit entire environment hierarchies in your editor:

```bash
rsenv tree-edit <directory>
```

### Demo

<a href="https://asciinema.org/a/605950?autoplay=1&speed=1.5" target="_blank"><img src="https://asciinema.org/a/605950.svg" /></a>

### What It Does

1. **Discovers** all `.env` files in the directory
2. **Builds** the hierarchy tree
3. **Opens** all files simultaneously in your editor
4. **Arranges** files hierarchically (parent-to-child)

### Usage

```bash
# Edit hierarchy in current directory
rsenv tree-edit .

# Edit specific directory
rsenv tree-edit environments/

# With specific editor
EDITOR=vim rsenv tree-edit .
```

## Side-by-Side Editing

The files are opened in split windows (for supported editors).

### Example Layout (Vim)

```
┌─────────────────┬─────────────────┬─────────────────┐
│   base.env      │   cloud.env     │ production.env  │
│                 │                 │                 │
│ export DB=local │ export DB=cloud │ export DB=prod  │
│ export LOG=info │ export LOG=warn │ export LOG=err  │
└─────────────────┴─────────────────┴─────────────────┘
```

This layout shows the hierarchy **left-to-right**, making it easy to:
- **See inheritance** at a glance
- **Compare values** across environments
- **Understand overrides** visually
- **Edit consistently** across the chain

## Editor Support

### Vim/Neovim

Opens files in vertical splits:

```bash
EDITOR=vim rsenv tree-edit .
```

**Vim commands**:
- `Ctrl+W h/l` - Move between splits
- `:wall` - Save all files
- `:qall` - Close all files

### VS Code

Opens all files as tabs:

```bash
EDITOR=code rsenv tree-edit .
```

Files appear in the order: parent → child

### Other Editors

Most editors receive all file paths as arguments:

```bash
EDITOR=emacs rsenv tree-edit .
EDITOR=sublime rsenv tree-edit .
```

## Use Cases

### Refactoring Hierarchies

**Scenario**: Move a variable from child to parent

```bash
# Before refactoring
rsenv tree-edit environments/

# In the editor:
# 1. See "DATABASE_PORT=5432" duplicated in all files
# 2. Move to base.env (leftmost)
# 3. Remove from child files
# 4. Save all

# Verify
rsenv build production.env | grep DATABASE_PORT
```

### Consistency Checks

**Scenario**: Ensure naming consistency across hierarchy

```bash
rsenv tree-edit .

# Visually scan all files for:
# - Naming patterns (AWS_* prefix, etc.)
# - Duplicated values that could be inherited
# - Missing variables in children
```

### Learning Hierarchies

**Scenario**: Understand an unfamiliar project

```bash
# First, see the structure
rsenv tree .

# Then, open all files to understand relationships
rsenv tree-edit .

# Review parent-to-child progression
```

## Workflow Example

### Complete Refactoring Session

```bash
# 1. View the hierarchy
rsenv tree environments/

# Output:
# base.env
#   └── cloud.env
#        └── production.env

# 2. Open all files
rsenv tree-edit environments/

# 3. Make changes in editor:
#    - Move common vars to base.env
#    - Remove duplication from child files
#    - Add production-specific values

# 4. Save and exit

# 5. Verify changes
rsenv files production.env
rsenv build production.env

# 6. Test the environment
source <(rsenv build production.env)
echo $DATABASE_HOST
```

## Advanced Usage

### Editing Specific Branches

Edit only a specific hierarchy branch:

```bash
# First, identify the branch
rsenv files production.env

# Output:
# base.env
# cloud.env
# production.env

# Edit just this chain
vim $(rsenv files production.env)
```

### Combining with Search

Find and edit specific patterns:

```bash
# Find all production environments
PROD_ENVS=$(find . -name "*prod*.env")

# Edit them all
vim $PROD_ENVS
```

### Custom Editor Layouts

**tmux integration**:
```bash
#!/bin/bash
# Open hierarchy in tmux splits
files=$(rsenv files production.env)
tmux new-window -n "env-edit"
for file in $files; do
  tmux split-window -h "vim $file"
  tmux select-layout even-horizontal
done
```

## Troubleshooting

### Too Many Files Open

**Issue**: Editor complains about too many files

**Solutions**:
```bash
# Limit to specific branch
vim $(rsenv files production.env)

# Or edit one at a time
rsenv edit .
```

### Files Not Arranged Properly

**Issue**: Files open in wrong order

**Explanation**: Some editors don't preserve argument order. Files are passed in parent-to-child order, but editor behavior varies.

**Workarounds**:
```bash
# For Vim: Force vertical splits
vim -O $(rsenv files production.env)

# For VS Code: Manual arrangement
code $(rsenv files production.env)
# Then arrange tabs manually
```

### Editor Not Opening

**Issue**: `tree-edit` fails to open editor

**Solutions**:
```bash
# Check EDITOR is set
echo $EDITOR

# Set if missing
export EDITOR=vim

# Verify editor works
which vim
```

## Tips & Tricks

### Quick Navigation

**In Vim**:
```vim
" Jump between splits
nnoremap <C-h> <C-w>h
nnoremap <C-l> <C-w>l

" Save all
:wall

" Close all
:qall
```

### Diff Between Files

Compare parent and child:

```bash
# In Vim, with files open
:windo diffthis   " Enable diff mode
:windo diffoff    " Disable diff mode
```

### Mass Editing

Use editor macros for repeated changes:

```vim
" In Vim: record macro to update all files
qa                " Start recording to register 'a'
" Make your changes
q                 " Stop recording
:bufdo normal @a  " Apply to all buffers
:wall             " Save all
```

### Validation After Editing

Always verify after major changes:

```bash
# Edit
rsenv tree-edit .

# Validate
rsenv tree .                    # Check structure unchanged
rsenv build production.env      # Check builds successfully
source <(rsenv build production.env)  # Test loading
```

## Best Practices

1. **View tree first**: Run `rsenv tree .` before editing to understand structure
2. **Edit hierarchically**: Make changes from parent to child
3. **Save frequently**: Use `:wall` or equivalent to save all files
4. **Verify after editing**: Always run `rsenv build` to test
5. **Use version control**: Commit before major refactoring

## Next Steps

- **[Interactive Selection](Interactive-Selection)** - Quick selection and editing
- **[Building Environments](Building-Environments)** - Compile and test your changes
- **[Managing Links](Managing-Links)** - Programmatic link management
- **[Complex Hierarchies](Complex-Hierarchies)** - Advanced patterns
