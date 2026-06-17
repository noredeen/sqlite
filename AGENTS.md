# AGENTS.md

## Project overview

Minimal SQLite-style database REPL (Build Your Own SQLite tutorial). Single C binary (`db`) accepts `insert`, `select`, and `.exit` over stdin/stdout. Data is stored in memory using paged rows.

## Cursor Cloud specific instructions

### Services

| Service | Required | Notes |
|---------|----------|-------|
| `db` binary (from `db.c`) | Yes | Only runtime artifact |
| GCC | Yes | Builds via `compile.sh` |
| Ruby + RSpec | Yes (for tests) | `test.sh` runs the spec suite |

No Docker, databases, or web servers are needed.

### Build and run

```bash
bash compile.sh          # produces ./db
./db                     # interactive REPL
bash test.sh             # compile + rspec
```

The committed `db` binary in the repo is a macOS Mach-O executable. On Linux, always compile from `db.c` with `compile.sh`.

`compile.sh` uses `-D_GNU_SOURCE` and `-include stdint.h` so the C source builds on Linux (POSIX `getline`, `stdint` types).

### Hello-world smoke test

```bash
printf 'insert 1 alice alice@example.com\nselect\n.exit\n' | ./db
```

Expected output includes `(1, alice, alice@example.com)` and `Executed.`

### Lint

No linter is configured. Optional manual check:

```bash
gcc -std=c99 -D_GNU_SOURCE -include stdint.h -Wall -Wextra db.c -o db
```

### Test caveats

`spec/sqlite_spec.rb` has 4 examples. Three pass with the current `db.c`. The "strings are too long" example expects `String is too long.` validation that is not implemented in `prepare_stmt` yet; that failure is unrelated to environment setup.
