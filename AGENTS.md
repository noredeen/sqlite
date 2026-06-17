# AGENTS.md

## Project overview

Tiny C project: an in-memory SQLite-clone REPL (`db.c`) with a Ruby/RSpec black-box test
suite (`spec/sqlite_spec.rb`) that drives the compiled `./db` binary over stdin/stdout.
No web UI, no network ports, no Docker, no package manager (`Gemfile`/`package.json` absent).

## Cursor Cloud specific instructions

- Toolchain: `gcc` builds the binary; `ruby` + the `rspec` gem run the tests (installed by the
  update script).
- The committed `db` binary is a **macOS Mach-O** executable and will NOT run on Linux. Always
  rebuild from source on this VM before running or testing.
- Linux build caveat: `compile.sh` (and therefore `test.sh`, which calls it) runs plain
  `gcc -std=c99 db.c -o db`, which fails here because `db.c` uses `uint32_t`/`ssize_t`/`getline`
  without including `<stdint.h>` or a GNU/POSIX feature-test macro (these resolve transitively on
  macOS but not on Linux glibc under strict `-std=c99`). This is a pre-existing source issue, not
  an env problem. Build instead with the equivalent invocation, which only changes compile flags,
  not program behavior:

  ```bash
  gcc -std=c99 -D_GNU_SOURCE -include stdint.h db.c -o db
  ```

- Run the REPL: `./db`, then commands like `insert 1 alice alice@example.com`, `select`, `.exit`.
- Run tests: build with the command above first, then `rspec spec/sqlite_spec.rb`. (Do not rely on
  `bash test.sh` here, since its `compile.sh` step fails for the reason above.)
- Known pre-existing test failure: the `prints error message if strings are too long` spec fails
  because max-length string validation is not implemented in `db.c` (work-in-progress tutorial
  code). The other 3 specs pass. This is a product code issue, not an environment problem.
