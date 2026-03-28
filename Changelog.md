# Changelog

All notable changes to this project. Format follows [Keep a Changelog](https://keepachangelog.com/). Versioning follows [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Added
- Interactive menu system with guided input, validation, and cancel support
- ASCII art banner for the interactive menu
- Dependency check menu option

### Security (Audit Remediation — 22 findings, all fixed)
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

### Changed
- No-args behavior: interactive menu instead of help text
- Session file format v2.3
- Makefile v2.0.0: `test-smoke` target, `lint` on all bash files, `check-deps` includes flock, `dist` includes wiki + .github, `clean` removes test artifacts + lock files, `verify` checks menu
- Test suite: 220 tests (was 187). 33 new tests for audit functions
- `.shellcheckrc`: SC2015 and nameref documentation
- `.gitignore`: `sessions/.lock` added

---

## [2.3.0] - 2026-03-20

### Added
- `--capture` flag extended to **all operational modes** (listen, batch, forward, tunnel, redirect). Previously only redirect had capture support.
- `--proto` flag added to **tunnel mode** with TLS-aware validation: tcp/tcp4 accepted, tcp6 accepted with warning, udp rejected with guidance to use `forward --proto udp4`.
- `--capture` added to listen mode help text (was missing despite parser support).
- Source guard for testability: `if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then main "$@"; fi`
- Comprehensive test suite: 220 BATS tests across 6 test files.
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

| Feature | v1.0 | v2.0 | v2.1 | v2.2 | v2.3 |
|---------|------|------|------|------|------|
| Session IDs | ❌ PID-based | ✅ 8-char hex | ✅ | ✅ | ✅ |
| Process groups | ❌ | ✅ setsid | ✅ | ✅ | ✅ |
| PID tracking | ⚠️ Wrapper PID | ⚠️ Wrapper PID | ✅ PID-file handoff | ✅ | ✅ |
| Non-blocking launch | ❌ Hangs | ❌ Hangs | ✅ Global var | ✅ | ✅ |
| Protocol-scoped stop | ❌ | ❌ | ❌ | ✅ | ✅ |
| Dual-stack | ❌ | ❌ | ✅ | ✅ | ✅ |
| Capture (all modes) | ❌ | ❌ | ❌ | ❌ redirect only | ✅ |
| `--proto` on tunnel | ❌ | ❌ | ❌ | ❌ | ✅ |
| Test suite | ❌ | ❌ | ❌ | ❌ | ✅ 220 tests |
