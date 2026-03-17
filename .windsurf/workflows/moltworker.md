---
description: Deploy and manage MoltWorker (Moltbot on Cloudflare) — a 100% Cloudflare-native personal AI agent
---

# MoltWorker Deployment Workflow

MoltWorker runs Moltbot (OpenClaw) on Cloudflare Workers + Sandbox containers.
No dedicated hardware needed — just a Cloudflare account with a $5/mo Workers paid plan.

**Source:** https://blog.cloudflare.com/moltworker-self-hosted-ai-agent/
**Repo:** https://github.com/cloudflare/moltworker

---

## Prerequisites

- **Cloudflare account** with **$5/mo Workers paid plan** (minimum, for Sandbox containers)
- **AI provider API key** — Anthropic Claude recommended
- **Node.js >= 22** + npm/pnpm locally
- **Wrangler CLI**: `npm install -g wrangler`

---

## Architecture

```
Chat Apps (Telegram / Slack / Discord / WhatsApp)
        │
        ▼
┌─────────────────────────────┐
│  Entrypoint Worker (Hono)   │  ← Protected by CF Zero Trust Access
│  + Admin UI + API routes    │
└──────────┬──────────────────┘
           │
    ┌──────┴──────┐
    │  Sandbox    │  ← Moltbot Gateway runtime (openclaw/moltbot CLI)
    │  Container  │     running in isolation via @cloudflare/sandbox
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │  R2 Bucket  │  ← Persistent storage (memory, sessions, conversations)
    └─────────────┘

Other CF services:
  - AI Gateway → proxy to AI providers (logging, analytics, fallbacks, unified billing)
  - Browser Rendering → headless Chromium for web automation
  - Zero Trust Access → JWT auth for all protected endpoints
```

---

## Step 1: Clone and Install

```bash
git clone https://github.com/cloudflare/moltworker.git
cd moltworker
npm install
```

## Step 2: Create R2 Bucket

```bash
npx wrangler r2 bucket create moltbot-data
```

The bucket name `moltbot-data` matches the default in `wrangler.jsonc`.

## Step 3: Configure AI Gateway (Recommended)

1. Go to **Cloudflare Dashboard → AI → AI Gateway**
2. Create a new gateway instance
3. Enable the **Anthropic** provider
4. Either:
   - **BYOK**: Add your Anthropic API key via Secrets Store
   - **Unified Billing**: Purchase credits (no key management needed)
5. Note your **Account ID**, **Gateway ID**, and **API Key**

Set the secrets:

```bash
npx wrangler secret put CLOUDFLARE_AI_GATEWAY_API_KEY
npx wrangler secret put CF_AI_GATEWAY_ACCOUNT_ID
npx wrangler secret put CF_AI_GATEWAY_GATEWAY_ID
```

**Or use a direct Anthropic key (simpler):**

```bash
npx wrangler secret put ANTHROPIC_API_KEY
```

## Step 4: Set Required Secrets

```bash
# Gateway token (protects the Moltbot Gateway WebSocket)
npx wrangler secret put MOLTBOT_GATEWAY_TOKEN

# Zero Trust Access (protects Worker endpoints)
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN    # e.g. myteam.cloudflareaccess.com
npx wrangler secret put CF_ACCESS_AUD            # Application Audience tag from ZT dashboard
```

**For dev/testing (skip Zero Trust + device pairing):**

```bash
echo true | npx wrangler secret put DEV_MODE
```

## Step 5: Configure Zero Trust Access

1. Go to **Cloudflare Dashboard → Zero Trust → Access → Applications**
2. Create a **Self-hosted** application
3. Set the domain to your Worker URL (e.g. `moltbot.your-domain.workers.dev`)
4. Add policies:
   - **Email-based**: Allow specific emails
   - **Service Auth**: Create a service token for API access (needed for external integrations)
5. Note the **Application Audience (AUD)** tag

## Step 6: Optional — Chat Channels

```bash
# Telegram
npx wrangler secret put TELEGRAM_BOT_TOKEN

# Discord
npx wrangler secret put DISCORD_BOT_TOKEN

# Slack
npx wrangler secret put SLACK_BOT_TOKEN
npx wrangler secret put SLACK_APP_TOKEN
```

## Step 7: Optional — R2 Persistent Storage Credentials

For data to survive container restarts:

```bash
npx wrangler secret put R2_ACCESS_KEY_ID
npx wrangler secret put R2_SECRET_ACCESS_KEY
npx wrangler secret put CF_ACCOUNT_ID
```

Create R2 API tokens in **Cloudflare Dashboard → R2 → Manage R2 API Tokens**.

## Step 8: Optional — Browser Rendering

For web automation tasks, add a CDP secret:

```bash
npx wrangler secret put CDP_SECRET
npx wrangler secret put WORKER_URL    # Public URL of your worker
```

Browser Rendering binding is already configured in `wrangler.jsonc`.

## Step 9: Deploy

// turbo
```bash
npx wrangler deploy
```

## Step 10: Verify

1. Visit `https://your-worker.workers.dev` — should show the Admin UI (after ZT login)
2. Check health: `https://your-worker.workers.dev/sandbox-health`
3. Monitor logs:

```bash
npx wrangler tail --format pretty
```

4. Send a message via connected chat channel (Telegram, Slack, etc.)

---

## Key Files in MoltWorker Repo

| File | Purpose |
|------|---------|
| `wrangler.jsonc` | Worker config: containers, R2, cron, browser binding |
| `src/index.ts` | Main Worker: routing, middleware, WebSocket proxy |
| `src/routes/api.ts` | API routes including `/api/task` endpoint |
| `src/gateway/process.ts` | Sandbox container lifecycle (start/stop Gateway) |
| `src/gateway/env.ts` | Environment variable mapping (Worker → container) |
| `src/auth/middleware.ts` | CF Access JWT validation middleware |
| `Dockerfile` | Container image: Node 22 + openclaw CLI |
| `start-openclaw.sh` | Container startup: onboard, config patch, gateway start |

---

## CLI Commands Inside the Container

The container runs `openclaw` (npm package) which provides the `openclaw` binary.
The Moltbot Gateway runs on `ws://localhost:18789` inside the container.

```bash
# Check version
openclaw --version

# Start gateway (done by start-openclaw.sh)
openclaw gateway --port 18789 --verbose

# Send a message to the agent
# NOTE: The CLI auto-discovers the local gateway. No --url flag needed.
openclaw agent --message "Hello" --thinking high

# Health check
openclaw status
openclaw doctor
```

**Important CLI notes:**
- The npm package is `openclaw` and the binary is `openclaw`
- Formerly `clawdbot` / `moltbot` — some docs may reference old names
- The `agent` subcommand does NOT accept `--url`, `--token`, or `--session-id`
- The CLI reads config from `~/.openclaw/openclaw.json` for gateway token and URL
- Use `DEV_MODE=true` to enable `allowInsecureAuth` (bypasses device pairing)

---

## The /api/task Endpoint

The `/api/task` HTTP endpoint is the simplest way to send messages programmatically:

```bash
curl -X POST https://your-worker.workers.dev/api/task \
  -H "Content-Type: application/json" \
  -H "CF-Access-Client-Id: YOUR_SERVICE_TOKEN_ID" \
  -H "CF-Access-Client-Secret: YOUR_SERVICE_TOKEN_SECRET" \
  -d '{"message": "Hello", "timeout": 60000}'
```

**Request body:**
- `message` (required): The message to send to the agent
- `session_id` (optional): Conversation session ID
- `timeout` (optional): Timeout in milliseconds (default: 180000)

**Response:**
```json
{
  "status": "completed",
  "result": { "content": "Agent's response text" }
}
```

**Error responses:**
- `504` with `{"status": "timeout", "error": "Agent command timed out"}`
- `500` with `{"status": "error", "error": "..."}`

---

## Troubleshooting

### Request times out (never reaches Worker)
- CF Access is blocking at the edge. Add CF Access service token headers.
- Check Zero Trust dashboard for blocked requests.

### Agent command timed out (504)
- The `openclaw agent` CLI is hanging inside the container.
- Check `wrangler tail` for `[TASK]` logs and stderr output.
- Ensure `DEV_MODE=true` is set (bypasses device pairing).
- Verify the Gateway is running: check for `Gateway is reachable` in logs.

### Unknown CLI option errors
- The `openclaw agent` command has limited flags. Check `openclaw agent -h`.
- Do NOT use `--url`, `--token`, or `--session-id` — these are not valid flags.
- The CLI reads gateway URL and token from `~/.openclaw/openclaw.json`.

### Durable Object reset errors
- Transient — the DO resets when code is updated. Wait 30-60s and retry.

### R2 storage not configured
- Non-blocking. Set `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `CF_ACCOUNT_ID`.
- Without R2, data won't persist across container restarts.

---

## Updating MoltWorker

```bash
cd moltworker
git pull
npx wrangler deploy
```

To update the OpenClaw version in the container, edit `Dockerfile`:

```dockerfile
RUN npm install -g openclaw@YYYY.M.D \
    && openclaw --version
```

Then redeploy. The container will rebuild automatically.
