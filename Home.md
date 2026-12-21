<img src="https://raw.githubusercontent.com/sysid/rs-env/main/doc/logo.png" alt="rsenv logo" width="240">

# rsenv

rsenv keeps what belongs to a project but must not be committed with it (env vars, secrets,
local overrides, notes) in a **vault** outside the repo. The project keeps one `.envrc` symlink
into its vault.

## Read in this order

1. **[Getting Started](Getting-Started)**: install, first vault, ten minutes.
2. **[Core Concepts](Core-Concepts)**: vault, link, guard vs. swap, config layers.
3. The feature you need:

| Page | For |
|---|---|
| [Environment Variables](Environment-Variables) | env files that inherit from each other |
| [Vault Management](Vault-Management) | vault lifecycle, guarding secrets |
| [File Swapping](File-Swapping) | local versions of committed files |
| [Git Worktrees](Git-Worktrees) | using the vault from `git worktree add` checkouts |
| [SOPS Encryption](SOPS-Encryption) | how encryption and `.gitignore` keep secrets out of git; plain directories |
| [Backup and Recovery](Backup-and-Recovery) | the vault repo, restoring old versions |

Reference: [Command Reference](Command-Reference) · [Configuration](Configuration) ·
[Troubleshooting](Troubleshooting) · [Migration](MIGRATION)
