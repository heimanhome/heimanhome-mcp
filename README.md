# Heiman Smart Home MCP Server

Use an AI assistant to query and control Heiman smart home devices in natural language — lights, air conditioning, curtains, temperature and humidity, device logs, rooms, scenes and security — through one remote MCP endpoint.

| | |
| --- | --- |
| Endpoint | `https://spmcp.heimanhome.com/mcp` |
| Transport | MCP Streamable HTTP |
| Authorization | OAuth 2.1 with PKCE (sign in with your smart home account) |
| Repository | `https://github.com/heimanhome/heimanhome-mcp.git` |
| Support | `help@heimanhome.com` |

This is a third-party integration, not an official Heiman / WorkBuddy / CodeBuddy / Anthropic / OpenAI / Microsoft product. Ownership and licensing boundaries are in `NOTICE` and `OPEN-SOURCE-STATEMENT.md`.

---

## What you can do

| Capability | Example request |
| --- | --- |
| Device status and control | "Set the living room light brightness to 50%" |
| Climate and sensors | "What is the current temperature and humidity in the living room?" |
| Appliances | "Turn on the living room AC and set it to 26 degrees" |
| Scenes | "Close the curtains and run the Home scene" |
| History and aggregates | "Show the average temperature and humidity of the last 24 hours" |
| Automations | "Create an automation that turns off the living room light every day at 11 pm" |
| Security | Arm / disarm, alarm acknowledgement, alarm logs |

The full tool list, parameters and dialogue examples are in [`skills/heimanhome-skill/SKILL.md`](skills/heimanhome-skill/SKILL.md).

---

## Publishing as a public MCP server (not WorkBuddy-only)

### 1. Deployment prerequisites

| Requirement | Setting |
| --- | --- |
| Public HTTPS origin (TLS terminated at a reverse proxy) | `MCP_PUBLIC_BASE_URL=https://<domain>` |
| Real upstream account, never the mock backend | `HEIMAN_MOCK=0`, `HEIMAN_CLIENT_ID`, `HEIMAN_CLIENT_SECRET` |
| Multi-instance-safe encrypted state | `STORE_BACKEND=sqlite|redis` + `STORE_ENCRYPTION_KEYS` |
| Tightened client allowlist | `OAUTH_ALLOWED_REDIRECT_HOSTS` (default covers mainstream clients; avoid `*`) |
| Protocol | MCP `2026-07-28` preferred, `initialize`-era revisions accepted; Streamable HTTP `/mcp`, stdio for local use |

`MCP_PUBLIC_BASE_URL` is the single source of truth for the MCP endpoint, the OAuth issuer and the RFC 8707 `resource` audience. Do not edit per-host URLs by hand.

### 2. Render all publishing artifacts

```bash
export MCP_PUBLIC_BASE_URL=https://<domain>
python -m smart_home_mcp --render-publish
```

This rewrites the remote URL in `server.json`, `mcp.json` and `connector-meta.json` in one pass and is idempotent. Then replace `io.github.<OWNER>/...` and the repository URL in `server.json` with a namespace and repository you actually control (the Registry verifies namespace ownership; it does **not** verify the remote URL).

### 3. Publish to the MCP Registry

Putting the files on GitHub does **not** list the server in the public MCP Registry. The repository is only the source of truth for the metadata; the Registry is a separate catalog at `https://registry.modelcontextprotocol.io`. Likewise, `claude mcp add` only registers the endpoint in one local client — it publishes nothing.

Install the official publisher:

```bash
brew install mcp-publisher
```

Log in with a GitHub account that controls the namespace in `server.json`. The current name `io.github.heimanhome/heimanhome-mcp` requires access to the **heimanhome** GitHub org:

```bash
mcp-publisher login github
```

Validate, then publish:

```bash
mcp-publisher validate          # schema only, never publishes
mcp-publisher publish
```

Use the dedicated `validate` subcommand. `publish` has **no** `--dry-run` option: in v1.8.9 an unknown flag is ignored, so `publish --dry-run` performs a real publish. Publishing is also immutable — a version cannot be published twice, so bump `version` in `server.json` for every subsequent release.

The CLI reads `server.json` from the current directory; pass a path as a positional argument to override.

Notes:

- The Registry verifies ownership of the `name` namespace, **not** the `remotes[].url` domain. The endpoint only has to be publicly reachable over HTTPS.
- There is no manual approval step: once schema, namespace and ownership checks pass, the listing is live.
- For automated releases, use `mcp-publisher login github-oidc` in GitHub Actions with `permissions: id-token: write`.
- Check the result at `https://registry.modelcontextprotocol.io/v0/servers/io.github.heimanhome%2Fheimanhome-mcp/versions/latest` (the `/` in the name must be URL-encoded as `%2F`).
- Keep `description` within 100 characters or schema validation fails.

### Clients that only support stdio

Bridge to the remote endpoint with `mcp-remote`:

```json
{
  "mcpServers": {
    "heiman-smart-home": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://spmcp.heimanhome.com/mcp"]
    }
  }
}
```

### Hosted clients

ChatGPT connectors / apps, Claude.ai connectors, Copilot Studio, the OpenAI Responses API `mcp` tool, Gemini CLI and the WorkBuddy / CodeBuddy Connector marketplace: register a new remote MCP server in the client's own UI and paste the same URL. No file from this repository is required for that registration.

---

## 3. Scopes and safe writes

| Scope | Allows |
| --- | --- |
| `device:read` | Device lists, status, capabilities, firmware, logs, sensor readings |
| `device:control` | Switching devices on/off, brightness, target temperature, curtains |
| `scene:read` | Scenes, rooms, homes, automation listings |
| `scene:execute` | Running, creating, updating and deleting scenes / automations |
| `security:control` | Arm / disarm, alarm acknowledgement |

- Without an explicit scope request the server grants read-only access.
- High-impact actions require `confirm=true`; preview them first with `dry_run=true`.
- When retrying a control command, pass `idempotent_key`, then check `get_command_status(trace_id)`. A successful response means the command was **accepted**, not necessarily executed by the device.
- `whoami` shows the current identity and granted scopes.
- If a call is refused, fix the scope / parameter / confirmation instead of retrying the identical call.

---

## 4. Example prompts

```
Set the living room light brightness to 50%
What is the current temperature and humidity in the living room?
Turn on the living room AC and set it to 26 degrees
Close the curtains and run the Home scene
Show the average temperature and humidity of the last 24 hours
Create an automation that turns off the living room light every day at 11 pm
When the temperature is above 28 degrees, turn on the AC and set it to 26 degrees
```

The assistant answers in the language you use. Example utterances in 8 languages are in `connector-meta.json` → `i18n.locales`.

---

## 5. Troubleshooting

| Symptom | What to do |
| --- | --- |
| `401` / authorization expired | Reconnect and authorize again in the client |
| "scope not granted" | Re-authorize and tick the required scope on the consent page |
| Command accepted but device unchanged | Check `get_command_status(trace_id)`; allow time for the device to report back |
| Too many requests | Wait before retrying; do not loop on the identical call |
| Cannot connect | Confirm the client supports Streamable HTTP + OAuth and the endpoint is reachable over HTTPS |

---

## 6. Privacy and safety

- Device control changes the physical world. Review `dry_run` previews, keep write scopes to the minimum and use two-step confirmation.
- Access tokens and upstream credentials stay on the server. Never paste tokens, passwords or verification codes into public issues; report security issues to `help@heimanhome.com`.
- The operator of the remote service is the data controller for home and device data — see `OPEN-SOURCE-STATEMENT.md`.

---

## Documentation languages

| Language | Document |
| --- | --- |
| English (authoritative) | [`README.md`](README.md) |
| Deutsch | [`i18n/README.de.md`](i18n/README.de.md) |
| Français | [`i18n/README.fr.md`](i18n/README.fr.md) |
| Español | [`i18n/README.es.md`](i18n/README.es.md) |
| Português | [`i18n/README.pt.md`](i18n/README.pt.md) |
| العربية (RTL) | [`i18n/README.ar.md`](i18n/README.ar.md) |
| Русский | [`i18n/README.ru.md`](i18n/README.ru.md) |
| 简体中文 | [`i18n/README.zh.md`](i18n/README.zh.md) |

English is authoritative; translations are convenience copies. Arabic is right-to-left, while code blocks, tool names and JSON stay LTR.

## License

MIT — see `LICENSE`. Ownership and trademark boundaries: `NOTICE`. Full statement: `OPEN-SOURCE-STATEMENT.md`.
