# 🤖 Hermes Quickstart

**Bot Telegram AI yang siap jalan dalam 5 menit di VPS Ubuntu kosong.**

Cukup satu perintah, kamu dapat:
- 🤖 **Bot Telegram** yang bisa diajak chat AI
- 🌐 **Dashboard web** untuk monitor & atur model AI
- ⚡ **Pilihan banyak model** (MiMo, Claude, GPT, Gemini, dll)

---

## 📋 Yang kamu butuhkan

| | Apa | Cara dapat |
|---|---|---|
| 🖥️ | **VPS Ubuntu** (22 atau 24) | Contabo, Hetzner, DigitalOcean, dll. RAM minimal 1 GB |
| 🔑 | **Akses root** ke VPS | Lewat SSH `ssh root@ip-vps-mu` |
| 🤖 | **Token Bot Telegram** | Chat [@BotFather](https://t.me/BotFather) → `/newbot` → ikutin instruksi |
| 🆔 | **ID Telegram kamu** | Chat [@userinfobot](https://t.me/userinfobot) → dia kasih nomor |
| 🔐 | **API Key MiMo** | Daftar di [mimo.xiaomi.com](https://mimo.xiaomi.com) → Token Plan → key dimulai `tp-...` |

---

## 🚀 Cara install (1 command)

Ganti `xxx` dengan token kamu, lalu paste ke terminal VPS:

```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=xxxxxxx \
  TELEGRAM_ALLOWED_USERS=xxxxxxx \
  MIMO_TOKEN=tp-xxxxxxx \
  bash
```

**Contoh nyata:**

```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=8123456789:AAFabcdefghijklmnop \
  TELEGRAM_ALLOWED_USERS=1402173933 \
  MIMO_TOKEN=tp-svtnl6tmk7im9zknw8kreoa2a8ezk81qbww87gh002qkw54c \
  bash
```

⏳ Tunggu **5-8 menit**. Selesai akan keluar box hijau dengan password dashboard + URL.

---

## ✅ Habis install — cek bot

1. Buka Telegram → cari nama bot kamu (yang dari @BotFather)
2. Kirim `/start` atau ketik `halo`
3. Bot bakal balas dalam **2-4 detik**

Kalau bot diem, cek log:
```bash
journalctl -u hermes-gateway -f
```

---

## 🎨 Ganti model AI

Mau cobain Claude, Opus, atau model lain? Tinggal ketik di VPS:

```bash
hermes-mimo                                       # MiMo (default, cepat)
MODEL=mimo-v2.5-pro hermes-mimo                   # MiMo Pro (lebih pinter)

hermes-9router                                    # Pakai 9router pool
MODEL=cc/claude-opus-4-6 hermes-9router           # Claude Opus
MODEL=cc/claude-haiku-4-5-20251001 hermes-9router # Claude Haiku (paling cepat)
```

Setelah ketik, bot otomatis pakai model baru. **Tidak perlu restart manual.**

---

## 🌐 Dashboard web

Buka di browser:

```
http://IP-VPS-KAMU/dashboard
```

Login pakai password yang muncul di akhir install (catet ya!).

Di dashboard kamu bisa:
- ➕ Tambah provider AI lain (Claude, OpenAI, Gemini, Cerebras, gratis)
- 📊 Lihat pemakaian token per provider
- 🔁 Setup fallback otomatis kalau quota habis
- 🔑 Bikin API key untuk app lain

---

## ❓ FAQ

<details>
<summary><b>Bot balas chat tapi lambat / patah-patah</b></summary>

Ganti ke model lebih cepat:
```bash
hermes-mimo                          # default mimo-v2.5
# atau via 9router pakai Haiku:
MODEL=cc/claude-haiku-4-5-20251001 hermes-9router
```
</details>

<details>
<summary><b>Bot diem total / error "something went wrong"</b></summary>

```bash
systemctl restart hermes-gateway
journalctl -u hermes-gateway -n 30
```
Kalau masih, paste output log ke [Issues](https://github.com/FlipZ3ro/hermes-quickstart/issues).
</details>

<details>
<summary><b>Lupa password dashboard</b></summary>

```bash
grep INITIAL_PASSWORD /opt/9router/.env
```
Itu password-nya.
</details>

<details>
<summary><b>Mau nambah orang lain bisa chat bot</b></summary>

Edit `/root/.hermes/.env` → tambah ID Telegram orangnya dipisah koma:
```
TELEGRAM_ALLOWED_USERS=1402173933,987654321,555000111
```
Lalu:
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
<summary><b>Install ulang dari nol (kalau rusak parah)</b></summary>

```bash
# Stop & hapus dulu
systemctl stop 9router hermes-gateway 2>/dev/null
hermes gateway uninstall --system 2>/dev/null
pipx uninstall hermes-agent 2>/dev/null
rm -rf /opt/9router /var/lib/9router /root/.hermes
rm -f /etc/systemd/system/9router.service
rm -f /etc/nginx/sites-enabled/9router /etc/nginx/sites-available/9router
systemctl daemon-reload

# Lalu jalanin install.sh lagi
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=... TELEGRAM_ALLOWED_USERS=... MIMO_TOKEN=... bash
```
</details>

<details>
<summary><b>Opsi env var lengkap</b></summary>

**Wajib:**
| Var | Contoh |
|---|---|
| `TELEGRAM_BOT_TOKEN` | `8123:AAF...` |
| `TELEGRAM_ALLOWED_USERS` | `1402173933` |
| `MIMO_TOKEN` | `tp-svtnl...` |

**Opsional:**
| Var | Default | Untuk |
|---|---|---|
| `NINER_PASSWORD` | random 16 karakter | Password dashboard 9router |
| `MIMO_REGION` | `sgp` | `sgp` / `cn` / `ams` |
| `VPS_IP` | auto-detect | IP publik buat embed di dashboard |
| `SKIP_UFW=1` | (firewall aktif) | Skip setup firewall |

Contoh dengan custom password:
```bash
curl -fsSL https://raw.githubusercontent.com/FlipZ3ro/hermes-quickstart/main/install.sh | \
  TELEGRAM_BOT_TOKEN=... \
  TELEGRAM_ALLOWED_USERS=... \
  MIMO_TOKEN=... \
  NINER_PASSWORD=MyPass123! \
  MIMO_REGION=cn \
  bash
```
</details>

---

## 🔒 Keamanan

- ✅ Password dashboard di-generate random secara default
- ✅ Bot Telegram cuma respond ke user yang ada di whitelist
- ✅ Semua secret disimpan di file `.env` mode 600 (cuma root yang baca)
- ✅ SSH key wajib (script tidak setup password SSH)
- ⚠️ Dashboard expose di port 80 tanpa HTTPS. Untuk produksi, pakai domain + Cloudflare/Let's Encrypt.

---

## 🧩 Apa yang ke-install

| | Komponen | Fungsi |
|---|---|---|
| 🚏 | **[9router](https://github.com/decolua/9router)** | Dashboard model router, OpenAI-compatible API |
| 🤝 | **[Hermes Agent](https://hermes-agent.nousresearch.com)** | AI agent dengan Telegram, tool use, memory |
| 🌐 | **nginx** | Reverse proxy port 80 → 9router |
| 🟢 | **Node.js 22** | Runtime untuk 9router |
| 🐍 | **Python 3.12 + pipx** | Runtime untuk Hermes |
| 🛡️ | **UFW firewall** | Allow port 22 & 80 doang |

---

## 📂 File penting setelah install

| File | Isi |
|---|---|
| `/opt/9router/.env` | Password dashboard + secrets |
| `/root/.hermes/config.yaml` | Setting model Hermes |
| `/root/.hermes/.env` | Token Telegram + whitelist |
| `/usr/local/bin/hermes-mimo` | CLI switch ke MiMo |
| `/usr/local/bin/hermes-9router` | CLI switch ke 9router |

---

## 🛠️ Buat developer

Mau kontribusi atau modif?

```bash
git clone https://github.com/FlipZ3ro/hermes-quickstart.git
cd hermes-quickstart

# Edit install.sh
# Test syntax:
bash -n install.sh

# Test di VPS development
scp install.sh root@dev-vps:/tmp/
ssh root@dev-vps "TELEGRAM_BOT_TOKEN=xxx ... bash /tmp/install.sh"
```

PR welcome di [GitHub](https://github.com/FlipZ3ro/hermes-quickstart/pulls).

---

## 📜 License

[MIT](LICENSE) — bebas dipakai, modif, distribute.

## 🙏 Credits

- [9router](https://github.com/decolua/9router) by [@decolua](https://github.com/decolua)
- [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research
- Xiaomi MiMo model family
- Bootstrap by [@FlipZ3ro](https://github.com/FlipZ3ro)
