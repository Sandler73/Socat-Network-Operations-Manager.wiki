# Troubleshooting Guide

Common issues, diagnostics, and solutions.

---

## Session Won't Start

### "Port already in use"

Another process is listening on the requested port.

**Diagnose:**

```bash
# Check what's on the port (TCP)
ss -tlnp | grep :8080

# Check what's on the port (UDP)
ss -ulnp | grep :8080
```

**Fix:** Stop the conflicting process, choose a different port, or use a different protocol:

```bash
socat-manager listen --port 8081
# Or if TCP is taken but UDP is free:
socat-manager listen --port 8080 --proto udp4
```

### "Permission denied" on Ports Below 1024

Privileged ports require root:

```bash
sudo socat-manager listen --port 443
```

### "socat: not found"

socat is not installed or not on PATH:

```bash
# Debian/Ubuntu
sudo apt-get install -y socat

# RHEL/Rocky/Alma
sudo dnf install -y socat

# Arch
sudo pacman -S socat

# Verify
which socat
socat -V | head -2
```

---

## Session Started but No Data Captured

### Capture Not Enabled

Traffic capture requires the `--capture` flag:

```bash
socat-manager listen --port 8080 --capture
```

Without `--capture`, socat runs without the `-v` verbose flag and no traffic hex dump is produced.

### Capture Log Location

Capture logs are in the `logs/` directory:

```bash
ls logs/capture-*
```

The filename includes the protocol, port, and timestamp:

```
logs/capture-tcp4-8080-2026-03-20T14:30:00.log
```

---

## Session Shows in Status but Port Isn't Listening

### Stale Session File

The socat process died but the session file wasn't cleaned up.

**Diagnose:**

```bash
socat-manager status --detail
# Check if the PID listed is actually running:
ps -p <PID>
```

**Fix:**

```bash
socat-manager status --cleanup
```

This removes session files for processes that are no longer running.

---

## Stop Doesn't Work

### Session Still Running After `stop --all`

The 9-step stop sequence handles most cases, but if a process resists SIGKILL (kernel-level hang, zombie state), manual intervention may be needed:

```bash
# Check for zombies
ps aux | grep socat | grep -v grep

# Force kill by PID
kill -9 <PID>

# Clean up session files
socat-manager status --cleanup
```

### Wrong Session Stopped (Cross-Protocol Kill)

If stopping a TCP session also kills a UDP session on the same port, you may have an older version of the script. This was fixed in v2.2.0 with protocol-scoped stop operations. Verify your version:

```bash
socat-manager --version
```

---

## Dual-Stack Issues

### Only One Protocol Starts

If `--dual-stack` only launches one session, the other protocol's port may already be in use:

```bash
socat-manager listen --port 8080 --dual-stack
socat-manager status
# Should show 2 sessions - check for error messages in logs
cat logs/socat_manager-*.log | tail -20
```

### Stopping One Protocol Kills Both

This is the cross-protocol kill bug present in older versions. Update to the latest version:

```bash
socat-manager --version
# Should be 2.2.0 or later
```

---

## Watchdog Issues

### Watchdog Keeps Restarting a Session

If the underlying issue isn't resolved (e.g., port conflict), the watchdog will keep restarting and failing. The exponential backoff prevents a tight loop, but the session will cycle.

**Diagnose:**

```bash
# Check session error log
cat logs/session-<SID>-error.log

# Check master log for restart entries
grep "restart" logs/socat_manager-*.log
```

**Fix:** Resolve the underlying issue, then restart:

```bash
socat-manager stop --name <session-name>
# Fix the issue (free the port, fix network, etc.)
socat-manager listen --port 8080 --watchdog
```

### Watchdog Doesn't Restart After Crash

The `.stop` signal file may exist from a previous manual stop:

```bash
ls sessions/*.stop
# If present, remove it:
rm sessions/<SID>.stop
```

---

## Log Issues

### Logs Directory Not Created

The `logs/` directory is created automatically on first use. If it's missing, the script may not have write permissions to its directory:

```bash
ls -la $(dirname $(which socat-manager))/
# Check for write permission on the installation directory
```

**Fix for `make install`:**

```bash
sudo mkdir -p /opt/tools/socat-manager/logs
sudo chown $(whoami) /opt/tools/socat-manager/logs
```

### Logs Growing Too Large

Capture logs can grow quickly under high traffic. Monitor and rotate:

```bash
# Check log sizes
du -sh logs/

# Archive old logs
tar czf logs-archive-$(date +%Y%m%d).tar.gz logs/
rm logs/capture-*.log  # Only capture logs, keep session/master logs
```

---

## Installation Issues

### `make install` Fails: "socat not found"

The install target verifies socat is present. Install socat first:

```bash
sudo apt-get install -y socat
sudo make install
```

### `socat-manager` Command Not Found After Install

The wrapper is installed to `/usr/local/bin/` by default. Verify it's on your PATH:

```bash
echo $PATH | tr ':' '\n' | grep local
ls -la /usr/local/bin/socat-manager
```

For user-local installs:

```bash
make install PREFIX=~/.local/socat-manager BINDIR=~/.local/bin
# Add to PATH if needed:
export PATH="$HOME/.local/bin:$PATH"
```

### `make verify` Fails

Run `make verify` after install to diagnose:

```bash
sudo make verify
```

This checks: command on PATH, version output, install directory, runtime directories, socat availability.

---

## Getting Help

If your issue isn't covered here:

1. Check the **[[FAQ]]** for common questions
2. Search [existing issues](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues)
3. [Open a bug report](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues/new?template=bug_report.md) with:
   - `socat-manager --version` output
   - OS and bash version (`bash --version`)
   - Steps to reproduce
   - Relevant log output from `logs/`
