# Security Policy

## Reporting Vulnerabilities

**Do not open a public issue for security vulnerabilities.** Public disclosure before a fix is available puts all users at risk.

### How to Report

1. **GitHub Security Advisories** (preferred): Navigate to the repository's **Security** tab → **Report a vulnerability**
2. Direct contact via the repository owner's GitHub profile

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Impact assessment (what can an attacker do?)
- Affected version(s)
- Suggested fix (if you have one)

### Response Timeline

| Action | Target |
|--------|--------|
| Acknowledgment | 48 hours |
| Initial assessment | 5 business days |
| Fix development | Depends on severity |
| Coordinated disclosure | After fix is released |

### Severity Classification

| Severity | Response Target | Examples |
|----------|----------------|----------|
| **Critical** | Fix within 48 hours | Remote code execution, privilege escalation |
| **High** | Fix within 7 days | Command injection via unsanitized input |
| **Medium** | Fix within 30 days | Information disclosure, path traversal |
| **Low** | Next release | Minor information leak, hardening improvement |

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.3.x | ✅ Active |
| 2.2.x | ⚠️ Critical fixes only |
| 2.1.x | ❌ End of life |
| 2.0.x | ❌ End of life |
| 1.x.x | ❌ End of life |

## Threat Model

### In Scope

| Threat | Mitigation |
|--------|-----------|
| Command injection via CLI arguments | All inputs validated by `validate_*` functions; shell metacharacters rejected |
| Path traversal via `--logfile` or `--file` | `validate_file_path` rejects `..`, `;`, `\|`, backticks |
| Session file tampering | `sessions/` directory permissions 700, session files 600 |
| Private key exposure | TLS keys generated with 600 permissions |
| Unauthorized port binding | Privileged ports require root; script does not elevate privileges |
| Process impersonation via PID reuse | Session files include PGID, correlation ID, and multiple verification checks |

### Out of Scope

- Network-level attacks (MITM on socat traffic without TLS)
- Denial of service via resource exhaustion (socat's responsibility)
- Physical access to the host
- Vulnerabilities in socat, openssl, or the Linux kernel
- Social engineering

## Implemented Security Controls

1. **Input validation** on all user-supplied data at the entry boundary:
   - `validate_socat_opts()` - two passes for `--socat-opts`: a character whitelist (`[a-zA-Z0-9=,.:/_-]`) and a keyword allowlist that permits only known socat options and rejects everything else, including `exec`, `system`, and `shell`
   - `validate_session_name()` - whitelist for `--name` (`[a-zA-Z0-9._-]`, max 64 chars)
   - `validate_source_range()` - CIDR validation and host-bit masking for `--allow`; `validate_tcpwrap_name()` for `--tcpwrap`
   - `stop --pid` validated as numeric-only before use
2. **Restrictive file permissions** (700 on directories, 600 on session files and keys)
3. **No privilege escalation** - the script never calls `sudo` internally
4. **Process group isolation** - sessions cannot interfere with each other
5. **Signal file coordination** - prevents watchdog from overriding intentional stops
6. **ShellCheck compliance** - static analysis on every commit via CI
7. **Zero `eval` and no shell re-parsing at launch** - the socat command is tokenized once into an argument array (`read -ra`) and executed argv-based through a fixed launcher (`exec "$@"`) with `argv[0]` pinned to `socat`. The command is never passed back through a shell, so a validated option value cannot be re-interpreted as shell syntax
8. **Source-based access control** - optional `--allow <CIDR>` restricts listeners to a source network, and `--tcpwrap <name>` engages libwrap; both are validated before launch
9. **Session concurrency control** - advisory file locking via `flock` on the session directory
10. **Resource exhaustion protection** - `MAX_SESSIONS=256` limit enforced at launch
11. **Capture log protection** - traffic capture files created with `chmod 600`
12. **Optional audit trail** - when `sqlite3` is present, lifecycle events are recorded with SQL-escaped values and optional remote-host redaction

## Known Limitations

1. **Self-signed certificates** - tunnel mode auto-generates self-signed certs by default (no CA validation)
2. **Plaintext session files** - session metadata is stored as plaintext key-value files
3. **No authentication** - the management interface (CLI) has no authentication layer
4. **Log file permissions** - log files are created with default umask (typically 644)
5. **No encryption at rest** - capture logs contain raw traffic in hex format
6. **Shared host risk** - other users on the same host with appropriate permissions can read session files

## Secure Deployment Recommendations

1. Run with a dedicated service account, not root (except for privileged ports)
2. Use a virtual environment to isolate per-engagement data
3. Set restrictive umask before running: `umask 077`
4. Use `--cert` and `--key` with properly CA-signed certificates for tunnel mode in production
5. Monitor capture logs for sensitive data and purge after use
6. Deploy behind a firewall - socat listeners are accessible to any client that can reach the host
