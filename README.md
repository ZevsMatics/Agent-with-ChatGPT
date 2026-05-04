# Agent-with-ChatGPT

Using Agent mode in ChatGPT for daily scheduled tasks.

## MCP Hub setup via GitHub (multi-MCP architecture)

This guide sets up a **single GitHub App** as the auth backbone for an MCP Hub that can route to different MCP servers (GitHub, files, DB, issue trackers, internal APIs).

---

### 1) Architecture (recommended)

- **MCP Hub (gateway/router):** one endpoint your AI client connects to.
- **MCP servers:** independent servers for each capability (GitHub, Slack, Notion, Postgres, etc.).
- **GitHub App auth service:** issues installation tokens for org/repo scoped GitHub access.
- **Secret manager:** stores private key and client secret.

Benefits:
- Central policy and audit control.
- Per-server isolation and blast-radius reduction.
- Easy to add/remove MCP providers without reconfiguring clients.

---

### 2) Create the GitHub App

Use the screen shown in your screenshot (`Settings → Developer settings → GitHub Apps → New GitHub App`).

#### Required form values

- **GitHub App name**: `mcp-hub-<org-or-team>` (globally unique on GitHub).
- **Homepage URL**: `https://<your-domain>`
- **Callback URL**: `https://<your-domain>/auth/github/callback`
- **Setup URL** (optional): `https://<your-domain>/github/setup`
- **Webhook URL** (if using events): `https://<your-domain>/webhooks/github`
- **Webhook secret**: strong random secret (store in secrets manager)

#### User authorization section

- Keep **Expire user authorization tokens**: enabled.
- Enable **Request user authorization (OAuth) during installation** only if you need user-level identity in addition to installation access.
- Enable **Device Flow** only for CLI/device sign-in use cases.

#### Permissions (minimum baseline)

Repository permissions:
- **Contents**: Read
- **Pull requests**: Read & write (if PR automation)
- **Issues**: Read & write (if issue automation)
- **Metadata**: Read-only (always required)

Organization permissions (only if needed):
- **Members**: Read-only
- **Administration**: Read-only (avoid write unless required)

Subscribe only to required webhook events (e.g. `pull_request`, `issues`, `push`).

> Principle: start least-privilege, expand only on explicit feature need.

---

### 3) Install the app and collect credentials

After creating the app:

1. Note **App ID**.
2. Note **Client ID** and generate **Client Secret**.
3. Generate and download **Private Key** (`.pem`).
4. Install app to the target org/repositories.
5. Capture **Installation ID** (from installation URL/API).

Store all of these in a secret manager, not in source control.

---

### 4) MCP Hub environment template

Create `.env` (or your deployment secret config):

```bash
# Core GitHub App auth
GITHUB_APP_ID=123456
GITHUB_CLIENT_ID=Iv1.xxxxxxxxx
GITHUB_CLIENT_SECRET=xxxxxxxxxxxxxxxx
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
GITHUB_WEBHOOK_SECRET=xxxxxxxxxxxxxxxx
GITHUB_INSTALLATION_ID=98765432

# Hub runtime
MCP_HUB_PORT=8080
MCP_HUB_BASE_URL=https://mcp.example.com

# Optional providers routed by the hub
NOTION_TOKEN=...
SLACK_BOT_TOKEN=...
POSTGRES_URL=postgres://...
```

If your platform does not support multiline secrets, base64 encode the PEM and decode at runtime.

---

### 5) MCP Hub server manifest pattern

Use a single hub config that mounts multiple MCP providers:

```json
{
  "servers": {
    "github": {
      "transport": "http",
      "url": "https://mcp.example.com/servers/github",
      "auth": "github_app"
    },
    "notion": {
      "transport": "http",
      "url": "https://mcp.example.com/servers/notion",
      "auth": "bearer"
    },
    "postgres": {
      "transport": "http",
      "url": "https://mcp.example.com/servers/postgres",
      "auth": "service_token"
    }
  }
}
```

This keeps the client config stable while you evolve backend MCP services.

---

### 6) Security hardening checklist

- Rotate GitHub private key on a schedule.
- Rotate webhook/client secrets periodically.
- Verify webhook signatures.
- Issue short-lived installation tokens only server-side.
- Enforce RBAC + per-tool allowlists in the hub.
- Add request/response audit logs with PII redaction.
- Add rate limits and circuit breakers per MCP backend.

---

### 7) Validation checklist

- App installed in expected org/repos.
- Installation token generation works.
- Hub can call GitHub API through app auth.
- Non-GitHub MCP servers reachable from the hub.
- End-to-end tool execution from AI client succeeds.
- 401/403 errors produce actionable diagnostics.

---

### 8) Troubleshooting

- **"Bad credentials"**: check App ID/private key pair and token expiry.
- **"Resource not accessible by integration"**: permission missing or repo not installed.
- **Webhook 401**: signature verification mismatch.
- **Callback errors**: callback URL mismatch between GitHub App and auth service.

---

### 9) Scale pattern (production)

- Deploy MCP Hub stateless behind a load balancer.
- Cache installation tokens with safe TTL.
- Separate workers for long-running MCP actions.
- Add observability (`logs + metrics + traces`) and alerting on auth/token failures.

