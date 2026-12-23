<img src="https://raw.githubusercontent.com/sysid/rs-env/main/doc/logo.png" alt="rsenv logo" width="240">

# Your private layer on top of any git repo

Some files belong to your work on a project but not in its repo: your variant of `compose.yml`, your
notes, your `.env`. rsenv keeps them in a **vault** outside the repo, lays them over your working
directory while you work, and backs them up in a private git repo with the secrets encrypted.

![The working directory combines the team's files from the repo with your files from the vault](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/overview.svg)

| You want to | Use | Page |
|---|---|---|
| work with your own version of a committed file, or add your own files | **swap** | [Swap](File-Swapping) |
| keep a secret on disk but out of the repo | **guard** | [Guard](Guarding-Secrets) |
| stop copying variables between env files | **env** | [Env files](Environment-Variables) |
| have all of it versioned, encrypted and on your next machine | **vault commit** | [Backup](Backup-and-Recovery) |

rsenv is opinionated: it is built on [direnv](https://direnv.net), and the project's `.envrc` becomes
a symlink into the vault. [How It Works](Core-Concepts) explains that choice and the others.

## Where to start

1. **[Getting Started](Getting-Started)**: ten minutes, one project, from install to encrypted backup.
2. **[How It Works](Core-Concepts)**: the vault, the direnv link, and when to swap or guard.
3. Then the page for the feature you use. Most days that is [Swap](File-Swapping).
