# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single, self-contained product: a from-scratch, in-memory **SQLite-style database REPL written in C** (`db.c`), exercised by a **Ruby RSpec** end-to-end test harness (`spec/sqlite_spec.rb`). There is no server, network, or external database — data lives in process memory only.

### Toolchain
`gcc` is in the base image. The startup update script installs `ruby` and the `rspec` gem (there is no `Gemfile`, so `rspec` is installed globally via `gem install`).

### Building (non-obvious caveat)
- `bash compile.sh` (`gcc -std=c99 db.c -o db`) **fails on Linux**: the committed `db.c` is missing `#include <stdint.h>` / `#include <sys/types.h>` and uses `getline` (needs `_GNU_SOURCE`). It only compiled on macOS, where those types resolve transitively. This is a pre-existing code issue, not an environment one.
- The checked-in `db` binary is a **macOS Mach-O** executable and will NOT run on Linux.
- To build a runnable Linux binary without modifying the source, supply the includes via flags:
  ```
  gcc -std=c99 -D_GNU_SOURCE -include stdint.h -include sys/types.h db.c -o db
  ```

### Running the app
`./db`, then enter commands at the `db > ` prompt: `insert <id> <username> <email>`, `select`, `.exit`. Storage is in-memory (max ~1400 rows).

### Testing
- `rspec spec/sqlite_spec.rb --color --format doc` runs the suite (it spawns `./db` via `IO.popen` and pipes commands to stdin). Build a Linux `./db` first (see above).
- `test.sh` runs `compile.sh` before `rspec`; on Linux the `compile.sh` step fails (see build caveat), so build `./db` with the flag-based command above and run `rspec` directly.
- Currently **1 of 4 examples fails** ("prints error message if strings are too long") because the committed code never implements max-length validation (`prepare_insert` is empty/unused). This is a pre-existing code limitation, not an environment problem.

### Linting
No linter is configured in this repo.
