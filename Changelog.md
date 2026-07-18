# Changelog

All notable changes to this project. Format follows [Keep a Changelog](https://keepachangelog.com/). Versioning follows [Semantic Versioning](https://semver.org/).

---

## [2.5.1] - 2026-07-17

### Added
- Interactive menu system with guided input, validation, and cancel support
- ASCII art banner for the interactive menu
- Dependency check menu option

### Changed
- No-args behavior: interactive menu instead of help text
- Session file format v2.3
- Makefile v2.0.0: `test-smoke` target, `lint` on all bash files, `check-deps` includes flock, `dist` includes wiki + .github, `clean` removes test artifacts + lock files, `verify` checks menu
- Added audit-function tests (`validate_socat_opts`, `validate_session_name`, IPv6 rejection, `session_read_field`, `_session_lock`)
- `.shellcheckrc`: SC2015 and nameref documentation
- `.gitignore`: `sessions/.lock` added

### Fixed
- `-v`/`--verbose` were mistaken for the mode in the global position; they are now
  handled in the global pre-parse and work before, after, or without a mode.
- Removed a python3 dependency from a `log_format.bats` test (it failed on
  distributions without python3 via BATS BW01); the JSON escaping is now checked
  with a shell string match. Added global-verbose regression tests.

### Security (Audit Remediation - 22 findings, all fixed)
- Eliminated all `eval` calls (C-1)
- `validate_socat_opts()` whitelist for `--socat-opts` (C-2)
- `validate_session_name()` whitelist for `--name` (C-4)
- `stop --pid` numeric validation (H-3)
- `session_read_field` awk exact-match (H-4)
- `readonly` on all DEFAULT_ variables (H-5)
- Advisory file locking via flock (M-2)
- `MAX_SESSIONS=256` limit (M-4)
- Capture logs `chmod 600` (M-5)
- IPv6 validation hardening (M-6)
- Terminal color detection (L-1)

---

## [2.5.0] - 2026-07-17



### Added

- Example files for `conf/` (annotated `example-ports.conf` + `README.md`) and
  `certs/` (`README.md` with generation/BYO guidance + a sample public
  certificate). Shipped in the release tarball; runtime data and keys stay
  ignored.

### Documentation

- Expanded README batch/tunnel sections (config-file format, `--key-type`,
  certificate handling) with references to the example files; fixed a stale
  `--file` reference; updated the Configuration Reference directory table.

---

## [2.4.9] - 2026-07-17

### Fixed

- Interactive menu no longer closes on Ctrl+C (menu installs a non-exiting INT
  trap; CLI keeps cleanup-on-signal).
- Interactive menu no longer appears to hang after a stop. A command-less
  `exec 200>file 2>/dev/null` had permanently silenced stderr (the menu UI); the
  redirection is now scoped. All four stop paths return to the menu. Prompt reads
  also handle closed stdin cleanly.
- Traffic capture uses socat `-v -x` for a plain-text hex + ASCII dump (not a
  pcap); documented how to view it and how to capture a pcap separately.

### Added

- `--log-level <DEBUG|INFO|WARNING|ERROR|CRITICAL>` severity threshold (default
  INFO; `-v` forces DEBUG; also `SOCAT_MANAGER_LOG_LEVEL`).

### Changed

- Refreshed the script header to cover all current modes, options, and the audit
  store; added `sqlite3` as an optional dependency.

---

## [2.4.8] - 2026-07-16

### Fixed

- Removed all em-dash (U+2014) and dash-like Unicode from code, tests, and docs
  (style rule); some menu and help output now uses a hyphen separator. Removed
  AI-language indicators from comments, help text, and docs.

### Documentation

- Corrected test counts and the SECURITY command-execution section (argv launch,
  `--socat-opts` allowlist). Documented `--allow`, `--tcpwrap`, `--key-type`,
  `--log-format`, the `audit` command, and the `SOCAT_MANAGER_*` variables.
  Normalized stale version call-outs; disambiguated the Developer vs Development
  guides; removed a stray planning document.

---

## [2.4.7] - 2026-07-15

### Changed

- **De-monolith (A-01)**: developed as `lib/*.sh` module sources assembled into the
  single-file `socat_manager.sh` via `scripts/build-dist.sh` (`make build`); the
  shipped artifact stays one self-contained script. `make verify-build` gates
  sync and runs first in `make test`. Behaviour is unchanged (byte-identical split
  plus a generated-file notice).

---

## [2.4.6] - 2026-07-15

### Added

- **JSON log output (P-06)**: `--log-format text|json` (or `SOCAT_MANAGER_LOG_FORMAT`)
  writes log files as NDJSON with escaped values; console output stays
  human-readable. The default is text.

---

## [2.4.5] - 2026-07-15

### Added

- **Optional SQLite audit store (P-04)**: launch/stop/restart/crash events are
  recorded to `<base>/audit/audit.db` when `sqlite3` is available, viewable with a
  new `audit` command (`--limit`, `--type`, `--session`, `--prune`). Controlled by
  `SOCAT_MANAGER_AUDIT`, `SOCAT_MANAGER_AUDIT_REDACT`, `SOCAT_MANAGER_AUDIT_DB`, and
  `SOCAT_MANAGER_AUDIT_RETENTION_DAYS`. All values are escaped SQL literals.

---

## [2.4.4] - 2026-07-15

### Added

- **`SOCAT_MANAGER_BASE` environment override (P-05)**: runtime data directories are
  rooted at `SOCAT_MANAGER_BASE` when set (relative values made absolute; resolved
  base exported for the watchdog re-exec), otherwise the script directory as before.

---

## [2.4.3] - 2026-07-15

### Added

- **Source-address access control (P-03)**: `--allow <CIDR>` (socat `range=`,
  IPv4/IPv6 with host-bit masking) and `--tcpwrap [NAME]` (TCP wrappers, default
  daemon `socat`) on the listener modes (listen, batch, forward, tunnel,
  redirect), reaching parity with the Python variant. New validators
  `validate_source_range` and `validate_tcpwrap_name` back the flags.

---

## [2.4.2] - 2026-07-15

### Security

- **Exact local-port matching in `_kill_by_port` (S-05)**: PIDs are matched against
  the local address column with an exact port comparison (awk), and extracted with
  portable ERE rather than GNU-only `grep -P`. The socat version probe was moved to
  `sed` for the same portability reason.

---

## [2.4.1] - 2026-07-15

### Security

- **Hardened self-signed tunnel certificates (S-04)**: certificates carry a
  subjectAltName (IP or DNS derived from the CN, plus localhost identities), are
  signed with SHA-256 explicitly, and support a new `tunnel --key-type rsa|ec`
  flag (RSA-2048 default, EC prime256v1 optional).

---

## [2.4.0] - 2026-07-15

### Security

- **Stricter host validation (S-03)**: IPv6 literals are validated structurally
  (1-4 hex per group, single `::`, correct group count); hostnames are capped at
  253 characters.

---

## [2.3.9] - 2026-07-15

### Security

- **`--socat-opts` keyword allowlist (S-02)**: options are validated against an
  allowlist of known-safe socat address options; `exec`, `system`, `shell`, and
  unknown keywords are rejected (character filter retained as a first pass).

---

## [2.3.8] - 2026-07-15

### Security

- **Hardened process launch (S-01)**: socat is executed via an argv array passed
  to a fixed launcher script instead of an interpolated `bash -c` string, so shell
  metacharacters and globs in the command are inert. Behavior is otherwise
  unchanged.

---

## [2.3.7] - 2026-07-15

### Fixed

- **Single-port ranges were rejected**: `validate_port_range` now accepts
  `start == end` (e.g. `8080-8080`) and yields one port; only inverted ranges
  are rejected.

---

## [2.3.6] - 2026-07-15

### Fixed

- **`stop` removed the session file even when death was unconfirmed**: the file
  is now retained (and a non-zero status returned) unless the process is
  confirmed stopped, so a surviving process is not orphaned from tracking.

---

## [2.3.5] - 2026-07-15

### Fixed

- **`forward --logfile` was silently ignored**: it now overrides the capture log
  path (used with `--capture`), matching `redirect` and `tunnel`.

---

## [2.3.4] - 2026-07-15

### Fixed

- **Encrypted tunnel remote leg was hardcoded to TCP4**: the plaintext leg now
  selects TCP4/TCP6 - `--proto tcp6` is honored and IPv6 literal targets are
  auto-routed over TCP6. UDP tunnels remain rejected with guidance.

---

## [2.3.3] - 2026-07-15

### Fixed

- **IPv6 remote literals were not bracketed**: remote endpoints for forward,
  tunnel, and redirect now bracket IPv6 literals (`TCP6:[fe80::1]:443`) via the
  new `format_socat_endpoint` helper; hostnames and IPv4 are unchanged.

---

## [2.3.2] - 2026-07-15

### Fixed

- **`listen --capture` produced no capture file**: the primary listener now
  creates its `0600` capture log and routes socat stderr to it, matching the
  other modes (the dual-stack alternate was already correct).

---

## [2.3.1] - 2026-07-15

### Fixed

- **Watchdog auto-restart now functions**: `--watchdog` sessions spawn a detached
  supervisor that owns the socat process, restarts it on crash with exponential
  backoff (1s→60s) up to the configured limit, and honors the `.stop` signal.
- **Stale PID after restart**: The session file `PID` is refreshed on every
  restart, so `status` and `stop` always target the live process.

### Changed

- Shared `_spawn_socat` primitive backs both direct launches and the supervisor.
- Supervised session files carry `WATCHDOG`, `WATCHDOG_MAX`, `WATCHDOG_INTERVAL`,
  `STDERR_LOG`, and `SUPERVISOR_PID`; the supervisor is the session's
  process-group leader so one signal on `stop` stops the whole tree.

---

## [2.3.0] - 2026-03-20

### Added
- `--capture` flag extended to **all operational modes** (listen, batch, forward, tunnel, redirect). Previously only redirect had capture support.
- `--proto` flag added to **tunnel mode** with TLS-aware validation: tcp/tcp4 accepted, tcp6 accepted with warning, udp rejected with guidance to use `forward --proto udp4`.
- `--capture` added to listen mode help text (was missing despite parser support).
- Source guard for testability: `if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then main "$@"; fi`
- Full test suite: 220 BATS tests across 6 test files.
- CI/CD pipeline: GitHub Actions with 8-distro test matrix and automated releases.
- Makefile with 12 targets (help, check-deps, lint, test, install, uninstall, verify, venv, dist, clean).
- Complete documentation suite: README, USAGE_GUIDE, CONTRIBUTING, SECURITY, CODE_OF_CONDUCT, LICENSE, wiki.

### Changed
- Capture log paths now include protocol prefix for dual-stack differentiation.
- Dual-stack + capture creates per-protocol capture files.

---

## [2.2.0] - 2026-03-20

### Added
- `--proto` flag on **redirect mode**.
- Full function documentation headers restored (regression from v2.1.0).

### Fixed
- **Critical: Cross-protocol kill on dual-stack stop.** Stopping a TCP session on a shared port no longer kills the UDP session (and vice versa). Root cause: `_stop_session` checked both TCP and UDP; `_kill_by_port` merged PIDs across protocols; `session_cleanup_dead` swept the orphaned session.
- All stop-path functions now protocol-scoped: `_stop_session` reads PROTOCOL from session file, `_kill_by_port(port, proto)` uses protocol-specific ss flags, `check_port_freed(port, proto)` checks only the specified protocol.
- Session names include protocol suffix for dual-stack uniqueness.

---

## [2.1.0] - 2026-03-20

### Added
- `--dual-stack` flag on **all modes**.
- `get_alt_protocol()` utility function.
- Session error logs (`session-<SID>-error.log`).

### Fixed
- **Critical: Terminal blocking on launch.** `sid="$(launch_socat_session ...)"` used `$()` subshell capture which waited for all child stdout FDs to close. Fix: `LAUNCH_SID` global variable replaces subshell capture.
- **Critical: Wrong PID tracked.** `setsid cmd &` + `$!` captured the dead setsid wrapper PID. Fix: PID-file handoff pattern where bash writes `$$` before `exec` replaces it with socat.
- **Critical: SIGTERM→SIGKILL fallback** caused by wrong PGID from stale wrapper PID.
- Stop grace period increased from 3s to 5s.

### Changed
- `build_socat_redirect_cmd` now protocol-aware.

---

## [2.0.0] - 2026-03-20

### Added
- **Session ID system**: 8-character hex IDs from `/proc/sys/kernel/random/uuid`.
- **`.session` metadata files** with 13 fields: SESSION_ID, PID, PGID, MODE, PROTOCOL, LOCAL_PORT, REMOTE_HOST, REMOTE_PORT, SOCAT_CMD, STARTED, CORRELATION, LAUNCHER_PID, SESSION_NAME.
- **`setsid` process group isolation**: each session runs in its own process group.
- **9-step stop sequence** with SIGTERM, SIGKILL, kill-by-port, and port-freed verification.
- Session lookup functions: `session_find_by_name`, `session_find_by_port`, `session_find_by_pid`.
- Dead session cleanup: `session_cleanup_dead`, `_cleanup_orphaned_socat`.
- v1 session file migration on startup.

### Fixed
- All `((count++))` expressions protected with `|| true` for `set -e` compatibility.

### Changed
- `setsid` process group isolation for full session detachment from parent shell.

---

## [1.0.0] - 2026-03-20

### Added
- Initial release.
- Six operational modes: listen, batch, forward, tunnel, redirect, status/stop.
- PID-file tracking for session management.
- Watchdog auto-restart with exponential backoff.
- Structured logging with correlation IDs.
- Input validation for all user-supplied data.
- Auto-generated TLS certificates for tunnel mode.
- Signal handling and cleanup on exit.

---

## Version Comparison

| Feature | v1.0 | v2.0 | v2.1 | v2.2 | v2.3 | v2.4 | v2.5 |
|---------|------|------|------|------|------|------|------|
| Session IDs | ❌ PID-based | ✅ 8-char hex | ✅ | ✅ | ✅ | ✅ | ✅ |
| Process groups | ❌ | ✅ setsid | ✅ | ✅ | ✅ | ✅ | ✅ |
| PID tracking | ⚠️ Wrapper PID | ⚠️ Wrapper PID | ✅ PID-file handoff | ✅ | ✅ | ✅ | ✅ |
| Non-blocking launch | ❌ Hangs | ❌ Hangs | ✅ Global var | ✅ | ✅ | ✅ | ✅ |
| Protocol-scoped stop | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Dual-stack | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Capture (all modes) | ❌ | ❌ | ❌ | ❌ redirect only | ✅ | ✅ readable `-v -x` | ✅ |
| `--proto` on tunnel | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Argv-based launch | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| `--socat-opts` allowlist | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Access control (`--allow`/`--tcpwrap`) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Cert key-type (RSA/EC) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Audit store (SQLite) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| `SOCAT_MANAGER_BASE` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Log format (text/JSON) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Log-level threshold | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Modular `lib/` build | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Interactive menu | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Test suite | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ 319 tests |
| CI matrix (multi-distro) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
