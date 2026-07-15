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

> **Audit:** Terakhir diverifikasi **2026-07-15**. Kuota dan kebijakan dapat berubah; cek [sumber resmi](https://github.com/ridloabelian/awesome-rp0-id) sebelum implementasi.
>
> **Disclaimer:** Stack Nol Rupiah adalah proyek komunitas independen. Tidak berafiliasi dengan atau didukung oleh Cloudflare, Google, Supabase, Telegram, maupun Oracle. Seluruh merek dan logo adalah milik pemegangnya masing-masing.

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
| [**✨ Kitab Google**](https://github.com/ridloabelian/awesome-google-free-id) | Apps Script, Sheets, Firebase, Gemini/AI Studio | Operator bisnis, non-coder | Automasi & AI |
| [**⚡️ Kitab Supabase**](https://github.com/ridloabelian/awesome-supabase-id) | Supabase (Postgres, Auth, Realtime) | Developer SaaS | Database & Backend |
| [**✈️ Kitab Telegram**](https://github.com/ridloabelian/awesome-telegram-infra-id) | Telegram Bot API & MTProto | Bisnis berbasis chat (Indo banget) | Infra Chat, Storage & Notif |
| [**🗄️ Kitab Oracle Cloud**](https://github.com/ridloabelian/awesome-oracle-free-id) | Oracle Always Free (sesuai kapasitas/ketentuan) | Butuh VPS/Docker/DB berat | Compute Penuh (VPS) |

---

## 🤔 Kapan Pakai yang Mana?

Bingung mulai dari mana? Ikuti panduan cepat ini:

| Kebutuhan Anda | Gunakan | Kenapa |
|----------------|---------|--------|
| **Landing page / web statis** | Cloudflare Pages / Firebase Hosting | Gratis, cepat, SSL otomatis |
| **API / backend logic** | Cloudflare Workers / Supabase Edge Functions | Serverless, skala otomatis |
| **Database SQL** | Supabase (Postgres) / Cloudflare D1 | SQL penuh gratis |
| **Auth / login** | Supabase Auth / Firebase Auth | 50rb+ user gratis |
| **Automasi & cron (non-coder)** | Google Apps Script | Backend + scheduler tanpa server |
| **AI / chatbot** | Google AI Studio (Gemini) | Free tier berbeda menurut model/akun; cek AI Studio |
| **Bot jualan / CRM chat** | Telegram Bot | Gratis total, orang Indo pakai WA/TG |
| **Object storage / distribusi file** | Cloudflare R2; Telegram hanya non-kritis | R2 punya kontrak object storage; Telegram tidak |
| **Butuh Docker / server beneran** | Oracle Cloud Always Free | Resource Always Free sesuai kapasitas & kebijakan |
| **Notifikasi ke HP** | Telegram Bot | 1 baris curl, realtime |

---

## 🏗️ Resep Kombinasi Populer

Kekuatan sesungguhnya muncul saat mengombinasikan beberapa ekosistem:

### 🥇 The Indie SaaS Stack
> **Cloudflare Pages** (frontend) + **Supabase** (database & auth) + **Cloudflare Workers** (API edge)

Stack SaaS Rp 0 paling populer 2026. Skalabel, cepat, gratis sampai ribuan pengguna.

### 🥈 The Business Automation Stack
> **Google Apps Script** (backend + cron) + **Google Sheets** (database) + **Telegram Bot** (notifikasi & CRM) + **Gemini** (AI)

Untuk operator bisnis/UMKM. Tanpa coding berat, automasi penuh.

### 🥉 The Self-Hosted Power Stack
> **Oracle Cloud** (VPS gratis) + **Coolify/Dokploy** (PaaS) + **PocketBase** (backend 1 file) + **Cloudflare** (DNS & proteksi)

Untuk yang butuh kontrol penuh & beban berat, tetap Rp 0.

---

## 📊 Ringkasan Free Tier

| Ekosistem | Compute | Database | Storage | Highlight |
|-----------|---------|----------|---------|-----------|
| **Cloudflare** | 100rb req/hari | D1 5GB | R2 10GB (egress gratis) | Edge global, egress gratis |
| **Google** | Apps Script 90 mnt/hari | Sheets/Firestore | Drive 15GB | Gemini AI gratis |
| **Supabase** | Edge Func 500rb/bln | Postgres 500MB | 1GB | 50rb MAU auth |
| **Telegram** | Bot API dengan rate limit | — | File berbasis platform, tanpa SLA | Notifikasi & chat automation |
| **Oracle** | 4-core ARM + 24GB RAM | Autonomous DB 2×20GB | 200GB block | VPS penuh permanen |

> ⚠️ Semua angka adalah acuan umum & bisa berubah. Selalu cek halaman resmi masing-masing penyedia. Detail lengkap + peringatan ada di dalam tiap Kitab.

---

## 🧪 Governance & Audit

- **Jenis gratis:** bedakan free tier, Always Free, trial, dan layanan yang memerlukan kartu verifikasi.
- **Audit katalog:** setiap Kitab menyimpan `CATALOG_AUDIT.md` berisi status `Official`, `Community`, `Experimental`, atau `Archived`, stars, last push, dan keberadaan README upstream.
- **Pemeliharaan:** GitHub Actions menjalankan pemeriksaan link mingguan dan membuka issue bila menemukan kegagalan.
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
