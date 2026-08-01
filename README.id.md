# 🤖 Hermes Quickstart

[![🌐 English](https://img.shields.io/badge/lang-English-2563eb?style=for-the-badge)](README.md)
[![🇮🇩 Bahasa Indonesia](https://img.shields.io/badge/lang-Bahasa_Indonesia-ef4444?style=for-the-badge)](README.id.md)
[![npm](https://img.shields.io/npm/v/hermes-mimo.svg?logo=npm&color=cb3837)](https://www.npmjs.com/package/hermes-mimo)

**Bot Telegram AI yang siap jalan dalam 5 menit di VPS Ubuntu kosong.**

Cukup satu perintah, kamu dapat:
- 🤖 **Bot Telegram** yang bisa diajak chat AI
- 🌐 **Dashboard web** untuk monitor & atur model AI
- 🆓 **Model AI gratis by default** (OpenRouter free tier — tanpa kartu kredit)
- ⚡ **Model lain sesuai kebutuhan** (Claude, GPT, MiMo, Gemini, dll — dari dashboard)

---

## 📋 Yang kamu butuhkan

| | Apa | Cara dapat |
|---|---|---|
| 🖥️ | **VPS Ubuntu** (22 atau 24) | Contabo, Hetzner, DigitalOcean, dll. RAM minimal 1 GB |
| 🔑 | **Akses root** ke VPS | Lewat SSH `ssh root@ip-vps-mu` |
| 🤖 | **Token Bot Telegram** | Chat [@BotFather](https://t.me/BotFather) → `/newbot` → ikutin instruksi |
| 🆔 | **ID Telegram kamu** | Chat [@userinfobot](https://t.me/userinfobot) → dia kasih nomor |
| 🆓 | **API Key OpenRouter** | Daftar di [openrouter.ai/keys](https://openrouter.ai/keys) → key dimulai `sk-or-v1-...` (gratis, no card) |

---

## 🚀 Cara install (1 command)

Ganti `xxx` dengan token kamu, lalu paste ke terminal VPS:

```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=xxxxxxx \
  TELEGRAM_ALLOWED_USERS=xxxxxxx \
  OPENROUTER_API_KEY=sk-or-v1-xxxxxxx \
  bash
```

**Contoh nyata:**

```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=8123456789:AAFabcdefghijklmnop \
  TELEGRAM_ALLOWED_USERS=1402173933 \
  OPENROUTER_API_KEY=sk-or-v1-abcdef0123456789 \
  bash
```

⏳ Tunggu **5-8 menit**. Selesai akan keluar box hijau dengan password dashboard + URL.

> 💡 **Mau model free lain?** Tambahin `OPENROUTER_MODEL=x-ai/grok-4-fast:free` (atau id free model lain).
> Katalog lengkap: [openrouter.ai/models](https://openrouter.ai/models?fmt=cards&order=pricing-low-to-high) — semua id yang ada `:free` = gratis.

> 💡 **Mau MiMo direct juga?** Tambahin `MIMO_TOKEN=tp-...` waktu install biar CLI `hermes-mimo` juga aktif.

---

## ✅ Habis install — cek botnya

1. Buka Telegram → cari bot kamu (nama yg lo set di @BotFather)
2. Ketik `/start` atau langsung `halo`
3. Bot bakal balas dalam **2-4 detik** pakai model free

Kalau bot diem aja, cek log:
```bash
journalctl -u hermes-gateway -f
```

---

## 🗺️ Cara kerjanya (full flow)

```
   [1] Install sekali                     [2] Add provider manual                 [3] Ganti model via CLI
   ━━━━━━━━━━━━━━━━━━━━━                ━━━━━━━━━━━━━━━━━━━━━━━━━              ━━━━━━━━━━━━━━━━━━━━━━━━
        ┌────────────┐                    ┌────────────┐                          ┌────────────┐
        │  curl|bash │                    │  Dashboard │  ←─ paste API key ─┐    │   SSH ke   │
        │ (5-8 menit)│                    │  9router   │     (Claude / GPT  │    │    VPS     │
        └─────┬──────┘                    └─────┬──────┘      / MiMo / dll) │    └─────┬──────┘
              │                                  │                           │          │
              ▼                                  ▼                           │          ▼
        ┌────────────┐                    ┌────────────┐                     │   ┌────────────┐
        │ Bot, 9R,   │                    │  Provider  │                     │   │ Ketik msl. │
        │ Hermes UP  │                    │ unlocked   │                     │   │ hermes-9r..│
        │ (OR free)  │                    └────────────┘                     │   │  /  -or    │
        └────────────┘                                                        │   └─────┬──────┘
                                                                              │         │
                                                                              │         ▼
                                                                              │   ┌────────────┐
                                                                              │   │ Bot pake   │
                                                                              │   │ model baru │
                                                                              │   │            │
                                                                              │   └────────────┘
                                                                              │
                                              Add sekali, switch kapan aja ──┘
```

### Step 1 — **Install** (sekali di awal)

Jalanin curl one-liner di VPS kosong (lihat [Install](#-cara-install-1-command) di atas). Kalau udah selesai, kamu punya:
- Bot Telegram yg jalan (default: **OpenRouter free tier** — no charge)
- Dashboard 9router di `http://IP-VPS/dashboard`

### Step 2 — **Tambah provider** (opsional, di dashboard)

Kamu udah punya OpenRouter free jalan langsung. Tambah provider lain cuma kalau butuh model lebih banyak atau rate limit lebih tinggi. **Sekali per provider** — habis itu model-nya available terus.

1. Buka **http://IP-VPS/dashboard** → login pake password (cari pake `grep INITIAL_PASSWORD /opt/9router/.env`)
2. Sidebar → **Providers** → **+ Add**
3. Pilih provider (OpenRouter, Xiaomi MiMo, Claude Code, OpenCode Free, Cerebras, dll)
4. Paste API key / login OAuth
5. **Save** → 9router validasi otomatis

Provider populer:

| Provider | Cara dapat | Catatan |
|---|---|---|
| **OpenRouter** | [openrouter.ai/keys](https://openrouter.ai/keys) | Udah otomatis di-add. Free tier puluhan model dengan suffix `:free` |
| **Xiaomi MiMo (Token Plan)** | [mimo.xiaomi.com](https://mimo.xiaomi.com) → Token Plan | Opsional. Tambahin `MIMO_TOKEN=` di install biar juga aktif |
| **OpenCode Free** | Gk perlu daftar, add langsung | Claude Sonnet gratis, ada rate limit |
| **Cerebras** | [cerebras.ai](https://cerebras.ai) → free key | Gratis, super cepet Llama 70B |
| **Groq** | [groq.com](https://groq.com) → API key | Gratis, throughput tinggi |
| **Google Gemini** | [aistudio.google.com](https://aistudio.google.com) | Gratis 60 req/menit |
| **Claude Code (OAuth)** | Login pake akun Claude Pro | ⚠️ Risk ban — pake akun cadangan |

### Step 3 — **Ganti model** (kapan aja, via CLI)

> 💡 **Install via npm** (di mesin manapun yg udah ada Hermes Agent):
> ```bash
> npm install -g hermes-mimo
> ```
> Kamu dapet tiga command global: `hermes-openrouter`, `hermes-mimo`, `hermes-9router`. CLI-nya
> auto-detect binary `hermes` dari `PATH` (fallback ke `/root/.local/bin/hermes`). Linux/macOS.
> Di VPS yg dibuat pake `install.sh`, ketiga command sudah pre-installed dengan token embedded —
> jadi npm package ini utamanya buat manual/reference.

Setelah provider di-add, model-nya bisa dipake langsung. Ganti default model bot pake command ini:

```bash
# Direct OpenRouter (default, gratis)
hermes-openrouter                                  # default: deepseek-chat-v3.1:free
MODEL=x-ai/grok-4-fast:free hermes-openrouter     # ganti model
MODEL=meta-llama/llama-3.3-70b-instruct:free hermes-openrouter

# Via 9router pool (semua provider yg udah di-add)
hermes-9router                                    # default: OpenRouter free via pool
MODEL=cc/claude-opus-4-6 hermes-9router           # ganti ke Claude Opus (via 9router)
MODEL=cc/claude-haiku-4-5-20251001 hermes-9router # Claude Haiku
MODEL=xmtp/mimo-v2.5 hermes-9router               # ganti ke MiMo

# Direct MiMo (cuma kalau MIMO_TOKEN di-set waktu install)
hermes-mimo
```

Bot **pake model baru otomatis** — gk usah restart manual.

> 💡 **Tip**: cari full model ID di dashboard → **Providers** → klik provider → tab **Available Models**. Copy ID (msl. `openrouter/x-ai/grok-4-fast:free` atau `cc/claude-opus-4-6`).

### `hermes-openrouter` vs `hermes-mimo` vs `hermes-9router`

| | `hermes-openrouter` | `hermes-mimo` | `hermes-9router` |
|---|---|---|---|
| Route | Bot → OpenRouter direct | Bot → MiMo direct | Bot → 9router → provider apapun |
| Biaya | 🆓 Free tier default | 💰 Bayar Token Plan | Tergantung backend |
| Speed | ⚡ Cepet (1 hop) | ⚡ Paling cepet (1 hop) | Dikit lebih lambat (+20-50ms) |
| Multi-provider | ❌ OpenRouter only | ❌ MiMo only | ✅ Semua provider yg di-add |
| Auto fallback | ❌ | ❌ | ✅ Auto pindah kalau kuota abis |
| Usage di dashboard | ❌ Bypass | ❌ Bypass | ✅ Ke-track full |
| Selalu available? | ✅ Ke-install default | Opsional (butuh MIMO_TOKEN) | ✅ Ke-install default |

**Rule of thumb**:
- Pake `hermes-openrouter` buat chat gratis yg tinggal jalan
- Pake `hermes-mimo` kalau punya Token Plan & mau latency paling rendah
- Pake `hermes-9router` kalau mau monitoring + multi-model + auto-fallback (recommended untuk production)

---

## 🌐 Dashboard web

Buka di browser:

```
http://IP-VPS-KAMU/dashboard
```

Login pake password yg muncul di akhir install (catet ya!).

Di dashboard kamu bisa:
- ➕ Tambah provider AI lain (Claude, OpenAI, Gemini, Cerebras, free tier)
- 📊 Lihat pemakaian token per provider
- 🔁 Set fallback otomatis kalau kuota abis
- 🔑 Bikin API key untuk aplikasi lain

---

## ❓ FAQ

<details>
<summary><b>Bot balas tapi lambat / patah-patah</b></summary>

Coba model free yang lebih cepet:
```bash
MODEL=x-ai/grok-4-fast:free hermes-openrouter
# atau kalau lo set MiMo:
hermes-mimo
```
</details>

<details>
<summary><b>Kena rate limit OpenRouter</b></summary>

Free model di OpenRouter ada limit per-key. Pilihan:
- Ganti free model lain: `MODEL=meta-llama/llama-3.3-70b-instruct:free hermes-openrouter`
- Add provider lain di dashboard (Cerebras, Groq, Gemini semua ada free tier gede)
- Route via 9router biar auto-failover: `hermes-9router`
</details>

<details>
<summary><b>Bot diem total / error "something went wrong"</b></summary>

```bash
systemctl restart hermes-gateway
journalctl -u hermes-gateway -n 30
```
Masih rusak? Paste log ke [Issues](https://github.com/FlipZ3ro/hermes-quickstart/issues).
</details>

<details>
<summary><b>Lupa password dashboard</b></summary>

```bash
grep INITIAL_PASSWORD /opt/9router/.env
```
Itu password lo.
</details>

<details>
<summary><b>Kasih izin orang lain chat sama bot</b></summary>

Edit `/root/.hermes/.env` → tambahin ID Telegram mereka dipisah koma:
```
TELEGRAM_ALLOWED_USERS=1402173933,987654321,555000111
```
Terus:
```bash
systemctl restart hermes-gateway
```
</details>

<details>
<summary><b>Update 9router ke versi terbaru</b></summary>

```bash
cd /opt/9router && systemctl stop 9router && \
  git pull && npm install && npm run build && \
  cp -r public .next/standalone/ && \
  cp -r .next/static .next/standalone/.next/ && \
  systemctl start 9router
```
</details>

<details>
<summary><b>Update Hermes Agent</b></summary>

```bash
pipx upgrade hermes-agent
systemctl restart hermes-gateway
```
</details>

<details>
<summary><b>Reinstall dari nol (kalau parah banget)</b></summary>

```bash
# Stop & hapus dulu
systemctl stop 9router hermes-gateway 2>/dev/null
hermes gateway uninstall --system 2>/dev/null
pipx uninstall hermes-agent 2>/dev/null
rm -rf /opt/9router /var/lib/9router /root/.hermes
rm -f /etc/systemd/system/9router.service
rm -f /etc/nginx/sites-enabled/9router /etc/nginx/sites-available/9router
systemctl daemon-reload

# Terus jalanin install.sh lagi
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=... TELEGRAM_ALLOWED_USERS=... OPENROUTER_API_KEY=sk-or-v1-... bash
```
</details>

<details>
<summary><b>Full referensi env var</b></summary>

**Wajib:**
| Var | Contoh |
|---|---|
| `TELEGRAM_BOT_TOKEN` | `8123:AAF...` |
| `TELEGRAM_ALLOWED_USERS` | `1402173933` |
| `OPENROUTER_API_KEY` | `sk-or-v1-...` |

**Opsional:**
| Var | Default | Fungsi |
|---|---|---|
| `OPENROUTER_MODEL` | `deepseek/deepseek-chat-v3.1:free` | Free model id apapun dari openrouter.ai |
| `MIMO_TOKEN` | (kosong) | Set biar CLI `hermes-mimo` juga aktif |
| `MIMO_REGION` | `sgp` | `sgp` / `cn` / `ams` (relevan cuma kalau MIMO_TOKEN di-set) |
| `NINER_PASSWORD` | random 16 char | Password dashboard 9router |
| `VPS_IP` | auto-detect | Public IP yg di-embed ke dashboard |
| `SKIP_UFW=1` | (firewall on) | Skip setup firewall |

Contoh dengan custom model + MiMo aktif:
```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=... \
  TELEGRAM_ALLOWED_USERS=... \
  OPENROUTER_API_KEY=sk-or-v1-... \
  OPENROUTER_MODEL=x-ai/grok-4-fast:free \
  MIMO_TOKEN=tp-... \
  NINER_PASSWORD=MyPass123! \
  bash
```
</details>

---

## 🔒 Security

- ✅ Password dashboard random by default
- ✅ Bot Telegram cuma respon ke user whitelist
- ✅ Semua secret di `.env` file dgn mode 600 (cuma root bisa baca)
- ✅ SSH key wajib (script gk setup password SSH)
- ⚠️ Dashboard exposed di port 80 tanpa HTTPS. Untuk production, pake domain + Cloudflare / Let's Encrypt.

---

## 🧩 Yang ke-install

| | Component | Fungsi |
|---|---|---|
| 🚏 | **[9router](https://github.com/decolua/9router)** | Dashboard model-router, API OpenAI-compatible |
| 🤝 | **[Hermes Agent](https://hermes-agent.nousresearch.com)** | AI agent dgn Telegram, tool use, memory |
| 🌐 | **nginx** | Reverse proxy port 80 → 9router |
| 🟢 | **Node.js 22** | Runtime buat 9router |
| 🐍 | **Python 3.12 + pipx** | Runtime buat Hermes |
| 🛡️ | **UFW firewall** | Allow port 22 & 80 aja |

---

## 📂 File penting setelah install

| File | Isi |
|---|---|
| `/opt/9router/.env` | Password dashboard + secret |
| `/root/.hermes/config.yaml` | Setting model Hermes |
| `/root/.hermes/.env` | Token Telegram + whitelist |
| `/usr/local/bin/hermes-openrouter` | CLI: switch ke OpenRouter direct (default) |
| `/usr/local/bin/hermes-mimo` | CLI: switch ke MiMo (cuma kalau `MIMO_TOKEN` di-set) |
| `/usr/local/bin/hermes-9router` | CLI: switch ke 9router pool |

---

## 🛠️ Buat developer

Mau contribute atau ngoprek?

```bash
git clone https://github.com/FlipZ3ro/hermes-quickstart.git
cd hermes-quickstart

# Edit install.sh
# Syntax check:
bash -n install.sh

# Test di VPS dev
scp install.sh root@dev-vps:/tmp/
ssh root@dev-vps "TELEGRAM_BOT_TOKEN=xxx ... bash /tmp/install.sh"
```

PR welcome di [GitHub](https://github.com/FlipZ3ro/hermes-quickstart/pulls).

---

## 📜 License

[MIT](LICENSE) — bebas dipake, dimodif, disebar.

## 🙏 Credits

- [9router](https://github.com/decolua/9router) by [@decolua](https://github.com/decolua)
- [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research
- [OpenRouter](https://openrouter.ai) untuk pool model free-tier
- Xiaomi MiMo model family
- Bootstrap by [@FlipZ3ro](https://github.com/FlipZ3ro)
