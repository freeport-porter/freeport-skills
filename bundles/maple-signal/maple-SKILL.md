---
name: maple
description: Configure and operate the Maple AI Proxy (via OpenSecret) as a local inference provider for OpenClaw. Use this skill whenever the agent needs to add Maple as a provider, list available models, troubleshoot proxy connectivity, manage auth-profiles, or tune the failover chain to route through Maple. Always read this skill before touching openclaw.json provider or auth-profile settings for Maple.
license: MIT
metadata:
  author: freeport-porter
  version: "1.1.0"
compatibility: Requires Docker (or the Maple desktop app), curl, jq. OpenClaw must be installed and the gateway service running. Maple account required (Pro, Team, or Max plan).
---

# Maple Skill

[Maple](https://trymaple.ai) (powered by [OpenSecret](https://github.com/OpenSecretCloud/maple-proxy)) is a local reverse-proxy that routes LLM requests through a Trusted Execution Environment (TEE), providing privacy-preserving inference. It presents an OpenAI-compatible API on `localhost`, so any OpenAI-compatible client — including OpenClaw — can use it without code changes.

Maple handles authentication, TEE attestation, and quota management. Your requests never leave your machine unencrypted.

> **Key facts:**
> - Runs locally on `localhost` (default port `8080`)
> - OpenAI-compatible API at `http://localhost:<PORT>/v1`
> - Quota resets every 5 days
> - API key is stored in `auth-profiles.json` — **not** in `openclaw.json` env vars
> - Use bare model IDs when calling the proxy directly (no `maple/` prefix)

---

## Prerequisites

1. **Maple account** — sign up at [trymaple.ai](https://trymaple.ai) (Pro plan minimum)
2. **Docker** installed and running (for headless / server deployments)
3. **Maple API key** — obtained from the Maple dashboard after account creation
4. **OpenClaw** installed and gateway service running

---

## Installation

### Option A: Desktop App (easiest, local dev)

1. Download the Maple app from [trymaple.ai/downloads](https://trymaple.ai/downloads)
2. Sign in and navigate to **API Management → Local Proxy → Start Proxy**
3. The app starts the proxy on `localhost:8080` automatically

### Option B: Docker (recommended for headless servers)

```bash
# Pull the official image
docker pull ghcr.io/opensecretcloud/maple-proxy:latest

# Run the proxy (replace PORT and API_KEY)
docker run -d \
  --name maple-proxy \
  --restart unless-stopped \
  -p <PORT>:8080 \
  -e MAPLE_API_KEY=<YOUR_MAPLE_API_KEY> \
  ghcr.io/opensecretcloud/maple-proxy:latest
```

**Notes:**
- Choose a `PORT` that doesn't conflict with other services (e.g., `8080`, `8081`)
- If running multiple agents on the same host, assign each a unique port
- The container must be on the `localhost` loopback or LAN only — do not expose to the public internet

```bash
# Verify the proxy is running
docker ps | grep maple-proxy

# Test the endpoint
curl -s http://localhost:<PORT>/v1/models | jq '.data | length'
# Should return a count of available models
```

### Firewall

```bash
# If using UFW, restrict Maple port to localhost only
sudo ufw deny <PORT>
# The proxy binds to 127.0.0.1 by default — no additional rules needed for loopback-only access
```

---

## OpenClaw Configuration

### Step 1: Add Maple to auth-profiles.json

Maple authentication lives in `~/.openclaw/auth-profiles.json`, **not** in `openclaw.json`. Providers absent from `auth-profiles.json` are silently skipped in the failover chain even if keys exist elsewhere.

```bash
# View current auth profiles
cat ~/.openclaw/auth-profiles.json | jq '.'
```

Add a Maple entry:

```json
{
  "maple": {
    "apiKey": "<YOUR_MAPLE_API_KEY>",
    "baseUrl": "http://localhost:<PORT>/v1"
  }
}
```

Edit safely:

```bash
# Backup first
cp ~/.openclaw/auth-profiles.json ~/.openclaw/auth-profiles.json.backup.$(date +%Y%m%d_%H%M%S)

# Add/update Maple entry using jq
jq '.maple = {"apiKey": "<YOUR_MAPLE_API_KEY>", "baseUrl": "http://localhost:<PORT>/v1"}' \
  ~/.openclaw/auth-profiles.json > /tmp/ap_tmp.json \
  && jq '.' /tmp/ap_tmp.json > /dev/null \
  && mv /tmp/ap_tmp.json ~/.openclaw/auth-profiles.json \
  && chmod 600 ~/.openclaw/auth-profiles.json

echo "✅ auth-profiles.json updated"
```

### Step 2: Add Maple as a provider in openclaw.json

Use the safe edit pattern to avoid writing malformed JSON:

```bash
# Backup
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.$(date +%Y%m%d_%H%M%S)

# Add Maple provider block
jq '.providers.maple = {
  "type": "openai-compatible",
  "baseUrl": "http://localhost:<PORT>/v1",
  "authProfile": "maple"
}' ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json

echo "✅ Provider added"
```

### Step 3: Register Maple models

Add model aliases so the failover chain and `/model` commands can reference them:

```bash
jq '.models += [
  {"id": "maple/gpt-oss-120b",      "provider": "maple", "model": "gpt-oss-120b"},
  {"id": "maple/kimi-k2-5",         "provider": "maple", "model": "kimi-k2-5"},
  {"id": "maple/deepseek-r1-0528",  "provider": "maple", "model": "deepseek-r1-0528"},
  {"id": "maple/llama-3.3-70b",     "provider": "maple", "model": "llama-3.3-70b"},
  {"id": "maple/qwen3-vl-30b",      "provider": "maple", "model": "qwen3-vl-30b"},
  {"id": "maple/gemma-3-27b",       "provider": "maple", "model": "gemma-3-27b"}
]' ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

### Step 4: Set Maple as primary in the failover chain

```bash
jq '.session.primaryModel = "maple/gpt-oss-120b"' \
  ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

### Step 5: Configure automatic cooldowns

Cooldowns prevent hammering a quota-exhausted provider. This config backs off exponentially and resets after 24 hours of clean operation:

```bash
jq '.auth.cooldowns = {
  "billingBackoffHours": 1,
  "billingMaxHours": 6,
  "failureWindowHours": 24
}' ~/.openclaw/openclaw.json > /tmp/oc_tmp.json \
  && jq '.' /tmp/oc_tmp.json > /dev/null \
  && mv /tmp/oc_tmp.json ~/.openclaw/openclaw.json \
  && chmod 600 ~/.openclaw/openclaw.json
```

**How cooldowns work:**
- First failure → marked for 1-hour cooldown
- Repeated failures → doubles: 2h → 4h → 6h (max)
- 24 hours clean → counter resets
- Fully automatic — no manual intervention needed

### Step 6: Restart the gateway

```bash
systemctl --user restart openclaw-gateway
systemctl --user status openclaw-gateway
```

---

## Available Models

| Model ID | Best For | Input / Output (per 1M tokens) |
|---|---|---|
| `gpt-oss-120b` | General tasks, primary workhorse | $1.50 / $2.50 |
| `kimi-k2-5` | Hard agentic tasks, reasoning | $3.00 / $10.50 |
| `deepseek-r1-0528` | Research, math, long reasoning | $3.00 / $10.50 |
| `llama-3.3-70b` | General reasoning, fallback | $3.50 / $5.50 |
| `qwen3-vl-30b` | Vision tasks, multimodal | $2.50 / $8.00 |
| `gemma-3-27b` | Fast vision tasks | $10.00 / $10.00 |

> **Note:** Model availability and pricing change frequently. Verify the current catalog and rates on the [Maple dashboard](https://trymaple.ai) before deploying. Run `curl -s http://localhost:<PORT>/v1/models | jq '[.data[].id]'` to see the live list from your proxy.

**Recommended failover order (text):**
```
maple/gpt-oss-120b → [next provider] → ... → maple/kimi-k2-5 → maple/deepseek-r1-0528
```

**Recommended failover order (vision):**
```
maple/qwen3-vl-30b → maple/kimi-k2-5 → [vision-capable fallback]
```

> **Cron job note:** Cron jobs do not traverse the failover chain — model failures in crons are terminal. Assign a reliable model directly and do not rely on Maple as the sole cron model if quota exhaustion is possible.

---

## Verification

```bash
# 1. Confirm Docker container is running
docker ps | grep maple-proxy

# 2. Test model list endpoint
curl -s http://localhost:<PORT>/v1/models | jq '[.data[].id]'

# 3. Send a test completion
curl -s http://localhost:<PORT>/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_MAPLE_API_KEY>" \
  -d '{
    "model": "gpt-oss-120b",
    "messages": [{"role": "user", "content": "Reply with one word: online"}],
    "max_tokens": 10
  }' | jq '.choices[0].message.content'

# 4. Check OpenClaw sees the provider
openclaw models list | grep maple

# 5. Verify auth profile loaded
openclaw models status | grep -i maple
```

---

## Troubleshooting

### Proxy not responding

```bash
# Check Docker container status
docker ps -a | grep maple-proxy
docker logs maple-proxy --tail 50

# Restart container
docker restart maple-proxy

# Confirm port is bound
ss -tlnp | grep <PORT>
```

### Provider silently skipped in failover

The most common cause is a missing or malformed `auth-profiles.json` entry.

```bash
# Verify the entry exists
jq '.maple' ~/.openclaw/auth-profiles.json

# Confirm file permissions (must be 600)
ls -l ~/.openclaw/auth-profiles.json
chmod 600 ~/.openclaw/auth-profiles.json
```

### Quota exhausted

```bash
# Check current cooldown state
jq '.auth.cooldowns' ~/.openclaw/openclaw.json

# Maple quota resets every 5 days
# Check dashboard at trymaple.ai for current usage
```

### All models failing after config change

```bash
# Validate JSON integrity
jq '.' ~/.openclaw/openclaw.json > /dev/null && echo "✅ Valid" || echo "❌ Invalid JSON"

# Restore backup if needed
ls -lt ~/.openclaw/openclaw.json.backup.*
cp ~/.openclaw/openclaw.json.backup.<TIMESTAMP> ~/.openclaw/openclaw.json

# Restart gateway
systemctl --user restart openclaw-gateway
```

---

## Multi-Agent Port Assignment

If running multiple OpenClaw agents on the same host or LAN, assign each Maple proxy a unique port:

| Agent | Proxy Port | baseUrl |
|---|---|---|
| Agent 1 | 8080 | `http://localhost:8080/v1` |
| Agent 2 | 8081 | `http://localhost:8081/v1` |
| Remote agent | host IP | `http://<LAN-IP>:<PORT>/v1` |

Each agent must have its own `auth-profiles.json` entry pointing to its assigned port. Both agents may share the same Maple API key (quota is shared at the account level).

---

## References

- [Maple Documentation](https://blog.trymaple.ai/maple-proxy-documentation/)
- [OpenSecret / maple-proxy on GitHub](https://github.com/OpenSecretCloud/maple-proxy)
- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Video walkthrough by @marksuman](https://www.youtube.com/live/y5aJ3i79kAE?si=LYVt0YA2ylkcRFD2) — full Maple + Signal + OpenClaw setup in production
