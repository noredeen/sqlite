# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single-file, in-memory SQLite-clone REPL written in C (`db.c`), with a
Ruby/RSpec black-box test suite in `spec/`. There are no long-running services, servers,
or external datastores — "running the app" means executing the `db` CLI binary.

Standard commands (already defined in the repo, don't duplicate logic):
- Build: `bash compile.sh` (`gcc -std=c99 db.c -o db`).
- Run: `./db` then type commands at the `db > ` prompt: `insert <id> <username> <email>`,
  `select`, `.exit`.
- Test: `bash test.sh` (builds, then `rspec spec/sqlite_spec.rb`). RSpec is installed
  system-wide (no `Gemfile`).

Non-obvious caveats (durable, discovered during setup):
- The checked-in `db` binary is built for a different architecture and will NOT run on
  the Linux VM (`Exec format error`). Always rebuild before running/testing.
- `compile.sh` as-is FAILS to compile on Linux/glibc: `db.c` omits `#include <stdint.h>`
  and uses `getline`/`ssize_t` without feature macros (macOS headers pull these in
  transitively). This is a pre-existing code/portability issue, not an environment one.
  To build on Linux without editing source, add flags:
  `gcc -std=c99 -D_GNU_SOURCE -include stdint.h -include sys/types.h db.c -o db`.
- One RSpec example ("prints error message if strings are too long") currently FAILS
  because the string-length check is unimplemented in `db.c` (a known code bug). The
  other 3 examples pass. This failure is a code issue, not an environment issue.
