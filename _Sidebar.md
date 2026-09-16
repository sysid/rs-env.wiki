**rsenv Documentation**

<details open>
<summary><b>Getting Started</b></summary>

- [Home](Home)
- <details><summary><a href="Quick-Start">Quick Start</a></summary>

  - [Prerequisites](Quick-Start#prerequisites)
  - [Installation](Quick-Start#installation)
  - [Your First Vault](Quick-Start#your-first-vault)
  - [Set Up Environment Hierarchy](Quick-Start#set-up-environment-hierarchy)
  - [Guard a Sensitive File](Quick-Start#guard-a-sensitive-file)
  - [Interactive Selection](Quick-Start#interactive-selection)
  - [Essential Workflows](Quick-Start#essential-workflows)
  - [Resetting](Quick-Start#resetting)
  - [Common Commands](Quick-Start#common-commands)
  - [Next Steps](Quick-Start#next-steps)
  - [Troubleshooting](Quick-Start#troubleshooting)
  </details>
- <details><summary><a href="Installation">Installation</a></summary>

  - [Requirements](Installation#requirements)
  - [Install rsenv](Installation#install-rsenv)
  - [Install direnv](Installation#install-direnv)
  - [Install SOPS (Optional)](Installation#install-sops-optional)
  - [Shell Completions](Installation#shell-completions)
  - [Initial Configuration](Installation#initial-configuration)
  - [Verify Setup](Installation#verify-setup)
  - [Next Steps](Installation#next-steps)
  </details>
- <details><summary><a href="Core-Concepts">Core Concepts</a></summary>

  - [The Three Problems](Core-Concepts#the-three-problems)
  - [The Vault: A Unified Solution](Core-Concepts#the-vault-a-unified-solution)
  - [Three Capabilities, One Tool](Core-Concepts#three-capabilities-one-tool)
  - [The Vault Structure](Core-Concepts#the-vault-structure)
  - [How It All Fits Together](Core-Concepts#how-it-all-fits-together)
  - [Why This Design?](Core-Concepts#why-this-design)
  - [Next Steps](Core-Concepts#next-steps)
  </details>

</details>

<details open>
<summary><b>Features</b></summary>

- <details><summary><a href="Environment-Variables">Environment Variables</a></summary>

  - [The Hierarchy Concept](Environment-Variables#the-hierarchy-concept)
  - [File Format](Environment-Variables#file-format)
  - [Commands](Environment-Variables#commands)
  - [Variable Resolution](Environment-Variables#variable-resolution)
  - [direnv Integration](Environment-Variables#direnv-integration)
  - [Best Practices](Environment-Variables#best-practices)
  - [Troubleshooting](Environment-Variables#troubleshooting)
  - [Related](Environment-Variables#related)
  </details>
- <details><summary><a href="Vault-Management">Vault Management</a></summary>

  - [Understanding the Vault](Vault-Management#understanding-the-vault)
  - [Initialization](Vault-Management#initialization)
  - [File Guarding](Vault-Management#file-guarding)
  - [The dot.envrc File](Vault-Management#the-dotenvrc-file)
  - [Vault Location](Vault-Management#vault-location)
  - [Working with Multiple Projects](Vault-Management#working-with-multiple-projects)
  - [Best Practices](Vault-Management#best-practices)
  - [Environment Hierarchy](Vault-Management#environment-hierarchy)
  - [Guarded Files](Vault-Management#guarded-files)
  - [Encryption](Vault-Management#encryption)
  - [Troubleshooting](Vault-Management#troubleshooting)
  - [Related](Vault-Management#related)
  </details>
- <details><summary><a href="File-Swapping">File Swapping</a></summary>

  - [The Swap Concept](File-Swapping#the-swap-concept)
  - [Commands](File-Swapping#commands)
  - [Inspecting Changes](File-Swapping#inspecting-changes)
  - [Use Cases](File-Swapping#use-cases)
  - [Hostname Tracking](File-Swapping#hostname-tracking)
  - [Detecting Swap State](File-Swapping#detecting-swap-state)
  - [Dotfile Handling](File-Swapping#dotfile-handling)
  - [Workflow Example](File-Swapping#workflow-example)
  - [File Locations](File-Swapping#file-locations)
  - [Best Practices](File-Swapping#best-practices)
  - [Guard vs Swap](File-Swapping#guard-vs-swap)
  - [Troubleshooting](File-Swapping#troubleshooting)
  - [Related](File-Swapping#related)
  </details>
- <details><summary><a href="SOPS-Encryption">SOPS Encryption</a></summary>

  - [Overview](SOPS-Encryption#overview)
  - [Hash-Based Staleness Detection](SOPS-Encryption#hash-based-staleness-detection)
  - [Setup](SOPS-Encryption#setup)
  - [Commands](SOPS-Encryption#commands)
  - [Workflow](SOPS-Encryption#workflow)
  - [.gitignore Management](SOPS-Encryption#gitignore-management)
  - [File Format Handling](SOPS-Encryption#file-format-handling)
  - [Configuration Reference](SOPS-Encryption#configuration-reference)
  - [Parallel Processing](SOPS-Encryption#parallel-processing)
  - [Age Backend (Alternative to GPG)](SOPS-Encryption#age-backend-alternative-to-gpg)
  - [Security Model](SOPS-Encryption#security-model)
  - [Troubleshooting](SOPS-Encryption#troubleshooting)
  - [Pre-commit Hook](SOPS-Encryption#pre-commit-hook)
  - [Related](SOPS-Encryption#related)
  </details>
- <details><summary><a href="Backup-and-Recovery">Backup and Recovery</a></summary>

  - [What Is Actually Durable](Backup-and-Recovery#what-is-actually-durable)
  - [Why the Hash Is Part of the Filename](Backup-and-Recovery#why-the-hash-is-part-of-the-filename)
  - [Setting Up the Vault Repository](Backup-and-Recovery#setting-up-the-vault-repository)
  - [Routine Backup](Backup-and-Recovery#routine-backup)
  - [Recovery](Backup-and-Recovery#recovery)
  - [What Is Not Backed Up](Backup-and-Recovery#what-is-not-backed-up)
  </details>

</details>

<details open>
<summary><b>Reference</b></summary>

- <details><summary><a href="Command-Reference">Command Reference</a></summary>

  - [Global Options](Command-Reference#global-options)
  - [Vault Requirements](Command-Reference#vault-requirements)
  - [vault](Command-Reference#vault)
  - [env](Command-Reference#env)
  - [guard](Command-Reference#guard)
  - [swap](Command-Reference#swap)
  - [sops](Command-Reference#sops)
  - [hook](Command-Reference#hook)
  - [config](Command-Reference#config)
  - [info](Command-Reference#info)
  - [completion](Command-Reference#completion)
  - [Exit Codes](Command-Reference#exit-codes)
  - [Environment Variables](Command-Reference#environment-variables)
  </details>
- <details><summary><a href="Configuration">Configuration</a></summary>

  - [Configuration Precedence](Configuration#configuration-precedence)
  - [Quick Setup](Configuration#quick-setup)
  - [Configuration File](Configuration#configuration-file)
  - [Configuration Options](Configuration#configuration-options)
  - [Environment Variables](Configuration#environment-variables)
  - [Vault-Specific Config](Configuration#vault-specific-config)
  - [Commands](Configuration#commands)
  - [Defaults](Configuration#defaults)
  - [Path Expansion](Configuration#path-expansion)
  - [XDG Compliance](Configuration#xdg-compliance)
  - [Per-Vault Configuration](Configuration#per-vault-configuration)
  - [Troubleshooting](Configuration#troubleshooting)
  - [Related](Configuration#related)
  </details>
- <details><summary><a href="Troubleshooting">Troubleshooting</a></summary>

  - [Installation Issues](Troubleshooting#installation-issues)
  - [Vault Issues](Troubleshooting#vault-issues)
  - [Environment Issues](Troubleshooting#environment-issues)
  - [Guarding Issues](Troubleshooting#guarding-issues)
  - [Swap Issues](Troubleshooting#swap-issues)
  - [SOPS Issues](Troubleshooting#sops-issues)
  - [direnv Issues](Troubleshooting#direnv-issues)
  - [Configuration Issues](Troubleshooting#configuration-issues)
  - [General Debugging](Troubleshooting#general-debugging)
  - [Getting Help](Troubleshooting#getting-help)
  </details>

</details>

<details>
<summary><b>Upgrading</b></summary>

- <details><summary><a href="MIGRATION">Migration Guide</a></summary>

  - [Quick Migration](MIGRATION#quick-migration)
  - [Command Mapping](MIGRATION#command-mapping)
  - [Shell Alias Updates](MIGRATION#shell-alias-updates)
  - [File Format: No Changes](MIGRATION#file-format-no-changes)
  - [What's New in v2](MIGRATION#whats-new-in-v2)
  - [Environment Variables](MIGRATION#environment-variables)
  - [Gradual Adoption](MIGRATION#gradual-adoption)
  - [Troubleshooting](MIGRATION#troubleshooting)
  - [See Also](MIGRATION#see-also)
  </details>

</details>
