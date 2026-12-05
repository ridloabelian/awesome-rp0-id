<div align="center">

<h1 align="center">🇮🇩 Stack Nol Rupiah<br><sub>Peta Bootstrap Gratisan untuk Indie Hacker Indonesia</sub></h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=22C55E&center=true&vCenter=true&width=700&lines=Bangun+Bisnis+Digital+Modal+Rp+0;Serverless%2C+Database%2C+VPS+%E2%80%94+Semua+Gratis;5+Kitab+Untuk+Solopreneur+Indonesia;Berhenti+Bayar+Sebelum+Ada+Pengguna" alt="Typing SVG" />
</p>

**Peta jalan (index) menuju 5 "Kitab" berisi ratusan tools & template open-source untuk membangun produk digital dengan biaya infrastruktur Rp 0.**
Dikurasi khusus untuk solopreneur, *indie hacker*, dan developer Indonesia yang ingin memvalidasi ide **sebelum** mengeluarkan uang.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](#-kontribusi)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)](LICENSE)
[![Made in Indonesia](https://img.shields.io/badge/Made%20in-Indonesia%20%F0%9F%87%AE%F0%9F%87%A9-red?style=flat)](https://github.com/ridloabelian)

</div>

> **Audit:** Katalog baseline diverifikasi **2026-12-05**; ringkasan Telegram diperbarui **2026-12-09** mencakup Telegram Serverless (`@tgcloud/cli@0.3.0`). Kuota dan kebijakan dapat berubah; cek [sumber resmi free tier](#-sumber-resmi-free-tier) dan [indeks audit katalog](CATALOG_AUDIT.md) sebelum implementasi.
>
> **Disclaimer:** Stack Nol Rupiah adalah proyek komunitas independen. Tidak berafiliasi dengan atau didukung oleh Cloudflare, Google, Supabase, Telegram, maupun Oracle. Seluruh merek dan logo adalah milik pemegangnya masing-masing.

---

## Daftar Isi

- [🧭 Filosofi](#-filosofi)
- [📚 5 Kitab (Klik untuk Menyelam)](#-5-kitab-klik-untuk-menyelam)
- [🤔 Kapan Pakai yang Mana?](#-kapan-pakai-yang-mana)
- [🏗️ Resep Kombinasi Populer](#-resep-kombinasi-populer)
- [📊 Ringkasan Free Tier](#-ringkasan-free-tier)
- [🔗 Sumber Resmi Free Tier](#-sumber-resmi-free-tier)
- [🧪 Governance & Audit](#-governance--audit)
- [🤝 Kontribusi](#-kontribusi)

---

## 🧭 Filosofi

> **"The best code is the code you never write. The best server is the server you never pay for."**

Sebagian besar *startup* dan *side project* mati bukan karena idenya jelek, tapi karena kehabisan napas (uang) sebelum menemukan *product-market fit*. Ekosistem *free tier* modern begitu murah hati sehingga Anda bisa membangun sistem yang menangani ribuan pengguna pertama **tanpa mengeluarkan satu rupiah pun** untuk server.

Repo ini adalah **peta**. Setiap "Kitab" di bawah adalah koleksi mendalam tools, boilerplate, dan template terverifikasi untuk satu ekosistem.

---

## 📚 5 Kitab (Klik untuk Menyelam)

| Kitab | Ekosistem | Paling Cocok Untuk | Fokus |
|-------|-----------|--------------------|-------|
| [**⛅️ Kitab Cloudflare**](https://github.com/ridloabelian/awesome-cloudflare-id) | Cloudflare Workers/Pages/D1/R2 | Developer, web app skalabel | Edge & Serverless |
| [**✨ Kitab Google**](https://github.com/ridloabelian/awesome-google-free-id) | Apps Script, Sheets, Blogger, Firebase, AI Studio & Gemini API | Operator bisnis, non-coder | Automasi & AI |
| [**⚡️ Kitab Supabase**](https://github.com/ridloabelian/awesome-supabase-id) | Supabase (Postgres, Auth, Realtime) | Developer SaaS | Database & Backend |
| [**✈️ Kitab Telegram**](https://github.com/ridloabelian/awesome-telegram-infra-id) | Telegram Bot API, Serverless (`tgcloud`) & MTProto | Bisnis berbasis chat (Indo banget) | Infra Chat, Mini Apps, Notif & File Non-Kritis |
| [**🗄️ Kitab Oracle Cloud**](https://github.com/ridloabelian/awesome-oracle-free-id) | Oracle Always Free (sesuai kapasitas/ketentuan) | Butuh VPS/Docker/DB berat | Linux VM / Compute Penuh (VPS) |

---

## 🤔 Kapan Pakai yang Mana?

Bingung mulai dari mana? Ikuti panduan cepat ini:

| Kebutuhan Anda | Gunakan | Kenapa |
|----------------|---------|--------|
| **Landing page / blog statis** | Cloudflare Pages / Firebase Hosting / Blogger | Gratis, cepat, SSL otomatis |
| **API / backend logic** | Cloudflare Workers / Supabase Edge Functions | Serverless, skala otomatis |
| **Database SQL** | Supabase (Postgres) / Cloudflare D1 | SQL penuh gratis |
| **Auth / login** | Supabase Auth / Firebase Auth | Supabase 50rb MAU gratis; Firebase tergantung metode login |
| **Automasi & cron (non-coder)** | Google Apps Script | Backend + scheduler tanpa server |
| **AI / chatbot** | Google AI Studio / Gemini API | Eksperimen di AI Studio; free tier API berbeda menurut model/project/akun/region |
| **Bot jualan / CRM chat** | Telegram Bot + Telegram Serverless (`tgcloud`) / Cloudflare Workers | Bot API gratis (dengan rate limit platform) & Mini App native, cocok untuk pasar chat Indonesia |
| **Object storage / distribusi file** | Cloudflare R2; Telegram hanya non-kritis | R2 punya kontrak object storage; Telegram tidak |
| **Butuh Docker / server beneran** | Oracle Cloud Always Free | Linux VM Always Free sesuai kapasitas, region, dan verifikasi kartu/HP |
| **Notifikasi ke HP** | Telegram Bot | 1 baris curl, realtime |

---

## 🏗️ Resep Kombinasi Populer

Kekuatan sesungguhnya muncul saat mengombinasikan beberapa ekosistem:

### 🥇 The Indie SaaS Stack
> **Cloudflare Pages** (frontend) + **Supabase** (database & auth) + **Cloudflare Workers** (API edge)

Stack SaaS Rp 0 paling populer 2026. Skalabel, cepat, gratis sampai ribuan pengguna.

> ⚠️ **Catatan risiko:** Proyek Supabase Free dapat di-*pause* otomatis setelah 7 hari inaktif, dan wajib mengaktifkan Row Level Security (RLS) pada setiap tabel agar data pengguna tidak bocor.

### 🥈 The Business Automation Stack
> **Google Apps Script** (backend + cron) + **Google Sheets** (database) + **Telegram Bot** (notifikasi & CRM) + **Gemini** (AI)

Untuk operator bisnis/UMKM. Tanpa coding berat, automasi penuh.

> ⚠️ **Catatan risiko:** Apps Script memiliki batas 6 menit per eksekusi dan total runtime trigger 90 menit/hari untuk akun consumer (`@gmail.com`). Pada Gemini API free tier, prompt dan respons dapat digunakan Google untuk meningkatkan produk—hindari mengirim data sensitif.

### 🥉 The Self-Hosted Power Stack
> **Oracle Cloud** (VPS gratis) + **Coolify/Dokploy** (PaaS) + **PocketBase** (backend 1 file) + **Cloudflare** (DNS & proteksi)

Untuk yang butuh kontrol penuh & beban berat, tetap Rp 0.

> ⚠️ **Catatan risiko:** Oracle Always Free memerlukan verifikasi kartu dan nomor HP saat daftar, rawan mengalami *Out of Capacity* di region ramai, dan instance idle dapat di-*reclaim*—siapkan backup rutin di luar VM.

---

## 📊 Ringkasan Free Tier

| Ekosistem | Jenis & Verifikasi | Compute | Database | Storage | Highlight & Batasan Kritis |
|-----------|--------------------|---------|----------|---------|----------------------------|
| **Cloudflare** | `Free Tier` (Workers/Pages/D1 tanpa kartu; **R2 perlu kartu/PayPal**) | Workers 100rb req/hari (10ms CPU) | D1 500MB/DB (total 5GB, maks 10 DB) | R2 10GB-bln (egress gratis) | Edge global, egress R2 gratis; di atas kuota R2 ditagih pay-as-you-go |
| **Google** | `Free Tier` (tanpa kartu untuk Apps Script/Spark/AI Studio) | Apps Script trigger 90 mnt/hari (6 mnt/run) | Sheets / Firestore Spark (1GB) | Drive 15GB (gabungan akun) | AI Studio ≠ Gemini API; Cloud Functions butuh Blaze |
| **Supabase** | `Free Tier` (tanpa kartu; maks 2 proyek aktif) | Edge Func 500rb/bln | Postgres 500MB | 1GB (egress 5GB/bln) | 50rb MAU auth; auto-pause setelah 7 hari inaktif |
| **Telegram** | `Gratis ber-rate-limit` (perlu akun/HP Telegram) | Bot API + Telegram Serverless (V8 isolate, kuota publik belum dirinci) | SQLite + KV/Cache per bot (tanpa FK/export CLI) | Mini App static (`tgcloud.ai`) & file non-kritis tanpa SLA | Zero-ops bot, Mini App & notifikasi; bukan pengganti DB/object storage produksi |
| **Oracle Cloud** | `Always Free` (**perlu kartu & HP verifikasi**) | Ampere A1 ekuivalen 2 OCPU + 12GB RAM + 2× AMD Micro | Autonomous DB 2×20GB | 200GB block + 20GB object | Linux VM penuh; rawan Out of Capacity & reclaim saat idle |

> ⚠️ Semua angka adalah acuan umum & bisa berubah. Selalu cek [sumber resmi free tier](#-sumber-resmi-free-tier). Detail lengkap + peringatan ada di dalam tiap Kitab.

---

## 🔗 Sumber Resmi Free Tier

- **Cloudflare:** [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/) · [D1 Limits](https://developers.cloudflare.com/d1/platform/limits/) · [R2 Pricing](https://developers.cloudflare.com/r2/pricing/)
- **Google:** [Apps Script Quotas](https://developers.google.com/apps-script/guides/services/quotas) · [Firebase Pricing](https://firebase.google.com/pricing) · [Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Gemini API Rate Limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- **Supabase:** [Supabase Pricing](https://supabase.com/pricing)
- **Telegram:** [Telegram Bot API](https://core.telegram.org/bots/api) · [Telegram Bot FAQ](https://core.telegram.org/bots/faq) · [Telegram Serverless](https://core.telegram.org/bots/serverless)
- **Oracle Cloud:** [Oracle Cloud Free Tier Resource Reference](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm)

---

## 🧪 Governance & Audit

- **Jenis gratis:** bedakan free tier, Always Free, trial, dan layanan yang memerlukan kartu verifikasi.
- **Audit katalog:** indeks lintas Kitab tersedia di [`CATALOG_AUDIT.md`](CATALOG_AUDIT.md), dan setiap Kitab menyimpan `CATALOG_AUDIT.md` berisi status `Official`, `Community`, `Experimental`, atau `Archived`, stars, last push, dan keberadaan README upstream.
- **Pemeliharaan:** GitHub Actions menjalankan pemeriksaan link otomatis pada setiap perubahan Markdown (push/PR) maupun jadwal mingguan (dengan retry dan `GITHUB_TOKEN`), serta memperbarui atau membuka issue bila menemukan kegagalan pada audit terjadwal.
- **Freeze ekspansi:** tidak menambah ekosistem baru sebelum mendapat pengguna, star, issue, dan PR pertama.

## 🤝 Kontribusi

Seri ini hidup dari komunitas. Anda bisa berkontribusi dengan:
- **Menambah tools** ke salah satu Kitab (buka repo terkait, buat PR).
- **Melaporkan link mati** atau tools yang sudah tidak di-maintain.
- **Berbagi resep kombinasi** stack yang Anda pakai.

Setiap Kitab punya panduan `CONTRIBUTING.md`-nya sendiri.

## 📜 Lisensi
Lisensi MIT - [Ridlo Abelian](https://github.com/ridloabelian)

---

<div align="center">

**Dibuat dengan ❤️ untuk ekosistem developer & solopreneur Indonesia.**

⭐ *Star* repo ini jika bermanfaat, dan bagikan ke sesama pejuang *bootstrap*!

</div>
