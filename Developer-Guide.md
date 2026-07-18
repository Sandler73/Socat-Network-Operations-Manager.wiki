# Developer Guide

Internal API reference for developers who want to understand, modify, or extend the script. This page documents the function signatures, return codes, and calling conventions.

> Looking for how to set up a dev environment, build the single-file script from `lib/`, and run the tests? See the **Development Guide**. This page is the function-level API reference.

## Function Categories

The single-file script is generated from numbered modules under `lib/`, assembled in filename order. Each module owns a function group:

| Module | Group |
|--------|-------|
| `10_logging.sh` | Logging, log-level threshold, log-format (text/JSON) |
| `15_display.sh` | Colors, banners, formatting |
| `20_validation.sh` | Input sanitization, normalization, access-control filters |
| `30_session.sh` | Session register, read, find, list, cleanup, launch |
| `35_port.sh` | Port availability and protocol helpers |
| `40_builders.sh` | Construct socat command strings |
| `45_cert.sh` | Self-signed certificate generation |
| `50_audit.sh` | Optional SQLite audit store |
| `55_watchdog.sh` | Supervised launch and restart supervisor |
| `60_modes.sh` | One handler per operational mode |
| `70_signal.sh` | Signal and cleanup handling |
| `72_depcheck.sh` | Dependency checker |
| `74_help.sh` | Per-mode help text |
| `76_compat.sh` | Portability shims |
| `80_menu.sh` | Interactive menu system |
| `90_main.sh` | Argument pre-parse and mode dispatch |

As of v2.5.1 the assembled script is roughly 5,700 lines across 18 modules (114 functions).

---

## Logging Functions

A single writer, `_log_write`, backs the severity helpers. It applies the level
threshold and renders each line in the active format.

### _log_write

```bash
_log_write <LEVEL> <message> [component]
# Writes one entry to the master log (and, for warnings and above, the console).
# Suppressed when rank(LEVEL) < rank(LOG_LEVEL). --verbose forces the DEBUG
# threshold. Honors LOG_FORMAT (text|json).
```

### _log_level_rank

```bash
_log_level_rank <LEVEL>
# Output: numeric rank for DEBUG(10) < INFO(20) < WARNING(30) < ERROR(40) <
#         CRITICAL(50). Used to compare a message level against LOG_LEVEL.
```

### _json_escape

```bash
_json_escape <string>
# Output: the input with backslash and double-quote escaped (backslash first),
#         for safe embedding in a JSON log line when LOG_FORMAT=json.
```

### Severity helpers

```bash
log_debug | log_info | log_success | log_warning | log_error | log_critical
#   <message> [component]
# Thin wrappers over _log_write at the named level. log_session records a
# session lifecycle event.
```

`LOG_LEVEL` (default INFO) and `LOG_FORMAT` (default text) are set from the CLI
(`--log-level`, `--log-format`), from `SOCAT_MANAGER_LOG_LEVEL` /
`SOCAT_MANAGER_LOG_FORMAT`, or forced to DEBUG by `-v`/`--verbose`. All three are
parsed in the global pre-parse (see Argument Pre-Parse) so they apply before,
after, or without a mode, and are exported for the watchdog re-exec.

---

## Validation Functions

All validation functions return 0 on success, 1 on failure. They write normalized output to stdout where applicable.

### validate_port

```bash
validate_port <port>
# Returns: 0 if valid (1-65535, numeric), 1 if invalid
# Output: none
```

### validate_port_range

```bash
validate_port_range <range>
# Input: "8000-8010"
# Returns: 0 if valid (start < end, both valid ports, ≤1000 range), 1 if invalid
# Output: none
```

### validate_port_list

```bash
validate_port_list <list>
# Input: "8080,8081,8082" or "8080;8081;8082" (semicolons normalized to commas)
# Returns: 0 if at least one valid port, 1 if entirely invalid
# Output: cleaned, comma-separated list with invalid entries removed
```

### validate_hostname

```bash
validate_hostname <host>
# Accepts: IPv4, IPv6, RFC 1123 hostnames
# Rejects: shell metacharacters (;|`$)
# Returns: 0 if valid, 1 if invalid
# Output: none
```

### validate_protocol

```bash
validate_protocol <proto>
# Input: tcp, tcp4, tcp6, udp, udp4, udp6 (case-insensitive)
# Returns: 0 if valid, 1 if invalid
# Output: normalized string (tcp → tcp4, udp → udp4)
```

### validate_socat_opts

```bash
validate_socat_opts <opts>
# Two-pass validation of a comma-separated --socat-opts value:
#   Pass 1 - character whitelist: [a-zA-Z0-9=,.:/_-] only (rejects shell
#            metacharacters, whitespace, and redirection).
#   Pass 2 - keyword allowlist: each comma-separated token must be a known
#            bare flag (reuseaddr, fork, keepalive, ...) or a known key=value
#            option matched on its key (bind=, mode=, cert=, verify=, ...).
#            Underscores in keys are normalized to hyphens. Anything not on the
#            allowlist (notably exec, system, and shell) is rejected.
# Returns: 0 if safe, 1 if a forbidden character or unlisted keyword is present
```

### validate_session_name

```bash
validate_session_name <name>
# Whitelist: [a-zA-Z0-9._-], max 64 characters
# Returns: 0 if valid, 1 if invalid
```

### validate_file_path

```bash
validate_file_path <path>
# Rejects: path traversal (..), shell metacharacters (;|`$)
# Returns: 0 if valid, 1 if invalid
# Output: none
```

### validate_session_id

```bash
validate_session_id <sid>
# Accepts: exactly 8 lowercase hex characters
# Returns: 0 if valid, 1 if invalid
# Output: none
```

### validate_source_range

```bash
validate_source_range <cidr>
# Input: an IPv4 or IPv6 CIDR for the --allow source filter (e.g. 10.0.0.0/24)
# Validates structure, masks host bits, and normalizes to canonical form
# Returns: 0 if valid, 1 if invalid
# Output: normalized network/prefix (host bits cleared)
```

### _expand_ipv6

```bash
_expand_ipv6 <ipv6>
# Expands a validated IPv6 address to eight colon-separated groups, resolving
# any "::" compression. Used by validate_source_range to mask host bits.
# Output: fully expanded address
```

### validate_tcpwrap_name

```bash
validate_tcpwrap_name <name>
# Input: the daemon name used for the socat tcpwrap option (--tcpwrap)
# Whitelist: [a-zA-Z0-9._-], non-empty
# Returns: 0 if valid, 1 if invalid
```

### build_filter_opts

```bash
build_filter_opts <source_range> <tcpwrap_name>
# Assembles the socat address suffix for access control from a validated
# --allow range and/or --tcpwrap name (range=...,tcpwrap=...). Either may be
# empty; the result is empty when neither filter is requested.
# Output: comma-prefixed option fragment (or empty string)
```

---

## Session Management Functions

### generate_session_id

```bash
generate_session_id
# Returns: 0 on success, 1 if collision limit exceeded
# Output: 8-character lowercase hex string
```

Reads from `/proc/sys/kernel/random/uuid`, takes first 8 characters, lowercases. Retries up to 10 times on collision.

### session_register

```bash
session_register <sid> <name> <pid> <pgid> <mode> <proto> <port> <socat_cmd> [rhost] [rport]
# Creates: sessions/<sid>.session with all metadata fields
# Permissions: 600 on the session file
# Returns: 0
```

### session_unregister

```bash
session_unregister <sid>
# Removes: sessions/<sid>.session, sessions/<sid>.stop, sessions/<sid>.launching
# Returns: 0 (idempotent - no error if files don't exist)
```

### session_read_field

```bash
session_read_field <sid> <field_name>
# Output: field value (empty string if field or file not found)
# Returns: 0
# Example: session_read_field "a1b2c3d4" "PID" → "12345"
```

### session_find_by_name

```bash
session_find_by_name <name>
# Output: space-separated list of matching session IDs
# Returns: 0
```

### session_find_by_port

```bash
session_find_by_port <port>
# Output: space-separated list of matching session IDs (may include both TCP and UDP)
# Returns: 0
```

### session_find_by_pid

```bash
session_find_by_pid <pid>
# Output: matching session ID (or empty)
# Returns: 0
```

### session_is_alive

```bash
session_is_alive <sid>
# Returns: 0 if PID from session file is running, 1 otherwise
```

### session_get_all_ids

```bash
session_get_all_ids
# Output: space-separated list of all registered session IDs
# Returns: 0
```

### session_cleanup_dead

```bash
session_cleanup_dead
# Removes session files for processes that are no longer running
# Output: log messages for each cleaned session
# Returns: 0
```

---

## Command Builder Functions

Each builder constructs a socat command string. They do NOT execute it.

### build_socat_listen_cmd

```bash
build_socat_listen_cmd <proto> <port> <logfile> [socat_opts] [capture]
# Output: complete socat command string
# Example output: "socat -v -x TCP4-LISTEN:8080,reuseaddr,fork OPEN:/tmp/log.txt,creat,append"
```

### build_socat_forward_cmd

```bash
build_socat_forward_cmd <proto> <lport> <rhost> <rport> [remote_proto] [capture]
# Output: complete socat command string
```

### build_socat_tunnel_cmd

```bash
build_socat_tunnel_cmd <lport> <rhost> <rport> <cert> <key> [capture]
# Output: complete socat command string with SSL options
```

### build_socat_redirect_cmd

```bash
build_socat_redirect_cmd <proto> <lport> <rhost> <rport> [capture]
# Output: complete socat command string
```

### Capture Flag

When `capture` is `"true"`, the builder prepends `-v -x` to the socat command. `-v` enables socat's verbose data transfer trace and `-x` renders that trace as hex plus printable ASCII, so binary protocols are human-readable in the capture log. The output is a text trace on stderr (redirected to the capture log), not a pcap file; use `tcpdump`/`tshark` separately if a pcap is required.

---

## Launch Infrastructure

### launch_socat_session

```bash
launch_socat_session <name> <mode> <proto> <port> <socat_cmd> [rhost] [rport] [stderr_redirect]
# Sets: LAUNCH_SID global variable (session ID of the launched session)
# Creates: session file, PID staging file (cleaned up after launch)
# Returns: 0 on success, 1 on failure
```

This is the core launch function. It:
1. Generates a session ID
2. Creates a PID staging file
3. Launches socat under `setsid` with PID-file handoff
4. Waits for the PID file to be written (up to 2 seconds)
5. Registers the session with all metadata
6. Sets `LAUNCH_SID` for the caller

**Important:** Do NOT call this inside `$()` - it launches background processes. Use the `LAUNCH_SID` global variable instead.

### get_alt_protocol

```bash
get_alt_protocol <proto>
# Output: the "other" protocol (tcp4 → udp4, udp4 → tcp4, tcp6 → udp6, udp6 → tcp6)
# Returns: 0
```

### check_port_available

```bash
check_port_available <port> <proto>
# Returns: 0 if port is available, 1 if in use
# Uses: ss (preferred) or netstat (fallback)
```

### check_port_freed

```bash
check_port_freed <port> <proto> [max_retries]
# Returns: 0 if port is freed, 1 if still in use after all retries
# Calls check_port_available in a retry loop
```

### Supervised launch and dispatch

```bash
_launch_session <...launch args...>
# The launch entry point used by mode handlers. Dispatches to
# launch_socat_session (direct) or launch_supervised_session (when --watchdog
# is requested). Both set LAUNCH_SID.

launch_supervised_session <...launch args...>
# Starts a detached supervisor (setsid, re-exec) that relaunches the socat
# session if it exits unexpectedly, refreshing the recorded PID/PGID on each
# restart. Returns the session ID via LAUNCH_SID.
```

---

## Certificate Functions

### generate_self_signed_cert

```bash
generate_self_signed_cert <cn> <cert_out> <key_out> [key_type]
# Generates a self-signed X.509 certificate and unencrypted key with openssl:
#   - SHA-256, 365-day validity
#   - subjectAltName built from the CN plus localhost and 127.0.0.1
#   - key_type: rsa (2048, default) or ec (prime256v1)
# Writes the certificate 644 and the key 600 under certs/.
# Returns: 0 on success, 1 if openssl is missing or generation fails
```

Used by tunnel mode when no `--cert`/`--key` pair is supplied. See the
[[Configuration Reference]] and the repository `certs/README.md` for the storage
convention and a manual generation command.

---

## Audit Functions

The audit store is optional. When `sqlite3` is available and auditing is not
disabled, session lifecycle events are recorded to a SQLite database and are
viewable with the `audit` command.

| Function | Purpose |
|----------|---------|
| `_audit_available` | True when `sqlite3` is on PATH |
| `_audit_enabled` | True when available and `SOCAT_MANAGER_AUDIT` is not false-like |
| `_audit_redaction_enabled` | True when `SOCAT_MANAGER_AUDIT_REDACT` is set, redacting remote hosts |
| `_audit_retention_days` | Resolves `SOCAT_MANAGER_AUDIT_RETENTION_DAYS` (0 = keep all) |
| `_audit_db_path` | Resolves `SOCAT_MANAGER_AUDIT_DB` or the default `audit/audit.db` |
| `_audit_sql_text` / `_audit_sql_int` | Escape a text or integer value for safe SQL literals |
| `_audit_init` | Creates the schema and applies retention pruning |
| `_audit_record_event` | Inserts one lifecycle event (launch, stop, ...) |

All text values are single-quote escaped through `_audit_sql_text`, so operator
input cannot break out of the SQL literal.

---

## Argument Pre-Parse

`main()` runs a global pre-parse before dispatching to a mode. It recognizes the
global options `--log-format <text|json>`, `--log-level <LEVEL>`, and
`-v`/`--verbose` anywhere in the argument list (before the mode, after it, or on
their own), applies them, exports the resolved logging environment for the
watchdog re-exec, and passes the remaining arguments through to the mode. Because
verbose and the log options are consumed here, every documented global option is
recognized regardless of position; a bare `-v` with no mode opens the interactive
menu in verbose mode.

---

## Adding a New Mode

To add a new operational mode:

1. **Create the mode handler function:**
   ```bash
   mode_mymode() {
       local port="" rhost="" ...
       # Parse arguments
       while [[ $# -gt 0 ]]; do
           case "$1" in
               --port) port="$2"; shift 2 ;;
               --help|-h) show_mymode_help; return 0 ;;
               *) log_error "Unknown mymode option: $1"; return 1 ;;
           esac
       done
       # Validate inputs
       validate_port "${port}" || { log_error "Invalid port"; return 1; }
       # Build command
       local cmd
       cmd="$(build_socat_mymode_cmd ...)"
       # Launch
       launch_socat_session "mymode-${proto}-${port}" "mymode" "${proto}" "${port}" "${cmd}"
   }
   ```

2. **Create the command builder:**
   ```bash
   build_socat_mymode_cmd() { ... echo "${cmd}"; }
   ```

3. **Create the help function:**
   ```bash
   show_mymode_help() { cat << 'HELPEOF' ... HELPEOF }
   ```

4. **Register in the main dispatcher** (the `case` block in `main()`):
   ```bash
   mymode) mode_mymode "${@:2}" ;;
   ```

5. **Add to main help** (`show_main_help`)

6. **Add tests** in a new file or in `extended.bats`

7. **Update documentation:** README, USAGE_GUIDE, CHANGELOG, wiki

---

## Code Style

- **Function headers:** Every non-trivial function must have a comment block with Description, Parameters, Returns, and Output
- **Variable quoting:** Quote every `${variable}` expansion
- **Error handling:** `((count++)) || true` under `set -e`
- **No `$()` for launch functions:** Use global variables for functions that spawn background processes
- **ShellCheck clean:** No warnings at `--severity=warning`

---

## Interactive Menu System

The menu system is implemented as a set of `_menu_*` functions that collect
and validate input, then call `main()` with the constructed argument array.

### Key Functions

| Function | Purpose |
|----------|--------|
| `interactive_menu` | Root menu loop - displays options, dispatches to submenus |
| `_menu_listen`, `_menu_batch`, etc. | Per-mode submenus with guided input |
| `_menu_prompt` | Core input function - returns user input or `_MENU_CANCEL` on `q`/`quit`/`cancel`/`back` |
| `_menu_prompt_port` | Port input with validation loop |
| `_menu_prompt_host` | Hostname input with validation loop |
| `_menu_prompt_protocol` | Protocol selection menu |
| `_menu_prompt_yn` | Yes/no prompt with default |
| `_menu_collect_common_flags` | Collects protocol, dual-stack, capture, watchdog, name for any mode |
| `_menu_check_deps` | Dependency checker with version detection |

### Cancel Convention

All `_menu_prompt*` functions return exit code 2 on cancel. Submenus
catch code 2 and call `_menu_cancelled` to display feedback and return
to the root menu.

---

## Return Code Conventions

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Expected failure (port in use, validation failed, session not found) |
| 2 | Usage error (missing required flag, unknown option) |
