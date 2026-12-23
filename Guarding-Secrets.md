# Guard: Secrets

Some secrets have to be on disk, at a path your tools expect, and must never be committed. Guard moves
such a file into the vault and leaves a symlink in its place.

![rsenv guard add moves the secret into the vault and leaves a symlink](https://raw.githubusercontent.com/sysid/rs-env/main/doc/diagrams/guard.svg)

The demo guards a secret, backs up the vault, and shows what happens to a secret that no encryption
pattern covers:

![Demo: guard add, vault commit stores ciphertext, an uncovered secret is refused](https://raw.githubusercontent.com/sysid/rs-env/main/doc/demo-secrets.gif)

## Use it

```bash
rsenv guard add .env                   # move into the vault, leave a symlink
rsenv guard list                       # what is guarded
rsenv guard restore .env               # move it back
rsenv guard delete .env                # delete it for good; asks first
```

`guard add` works from any subdirectory of the project.

Git sees a symlink at most, never the content. If the path is not in the project's `.gitignore`, the
symlink shows up as untracked: add it to `.git/info/exclude`.

> **Was the secret committed before?** Then it is still in the project's history. Guarding protects it
> from now on; replace the old secret with a new one.

## Make sure it is encrypted

In the vault on your disk the file is plaintext, so that your tools can read it. It is encrypted when
you run `rsenv vault commit`, **if its name matches an encryption pattern**:

| You guard | Default patterns (`*.env`, `*.envrc`) |
|---|---|
| `.env`, `api.env` | encrypted |
| `config/secrets.yaml`, `.pypirc`, `id_rsa` | not covered: add a pattern first |

Add patterns with `rsenv config edit --global`:

```toml
[sops]
file_extensions_enc = ["env", "envrc", "yaml"]     # by extension
file_names_enc = ["dot.pypirc", "id_rsa"]          # by exact name; a leading dot becomes "dot."
```

If you forget, `rsenv vault commit` refuses the file instead of committing it as plaintext. A plain
`git commit` in `~/.rsenv` has no such check, so use `vault commit`.

Next: [Backup and new machines](Backup-and-Recovery). All rules in detail:
[Encryption in detail](SOPS-Encryption).
