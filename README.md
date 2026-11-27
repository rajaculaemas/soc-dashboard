
# 🛡️ SOC Dashboard – AI-Driven SecOps Platform

[![Node.js](https://img.shields.io/badge/Node.js-v20+-green.svg)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-v15.5-black.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-v5.9-blue.svg)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791.svg)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-v6.2-2D3748.svg)](https://www.prisma.io/)
[![PM2](https://img.shields.io/badge/PM2-Process%20Manager-2B037A.svg)](https://pm2.keymetrics.io/)

Platform terpadu **Security Operations Center (SOC)** berskala enterprise yang mengonsolidasikan pemantauan keamanan (*Single Pane of Glass*), manajemen kasus, alur eskalasi insiden berjenjang, serta otomasi investigasi berbasis **Kecerdasan Buatan (AI)** dari berbagai solusi SIEM dan XDR terkemuka: **IBM QRadar**, **Wazuh**, **Stellar Cyber**, dan **SOCFortress**.

---

## 📋 Daftar Isi
1. [Tentang Aplikasi](#-tentang-aplikasi)
2. [Fitur-Fitur Utama](#-fitur-fitur-utama)
3. [Spesifikasi & Persyaratan Sistem](#-spesifikasi--persyaratan-sistem)
4. [Sistem Proteksi & Manajemen Lisensi (Hardware-Locked)](#-sistem-proteksi--manajemen-lisensi-hardware-locked)
5. [Panduan Instalasi Step-by-Step](#-panduan-instalasi-step-by-step)
6. [Konfigurasi Environment (.env.local)](#-konfigurasi-environment-envlocal)
7. [Menjalankan Aplikasi & Telegram Bot Control](#-menjalankan-aplikasi--telegram-bot-control)
8. [Panduan Login Pertama Kali ke Aplikasi via UI](#-panduan-login-pertama-kali-ke-aplikasi-via-ui)
9. [Perintah Operasional & Backup Script](#-perintah-operasional--backup-script)
10. [Struktur Direktori Repositori](#-struktur-direktori-repositori)
11. [Troubleshooting Umum](#-troubleshooting-umum)

---

## 🔍 Tentang Aplikasi

SOC Dashboard dirancang untuk memecahkan masalah klasik pada operasional tim keamanan siber:
- **Alert Fatigue & Fragmentasi**: Analis tidak perlu lagi membuka puluhan tab browser untuk konsol SIEM yang berbeda. Semua alert distandarisasi ke dalam format seragam.
- **Investigasi AI Berkonteks (SOCGPT)**: Mengintegrasikan LLM secara natif dengan *Function Calling* (20+ tools) untuk kueri log langsung ke SIEM, pengecekan reputasi ancaman, hingga generate laporan resmi Word (`.docx`).
- **Zero Information Loss pada Eskalasi**: Alur eskalasi L1 $\rightarrow$ L2 $\rightarrow$ L3 terhubung langsung dengan Telegram Bot interaktif yang mencatat audit trail secara instan.
- **Standarisasi Triage**: Dilengkapi dengan *AI Alert Auto-Handling* (3-Tier Fallback Strategy) dan *AI Quality Scoring Engine* (penilaian kualitas investigasi analis berskala 10 poin).

---

## ✨ Fitur-Fitur Utama

### 1. Alert Management Terpusat
- **Multi-SIEM Ingestion**: Menarik alert real-time dari IBM QRadar, Wazuh Manager, Stellar Cyber XDR, dan SOCFortress Copilot.
- **Filter Multi-Dimensi**: Filter instan berdasarkan SIEM sumber, severity (*Critical, High, Medium, Low*), status (*Open, In Progress, Closed*), dan rentang waktu.
- **Triage & Bulk Actions**: Assign analis massal, update status serentak, penambahan tags, dan ekspor data ke Excel (`.xlsx`).

### 2. Case & Incident Management
- **Incident Timeline (`INC-YYYY-XXXX`)**: Pengelompokan alert menjadi insiden formal, ekstraksi otomatis Indicator of Compromise (IoC: IP, Port, Hash, Domain, Username), serta visualisasi kronologis log pendukung dalam jendela 12 jam.
- **Pelacakan SLA**: Perhitungan otomatis metrik **MTTD** (*Mean Time to Detect*) dan **MTTR** (*Mean Time to Resolve*).
- **Sinkronisasi Dua Arah**: Komentar dan status kasus otomatis tersinkronisasi kembali ke konsol SIEM eksternal.

### 3. Asisten AI (SOCGPT) & Multi-Agent Framework
- **Function Calling (20+ Tools)**: Kueri kueri AQL QRadar, penelusuran log Wazuh & Stellar Cyber, cek reputasi IP VirusTotal v3, pencarian web CVE terbaru, dan pembuatan dokumen Word investigasi instan.
- **Multi-Agent Coordinator**: Memecah investigasi hunting jangka panjang (>3 hari) ke specialist sub-agents (`QRadarSpecialist`, `WazuhSpecialist`, `StellarCyberSpecialist`) secara paralel dan terpaginasi.
- **Multi-LLM Router & Failover**: Mendukung Primary Provider (OpenRouter/OpenAI) dengan failover otomatis ke Local/Compatible Fallback Provider (vLLM, LiteLLM, DeepSeek, GLM) jika kuota habis atau rate limit.

### 4. AI Auto-Handling & Quality Scoring Engine
- **3-Tier Decision Strategy**: Tier 1 (Playbook Match) $\rightarrow$ Tier 2 (Historical 90d Pattern) $\rightarrow$ Tier 3 (Direct LLM Reasoning).
- **Auto-Execution**: Eksekusi otomatis jika tingkat keyakinan (*confidence*) $\ge 85\%$.
- **Audit Kualitas 10 Poin**: Menilai kelengkapan atribut (3 pt), kepatuhan playbook (1 pt), dan kedalaman analisa teknis analis (6 pt) pada setiap alert yang ditutup.

### 5. Eskalasi Berjenjang & Telegram Bot Mandiri
- **Eskalasi Interaktif**: Analis L1 mengirim eskalasi ke L2 via Telegram. Analis L2 cukup me-reply pesan bot dengan format `ANALYSIS`, `CONCLUSION`, `ACTION` untuk langsung memperbarui status di web dashboard.
- **PM2 Independent Control Daemon**: Bot kontrol berjalan sebagai proses terpisah (`telegram-control-bot`) yang tetap aktif saat aplikasi di-restart, mendukung remote control admin: `/status`, `/restart`, `/stop`.
- **Telegram Chat Assistant**: Asisten AI dapat diundang ke grup Telegram SOC dan merespons mention `@botname` dengan konteks operasional real-time.

### 6. Threat Intelligence & Offline Geolocation
- **VirusTotal v3 & PhishTank**: Cek reputasi IP, domain, dan hash file.
- **MaxMind GeoIP2 High-Capacity Streaming**: Middleware Busboy di `server.js` yang mampu menerima upload database GeoIP `.mmdb` hingga **500MB** tanpa memory crash.

---

## 💻 Spesifikasi & Persyaratan Sistem

### Hardware
| Komponen | Spesifikasi Minimum | Rekomendasi Produksi |
| :--- | :--- | :--- |
| **CPU** | 2 Core vCPU (2.4 GHz) | 4 – 8 Core vCPU |
| **RAM** | 4 GB | 8 – 16 GB |
| **Disk** | 30 GB SSD | 80 GB NVMe SSD |
| **Network** | Akses internet outbound untuk Telegram & LLM API | 1 Gbps LAN ke server SIEM |

### Software
- **Sistem Operasi**: Linux (Ubuntu 20.04/22.04 LTS, Debian 11/12, RHEL 8/9) atau macOS
- **Node.js**: Versi `20.19.5` LTS atau lebih baru
- **PostgreSQL**: Versi 14, 15, atau 16
- **Package Manager**: `pnpm` v8+ (direkomendasikan) atau `npm` v10+
- **PM2**: Versi 5.3+ (dapat dijalankan langsung dengan `pnpm dlx pm2` atau instalasi global `npm install -g pm2`)

---

## UI
<img width="1533" height="737" alt="image" src="https://github.com/user-attachments/assets/5a69227b-4f49-4b39-bca3-0ad15afe3478" />
<img width="1533" height="726" alt="image" src="https://github.com/user-attachments/assets/cd08ca21-b0ee-4efb-9921-9e2cb7eaee80" />
<img width="1533" height="723" alt="image" src="https://github.com/user-attachments/assets/34731a68-ecec-41c1-82d1-dc9d4f23ac5c" />
<img width="1533" height="725" alt="image" src="https://github.com/user-attachments/assets/de1031f4-70f0-4b84-8504-3cac06c7c3c6" />
<img width="1534" height="726" alt="image" src="https://github.com/user-attachments/assets/f8bb77ad-ab7c-4a2a-a808-b225e8adc1da" />
<img width="1533" height="728" alt="image" src="https://github.com/user-attachments/assets/64979e24-185c-47e8-a745-84d184f3d973" />
<img width="1534" height="722" alt="image" src="https://github.com/user-attachments/assets/e3bd14ba-3cc3-4153-a162-45cbd21aba4f" />
<img width="1534" height="728" alt="image" src="https://github.com/user-attachments/assets/50729999-16d2-4927-b352-f241cbae73d3" />
<img width="1534" height="730" alt="image" src="https://github.com/user-attachments/assets/5d422ca9-ecf0-47d9-9ca6-4f562b7ea7e1" />
<img width="1534" height="728" alt="image" src="https://github.com/user-attachments/assets/7bf2ebe7-8f1f-4a07-ab97-fa3f671c8bf5" />
<img width="1534" height="720" alt="image" src="https://github.com/user-attachments/assets/4677d3aa-1094-4ac2-9ed4-86d15ae7f943" />
<img width="1533" height="737" alt="image" src="https://github.com/user-attachments/assets/b7b3fc39-267d-4c71-a422-24ece16c9321" />
<img width="586" height="685" alt="image" src="https://github.com/user-attachments/assets/6b5fa6e0-ad3b-4cea-8e8e-c6d0e42b5cba" />
<img width="837" height="442" alt="image" src="https://github.com/user-attachments/assets/0bafa6ae-0949-4f90-9feb-536de7d98394" />

---

## 📥 Panduan Instalasi Step-by-Step

### Langkah 1: Clone Repositori
```bash
git clone https://github.com/rajaculaemas/soc-dashboard-license-version.git
cd soc-dashboard-license-version
```

### Langkah 2: Instal Dependencies
Gunakan `pnpm` (sangat direkomendasikan):
```bash
pnpm install
```
*Atau menggunakan npm:*
```bash
npm install
```

### Langkah 3: Konfigurasi Basis Data PostgreSQL
Masuk ke PostgreSQL dan buat database serta pengguna khusus:
```bash
sudo -u postgres psql
```
Jalankan perintah SQL berikut:
```sql
CREATE DATABASE socdashboard;
CREATE USER soc WITH PASSWORD 'punggawa';
ALTER ROLE soc SET client_encoding TO 'utf8';
ALTER ROLE soc SET default_transaction_isolation TO 'read committed';
ALTER ROLE soc SET default_timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE socdashboard TO soc;
ALTER DATABASE socdashboard OWNER TO soc;
\q
```

### Langkah 4: Siapkan File Environment
Salin template environment:
```bash
cp .env.example .env.local
```
Sesuaikan isi `.env.local` (lihat panduan konfigurasi di bawah).

### Langkah 5: Generate Prisma Client & Migrasi Database
Jalankan migrasi skema database Prisma:
```bash
# Generate Prisma Client
pnpm prisma generate

# Terapkan migrasi ke database PostgreSQL
pnpm prisma migrate deploy
```

---

## ⚙️ Konfigurasi Environment (`.env.local`)

Edit file `.env.local` dan lengkapi konfigurasi berikut:

```env
# ==========================================
# 1. DATABASE & SERVER
# ==========================================
DATABASE_URL="postgresql://user:pass@localhost:5432/socdashboard?schema=public"
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
JWT_SECRET="ganti-dengan-string-rahasia-panjang-acak-32-karakter"
CRON_SECRET="ganti-dengan-string-rahasia-cron-internal-anda"
PORT=3000

# ==========================================
# 2. LLM / AI CONFIGURATION
# ==========================================
# Primary LLM (OpenRouter / OpenAI)
OPENROUTER_API_KEY="sk-or-v1-xxxxxxxxxxxxxxxxxxxx"
OPENROUTER_BASE_URL="https://api.openai.com/v1"
OPENROUTER_MODEL="gpt-4-turbo"

# Fallback LLM (Opsional - Local vLLM / LiteLLM / DeepSeek / GLM)
LLM_BASE_URL="https://api.local-llm.com/v1"
LLM_API_KEY="sk-xxxxxxxxxxxxxxxxxxxx"
LLM_MODEL="glm-5.3"


# ==========================================
# 4. THREAT INTELLIGENCE
# ==========================================
VIRUSTOTAL_API_KEY="kunci-api-virustotal-v3"
PHISHTANK_API_KEY="kunci-api-phishtank"

# ==========================================
# 5. SIEM INTEGRATIONS
# ==========================================
# Stellar Cyber
STELLAR_CYBER_HOST="https://stellar.domain-anda.com"
STELLAR_CYBER_USERNAME="soc247"
STELLAR_CYBER_PASSWORD="password-stellar"

# Wazuh
WAZUH_HOST="https://wazuh.domain-anda.com:55000"
WAZUH_USERNAME="wazuh-api-user"
WAZUH_PASSWORD="password-wazuh"

# IBM QRadar
QRADAR_HOST="https://qradar.domain-anda.com"
QRADAR_USERNAME="admin"
QRADAR_PASSWORD="password-qradar"
```

---

## 🚀 Menjalankan Aplikasi & Telegram Bot Control

### Mode Development (Pengujian Lokal)
```bash
pnpm dev
```
Aplikasi web akan tersedia di `http://localhost:3000`.

---

### Mode Production dengan PM2 (Rekomendasi)
Sistem menggunakan konfigurasi dual daemon di [ecosystem.config.js](ecosystem.config.js):
1. **`soc-dashboard`**: Web server Next.js (port 3000) dengan socket streaming dan cron internal.
2. **`telegram-control-bot`**: Daemon long-polling Telegram mandiri yang berjalan secara independen.

#### 1. Build Aplikasi
```bash
npm run build
```

#### 2. Jalankan Proses via PM2
Jalankan kedua proses (`soc-dashboard` dan `telegram-control-bot`) sekaligus menggunakan ecosystem config:
```bash
pnpm dlx pm2 start ecosystem.config.js
```

Atau memulai service `soc-dashboard` secara langsung:
```bash
pnpm dlx pm2 start soc-dashboard
```

#### 3. Simpan Proses agar Auto-Start saat Reboot Server
```bash
pnpm dlx pm2 save
pnpm dlx pm2 startup
```

#### 4. Manajemen & Monitoring PM2 (Perintah Harian)
```bash
# Memeriksa status proses soc-dashboard
pnpm dlx pm2 status soc-dashboard

# Memeriksa daftar seluruh proses yang berjalan
pnpm dlx pm2 status
# atau:
pnpm dlx pm2 list

# Melakukan restart aplikasi dashboard
pnpm dlx pm2 restart soc-dashboard

# Menghentikan proses soc-dashboard jika diperlukan
pnpm dlx pm2 stop soc-dashboard
```


---


---

## 🔑 Panduan Login Pertama Kali ke Aplikasi via UI

Saat pertama kali menginstal aplikasi dengan basis data baru, belum ada pengguna yang terdaftar. Ikuti langkah mudah berikut:

### Langkah 1: Buat Akun Administrator Pertama via CLI
Gunakan script inisialisasi akun yang telah disediakan:

```bash
# Sintaks: node scripts/create-admin-user.js [email] [password] [name]
node scripts/create-admin-user.js admin@soc-dashboard.local Admin1234! "Administrator"
```

Output yang berhasil akan menampilkan:
```
[Create Admin] Setting up administrator account...
[Create Admin] Email: admin@soc-dashboard.local
[Create Admin] Name:  Administrator

✅ Administrator user ready!
   ID:       cmrhur8uq02amjwxa0vdsmjtd
   Email:    admin@soc-dashboard.local
   Password: Admin1234!
   Role:     administrator

You can now log in at http://localhost:3000/login with these credentials.
```

*(Catatan: Anda juga dapat memasukkan email dan password pilihan Anda sendiri).*

---

### Langkah 2: Buka Halaman Login UI
1. Buka browser dan arahkan ke: **`http://localhost:3000/login`**
2. Masukkan kredensial yang baru saja dibuat:
   - **Email**: `admin@soc-dashboard.local`
   - **Password**: `Admin1234!`
3. Klik tombol **Sign In**.

---

### Langkah 3: Langkah Awal Setelah Berhasil Login
Setelah masuk ke dalam dashboard:
1. **Atur Profil & Password**: Klik avatar profil di pojok kanan atas $\rightarrow$ **Profile Settings** untuk memperbarui password atau menautkan **Telegram Chat ID**.
2. **Kelola Pengguna Tim SOC**: Buka menu sidebar **User Management** (`/dashboard/admin`) untuk menambahkan analis (Tier 1, Tier 2, Tier 3) dan menentukan role (*Administrator*, *Analyst*, atau *Read-Only*).
3. **Konfigurasi Integrasi SIEM**: Buka menu sidebar **Integrations** (`/dashboard/integrations`) untuk memverifikasi koneksi ke QRadar, Wazuh, Stellar Cyber, atau SOCFortress.
4. **Konfigurasi Shift & Notifikasi**: Buka **Settings** $\rightarrow$ **Shift Configuration** untuk mengatur jadwal kerja tim dan grup Telegram penerima notifikasi pergantian shift.

---

## 🛠️ Perintah Operasional & Backup Script

Repositori ini menyertakan script operasional penting di folder [`scripts/`](scripts/):

### Backup Basis Data PostgreSQL
```bash
# Menjalankan backup harian otomatis
bash scripts/backup-daily.sh

# Memeriksa status dan integritas file backup
bash scripts/backup-check.sh

# Memulihkan data dari file backup
bash scripts/restore-from-backup.sh <nama-file-backup.dump>
```

### Sinkronisasi Notes QRadar
```bash
# Sinkronisasi catatan offense QRadar 2 arah
node batch-sync-qradar-notes-enhanced.mjs
```

### Upload Database MaxMind GeoIP Manual
```bash
node scripts/upload-maxmind-direct.js /path/to/GeoLite2-City.mmdb
```

---

## 📁 Struktur Direktori Repositori

```
soc-dashboard/
├── app/                                 # Next.js App Router (UI Pages & API Endpoints)
│   ├── api/                             # Backend REST API Routes
│   │   ├── alerts/                      # Manajemen Alert & Scoring
│   │   ├── cases/                       # Kasus & Tiket
│   │   ├── chat/                        # Endpoint SOCGPT & Tool Calling
│   │   ├── cron/                        # Schedulers Internal (X-Cron-Secret)
│   │   ├── incidents/                   # Incident Timeline & IoC Correlation
│   │   ├── integrations/                # Pengaturan SIEM & Health Check
│   │   └── telegram/                    # Webhook & Update Processing
│   ├── dashboard/                       # Halaman UI Modul Dashboard
│   └── login/                           # Halaman Login Autentikasi
├── components/                          # Komponen React UI (shadcn & custom)
├── lib/                                 # Logika Bisnis & Layanan Backend
│   ├── agents/                          # Multi-Agent Specialist Framework
│   ├── alert-scoring/                   # Engine Evaluasi Kualitas Alert
│   ├── api/                             # SIEM Client Adapters (QRadar, Wazuh, Stellar)
│   ├── chat/                            # Tool Executor SOCGPT (20+ Tools)
│   ├── llm/                             # Multi-Model Router & Failover Chain
│   ├── services/                        # Layanan Eskalasi, Shift, & Telegram
│   └── prisma.ts                        # Klien Database Prisma
├── prisma/
│   ├── schema.prisma                    # Definisi 22 Tabel Relasional Database
│   └── migrations/                      # Riwayat Migrasi PostgreSQL
├── public/                              # Aset Statis & Logo
├── scripts/                             # Script Operasional, Backup & Daemon
│   ├── backup-check.sh                  # Verifikasi Backup
│   ├── backup-daily.sh                  # Backup Harian Database
│   ├── create-admin-user.js             # CLI Pembuatan Admin Pertama
│   ├── telegram-control-bot.js          # PM2 Telegram Control Bot Daemon
│   └── ...
├── batch-sync-qradar-notes-enhanced.mjs # Sinkronisasi Catatan QRadar
├── ecosystem.config.js                  # Konfigurasi PM2 Dual Application
├── server.js                            # Custom Node.js Server (Busboy & Cron Workers)
├── middleware.ts                        # Edge Middleware (JWT & CORS)
├── package.json                         # Dependencies Manifest
├── .env.example                         # Template Konfigurasi Environment
└── README.md                            # Dokumentasi Utama
```

---

## 🔧 Troubleshooting Umum

### 1. Database Connection Refused
- Pastikan service PostgreSQL aktif: `sudo systemctl status postgresql`
- Periksa format `DATABASE_URL` di `.env.local`
- Uji koneksi terminal: `psql -U soc -d socdashboard -h localhost`

### 2. Bot Telegram Menampilkan Error 409 Conflict
- Pastikan hanya **satu** proses polling yang berjalan untuk bot token Anda.
- Jalankan `pnpm dlx pm2 status` dan pastikan tidak ada skrip polling lain yang aktif di background.
- Restart daemon bot: `pnpm dlx pm2 restart telegram-control-bot`

### 3. Upload File MaxMind Gagal (Error HTTP 413)
- Jika menggunakan Nginx sebagai reverse proxy di depan port 3000, tambahkan konfigurasi ukuran payload di blok Nginx:
  ```nginx
  client_max_body_size 500M;
  ```
  Lalu jalankan `sudo nginx -t && sudo systemctl reload nginx`.

### 4. Respon AI / SOCGPT Lambat
- Buka **Settings** $\rightarrow$ **AI Assistant**, ubah *Reasoning Effort* menjadi **low**.
- Pastikan model utama tidak sedang terkena *rate limit* atau beralih ke Fallback Model.

---

## 📄 Lisensi & Kontribusi

Sistem ini dikembangkan secara internal untuk operasional **Security Operations Center (SOC)**.  
Hak Cipta © 2026. *All Rights Reserved.*






