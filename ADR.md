# ADR

## Course — 2026-12-22: Completions for own commands

Feature. The shell's own commands in `functions/` get zsh completions as
autoloaded `functions/_<cmd>` files, using the existing `fpath` entry that
`zshrc.d/1-set-config-env` adds for this functions tree and that
`zshrc.d/6-functions-loader` autoloads. No new `fpath` wiring and no `alias/`
changes. Package commands complete names from live `paru -Ss` (the same search
`install-package` already uses on failure), archive extraction completes its
case extensions, mount commands complete `lsblk -no MOUNTPOINT`, and the speech
commands complete filenames.

Acceptance criteria:

1. `install-package` and `info-package` complete package names from live `paru` search, falling back to filenames when paru errors/returns nothing.
2. `extract-this` completes only archive files (its case extensions), no fallback.
3. `check_mount` and `run_command_in_mountpoint` complete mountpoints (`lsblk -no MOUNTPOINT`).
4. `delete-pacman-stuff` and `find-pacman-stuff` complete the same package names as (1).
5. `speak` and `speak-jp` complete filenames.
6. No other file under `functions/` or `alias/` gains a completion.

Stop condition. Scratch harness `/tmp/opencode/comptest-own/` fails before the
completion files exist and passes after, including the failing-paru filename
fallback; `zsh -n` exits 0 on every new file; `ls functions/_*` shows the nine
new files; `git status --short -uall` shows only those nine and this `ADR.md`.
No commit.

Rollback. Delete the nine `functions/_*` files and this `ADR.md`.

Scope boundary. Only the nine `functions/_*` files and this `ADR.md`.

Helpers reused. `fpath` entry from `zshrc.d/1-set-config-env`, autoload loop in
`zshrc.d/6-functions-loader`, `paru -Ss` search and awk first-field extraction in
`install-package`, `_files` from the zsh completion system, and the case
extensions in `extract-this`.
