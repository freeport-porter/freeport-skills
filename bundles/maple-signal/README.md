# OpenClaw Skills: Maple + Signal

A pair of OpenClaw skills for connecting your agent to **Maple AI Proxy** (privacy-preserving local inference) and **Signal** (encrypted command-and-control channel).

These skills document the patterns used in production OpenClaw deployments. They are generalized for public use — no system-specific details, keys, or addresses are included.

---

## Skills in This Bundle

### `maple-SKILL.md`
Configure the [Maple AI Proxy](https://trymaple.ai) (by [OpenSecret](https://github.com/OpenSecretCloud/maple-proxy)) as a local inference provider for OpenClaw.

**What it covers:**
- Docker-based and desktop app installation
- Adding Maple to `auth-profiles.json` and `openclaw.json`
- Registering model aliases (`gpt-oss-120b`, `kimi-k2-5`, `deepseek-r1-0528`, etc.)
- Failover chain configuration with automatic cooldowns
- Multi-agent port assignment
- Troubleshooting: proxy down, silently skipped provider, quota exhaustion

### `signal-SKILL.md`
Configure [Signal](https://signal.org) as an encrypted command channel for OpenClaw via [signal-cli](https://github.com/AsamK/signal-cli).

**What it covers:**
- signal-cli installation (Linux x86_64, ARM64, macOS)
- Phone number registration and verification
- Running signal-cli as a systemd user service
- Configuring the OpenClaw Signal channel (`allowFrom`, port, `dmScope`)
- Signal group targeting with colon notation
- Cron job channel configuration
- Troubleshooting: stale group keys, socket errors, delivery failures, ARM64 quirks

---

## Prerequisites

| Dependency | Notes |
|---|---|
| OpenClaw | Installed, gateway service running |
| Docker | For headless Maple proxy deployment |
| signal-cli 0.13.x | Java 17+ required |
| Maple account | Pro plan minimum ([trymaple.ai](https://trymaple.ai)) |
| Dedicated phone number | Do not use a personal number for Signal |
| `curl`, `jq` | Standard shell utilities |

---

## Quick Start

1. **Install Maple proxy** (Docker or desktop app) — see `maple-SKILL.md`
2. **Register a dedicated number with signal-cli** — see `signal-SKILL.md`
3. **Add both providers to OpenClaw config** using the jq edit patterns in each skill
4. **Restart the gateway:** `systemctl --user restart openclaw-gateway`
5. **Verify:** send `hello` from your number to the agent via Signal

---

## Safe Config Edit Pattern

Both skills use this pattern when editing `openclaw.json`. Always use it to prevent writing malformed JSON:

```bash
jq '<YOUR EDIT HERE>' ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

Steps: edit → validate → replace → lock permissions.

---

## Key Gotchas

- **`auth-profiles.json` is separate from `openclaw.json` env vars.** Maple (and other providers) must be registered in `auth-profiles.json` or they are silently skipped in the failover chain.
- **Cron jobs don't traverse the failover chain.** Model failures in crons are terminal — assign a reliable model directly.
- **Signal cron targets use colon notation:** `signal:group:<ID>`, not dot notation.
- **ARM64 boards** may hit illegal instruction errors with newer signal-cli releases — try 0.13.x or extract manually.
- **Maple quota is account-scoped.** Multiple agents sharing one Maple account share the same quota pool.

---

## License

MIT — use freely, attribution appreciated.

---

## Video Walkthrough

[@marksuman](https://www.youtube.com/@marksuman) published a full walkthrough of this configuration in production:

**[Maple AI Proxy + Signal + OpenClaw — Live Setup](https://www.youtube.com/live/y5aJ3i79kAE?si=LYVt0YA2ylkcRFD2)**

Covers installation, OpenClaw config, failover chain setup, and Signal group targeting end-to-end. Recommended viewing before your first deployment.

---

## References

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Maple Documentation](https://blog.trymaple.ai/maple-proxy-documentation/)
- [OpenSecret / maple-proxy](https://github.com/OpenSecretCloud/maple-proxy)
- [signal-cli](https://github.com/AsamK/signal-cli)
