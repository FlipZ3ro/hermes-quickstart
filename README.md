# hermes-quickstart

One-command bootstrap for a fresh Ubuntu VPS that gives you a **Telegram AI bot**, a **multi-provider model router**, and helper CLIs to switch backends — running in ~5 minutes.

```
┌──────────────┐    HTTPS    ┌──────────────────┐   HTTP   ┌─────────────────┐
│ Telegram bot │ ◀─────────▶ │  Hermes Agent    │ ◀──────▶ │   9router /     │
│  @your_bot   │   polling   │ (Python, pipx)   │   /v1    │  MiMo direct    │
└──────────────┘             │ systemd service  │          │ (Xiaomi xAI...) │
                             └──────────────────┘          └─────────────────┘
                                       ▲
                                       │ helper CLIs:
                                       │   hermes-mimo      ← bypass router
                                       │   hermes-9router   ← via router
```

## What you get

- **9router** — Next.js model gateway dashboard, OpenAI-compatible `/v1` API, multi-provider pool (Xiaomi MiMo, Claude OAuth, OpenRouter, Cerebras, Groq, Gemini, ...). Auto-fallback, RTK token compression.
- **Hermes Agent** — Python agent with tool-use, Telegram delivery, session memory, reasoning suppression. Runs as `hermes-gateway` systemd service.
- **Telegram bot** with user allowlist (pairing-based by default; here pre-approved via env).
- **Helper CLIs**:
  - `hermes-mimo` — switch to MiMo direct (lowest latency, one hop).
  - `hermes-9router` — switch to 9router pool (multi-model, fallback, usage tracking).

## Requirements

- Fresh Ubuntu 22.04 or 24.04 VPS, **root** access
- ~1 GB RAM, ~5 GB disk (uses ~150 MB after install)
- Open inbound TCP 22, 80 (UFW auto-configured)
- Three secrets:
  - **Telegram bot token** — create from [@BotFather](https://t.me/BotFather)
  - **Your Telegram user ID** — get from [@userinfobot](https://t.me/userinfobot)
  - **Xiaomi MiMo API key** — sign up at [mimo.xiaomi.com](https://mimo.xiaomi.com) → Token Plan → key starts with `tp-`

## Quick start (one command)

```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=8123456789:AAF... \
  TELEGRAM_ALLOWED_USERS=1402173933 \
  MIMO_TOKEN=tp-xxxxxxxxxxxxxxxx \
  bash
```

Or download + inspect first:

```bash
wget https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh
less install.sh   # review before running

TELEGRAM_BOT_TOKEN=... TELEGRAM_ALLOWED_USERS=... MIMO_TOKEN=... bash install.sh
```

Wait ~5–8 minutes (mostly `npm install` + Next.js build + Hermes pipx install). At the end you'll see:

```
═══════════════════════════════════════════════════════════════
✅ SETUP COMPLETE

▶ 9router dashboard:  http://<YOUR_VPS_IP>/dashboard
   Password         :  <generated or your NINER_PASSWORD>
   API key          :  <auto-created>

▶ Switch backend:
   hermes-mimo                            # direct to MiMo (fast)
   hermes-9router                         # via 9router pool
   MODEL=xmtp/mimo-v2.5-pro hermes-9router
═══════════════════════════════════════════════════════════════
```

Open Telegram, message your bot, and you should get an AI reply within ~2 seconds.

## Required env vars

| Var | Example | Description |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | `8123456789:AAF...` | From @BotFather |
| `TELEGRAM_ALLOWED_USERS` | `1402173933` or `123,456` | Whitelist (comma-separated user IDs) |
| `MIMO_TOKEN` | `tp-svtnl6...` | Xiaomi MiMo Token Plan key |

## Optional env vars

| Var | Default | Description |
|---|---|---|
| `NINER_PASSWORD` | random 16 chars | 9router dashboard login password |
| `MIMO_REGION` | `sgp` | `sgp` \| `cn` \| `ams` — MiMo cluster region |
| `VPS_IP` | auto-detect (`ifconfig.me`) | Public IP for BASE_URL embed |
| `SKIP_UFW` | unset | Set `=1` to skip firewall config |

## Post-install commands

### Switch model on-the-fly

```bash
# Direct MiMo (fastest, single provider)
hermes-mimo                            # default: mimo-v2.5
MODEL=mimo-v2.5-pro hermes-mimo        # reasoning-heavy
REGION=cn hermes-mimo                  # switch cluster

# Via 9router (multi-provider pool)
hermes-9router                         # default: xmtp/mimo-v2.5
MODEL=cc/claude-opus-4-6 hermes-9router         # Claude (if enabled)
MODEL=cc/claude-haiku-4-5-20251001 hermes-9router  # Claude Haiku (fast)
MODEL=xmtp/mimo-v2-omni hermes-9router          # MiMo multimodal
```

### One-shot prompt from shell

```bash
hermes -z "summarize the last commit in /opt/myproject"
```

### Logs / status

```bash
systemctl status hermes-gateway 9router nginx
journalctl -u hermes-gateway -f      # live log
journalctl -u 9router -f
```

### Update 9router

```bash
cd /opt/9router && systemctl stop 9router && \
  git pull origin master && npm install && npm run build && \
  cp -r public .next/standalone/ && cp -r .next/static .next/standalone/.next/ && \
  systemctl start 9router
```

### Update Hermes

```bash
pipx upgrade hermes-agent
systemctl restart hermes-gateway
```

## File layout after install

```
/opt/9router/                  # 9router source + standalone build
  .env                         # 9router secrets (mode 600)
/var/lib/9router/              # 9router SQLite DB (sessions, providers)
/root/.hermes/
  config.yaml                  # Hermes config (model, terminal, gateway, ...)
  .env                         # Telegram bot token + allowlist
/etc/systemd/system/
  9router.service              # systemd unit, Restart=always
  hermes-gateway.service       # systemd unit, Restart=always
/etc/nginx/sites-enabled/
  9router                      # nginx :80 reverse proxy
/usr/local/bin/
  hermes-mimo                  # helper CLI (token pre-filled)
  hermes-9router               # helper CLI (API key pre-filled)
```

## Troubleshooting

**Bot diem / tidak balas chat**
```bash
journalctl -u hermes-gateway -n 50
```
Common: model API unreachable, token quota habis, or session lock. Restart fixes most:
```bash
systemctl restart hermes-gateway
```

**`The user is asking…` muncul di chat (chain-of-thought leak)**
Hermes default `Reasoning: off` should suppress this. If still leaking, switch model to a non-reasoning one or check `hermes config show` → `Display.Reasoning`.

**9router 502 / dashboard tidak buka**
```bash
systemctl status 9router
ss -tlnp | grep :3000   # must show next-server listening
nginx -t && systemctl reload nginx
```

**Login dashboard error "Invalid password"**
The password is `NINER_PASSWORD` you set, or the random one printed at end of install. Lost? Reset DB:
```bash
systemctl stop 9router
rm -rf /var/lib/9router/*
# edit /opt/9router/.env, set INITIAL_PASSWORD=new-password
systemctl start 9router
```

**Hermes auth add xai-oauth (or other OAuth) times out from remote SSH**
The OAuth callback binds to `127.0.0.1:<random>` on the VPS. From your laptop, port-forward first:
```powershell
ssh -L 56121:127.0.0.1:56121 -i your-key root@vps  # use the port shown
```
Then open the auth URL in your laptop browser.

## Security notes

- **Dashboard is public on port 80** — anyone on the internet who knows your VPS IP can attempt login. Set a strong `NINER_PASSWORD`, and consider:
  - UFW `from <your-ip> to any port 80` (whitelist your IP)
  - HTTPS + domain + Let's Encrypt
  - nginx basic auth in front
- **Telegram allowlist** prevents random users from talking to your bot (Hermes default). Keep it tight.
- **Secrets in env vars** never get written to git — `.env` files are mode 600.
- This setup uses MiMo Token Plan API directly. **Respect provider ToS** (no abuse, multi-account farming, etc).

## Stack

| Component | Version | Source |
|---|---|---|
| 9router | latest master | [decolua/9router](https://github.com/decolua/9router) |
| Hermes Agent | latest from PyPI | [hermes-agent on PyPI](https://pypi.org/project/hermes-agent/) |
| Node.js | 22.x | NodeSource |
| nginx | 1.24+ | Ubuntu repo |
| Python | 3.12 | Ubuntu repo (via pipx) |

## License

MIT — see [LICENSE](LICENSE).

## Credits

- **9router** by [@decolua](https://github.com/decolua)
- **Hermes Agent** by [Nous Research](https://nousresearch.com)
- **Xiaomi MiMo** model family by Xiaomi
- This installer combining the stack: [@FlipZ3ro](https://github.com/FlipZ3ro)
