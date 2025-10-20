# JetBrains IDEs

Integrate rs-env with JetBrains IDEs (IntelliJ IDEA, PyCharm, WebStorm, etc.) using the [EnvFile plugin](https://plugins.jetbrains.com/plugin/7861-envfile).

## Setup

### 1. Install EnvFile Plugin

1. Open your JetBrains IDE (IntelliJ IDEA, PyCharm, etc.)
2. Go to **Settings/Preferences** → **Plugins**
3. Search for **"EnvFile"**
4. Click **Install**
5. Restart the IDE

### 2. Create Environment Script

Create a script that builds your environment:

```bash
#!/bin/bash
# runenv.sh
rsenv build "${RUN_ENV}.env"
```

Make it executable:
```bash
chmod +x runenv.sh
```

### 3. Configure Run Configuration

1. Open **Run** → **Edit Configurations**
2. Select your run configuration (or create new one)
3. Click the **EnvFile** tab
4. Click **+** to add a file
5. Select **"Enable EnvFile"**
6. Choose **"Process output of the script"**
7. Browse to your `runenv.sh` script

![JetBrains IDE Integration](https://raw.githubusercontent.com/sysid/rs-env/main/doc/jetbrain.png)

### 4. Set Environment Variable

In the same run configuration:
1. Go to **Environment variables**
2. Add: `RUN_ENV=production` (or whichever environment you want)
3. Click **OK**

## Usage

### Run with Different Environments

**For Production**:
1. Edit run configuration
2. Set `RUN_ENV=production`
3. Run

**For Development**:
1. Edit run configuration
2. Set `RUN_ENV=development`
3. Run

**For Staging**:
1. Edit run configuration
2. Set `RUN_ENV=staging`
3. Run

### Multiple Run Configurations

Create separate configurations for each environment:

1. **Run** → **Edit Configurations**
2. **Duplicate** your configuration
3. Name it (e.g., "App - Production", "App - Development")
4. Set different `RUN_ENV` values
5. Quick-switch between environments using the dropdown

## Advanced Setup

### Dynamic Environment Selection

Use a more sophisticated script for environment selection:

```bash
#!/bin/bash
# runenv.sh

# Default to development if RUN_ENV not set
ENV_FILE="${RUN_ENV:-development}.env"

# Check if file exists
if [ ! -f "$ENV_FILE" ]; then
  echo "Error: $ENV_FILE not found" >&2
  exit 1
fi

# Build and output environment
rsenv build "$ENV_FILE"
```

### With Hierarchical Paths

If your environments are in subdirectories:

```bash
#!/bin/bash
# runenv.sh

ENV_DIR="environments"
ENV_FILE="${ENV_DIR}/${RUN_ENV}.env"

if [ ! -f "$ENV_FILE" ]; then
  echo "Error: $ENV_FILE not found" >&2
  exit 1
fi

rsenv build "$ENV_FILE"
```

Then set: `RUN_ENV=production` (not `RUN_ENV=environments/production`)

### Debugging Script

Add debugging to troubleshoot issues:

```bash
#!/bin/bash
# runenv.sh

set -x  # Enable debug output

echo "RUN_ENV: $RUN_ENV" >&2
echo "Building: ${RUN_ENV}.env" >&2

rsenv build "${RUN_ENV}.env"
```

## Troubleshooting

### Variables Not Loading

**Issue**: Application doesn't see environment variables

**Solutions**:

1. **Verify script runs**:
   ```bash
   RUN_ENV=production ./runenv.sh
   ```

2. **Check EnvFile is enabled**:
   - Go to Run Configuration → EnvFile tab
   - Ensure checkbox is checked

3. **Verify RUN_ENV is set**:
   - Go to Run Configuration → Environment variables
   - Check `RUN_ENV` exists and has correct value

4. **Check script output**:
   - The script must output `export VAR=value` lines
   - Test: `./runenv.sh | head`

### Script Permission Denied

**Issue**: `Permission denied: ./runenv.sh`

**Solution**:
```bash
chmod +x runenv.sh
```

### File Not Found

**Issue**: `Error: production.env not found`

**Solutions**:

1. **Check working directory**:
   - Run Configuration → Working directory
   - Should be the project root where `.env` files are

2. **Use absolute paths**:
   ```bash
   #!/bin/bash
   PROJECT_ROOT="$(cd "$(dirname "$0")" && pwd)"
   rsenv build "$PROJECT_ROOT/${RUN_ENV}.env"
   ```

3. **Verify file exists**:
   ```bash
   ls -la production.env
   ```

### EnvFile Plugin Not Working

**Issue**: Plugin doesn't load variables

**Solutions**:

1. **Reinstall plugin**:
   - Settings → Plugins
   - Uninstall EnvFile
   - Restart IDE
   - Reinstall EnvFile
   - Restart IDE again

2. **Check plugin compatibility**:
   - Ensure plugin version matches your IDE version
   - Update IDE if needed

3. **Try different script mode**:
   - Instead of "Process output of the script"
   - Try saving output to file first:
     ```bash
     rsenv build production.env > .env
     ```
   - Then use "Load from file" in EnvFile

## Alternative Approaches

### Using .env Files Directly

Instead of a script, generate `.env` files:

```bash
# Generate .env for each environment
rsenv build production.env > .env.production
rsenv build development.env > .env.development
rsenv build staging.env > .env.staging
```

Then in EnvFile:
1. Add file: `.env.${RUN_ENV}`
2. EnvFile will expand the variable

### Using Makefile

Create a Makefile target:

```makefile
.PHONY: env-production env-development

env-production:
\t@rsenv build production.env

env-development:
\t@rsenv build development.env
```

In the script:
```bash
#!/bin/bash
make env-${RUN_ENV}
```

## IDE-Specific Notes

### IntelliJ IDEA

Works with all run configuration types:
- Application
- Spring Boot
- Gradle
- Maven

### PyCharm

Perfect for Python projects:
```bash
# runenv.sh
rsenv build "${RUN_ENV}.env"
```

Set `RUN_ENV` and run Flask/Django applications.

### WebStorm

Great for Node.js projects:
```bash
# runenv.sh for Node
rsenv build "${RUN_ENV}.env"
```

Run configurations: npm, Node.js, etc.

### GoLand

Use with Go applications:
```bash
# runenv.sh
rsenv build "${RUN_ENV}.env"
```

### Rider

.NET projects:
```bash
# runenv.sh
rsenv build "${RUN_ENV}.env"
```

## Best Practices

1. **Version control the script**: Commit `runenv.sh` so team members can use it
2. **Don't hardcode environments**: Always use `${RUN_ENV}` variable
3. **Document required variables**: Add README explaining which `RUN_ENV` values are valid
4. **Use .gitignore**: Don't commit generated `.env` files
5. **Test the script**: Run `./runenv.sh` manually to verify output

## Example Project Setup

```
project/
├── runenv.sh              # Environment building script
├── environments/
│   ├── base.env          # Base configuration
│   ├── development.env   # Dev environment
│   ├── staging.env       # Staging environment
│   └── production.env    # Prod environment
├── .gitignore            # Ignore generated .env files
└── README.md             # Document RUN_ENV values
```

**README.md**:
```markdown
## Environment Setup

Run configurations use the `RUN_ENV` variable:
- `RUN_ENV=development` - Local development
- `RUN_ENV=staging` - Staging environment
- `RUN_ENV=production` - Production environment

The `runenv.sh` script builds the environment from the hierarchy.
```

## Next Steps

- **[direnv Integration](direnv-Integration)** - Automatic environment loading
- **[Building Environments](Building-Environments)** - Understanding the build process
- **[Interactive Selection](Interactive-Selection)** - Quick environment switching
