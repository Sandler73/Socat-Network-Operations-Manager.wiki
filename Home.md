<p align="center">
  <img src="https://github.com/Sandler73/Socat-Network-Operations-Manager/blob/main/assets/images/Socat%20Network%20Operations%20Manager%20Banner.jpg" 
       alt="Socat Network Operations Manager" 
       width="50%" />
</p>

# Socat Network Operations Manager

Welcome to the **Socat Network Operations Manager** wiki - the documentation hub for `socat_manager.sh`.

## What Is This?

A production-grade bash utility that wraps [socat](http://www.dest-unreach.org/socat/) into a full session-managed network operations platform. Seven operational modes, process group isolation, protocol-scoped lifecycle management, traffic capture, watchdog auto-restart, and a 319-test CI suite verified across 8 Linux distributions.

## Quick Navigation

| Page | Description |
|------|-------------|
| **[[Quick Start Guide]]** | Install and run your first listener in 60 seconds |
| **[[Usage Guide]]** | Complete reference for all modes, flags, and features |
| **[[Configuration Reference]]** | Every CLI flag, config file, and environment variable |
| **[[Operational Scenarios]]** | Real-world playbooks: relays, tunnels, honeypots, labs |
| **[[Architecture and Design]]** | Internal design: session system, PID tracking, stop sequence |
| **[[Troubleshooting Guide]]** | Common issues, diagnostics, and solutions |
| **[[FAQ]]** | Frequently asked questions |
| **[[Development Guide]]** | Set up a dev environment and run the test suite |
| **[[Developer Guide]]** | Internal API reference for extending the script |
| **[[Contributing]]** | How to submit changes, coding standards, PR process |
| **[[Security Policy]]** | Vulnerability reporting, threat model, secure deployment |
| **[[Changelog]]** | Version history with detailed change descriptions |

## Key Features

- **Interactive menu** - run with no arguments for a guided, menu-driven interface with input validation and cancel support at every prompt
- **7 operational modes** - listen, batch, forward, tunnel (TLS), redirect, status, stop - plus an `audit` command for the event history
- **Session management** - 8-character hex session IDs, `.session` metadata files, process group isolation via `setsid`
- **Protocol-scoped operations** - TCP and UDP treated as independent resources; stopping one never kills the other
- **Dual-stack** - `--dual-stack` on any mode launches both TCP and UDP simultaneously
- **Traffic capture** - `--capture` enables a readable hex-plus-ASCII trace via socat's `-v -x`
- **Watchdog** - `--watchdog` auto-restarts crashed sessions with exponential backoff
- **Configurable logging** - `--log-level` severity threshold and `--log-format text|json` (NDJSON) for log shippers
- **Optional audit trail** - SQLite-backed event history when `sqlite3` is present
- **Cross-platform** - CI-verified on Ubuntu, Debian, Kali, Rocky Linux, AlmaLinux, Arch Linux

## Repository

- **Source**: [github.com/Sandler73/Socat-Network-Operations-Manager](https://github.com/Sandler73/Socat-Network-Operations-Manager)
- **Releases**: [Latest Release](https://github.com/Sandler73/Socat-Network-Operations-Manager/releases/latest)
- **Issues**: [Report a Bug](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues/new?template=bug_report.md) · [Request a Feature](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues/new?template=feature_request.md)
- **License**: MIT
