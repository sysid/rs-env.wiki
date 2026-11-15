# Migration

## Upgrading to 7.0: SOPS binary format

7.0 encrypts every file whole (SOPS binary mode), so decrypting gives back the exact bytes.
Ciphertexts written by 6.x for `.env`, `.json` or `.yaml` used SOPS' structured formats and fail
with `no binary data found in tree`. Re-encrypt them once:

1. **Before upgrading**, with 6.x: `rsenv sops decrypt --global` (and `--dir PATH` for each
   plain directory), so every plaintext is on disk. Already upgraded? Decrypt by hand:
   `sops -d --input-type dotenv --output-type dotenv --output X X.enc` (`json`/`yaml` likewise).
2. `rsenv sops status --global`: no `orphaned` files may be left; each is the only copy of a
   secret.
3. `find ~/.rsenv/vaults -name '*.enc' -delete`. Required: an unchanged plaintext has the same
   hash, so `encrypt` would skip it and keep the old-format file.
4. `rsenv sops encrypt --global`; `rsenv sops status --global --check` must exit 0.
5. Commit in `~/.rsenv`. Git history keeps the old ciphertexts.

## Coming from confguard

| confguard | rsenv |
|---|---|
| `guard` / `unguard` / `guard-one` / `relink` | `vault init` / `vault reset` / `guard add` / `vault reconnect` |
| `replace-link` | `guard restore` |
| `init` / `show` / `info` | `env init` / `info` / `config show` |
| `sops-init` | `config init --global` |
| `sops-enc` / `sops-dec` / `sops-clean` | `sops encrypt` / `decrypt` / `clean`, with `--dir PATH` outside a vault |

The SOPS settings keep their names (`gpg_key`, `file_extensions_enc`, ...) but move from
`confguard.toml` into the rsenv config. For a secrets directory confguard managed:

1. Copy its patterns into the global config (`rsenv config edit --global`).
2. `rsenv sops gitignore-sync --dir PATH`, then delete confguard's own `.gitignore` sections.
3. Get every plaintext on disk: confguard's ciphertexts are not binary-format, so decrypt them
   by hand as in step 1 above (other names: `--input-type binary`).
   `rsenv sops status --dir PATH` must list no orphaned files.
4. Delete the old `*.enc`, then `rsenv sops encrypt --dir PATH`. `X.enc` becomes
   `X.<hash8>.enc`; update anything that refers to a ciphertext by name.
5. `rsenv sops status --dir PATH --check` exits 0; commit.
6. `rsenv hook install --dir PATH`.
