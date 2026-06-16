# AGENTS.md

## Project overview

Minimal in-memory database REPL written in C (`db.c`), with Ruby RSpec integration tests in `spec/`. There is no web UI, Docker, or package manager (no `Gemfile` / `package.json`).

## Cursor Cloud specific instructions

### System dependencies

Install once at VM provisioning (not in the update script):

- `build-essential` (gcc)
- `ruby`, `ruby-dev`
- `ruby-rspec` (Debian/Ubuntu apt package; provides `rspec` and related gems)

### Linux compile caveat

`compile.sh` uses `gcc -std=c99`, which fails on Linux because `db.c` does not include `<stdint.h>` and `getline` requires GNU extensions. Use one of:

1. **Recommended for agents:** Put a gcc wrapper early in `PATH` before running `compile.sh` or `test.sh`:

   ```bash
   mkdir -p ~/bin
   cat > ~/bin/gcc << 'EOF'
   #!/bin/bash
   exec /usr/bin/gcc -std=gnu99 -D_GNU_SOURCE -include stdint.h "$@"
   EOF
   chmod +x ~/bin/gcc
   export PATH="$HOME/bin:$PATH"
   ```

2. **Alternative:** Compile manually with `gcc -std=gnu99 -D_GNU_SOURCE -include stdint.h db.c -o db`.

### Commands

| Task | Command |
|------|---------|
| Build | `bash compile.sh` (with gcc wrapper on Linux) |
| Run REPL | `./db` |
| Run tests | `bash test.sh` |

### Test status

`bash test.sh` runs 4 RSpec examples. Three pass out of the box. The example **"prints error message if strings are too long"** fails because string-length validation in `prepare_stmt()` is not implemented yet (work-in-progress tutorial code).

### Hello-world smoke test

```bash
export PATH="$HOME/bin:$PATH"   # if using gcc wrapper
bash compile.sh
printf 'insert 1 alice alice@example.com\nselect\n.exit\n' | ./db
```

Expected output includes `Executed.`, `(1, alice, alice@example.com)`, and a final `db >` prompt before exit.
