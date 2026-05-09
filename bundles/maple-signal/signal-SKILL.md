---
name: signal
description: Configure and operate Signal as a communication channel for OpenClaw. Use this skill whenever the agent needs to set up signal-cli, register a phone number, configure the OpenClaw Signal channel, restrict which numbers can send commands, troubleshoot delivery errors, or manage Signal group targets. Always read this skill before modifying Signal channel settings in openclaw.json or running signal-cli commands.
license: MIT
metadata:
  author: freeport-porter
  version: "1.1.0"
compatibility: Requires signal-cli (0.13.x recommended), Java 17+, curl, jq. OpenClaw must be installed. A dedicated phone number (SIM, VoIP, or Signal-registered number) is required — do not reuse a personal number.
---

# Signal Skill

[Signal](https://signal.org) provides end-to-end encrypted messaging. OpenClaw integrates with Signal via [signal-cli](https://github.com/AsamK/signal-cli), a command-line interface to the Signal protocol. Once configured, you can send commands to your agent and receive responses directly through Signal DMs or group chats.

> **Security reminder:** Use a dedicated phone number for your agent — not your personal Signal number. This isolates your personal conversations from agent traffic and lets you revoke access cleanly if needed.

---

## Prerequisites

1. **Java 17 or later** — required by signal-cli
2. **signal-cli** — see installation below
3. **A dedicated phone number** — SIM card, eSIM, or a VoIP number that can receive SMS verification
4. **OpenClaw** installed with the gateway service running

---

## Install signal-cli

### Linux (x86_64 / ARM64)

```bash
# Check latest release at: https://github.com/AsamK/signal-cli/releases
# NOTE: Verify the current release before installing — the version below may be outdated.
# ARM64 users: prefer 0.13.x series if newer releases cause illegal instruction errors.
SIGNAL_CLI_VERSION="0.13.24"   # Update to current release

wget https://github.com/AsamK/signal-cli/releases/download/v${SIGNAL_CLI_VERSION}/signal-cli-${SIGNAL_CLI_VERSION}-Linux.tar.gz
tar -xzf signal-cli-${SIGNAL_CLI_VERSION}-Linux.tar.gz
sudo mv signal-cli-${SIGNAL_CLI_VERSION} /opt/signal-cli
sudo ln -sf /opt/signal-cli/bin/signal-cli /usr/local/bin/signal-cli

# Verify
signal-cli --version
```

> **ARM64 note:** Some ARM64 boards (e.g., Cortex-A72) may encounter illegal instruction errors with newer releases. If this happens, try an older release (0.13.x series) or extract the tarball manually rather than using the installer script.

### macOS

```bash
brew install signal-cli
signal-cli --version
```

---

## Register Your Agent's Phone Number

### Step 1: Request verification code

```bash
# Replace +1XXXXXXXXXX with your agent's dedicated number (E.164 format)
signal-cli -u +1XXXXXXXXXX register
# Signal sends an SMS to the number with a 6-digit code
```

For VoIP numbers that can't receive SMS:

```bash
signal-cli -u +1XXXXXXXXXX register --voice
# Signal calls the number and reads the code aloud
```

### Step 2: Verify

```bash
signal-cli -u +1XXXXXXXXXX verify <6-DIGIT-CODE>
# On success: no output (exit 0)
```

### Step 3: Set a profile name (optional but recommended)

```bash
signal-cli -u +1XXXXXXXXXX updateProfile --name "YourAgentName"
# Note: Signal may log a warning about profile name length — this is cosmetic and can be ignored
```

---

## Start signal-cli as a Daemon

OpenClaw communicates with signal-cli via its JSON-RPC socket. The daemon must be running for the channel to work.

### Run as a systemd user service (recommended)

```bash
# Create the service file
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/signal-cli.service << 'EOF'
[Unit]
Description=signal-cli daemon
After=network.target

[Service]
ExecStart=/usr/local/bin/signal-cli -u +1XXXXXXXXXX daemon --socket /tmp/signal-cli.sock
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF

# Enable and start
systemctl --user daemon-reload
systemctl --user enable signal-cli
systemctl --user start signal-cli
systemctl --user status signal-cli
```

### Or run manually for testing

```bash
signal-cli -u +1XXXXXXXXXX daemon --socket /tmp/signal-cli.sock &
```

### Verify the socket is listening

```bash
ls -la /tmp/signal-cli.sock
# Should show a socket file (s---------  or srwxrwxrwx)
```

---

## Configure the Signal Channel in OpenClaw

### Add the Signal channel to openclaw.json

Use the safe edit pattern to prevent writing malformed JSON:

```bash
# Backup
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.$(date +%Y%m%d_%H%M%S)

# Add Signal channel configuration
jq '.channels.signal = {
  "enabled": true,
  "port": <SIGNAL_PORT>,
  "socketPath": "/tmp/signal-cli.sock",
  "phoneNumber": "+1XXXXXXXXXX",
  "dmScope": "per-channel-peer"
}' ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json

echo "✅ Signal channel configured"
```

**Port selection:** Pick a port not used by other services (e.g., `8080`, `8090`). This is the internal port OpenClaw uses to talk to signal-cli — it does not need to be open to the internet.

### Restrict which numbers can send commands

The `allowFrom` list acts as an access control list. Only numbers in this list can send commands to the agent. Use E.164 format.

```bash
jq '.channels.signal.allowFrom = ["+1XXXXXXXXXX"]' \
  ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

> **Security:** Keep this list to your own number(s). Anyone on this list can issue commands to the agent with full agent authority.

### Set Signal as the default channel for cron jobs

```bash
jq '.cron.defaultChannel = "signal"' \
  ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

> **Important:** Cron jobs must use `channel: "signal"` (colon notation), **not** `channel: "last"`. Using `"last"` in cron contexts causes delivery failures.

### Restart the gateway

```bash
systemctl --user restart openclaw-gateway
systemctl --user status openclaw-gateway
```

---

## Verify the Channel

```bash
# 1. Check signal-cli socket
ls -la /tmp/signal-cli.sock

# 2. Test signal-cli RPC directly
curl -s --unix-socket /tmp/signal-cli.sock \
  -X POST http://localhost \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"version","id":1}' | jq '.'

# 3. Check OpenClaw channel status
openclaw status --deep | grep -i signal

# 4. Send a test message from your personal number to the agent number
# Type: "hello" — the agent should respond
```

---

## Signal Groups

OpenClaw can receive messages from and send messages to Signal groups.

### Add a group as a message target

Signal groups are identified by their base64-encoded group ID. Use colon notation in target references:

```
signal:group:<BASE64_GROUP_ID>
```

### Find the group ID

```bash
# List all groups the agent number belongs to
signal-cli -u +1XXXXXXXXXX listGroups | jq '.'
# Look for: "id": "<BASE64_GROUP_ID>", "name": "Your Group Name"
```

### Send a message to a group (for testing)

```bash
signal-cli -u +1XXXXXXXXXX send \
  -g <BASE64_GROUP_ID> \
  -m "Agent online ✅"
```

### Group target format in cron/heartbeat configs

```yaml
channel: "signal"
target: "signal:group:<BASE64_GROUP_ID>"
```

> **Common error — stale group key:** If you see consecutive RPC delivery errors for a group target, the group's sealed sender key may have rotated. Fix: leave and rejoin the group, or have the group admin reset the group link. The group ID itself remains stable across key rotations.

---

## Troubleshooting

### signal-cli daemon not starting

```bash
# Check Java version (requires 17+)
java -version

# Check service logs
journalctl --user -u signal-cli -n 50

# Test manual start to see errors
signal-cli -u +1XXXXXXXXXX daemon --socket /tmp/signal-cli.sock
```

### Socket not found

```bash
# Check if daemon is running
ps aux | grep signal-cli

# Check socket path
ls -la /tmp/signal-cli.sock

# Restart daemon
systemctl --user restart signal-cli
```

### OpenClaw not receiving messages

```bash
# Confirm channel is enabled
jq '.channels.signal' ~/.openclaw/openclaw.json

# Confirm allowFrom list includes your number
jq '.channels.signal.allowFrom' ~/.openclaw/openclaw.json

# Check OpenClaw logs for Signal errors
tail -100 /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log | grep -i "signal\|error"

# Restart gateway
systemctl --user restart openclaw-gateway
```

### Consecutive RPC delivery errors (group)

```bash
# 1. Verify group ID is correct (colon notation, not dot notation)
#    Correct:   signal:group:<ID>
#    Incorrect: signal.group.<ID>

# 2. Check that signal-cli is still a member of the group
signal-cli -u +1XXXXXXXXXX listGroups | jq '.[] | select(.name == "<GROUP_NAME>")'

# 3. Re-sync group state
signal-cli -u +1XXXXXXXXXX updateGroup -g <BASE64_GROUP_ID>

# 4. If errors persist: leave and rejoin the group
signal-cli -u +1XXXXXXXXXX quitGroup -g <BASE64_GROUP_ID>
# Then rejoin via invite link
```

### Profile name warning on startup

This is a cosmetic warning from signal-cli about profile name length limits. It does not affect functionality and can be safely ignored.

---

## Session Isolation

OpenClaw's `dmScope: "per-channel-peer"` setting (recommended) gives each Signal number its own isolated conversation context. This means:

- Messages from different numbers do not bleed into each other's sessions
- Each sender gets a clean context window
- Group messages share a group-scoped session

To verify:

```bash
jq '.channels.signal.dmScope' ~/.openclaw/openclaw.json
# Should return: "per-channel-peer"
```

---

## Security Checklist

- [ ] Dedicated phone number used (not personal)
- [ ] `allowFrom` restricted to your own number(s)
- [ ] `openclaw.json` permissions set to `600`
- [ ] signal-cli daemon running as non-root user
- [ ] Signal socket not exposed outside localhost
- [ ] Approval gate in place before agent sends any public messages

---

## References

- [signal-cli on GitHub](https://github.com/AsamK/signal-cli)
- [signal-cli releases](https://github.com/AsamK/signal-cli/releases)
- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Signal Protocol](https://signal.org/docs/)
- [Video walkthrough by @marksuman](https://www.youtube.com/live/y5aJ3i79kAE?si=LYVt0YA2ylkcRFD2) — full Maple + Signal + OpenClaw setup in production
