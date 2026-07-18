# Development Guide

How to set up a development environment, run the test suite, and verify changes.

> Looking for function signatures, return codes, and calling conventions? See the **Developer Guide** (API reference). This page covers the development workflow, source layout, and testing.

## Prerequisites

| Tool | Version | Purpose | Install |
|------|---------|---------|---------|
| bash | 4.4+ | Script execution | Pre-installed |
| socat | any | Runtime dependency | `sudo apt-get install -y socat` |
| BATS | 1.5+ | Test framework | See below |
| ShellCheck | 0.8+ | Static analysis | `sudo apt-get install -y shellcheck` |
| GNU Make | 3.81+ | Build automation | Pre-installed |
| Git | 2.0+ | Version control | Pre-installed |

### Installing BATS

Install from source for the latest version (apt's version is outdated):

```bash
git clone --depth 1 https://github.com/bats-core/bats-core.git /tmp/bats-core
sudo /tmp/bats-core/install.sh /usr/local
bats --version
```

### Verify All Prerequisites

```bash
make check-deps
```

## Setting Up

```bash
git clone https://github.com/Sandler73/Socat-Network-Operations-Manager.git
cd Socat-Network-Operations-Manager
make check-deps
make test
```

You should see "✓ All tests passed".

## Source Layout and Building

The utility is developed as a set of focused module sources under `lib/` and
shipped as a single self-contained script, `socat_manager.sh`. The single-file
form is what users download and run; the modules are the editable source.

```
lib/
├── 00_preamble.sh     # Shebang, header block, strict mode
├── 05_constants.sh    # Version, base-dir resolution, colors, globals
├── 10_logging.sh      # _log_write, log_* wrappers, JSON escaping
├── 15_display.sh      # Banner and section printing
├── 20_validation.sh   # Input validation, CIDR/tcpwrap, filter builder
├── 30_session.sh      # Session id, session files, process launch wrapper
├── 35_port.sh         # Port detection and kill-by-port
├── 40_builders.sh     # socat command builders
├── 45_cert.sh         # Self-signed certificate generation
├── 50_audit.sh        # Optional SQLite audit store
├── 55_watchdog.sh     # Watchdog supervisor loop
├── 60_modes.sh        # listen/batch/forward/tunnel/redirect/status/stop
├── 70_signal.sh       # Signal handling and cleanup
├── 72_depcheck.sh     # Dependency check
├── 74_help.sh         # Help text
├── 76_compat.sh       # Backward-compatibility migration
├── 80_menu.sh         # Interactive menu, audit view command
└── 90_main.sh         # Dispatcher, main(), source guard
```

The modules are assembled in numeric-prefix order. To build the single-file
script after editing any module:

```bash
make build          # regenerate socat_manager.sh from lib/
make verify-build   # check socat_manager.sh is in sync with lib/ (CI gate)
```

Edit the modules under `lib/`, never `socat_manager.sh` directly - the built
file carries a generated-file notice and is overwritten by `make build`. The
`make test` target runs `verify-build` first, so a stale single-file artifact
fails the suite. ShellCheck runs against the assembled `socat_manager.sh` (the
modules are fragments and are not linted individually).

## Running Tests

### Full Suite

```bash
make test
```

Runs a build-sync check, ShellCheck lint, unit tests, then integration tests. All 319 tests must pass (plus 13 verified via the extended tail harness).

### Individual Groups

```bash
make lint             # ShellCheck only
make test-unit        # Unit tests (~2 seconds, no stubs)
make test-integration # Integration tests (~10 seconds, uses stubs)
```

### Single File or Test

```bash
bats tests/unit/validation.bats
bats tests/integration/lifecycle.bats --filter "non-blocking"
bats --recursive tests/ --filter "validate_port"
```

### Continuous Integration

CI (the "Test & Lint" workflow) does not invoke `bats` on a whole directory in one
process. A single directory run is fragile: an advisory `bats` warning makes the
process exit non-zero, and a multi-file run can let one file's hiccup sink the
rest, so the whole step fails at once. Instead, both the native and per-distro
jobs call `tests/run-suite.sh <dir>`, which runs each `*.bats` file in its own
`bats` process and aggregates the results. It fails only when a real `not ok`
line appears, treats a non-zero exit with no failing assertion as a non-fatal
warning, writes a combined TAP file for the artifact upload, and prints a
per-file and overall summary. To reproduce the CI run locally:

```bash
bash tests/run-suite.sh tests/unit
bash tests/run-suite.sh tests/integration
```

## Test Architecture

### Directory Layout

```
tests/
├── run-suite.sh            # Per-file suite runner (used by CI)
├── helpers/
│   └── test_helper.bash    # Shared setup/teardown
├── harness/
│   └── extended_tail.sh    # Direct-assertion runner for extended.bats tail
├── stubs/
│   ├── socat               # Mock socat (logs args, sleeps)
│   ├── ss                  # Mock ss (state-file-based output)
│   ├── openssl             # Mock openssl (dummy cert/key)
│   └── sqlite3             # Mock sqlite3 (logs SQL, canned SELECT rows)
├── fixtures/
│   ├── sample_session.session   # v2.2 session format
│   ├── legacy_session.pid       # v1.0 format (migration)
│   └── ports.conf               # Batch config
├── unit/
│   ├── validation.bats     # Input validation functions
│   ├── endpoint.bats       # Endpoint bracketing / family selection
│   └── session.bats        # Session management functions
└── integration/
    ├── lifecycle.bats      # Launch → status → stop
    ├── dual_stack.bats     # Protocol-scoped stop
    ├── capture.bats        # Traffic capture
    ├── watchdog.bats       # Supervisor restart + PID refresh
    ├── security.bats       # argv launch, cert hardening, port-kill
    ├── access.bats         # --allow / --tcpwrap source filters
    ├── base_dir.bats       # SOCAT_MANAGER_BASE override
    ├── audit.bats          # SQLite audit store
    ├── log_format.bats     # text / json log output
    ├── log_level.bats      # --log-level severity threshold
    └── extended.bats       # Port detection, help, flags, watchdog
```

### How Isolation Works

1. Each `@test` runs in its own BATS subshell
2. `setup()` creates a temp directory (`TEST_TMPDIR`)
3. The script is symlinked into `TEST_TMPDIR` so SCRIPT_DIR resolves there
4. All runtime directories (sessions/, logs/) are created in temp
5. Stubs are prepended to PATH (works for `exec`'d commands in child processes)
6. `teardown()` kills background jobs and removes the temp directory

### What Unit Tests Cover

Pure function testing - no stubs, no background processes:
- All `validate_*` functions (ports, hostnames, protocols, paths, session IDs)
- `generate_session_id`, `get_alt_protocol`
- `session_register`, `session_read_field`, `session_find_by_*`, `session_cleanup_dead`

### What Integration Tests Cover

Multi-function flows with stubbed socat:
- Launch → status → stop lifecycle
- PID-file handoff verification
- Process group isolation
- Protocol-scoped stop
- Dual-stack launch/stop independence
- Traffic capture flag propagation
- Port detection pattern matching
- Per-mode help and flag validation
- Watchdog stub behavior

### Important: ss Stub Limitations

The ss stub cannot be reliably intercepted when called from within sourced script functions in BATS. Port detection tests use inline output pattern matching instead of calling the stub. See the `extended.bats` file header comments for the full explanation.

## CI Pipeline

Every push triggers the [test.yml](https://github.com/Sandler73/Socat-Network-Operations-Manager/blob/main/.github/workflows/test.yml) workflow:

1. **ShellCheck** lint on `socat_manager.sh` and `bin/socat-manager`
2. **BATS** on Ubuntu 22.04 (bash 5.1), Ubuntu 24.04 (bash 5.2), Ubuntu 24.04 (bash 4.4 compiled)
3. **BATS** on Docker containers: Debian 12, Kali Rolling, Rocky Linux 9, AlmaLinux 9, Arch Linux

Total: 8 test environments per push.

## Makefile Targets

```bash
make help             # Show all targets
make check-deps       # Verify prerequisites (including flock)
make build            # Assemble socat_manager.sh from lib/ modules
make verify-build     # Check socat_manager.sh is in sync with lib/
make lint             # ShellCheck on all bash files (script, bin, stubs, helpers)
make test             # Full suite (verify-build + lint + unit + integration)
make test-unit        # Unit only
make test-integration # Integration only
make test-smoke       # Quick smoke test (menu, help, version, status - no BATS)
make install          # System-wide install
make uninstall        # Remove installation
make verify           # Post-install verification (includes menu check)
make venv             # Create virtual environment
make dist             # Build release tarballs + checksums (includes wiki, .github)
make clean            # Remove build artifacts, test temps, lock files
```
