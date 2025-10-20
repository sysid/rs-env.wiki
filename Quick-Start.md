# Quick Start

Get productive with rs-env in 5 minutes by creating a simple hierarchical environment setup.

## Prerequisites

Make sure rs-env is installed. See [Installation](Installation) if you haven't installed it yet.

```bash
# Verify installation
rsenv --version
```

## Example Scenario

We'll create a cloud application configuration with three environments:
- **base.env** - Shared configuration
- **cloud.env** - Cloud-specific settings (inherits from base)
- **production.env** - Production settings (inherits from cloud)

## Step 1: Create Base Configuration

Create a file called `base.env` with shared defaults:

```bash
# base.env
export DATABASE_HOST=localhost
export DATABASE_PORT=5432
export LOG_LEVEL=info
export APP_NAME=my-cloud-app
```

## Step 2: Create Cloud Configuration

Create `cloud.env` that inherits from `base.env` and overrides some values:

```bash
# cloud.env
# rsenv: base.env

# Cloud-specific configuration
export DATABASE_HOST=db.cloud.internal
export LOG_LEVEL=warn
export CLOUD_PROVIDER=aws
export REGION=us-east-1
```

**Key Point**: The `# rsenv: base.env` comment links this file to its parent.

## Step 3: Create Production Configuration

Create `production.env` that inherits from `cloud.env`:

```bash
# production.env
# rsenv: cloud.env

# Production-specific configuration
export DATABASE_HOST=prod-db.cloud.internal
export LOG_LEVEL=error
export ENVIRONMENT=production
export API_KEY=prod-secret-key-12345
export REGION=us-east-1
export ENABLE_MONITORING=true
```

## Step 4: Build and Use

Now build the complete production environment:

```bash
# Build production environment
rsenv build production.env
```

**Output**:
```bash
export DATABASE_HOST=prod-db.cloud.internal  # from production.env (overrides cloud → base)
export DATABASE_PORT=5432                     # from base.env (inherited)
export LOG_LEVEL=error                        # from production.env (overrides cloud → base)
export APP_NAME=my-cloud-app                  # from base.env (inherited)
export CLOUD_PROVIDER=aws                     # from cloud.env (inherited)
export REGION=us-east-1                       # from production.env (overrides cloud)
export ENVIRONMENT=production                 # from production.env (new)
export API_KEY=prod-secret-key-12345         # from production.env (new)
export ENABLE_MONITORING=true                # from production.env (new)
```

## Step 5: Load Into Your Shell

Source the environment into your current shell:

```bash
source <(rsenv build production.env)

# Verify
echo $DATABASE_HOST  # prod-db.cloud.internal
echo $LOG_LEVEL      # error
```

## Understanding What Happened

The hierarchy looks like this:

```
base.env (4 variables)
  └── cloud.env (overrides 2, adds 2)
       └── production.env (overrides 3, adds 3)
```

Variables are resolved using **child-wins override logic**:
1. Start with base.env variables
2. Override with cloud.env variables (DATABASE_HOST, LOG_LEVEL)
3. Override with production.env variables (DATABASE_HOST, LOG_LEVEL, REGION)
4. All child variables are added

## Visualizing the Hierarchy

```bash
# View the tree structure
rsenv tree .

# List all files in the hierarchy
rsenv files production.env

# See all environment chains
rsenv branches .
```

## Next Steps

- **[Building Environments](Building-Environments)** - Learn more about the `build` command
- **[Viewing Hierarchies](Viewing-Hierarchies)** - Explore visualization commands
- **[Core Concepts](Core-Concepts)** - Understand the hierarchy model in depth
- **[Interactive Selection](Interactive-Selection)** - Use fuzzy finder for quick selection

## Complete Example

The complete example used in this guide is available in the rs-env repository:
- Location: `doc/example-walkthrough/`
- Files: base.env, cloud.env, production.env, dev.env
- README: Detailed explanation of the structure
