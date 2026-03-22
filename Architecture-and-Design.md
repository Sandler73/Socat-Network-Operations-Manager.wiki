# Architecture and Design

Deep dive into the internal design decisions, session system, process isolation, and stop sequence. This page explains **why** the code works the way it does.

## Design Principles

1. **Every session is independently manageable** — start, stop, and inspect any session without affecting others
2. **Protocol scoping** — TCP and UDP on the same port are treated as completely independent resources
3. **Process group isolation** — each session runs in its own `setsid` process group, cleanly killable without affecting the management script
4. **Crash resilience** — the watchdog detects and restarts crashed sessions, and deliberate stops are distinguishable from crashes
5. **No external dependencies beyond socat** — the session management layer uses only bash builtins and standard coreutils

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

**The solution** — PID-file handoff:

```bash
pid_file="${SESSION_DIR}/${sid}.launching"
inner_script="echo \$\$ > '${pid_file}'; exec ${socat_cmd}"
setsid bash -c "${inner_script}" &>/dev/null &
disown
```

What happens:
1. `setsid` creates a new session and process group
2. `bash -c` starts as the session leader
3. `echo $$` writes bash's PID to the staging file
4. `exec socat ...` replaces bash with socat, keeping the same PID
5. The parent reads the PID from the staging file

Under `setsid`, the target process's PID equals its PGID (it's the session leader). This means `kill -TERM -${pid}` kills the entire process group.

### Why `disown`?

Without `disown`, the background process remains in the shell's job table. When the shell exits, it may:
- Print "terminated" messages
- Wait for the job to finish
- Send SIGHUP to the job

`disown` removes the process from the job table entirely.

### Why `&>/dev/null`?

Without redirecting stdout/stderr away from the parent, any `$()` subshell that wraps the launch function will block waiting for all FDs on its stdout pipe to close. The background process inherits the pipe FD and keeps it open. This manifests as the script hanging after launching a session.

## Stop Sequence Design

### Why 9 Steps?

Process termination on Linux is not instantaneous. The stop sequence handles:
- Processes that respond to SIGTERM (steps 3-4)
- Processes that ignore SIGTERM (step 6 — SIGKILL)
- Processes with children that survive parent death (step 7 — kill by port)
- Race conditions between stop and port release (step 8 — verify)
- Watchdog interference (step 2 — stop signal file)

### The Sequence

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

## Watchdog Architecture

### Problem Statement

Long-running socat processes can crash due to network errors, resource exhaustion, or signal interference. Without a watchdog, crashed sessions leave dead metadata and unmonitored ports.

### Design

The watchdog is a background monitor loop associated with each session:

```
while true:
    sleep backoff_interval
    if .stop file exists → exit (deliberate stop)
    if PID is alive → continue (healthy)
    if PID is dead:
        log crash detection
        relaunch socat with same parameters
        increase backoff (exponential, capped at 60s)
```

### Backoff Strategy

| Restart | Delay |
|---------|-------|
| 1st | 2s |
| 2nd | 4s |
| 3rd | 8s |
| 4th | 16s |
| 5th | 32s |
| 6th+ | 60s (capped) |

### Stop Coordination

The `.stop` signal file is the coordination mechanism between the stop command and the watchdog. Without it:
1. User runs `socat-manager stop --name session-x`
2. Stop kills the socat process
3. Watchdog detects the dead PID
4. Watchdog restarts socat
5. User sees the session come back to life

With the `.stop` file:
1. Stop touches `sessions/${sid}.stop`
2. Stop kills the socat process
3. Watchdog detects the dead PID
4. Watchdog checks for `.stop` file → found → exit watchdog loop
5. Session stays dead as intended

## Script Structure

The script follows a strict ordering:

```
1. Shebang + header comments
2. set -euo pipefail
3. Readonly constants and configuration
4. Color/formatting utilities
5. Logging functions
6. Validation functions (validate_*)
7. Session management functions (session_*)
8. Command builder functions (build_socat_*_cmd)
9. Launch infrastructure (launch_socat_session, watchdog)
10. Mode handlers (mode_listen, mode_batch, etc.)
11. Help functions (show_*_help)
12. Signal handling
13. Main function + source guard
```

New functions should be placed in the appropriate section. The ordering ensures that functions are defined before they're called (required under `set -e`).
