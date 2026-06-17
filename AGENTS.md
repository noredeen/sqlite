# AGENTS.md

## Cursor Cloud specific instructions

This repo is a tiny C project: an in-memory SQLite-clone REPL (`db.c`) with a Ruby/RSpec
black-box test suite (`spec/sqlite_spec.rb`) that drives the compiled `./db` binary.

- Toolchain: `gcc` (preinstalled) builds the binary; `ruby` + the `rspec` gem run the tests
  (installed by the update script).
- The committed `db` binary is a macOS Mach-O executable and will **not** run on Linux.
  Always rebuild from source on this VM before running or testing.
- Building on Linux: `compile.sh`'s plain `gcc -std=c99 db.c -o db` fails here because the
  source uses `uint32_t`/`ssize_t`/`getline` without including `<stdint.h>` and without a
  GNU/POSIX feature-test macro (these are exposed transitively on macOS but not on Linux
  glibc under strict `-std=c99`). Build instead with:
  `gcc -std=c99 -D_GNU_SOURCE -include stdint.h db.c -o db`
  This only changes the compile invocation, not the program's behavior.
- Run the REPL: `./db`, then commands like `insert 1 alice alice@example.com`, `select`, `.exit`.
- Run tests: build the binary with the command above, then `rspec spec/sqlite_spec.rb`.
  (`test.sh` calls `compile.sh` directly, so it fails on Linux for the build reason above —
  build manually first, then run `rspec`.)
- Known pre-existing failure: the `prints error message if strings are too long` spec fails
  because max-length enforcement isn't implemented in `db.c`. This is a product code issue,
  not an environment problem. The other 3 specs pass.
