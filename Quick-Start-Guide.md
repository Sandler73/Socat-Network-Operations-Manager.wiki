# Quick Start Guide

Get up and running in under 60 seconds.

## Prerequisites

You need **socat** and **bash 4.4+**. On Debian/Ubuntu:

```bash
sudo apt-get update && sudo apt-get install -y socat
```

On RHEL/Rocky/Alma:

```bash
sudo dnf install -y socat
```

On Arch:

```bash
sudo pacman -S socat
```

## Install

### Option A: System-Wide via Makefile (Recommended)

```bash
git clone https://github.com/Sandler73/Socat-Network-Operations-Manager.git
cd Socat-Network-Operations-Manager
sudo make install
socat-manager --version
```

This installs the script to `/opt/tools/socat-manager` and a wrapper command to `/usr/local/bin/socat-manager`.

### Option B: Run Directly (No Install)

```bash
git clone https://github.com/Sandler73/Socat-Network-Operations-Manager.git
cd Socat-Network-Operations-Manager
chmod +x socat_manager.sh
./socat_manager.sh --version
```

### Option C: From Release Tarball

```bash
curl -fsSL https://github.com/Sandler73/Socat-Network-Operations-Manager/releases/latest/download/socat-manager-v2.3.0.tar.gz | tar xz
cd socat-manager-v2.3.0
sudo make install
```

## Interactive Menu

Run with no arguments to launch the interactive menu:

```bash
socat-manager
# or
socat-manager menu
```

The menu provides guided input for every mode with validation and cancel support (type `q` at any prompt to return to the main menu).

## Your First Session

### Start a TCP Listener

```bash
socat-manager listen --port 8080
```

### Check What's Running

```bash
socat-manager status
```

### Stop Everything

```bash
socat-manager stop --all
```

## Mode Examples

### Listen — Single TCP/UDP Listener

```bash
socat-manager listen --port 8080
socat-manager listen --port 5353 --proto udp4
socat-manager listen --port 8080 --dual-stack --capture
```

### Batch — Multiple Listeners at Once

```bash
socat-manager batch --ports 8080,8081,8082
socat-manager batch --range 9000-9010
socat-manager batch --file conf/ports.conf
```

### Forward — Relay Traffic to a Remote Host

```bash
socat-manager forward --lport 8080 --rhost 10.0.0.5 --rport 80
socat-manager forward --lport 53 --rhost 10.0.0.1 --rport 53 --proto udp4
```

### Tunnel — TLS-Encrypted Tunnel

```bash
socat-manager tunnel --port 4443 --rhost 10.0.0.5 --rport 22
socat-manager tunnel --port 8443 --rhost db.internal --rport 3306 --capture
```

### Redirect — Transparent Port Redirection

```bash
socat-manager redirect --lport 80 --rhost 192.168.1.10 --rport 8080
socat-manager redirect --lport 443 --rhost backend --rport 8443 --dual-stack
```

### Status and Stop

```bash
socat-manager status
socat-manager status --detail
socat-manager stop --name listen-tcp4-8080
socat-manager stop --port 8080
socat-manager stop --all
```

## What's Next

- **[[Usage Guide]]** — Complete reference for all modes and flags
- **[[Configuration Reference]]** — Every option in one place
- **[[Operational Scenarios]]** — Real-world use case playbooks
