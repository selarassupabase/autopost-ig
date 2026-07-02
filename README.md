# Automation Post — Google Drive → Approval → Instagram

Automasi n8n: **desainer taruh gambar di Google Drive → n8n ambil → kirim preview ke Telegram untuk persetujuan → posting ke Instagram → pindahkan file ke folder "Posted".**

> Dokumen ini untuk melanjutkan pekerjaan di laptop lain. Baca bagian **Status** dan **Langkah selanjutnya**.

---

## Alur (target)

```
Desainer taruh file di Drive "IG Posts - Ready"
        ↓
n8n Google Drive trigger (deteksi file baru)
        ↓
Upload gambar ke Cloudinary → dapat URL JPEG publik yang bersih
        ↓
Kirim preview ke Telegram + tombol Approve / Reject  (n8n "Send and Wait for Response")
        ↓ (kalau Approve)
Instagram: buat media container → publish
        ↓
Pindahkan file Drive ke folder "Posted"
```

## Keputusan yang sudah ditetapkan
- **Tanpa caption** (post gambar saja).
- **Wajib approval** sebelum posting, lewat **Telegram**.
- Trigger dari **Google Drive** (file baru di folder "Ready"); setelah sukses, file dipindah ke "Posted".
- Hosting gambar pakai **Cloudinary** (link Drive langsung sering ditolak Instagram).

---

## Status

### ✅ Selesai & terverifikasi
- **n8n MCP server** terhubung ke Claude Code (user scope) + sudah OAuth.
  - URL: `https://teamitselaras.app.n8n.cloud/mcp-server/http`
- **Instagram API — sudah bisa posting (diuji end-to-end).**
  - Meta app: **AutoPost**, memakai **Instagram API with Instagram Login** (bukan jalur Facebook Page klasik).
  - Akun: **colorinfs**, `user_id = 17841461979139971`, tipe `MEDIA_CREATOR`.
  - Endpoint: **`https://graph.instagram.com`** (v21.0), token harus **`IGAA...`** (Instagram Login).
    Token `EAA...` (Facebook) **tidak dipakai** — akun tidak terhubung ke Facebook Page.
  - App boleh tetap **mode Development** (akun sendiri sudah jadi *Instagram Tester*). Langkah Webhook / Business Login / App Review **tidak diperlukan**.

### ⏳ Belum dikerjakan
- [ ] Daftar **Cloudinary** → catat **Cloud name** + buat **unsigned upload preset** (catat namanya).
- [ ] Buat **bot Telegram** (@BotFather) → **bot token**; ambil **chat ID** (@userinfobot); kirim 1 pesan ke bot agar dia boleh membalas.
- [ ] Buat folder Drive **"IG Posts - Ready"** dan **"Posted"**.
- [ ] Hubungkan **Google Drive** (OAuth) di n8n saat membangun.
- [ ] **Bangun workflow n8n** (Drive → Cloudinary → Telegram approval → IG post → pindah file).
- [ ] **Regenerate token IG** yang baru, simpan hanya di n8n (token lama sempat tampil saat setup).

---

## Detail teknis Instagram (yang sudah terbukti jalan)

Semua nilai rahasia ada di `.env` (lihat `.env.example`). Ganti `IGAA...` dengan token kamu.

**1. Cek identitas akun**
```bash
curl "https://graph.instagram.com/v21.0/me?fields=user_id,username,account_type,media_count&access_token=IGAA..."
```

**2. Buat media container (staging, belum tampil di profil)**
```bash
curl -X POST "https://graph.instagram.com/v21.0/me/media" \
  --data-urlencode "image_url=https://<URL_JPEG_PUBLIK_DARI_CLOUDINARY>" \
  --data-urlencode "caption=" \
  -d "access_token=IGAA..."
# → { "id": "<CREATION_ID>" }
```

**3. Publish**
```bash
curl -X POST "https://graph.instagram.com/v21.0/me/media_publish" \
  -d "creation_id=<CREATION_ID>" \
  -d "access_token=IGAA..."
```

**4. Perpanjang token (long-lived IGAA ~60 hari)**
```bash
curl "https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=IGAA..."
```

### Catatan penting soal URL gambar
Instagram hanya mau **URL JPEG publik yang bersih** (tanpa redirect, content-type benar).
- ❌ Link Google Drive langsung & Wikimedia → **ditolak** saat diuji.
- ✅ Cloudinary / Unsplash direct JPEG → **diterima**.

---

## Cara membangun workflow di n8n (langkah selanjutnya)

Prasyarat: kumpulkan dulu **Cloud name + nama upload preset (Cloudinary)** dan **bot token + chat ID (Telegram)**.

Node yang akan dipakai (garis besar):
1. **Google Drive Trigger** — watch folder "IG Posts - Ready".
2. **Google Drive (Download)** — ambil binary file.
3. **HTTP Request → Cloudinary** — POST ke `https://api.cloudinary.com/v1_1/<CLOUD_NAME>/image/upload` dengan `upload_preset=<PRESET>` + file. Ambil `secure_url`.
4. **Telegram → Send and Wait for Response** — kirim foto/preview + tombol Approve/Reject ke chat ID.
5. **IF** — lanjut hanya jika di-approve.
6. **HTTP Request → IG container** — POST `graph.instagram.com/v21.0/me/media` (`image_url` = secure_url, `access_token`).
7. **HTTP Request → IG publish** — POST `graph.instagram.com/v21.0/me/media_publish` (`creation_id`, `access_token`).
8. **Google Drive (Move)** — pindahkan file ke folder "Posted".

> Token IG sebaiknya disimpan sebagai **n8n credential "Query Auth"** (`access_token` sebagai query param), bukan ditulis langsung di node.

---

## Melanjutkan di laptop lain

1. `git clone <repo-ini>` lalu `cd automation-post`.
2. Copy `.env.example` → `.env`, isi nilai rahasia (JANGAN commit `.env`).
3. Buka Claude Code di folder ini dan lanjutkan; n8n MCP server sudah di **user scope** (perlu login/OAuth ulang di device baru).
4. Lanjut dari bagian **Status → Belum dikerjakan**.

## Referensi cepat
- n8n cloud: `https://teamitselaras.app.n8n.cloud`
- Meta app: **AutoPost** — <https://developers.facebook.com/apps>
- Dokumen IG content publishing: <https://developers.facebook.com/docs/instagram-platform/content-publishing>
