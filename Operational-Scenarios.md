# Operational Scenarios

Real-world playbooks for common network operations tasks. Each scenario includes the commands, expected behavior, and cleanup steps.

---

## Scenario 1: Penetration Testing - Port Relay

**Objective:** Relay traffic from a compromised host to an internal target that isn't directly reachable from your attacking machine.

**Setup:** You have shell access on host A (10.0.0.50). Target host B (10.0.0.100) runs a web application on port 8080 that's only accessible from host A's network.

```bash
# On host A: forward local port 9090 to target's 8080
socat-manager forward --lport 9090 --rhost 10.0.0.100 --rport 8080

# From your attacking machine: access the target through host A
curl http://10.0.0.50:9090
```

**With traffic capture for post-engagement analysis:**

```bash
socat-manager forward --lport 9090 --rhost 10.0.0.100 --rport 8080 --capture
```

**Cleanup:**

```bash
socat-manager stop --all
```

---

## Scenario 2: Honeypot Listener Array

**Objective:** Deploy listeners on multiple common service ports to detect network scanning and unauthorized access attempts.

```bash
# Create a ports config file
cat > conf/honeypot.conf << 'EOF'
21
22
23
25
80
110
139
443
445
3319
3389
5432
8080
8443
EOF

# Launch all listeners with traffic capture and watchdog
socat-manager batch --config conf/honeypot.conf --capture --watchdog

# Verify all sessions
socat-manager status
```

**With dual-stack to catch both TCP and UDP scanning:**

```bash
socat-manager batch --config conf/honeypot.conf --dual-stack --capture --watchdog
```

**Monitoring:** Capture logs accumulate in `logs/capture-*`. Review them periodically or set up external log monitoring.

**Cleanup:**

```bash
socat-manager stop --all
```

---

## Scenario 3: TLS-Encrypted Tunnel for Database Access

**Objective:** Create a secure tunnel from a jump box to an internal database server, allowing remote tools to connect over TLS.

```bash
# On the jump box: TLS tunnel from local 5432 to the DB server
socat-manager tunnel --port 5432 --rhost db.internal --rport 5432

# From your workstation: connect through the TLS tunnel
psql -h jumpbox.example.com -p 5432 -U admin mydb
```

**With traffic capture for audit logging:**

```bash
socat-manager tunnel --port 5432 --rhost db.internal --rport 5432 --capture --watchdog
```

The tunnel auto-generates self-signed certificates. For production use, specify your own:

```bash
socat-manager tunnel --port 5432 --rhost db.internal --rport 5432 \
    --cert certs/server.pem --key certs/server.key
```

---

## Scenario 4: Lab Network - Multi-Service Port Forwarding

**Objective:** Set up a lab environment where multiple services on different VMs are accessible from a single management host.

```bash
# Web server (VM1: 192.168.56.101)
socat-manager forward --lport 8080 --rhost 192.168.56.101 --rport 80 --name web

# SSH (VM2: 192.168.56.102)
socat-manager forward --lport 2222 --rhost 192.168.56.102 --rport 22 --name ssh

# Database (VM3: 192.168.56.103)
socat-manager forward --lport 3307 --rhost 192.168.56.103 --rport 3319 --name db

# DNS relay (VM4: 192.168.56.104, UDP)
socat-manager forward --lport 5353 --rhost 192.168.56.104 --rport 53 --proto udp4 --name dns

# Check all sessions
socat-manager status --detail
```

**Cleanup individual services:**

```bash
socat-manager stop --name dns    # Stop DNS relay only
socat-manager stop --name web    # Stop web forward only
socat-manager status             # Verify remaining sessions
```

---

## Scenario 5: Traffic Inspection and Capture

**Objective:** Intercept and inspect traffic between a client and server for debugging or security analysis.

```bash
# Redirect client traffic through the manager with full capture
socat-manager redirect --lport 8080 --rhost api.internal --rport 443 --capture

# Client connects to localhost:8080 instead of api.internal:443
curl http://localhost:8080/api/v1/health
```

**Inspecting capture output:**

```bash
# Capture files are in logs/
ls -la logs/capture-*

# View captured traffic (hex dump format)
cat logs/capture-tcp4-8080-api.internal-443-*.log

# Search for specific patterns
grep -a "Authorization:" logs/capture-*.log
grep -a "Set-Cookie:" logs/capture-*.log
```

**Dual-stack capture for protocols that may use both TCP and UDP:**

```bash
socat-manager redirect --lport 53 --rhost ns1.internal --rport 53 \
    --dual-stack --capture
```

---

## Scenario 6: Resilient Long-Running Relay

**Objective:** Set up a relay that survives network disruptions and process crashes, running unattended for extended periods.

```bash
# Forward with watchdog enabled - auto-restarts on crash
socat-manager forward --lport 8080 --rhost backend.cluster --rport 80 \
    --watchdog --capture --name resilient-relay

# Check watchdog status and restart history
socat-manager status --detail

# The watchdog uses exponential backoff:
#   1st restart: 1s delay
#   2nd restart: 2s
#   3rd restart: 4s
#   ... up to 60s max (10 restarts max)
```

**Combine with batch for multiple resilient relays:**

```bash
socat-manager batch --ports 80,443,8080 --watchdog
```

---

## Scenario 7: Virtual Environment for Isolated Engagements

**Objective:** Run socat-manager in a self-contained environment for a specific engagement, keeping sessions, logs, and certificates separate from other projects.

```bash
# Create a venv for this engagement
make venv VENV_DIR=/opt/engagements/project-alpha/socat-env

# Activate
source /opt/engagements/project-alpha/socat-env/activate.sh

# All sessions, logs, and certs are now under the venv directory
socat-manager listen --port 8080 --capture
socat-manager status

# Deactivate when done
deactivate_socat

# The venv directory contains the complete engagement record:
ls /opt/engagements/project-alpha/socat-env/
#   sessions/  logs/  certs/  conf/  socat_manager.sh  activate.sh
```

---

## Tips

- **Always use `--capture` in security-sensitive scenarios** - you may need the traffic log for reporting
- **Use `--watchdog` for unattended operations** - especially on unreliable networks
- **Use `--name` for clarity** when running multiple sessions - makes `status` and `stop` output human-readable
- **Use virtual environments** to keep engagement data isolated
- **Clean up with `socat-manager stop --all`** at the end of every engagement
- **Root/sudo is required for ports below 1024** - run the management command with appropriate privileges
