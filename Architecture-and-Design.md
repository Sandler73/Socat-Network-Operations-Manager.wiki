# Architecture and Design

Deep dive into the internal design decisions, session system, process isolation, and stop sequence. This page explains **why** the code works the way it does.

## System Overview

```mermaid
flowchart TB
    USER["User<br/>socat-manager &lt;mode&gt; [options]"] --> MAIN["main()"]

    MAIN --> |"listen/batch/forward<br/>tunnel/redirect"| LAUNCH_PATH
    MAIN --> |"status"| STATUS["mode_status()<br/><i>Read session files</i>"]
    MAIN --> |"stop"| STOP_PATH

    subgraph LAUNCH_PATH["Launch Path"]
        direction TB
        VALIDATE["Validate inputs<br/>validate_port, validate_hostname, ..."]
        BUILD["Build socat command<br/>build_socat_*_cmd()"]
        LAUNCH["launch_socat_session()<br/><i>setsid + PID-file handoff</i>"]
        REGISTER["session_register()<br/><i>Write .session file</i>"]
        VALIDATE --> BUILD --> LAUNCH --> REGISTER
    end

    subgraph STOP_PATH["Stop Path"]
        direction TB
        FIND["Find session(s)<br/>by name/port/pid/all"]
        READ_PROTO["Read PROTOCOL<br/>from .session file"]
        SIGNAL["Signal .stop file<br/>+ SIGTERM → SIGKILL"]
        VERIFY["check_port_freed()<br/><i>Protocol-scoped</i>"]
        CLEANUP["Remove session files"]
        FIND --> READ_PROTO --> SIGNAL --> VERIFY --> CLEANUP
    end

    LAUNCH --> |"--watchdog"| WATCHDOG["Watchdog loop<br/><i>Monitor → restart<br/>with backoff</i>"]

    subgraph RUNTIME["Runtime (per session)"]
        direction LR
        SOCAT(["socat process<br/><i>Own process group</i>"])
        SESSION_FILE[".session file<br/><i>PID, PGID, proto, port</i>"]
        LOGS["Log files<br/><i>Master, session,<br/>error, capture</i>"]
    end

    REGISTER --> RUNTIME

    style USER fill:#4a9eff,color:#fff
    style LAUNCH_PATH fill:#f0f7ff,stroke:#4a9eff
    style STOP_PATH fill:#fff0f0,stroke:#e74c3c
    style RUNTIME fill:#f0fff0,stroke:#27ae60
```

## Design Principles

1. **Every session is independently manageable** - start, stop, and inspect any session without affecting others
2. **Protocol scoping** - TCP and UDP on the same port are treated as completely independent resources
3. **Process group isolation** - each session runs in its own `setsid` process group, cleanly killable without affecting the management script
4. **Crash resilience** - the watchdog detects and restarts crashed sessions, and deliberate stops are distinguishable from crashes
5. **No external dependencies beyond socat** - the session management layer uses only bash builtins and standard coreutils

## Session ID System

### Why Session IDs?

PID-based tracking (v1.0) broke because:
- PIDs get reused by the OS after process death
- `setsid` wrapper PIDs die immediately, leaving stale references
- Multiple sessions on the same port (dual-stack) need unique identifiers

### Implementation

Session IDs are 8-character lowercase hex strings derived from `/proc/sys/kernel/random/uuid`:

```bash
uuid="$(cat /proc/sys/kernel/random/uuid)"
sid="${uuid:0:8}"
sid="${sid,,}"  # Lowercase
```

Collision checking: before use, verify that `sessions/${sid}.session` doesn't already exist. Retry up to 10 times.

### Session Naming

Session names are human-readable identifiers composed from the mode, protocol, port, and session ID:

```
listen-tcp4-8080-a1b2c3d4
redirect-udp4-53-e5f67890
```

The protocol suffix ensures dual-stack sessions on the same port have distinct names.

## Process Launch Architecture

### The PID-File Handoff Pattern

The critical challenge: launching a process under `setsid` and capturing its real PID.

**The problem** with `setsid cmd &; pid=$!`:
- `$!` captures the setsid wrapper PID
- The wrapper exits immediately after exec
- The captured PID is stale before you can use it

**The solution** - PID-file handoff:

```bash
# 1. Tokenize the built command into an argv array (a field split, NOT a shell
#    parse) and pin argv[0] to socat.
read -ra socat_argv <<< "${socat_cmd}"
[[ "${socat_argv[0]}" == "socat" ]] || fail

# 2. A FIXED launcher script with no interpolated user data. The variable parts
#    ride in as positional parameters ($1 = staging file, $2 = stderr target,
#    $3.. = socat argv), and the command is exec'd argv-based via "$@".
launcher='pf="$1"; tg="$2"; shift 2; echo $$ > "$pf"; exec "$@" >/dev/null 2>>"$tg"'
setsid bash -c "${launcher}" socat-launcher \
    "${pid_file}" "${target}" "${socat_argv[@]}" &>/dev/null &
```

What happens:
1. `setsid` creates a new session and process group
2. `bash -c "${launcher}"` starts as the session leader; the launcher text is a
   constant, so no user input is ever parsed as shell code
3. `echo $$` writes the launcher's PID to the staging file
4. `exec "$@"` replaces the launcher with socat, keeping the same PID; because
   the socat tokens arrive as positional parameters and are exec'd directly,
   metacharacters in an option value stay literal (defence in depth over the
   input-validation whitelist)
5. The parent reads the PID from the staging file
6. Under `setsid`, the process is fully detached - no `disown` needed since it is
   already in a separate session

Under `setsid`, the target process's PID equals its PGID (it's the session leader). This means `kill -TERM -${pid}` kills the entire process group. The watchdog uses the same launcher with an `inline` spawn mode so the supervisor can `wait` on socat directly.

### Launch Flow Diagram

```mermaid
sequenceDiagram
    participant M as socat_manager.sh<br/>(parent)
    participant S as setsid
    participant B as bash -c
    participant SC as socat<br/>(target process)
    participant F as .launching file
    participant SF as .session file

    M->>M: generate_session_id() → SID
    M->>F: Create staging file path
    M->>S: setsid bash -c "..." &>/dev/null &
    activate S
    S->>B: New session + process group
    activate B
    Note over B: PID = PGID<br/>(session leader)
    B->>F: echo $$ > .launching
    Note over F: PID written<br/>before exec
    B->>SC: exec socat ...<br/>(replaces bash, same PID)
    deactivate B
    activate SC
    deactivate S
    loop Poll for PID file (up to 2s)
        M->>F: Check file exists?
    end
    M->>F: Read PID from file
    F-->>M: PID (= PGID)
    M->>F: Remove staging file
    M->>M: sleep 0.3s (stability check)
    M->>SC: kill -0 PID (verify alive)
    SC-->>M: Process alive ✓
    M->>SF: session_register(SID, PID, PGID, ...)
    M->>M: LAUNCH_SID = SID
    Note over SC: socat runs independently<br/>in its own process group
```

### Why Each Component Matters

| Component | Without It |
|-----------|-----------|
| `setsid` | `kill -TERM -$pgid` kills the management script too |
| `echo $$ > pidfile` | You track the dead setsid wrapper PID |
| `exec` | Extra bash process sitting between you and socat |
| `&>/dev/null` | Subshell capture (`$()`) blocks waiting for FD close |
| `sleep 0.3` + `kill -0` | Silently register a session that died on startup |

> **Note:** `disown` is not used because `setsid` already creates a new session, fully detaching the child. The process is not in the parent shell's job table in any meaningful way since `setsid` moved it to a new session.

### Why `setsid` Eliminates the Need for `disown`

`setsid` creates an entirely new session and process group. The child process is no longer part of the parent's session, so:
- The parent shell doesn't track it in its job table
- The parent's exit doesn't send SIGHUP to the child
- No "terminated" messages appear on the parent's terminal
- `wait` in the parent never blocks on the child

This is stronger isolation than `disown`, which only removes a process from the job table while keeping it in the same session.

### Why `&>/dev/null`?

Without redirecting stdout/stderr away from the parent, any `$()` subshell that wraps the launch function will block waiting for all FDs on its stdout pipe to close. The background process inherits the pipe FD and keeps it open. This manifests as the script hanging after launching a session.

## Stop Sequence Design

### Why 9 Steps?

Process termination on Linux is not instantaneous. The stop sequence handles:
- Processes that respond to SIGTERM (steps 3-4)
- Processes that ignore SIGTERM (step 6 - SIGKILL)
- Processes with children that survive parent death (step 7 - kill by port)
- Race conditions between stop and port release (step 8 - verify)
- Watchdog interference (step 2 - stop signal file)

### The Sequence

```mermaid
flowchart TD
    START([stop --name / --port / --pid / --all]) --> S1

    S1["1. Read PROTOCOL from .session file"] --> S2
    S2["2. Touch .stop signal file<br/><i>Tells watchdog: do not restart</i>"] --> S3

    S3["3. kill -TERM -PGID<br/><i>SIGTERM → entire process group</i>"] --> S4
    S4["4. kill -TERM PID + pkill -TERM -P PID<br/><i>Belt and suspenders: direct + children</i>"] --> S5

    S5{"5. Wait up to 5s<br/>(0.5s intervals)<br/>Process dead?"}
    S5 -- "Yes" --> S8
    S5 -- "No (still alive)" --> S6

    S6["6. kill -KILL -PGID + kill -KILL PID<br/><i>SIGKILL - unblockable</i>"] --> S7

    S7["7. _kill_by_port(port, proto)<br/><i>Protocol-scoped fallback:<br/>find + kill any process on port/proto</i>"] --> S8

    S8{"8. check_port_freed(port, proto)<br/>Up to 3 retries, 0.5s delay"}
    S8 -- "Port freed" --> S9
    S8 -- "Still bound<br/>(TIME_WAIT)" --> S9

    S9["9. Remove .session + .stop + .launching files<br/><i>Cleanup only after termination</i>"] --> DONE([Session stopped])

    style S1 fill:#4a9eff,color:#fff
    style S2 fill:#f5a623,color:#fff
    style S3 fill:#e74c3c,color:#fff
    style S4 fill:#e74c3c,color:#fff
    style S6 fill:#c0392b,color:#fff
    style S7 fill:#8e44ad,color:#fff
    style S9 fill:#27ae60,color:#fff
```

**Detailed step reference:**

```
Step 1: Read PROTOCOL from session file
    → Ensures all subsequent port operations are protocol-scoped

Step 2: Touch .stop signal file
    → Watchdog sees this and knows not to restart

Step 3: kill -TERM -${PGID}
    → Sends SIGTERM to the entire process group

Step 4: kill -TERM ${PID} + pkill -TERM -P ${PID}
    → Direct signal to PID + all child processes (belt and suspenders)

Step 5: Wait STOP_GRACE_SECONDS (5s) in 0.5s intervals
    → Check if process died after each interval

Step 6: kill -KILL -${PGID} + kill -KILL ${PID}
    → SIGKILL (unblockable) if still alive

Step 7: _kill_by_port ${port} ${proto}
    → Protocol-scoped fallback: find any process on this port/protocol
      and kill it. Handles edge cases where PGID tracking failed.

Step 8: check_port_freed ${port} ${proto} 3
    → Verify the port is actually released (up to 3 retries with 0.5s delay)
      Handles TIME_WAIT and kernel port release delays.

Step 9: Remove session file + signal files
    → Cleanup only after successful termination
```

### Protocol Scoping in the Stop Path

The v2.2.0 cross-protocol kill bug occurred because stop-path functions didn't distinguish TCP from UDP. When stopping a TCP session on port 8080:

1. `check_port_freed` checked BOTH TCP and UDP on port 8080
2. Found the UDP session still listening
3. Called `_kill_by_port` which merged TCP and UDP PIDs
4. Killed the unrelated UDP session

The fix: every function in the stop path reads the session's `PROTOCOL` field and operates only on that protocol. `_kill_by_port(port, proto)` uses `-tln` for TCP and `-uln` for UDP. `check_port_freed(port, proto)` only verifies the specified protocol.

### Dual-Stack Session Independence

When `--dual-stack` is used, two completely independent sessions are created. This diagram shows how stopping TCP on port 8080 leaves UDP on 8080 untouched:

```mermaid
flowchart LR
    subgraph CMD["socat-manager listen --port 8080 --dual-stack"]
        direction TB
    end

    CMD --> TCP_SESSION
    CMD --> UDP_SESSION

    subgraph TCP_SESSION["TCP Session"]
        direction TB
        TCP_SID["SID: a1b2c3d4"]
        TCP_FILE["listen-tcp4-8080-a1b2c3d4.session<br/>PROTOCOL=tcp4<br/>PID=1001 · PGID=1001"]
        TCP_PROC(["socat TCP4-LISTEN:8080<br/>Process Group 1001"])
    end

    subgraph UDP_SESSION["UDP Session"]
        direction TB
        UDP_SID["SID: e5f67890"]
        UDP_FILE["listen-udp4-8080-e5f67890.session<br/>PROTOCOL=udp4<br/>PID=1002 · PGID=1002"]
        UDP_PROC(["socat UDP4-LISTEN:8080<br/>Process Group 1002"])
    end

    STOP["stop --name<br/>listen-tcp4-8080-a1b2c3d4"]

    STOP -->|"Reads PROTOCOL=tcp4<br/>from session file"| TCP_SESSION
    STOP -.-x|"Never touches<br/>UDP session"| UDP_SESSION

    style TCP_SESSION fill:#e74c3c22,stroke:#e74c3c
    style UDP_SESSION fill:#27ae6022,stroke:#27ae60
    style STOP fill:#e74c3c,color:#fff
```

## Watchdog Architecture

### Problem Statement

Long-running socat processes can crash due to network errors, resource exhaustion, or signal interference. Without a watchdog, crashed sessions leave dead metadata and unmonitored ports.

### Design

The watchdog is a background monitor loop associated with each session:

```mermaid
flowchart TD
    START([Session launched<br/>with --watchdog]) --> LAUNCH

    LAUNCH["Launch socat process<br/><i>argv-based exec, inline spawn</i>"] --> WAIT

    WAIT["wait $pid<br/><i>Block until process exits</i>"] --> CHECK_STOP

    CHECK_STOP{".stop file<br/>exists?"}
    CHECK_STOP -- "Yes" --> EXIT_CLEAN(["Exit watchdog<br/><i>Deliberate stop - do not restart</i>"])
    CHECK_STOP -- "No" --> CHECK_MAX

    CHECK_MAX{"restart_count ><br/>max_restarts?"}
    CHECK_MAX -- "Yes" --> EXIT_MAX(["Exit watchdog<br/><i>Max restarts exceeded</i>"])
    CHECK_MAX -- "No" --> BACKOFF

    BACKOFF["Sleep backoff interval<br/><i>1s → 2s → 4s → ... → 60s cap</i>"] --> LAUNCH

    style START fill:#4a9eff,color:#fff
    style WAIT fill:#f5a623,color:#fff
    style LAUNCH fill:#4a9eff,color:#fff
    style BACKOFF fill:#8e44ad,color:#fff
    style EXIT_CLEAN fill:#27ae60,color:#fff
    style EXIT_MAX fill:#e74c3c,color:#fff
```

> **Key design point:** The watchdog uses `wait $pid` (blocking) rather than a polling loop with `kill -0`. This means the watchdog consumes zero CPU while the session is healthy - it only wakes up when the process actually exits.

### Backoff Strategy

| Restart | Delay | Backoff Value |
|---------|-------|---------------|
| 1st | 1s | `backoff=1` (initial) |
| 2nd | 2s | `backoff *= 2` |
| 3rd | 4s | `backoff *= 2` |
| 4th | 8s | `backoff *= 2` |
| 5th | 16s | `backoff *= 2` |
| 6th | 32s | `backoff *= 2` |
| 7th+ | 60s | capped at 60 |

Maximum restarts before the watchdog gives up: `DEFAULT_WATCHDOG_MAX_RESTARTS` (default: 10).

### Stop Coordination

The `.stop` signal file is the coordination mechanism between the stop command and the watchdog. Without it:
1. User runs `socat-manager stop --name session-x`
2. Stop kills the socat process
3. `wait $pid` in the watchdog loop returns (process exited)
4. Watchdog sees no `.stop` file → interprets as a crash
5. Watchdog restarts socat
6. User sees the session come back to life

With the `.stop` file:
1. Stop touches `sessions/${sid}.stop`
2. Stop kills the socat process
3. `wait $pid` in the watchdog loop returns (process exited)
4. Watchdog checks for `.stop` file → found → exits loop
5. Session stays dead as intended

## Script Structure

The distributed `socat_manager.sh` is a single self-contained file, but it is
**generated**, not hand-edited. The source of truth is a set of numbered modules
under `lib/`, assembled in filename order by `scripts/build-dist.sh` (wired into
`make build`). Editing happens in `lib/`; the single file is rebuilt and a
build-sync check (`make verify-build`) proves the file matches the modules.

The module order is also the load order, so every function is defined before it
is called (required under `set -e`):

```
lib/00_preamble.sh   Shebang, header, set -euo pipefail
lib/05_constants.sh  Readonly constants and configuration (SCRIPT_VERSION, paths, limits)
lib/10_logging.sh    Logging, level threshold, text/JSON format
lib/15_display.sh    Colors, banners, formatting
lib/20_validation.sh Input validation, normalization, access-control filters
lib/30_session.sh    Session register/read/find/list/cleanup and direct launch
lib/35_port.sh       Port availability and protocol helpers
lib/40_builders.sh   socat command builders (build_socat_*_cmd)
lib/45_cert.sh       Self-signed certificate generation
lib/50_audit.sh      Optional SQLite audit store
lib/55_watchdog.sh   Supervised launch and restart supervisor
lib/60_modes.sh      Mode handlers (mode_listen, mode_batch, ...)
lib/70_signal.sh     Signal and cleanup handling
lib/72_depcheck.sh   Dependency checker
lib/74_help.sh       Per-mode help text
lib/76_compat.sh     Portability shims
lib/80_menu.sh       Interactive menu system
lib/90_main.sh       Argument pre-parse, mode dispatch, source guard
```

New functions go in the module that owns their group. After any `lib/` change,
run `make build` to regenerate the single file, then `make test` (which runs the
build-sync check first). See the [[Development Guide]] for the workflow and the
[[Developer Guide]] for function-level signatures.
