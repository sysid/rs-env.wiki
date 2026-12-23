# Troubleshooting

Start with `rsenv info`: it names most problems together with the command that fixes them.
`rsenv -v <command>` logs what rsenv does.

## Vault and direnv

**`.envrc is blocked`**: run `direnv allow`. Needed again after every `env envrc` and on
the first visit of a worktree.

**Vault not found after moving or cloning the project**: the `.envrc` symlink is missing or
broken. `rsenv vault reconnect <vault>/dot.envrc` re-creates it and updates the recorded path.

**`info` shows `source-dir-mismatch`**: the vault records another project path, usually after a
move. Same fix: `vault reconnect`.

**`.envrc` shows up in `git status`**: it is the link to your vault. Hide it in this clone with
`echo .envrc >> .git/info/exclude`, or for all projects in your global gitignore.

**`RSENV_VAULT` is empty**: direnv has not loaded the project. Check that direnv is hooked into your
shell, then run `direnv allow`.

## Environments

**A value with `$` arrives mangled** (`0$s7...` becomes `0...`): it was double-quoted, so
direnv expanded `$s7`. Use single quotes: `export PW='0$s7...'`.

**A parent is not found**: `# rsenv:` paths are relative to the file that names them, not to
the current directory.

## Swap

**`swapped in by host 'X'`**: swap out on host X. If X is gone for good, delete
`$RSENV_VAULT/swap/<path>@@X@@rsenv_active` and swap in again.

**A new file appeared in a swapped-out directory entry**: `rsenv swap init <path>` adds it to
the vault entry.

**A tracked file is missing after `swap init`**: init moves it into the vault;
`git restore <file>` brings the committed original back.

**`RSENV_SWAPPED` in your prompt is outdated**: a swap touches `dot.envrc`, so direnv
re-evaluates at the next prompt. If not, `direnv status` must list the `.envrc`;
`direnv reload` forces it.

## Worktrees

**Refused with "is a linked git worktree" (exit 77)**: intended; run the printed command in
the main checkout ([why](Git-Worktrees#what-rsenv-refuses-and-why)).

**`swap out` in main refused, "linked worktrees borrow these entries"**:
`rsenv worktree detach <dir>` first, or pass `--allow-borrowed` and swap in again later.

**`git worktree remove` refuses**: run `rsenv worktree detach <dir>` first. If git still
refuses, the worktree has real untracked or modified files; git is protecting them.

**Old `rsenv` without worktree support runs instead of the new one**: direnv restores `PATH`
when you leave a directory whose `.envrc` changed it. `type rsenv` shows which one runs.

## SOPS

**Plaintext shows up in `git status`**: either its name matches no encryption pattern (add
one), or the `.gitignore` block is out of date, e.g. after editing the config outside
`rsenv config edit`: `rsenv sops gitignore-sync` (`--global` for the base dir).
`git check-ignore -v FILE` shows which rule decides.

**`decrypt` lists files as "not decrypted"**: their plaintext differs from the ciphertext and
may hold unsaved edits. `sops status` says `stale`? Then `encrypt`. Want the ciphertext's
version? `decrypt --force`.

**`no binary data found in tree`**: the ciphertext predates rsenv 7.0 or comes from
confguard. See [Migration](MIGRATION).

**`Cannot allocate memory`** from gpg: gpg-agent's secure memory ran out. Re-run `decrypt`
(finished files are skipped), or add `auto-expand-secmem 0x30000` to
`~/.gnupg/gpg-agent.conf` and run `gpgconf --kill gpg-agent`.

**`vault commit` refuses plaintext in `guarded/`**: the file matches no encryption pattern.
Add its name to `sops.file_names_enc`, then `rsenv sops encrypt`. The refusal leaves the file
staged in `~/.rsenv`: unstage it with `git -C ~/.rsenv restore --staged <path>` before anyone
runs a plain `git commit` there.

**A plaintext secret is tracked in the vault repo** (`git ls-files` lists it): a `.gitignore`
rule does not apply to files git already tracks. `git rm --cached <file>`, make sure a pattern
covers it ([which files](SOPS-Encryption#which-files-the-patterns)), commit. If it was ever
pushed, the secret is in the history: rotate it.

**The pre-commit hook let a stale file through**: the hook passes when `rsenv` is not on
`PATH` (a GUI git client, a cron job) and when you commit with `--no-verify`. It also only
checks files that match an encryption pattern ([which files](SOPS-Encryption#which-files-the-patterns)).

## Report a bug

[github.com/sysid/rs-env/issues](https://github.com/sysid/rs-env/issues), with `rsenv --version`
and the output of `rsenv -v <command>`.
