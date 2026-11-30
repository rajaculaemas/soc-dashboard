
# 🛡️ SOC Dashboard – AI-Driven SecOps Platform

[![Node.js](https://img.shields.io/badge/Node.js-v20+-green.svg)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-v15.5-black.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-v5.9-blue.svg)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791.svg)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-v6.2-2D3748.svg)](https://www.prisma.io/)
[![PM2](https://img.shields.io/badge/PM2-Process%20Manager-2B037A.svg)](https://pm2.keymetrics.io/)

An integrated **Security Operations Center (SOC)** enterprise-grade platform that consolidates security monitoring (*Single Pane of Glass*), case management, tiered incident escalation workflows, and AI-powered investigation automation across **AI** dari berbagai solusi SIEM dan XDR: **IBM QRadar**, **Wazuh**, **Stellar Cyber**, dan **SOCFortress**.

---

## 📋 Table of Contents
1. [About the Application](#-about-the-application)
2. [Key Features](#-key-features)
3. [System Specifications & Requirements](#-system-specifications--requirements)
4. [Step-by-Step Installation Guide](#-step-by-step-installation-guide)
5. [Environment Configuration (.env.local)](#-environment-configuration-envlocal)
6. [Running the Application & Telegram Bot Control](#-running-the-application--telegram-bot-control)
7. [First-Time Application Login via the UI](#-first-time-application-login-via-ui)
8. [Operational Commands & Backup Scripts](#-operational-commands--backup-scripts)
9. [Repository Directory Structure](#-repository-directory-structure)
10. [General Troubleshooting](#-general-troubleshooting)

---

## 🔍 About the Application

SOC Dashboard is designed to address common challenges in cybersecurity operations:
- **Alert Fatigue & Fragmentasi**: Analysts no longer need to open dozens of browser tabs for different SIEM consoles. All alerts are normalized into a consistent format.
- **Investigasi AI Berkonteks (SOCGPT)**: Natively integrates LLMs with *Function Calling* (20+ tools) for direct log queries to SIEM platforms, threat reputation checks, and generating investigation reports in Word format (`.docx`).
- **Zero Information Loss During Escalation**: The escalation workflow L1 $\rightarrow$ L2 $\rightarrow$ L3 is directly integrated with an interactive Telegram bot that instantly records an audit trail.
- **Standarisasi Triage**: Includes *AI Alert Auto-Handling* (3-Tier Fallback Strategy) dan *AI Quality Scoring Engine* (a 10-point analyst investigation quality assessment).

---

## ✨ Key Features

### 1. Centralized Alert Management
- **Multi-SIEM Ingestion**: Ingests real-time alerts from IBM QRadar, Wazuh Manager, Stellar Cyber XDR, dan SOCFortress Copilot.
- **Filter Multi-Dimensi**: Instant filtering by source SIEM, severity (*Critical, High, Medium, Low*), status (*Open, In Progress, Closed*), and time range.
- **Triage & Bulk Actions**: Bulk analyst assignment, simultaneous status updates, tag management, and data export to Excel (`.xlsx`).

### 2. Case & Incident Management
- **Incident Timeline (`INC-YYYY-XXXX`)**: Groups alerts into formal incidents, automatically extracts Indicator of Compromise (IoC: IP, Port, Hash, Domain, Username), and provides a chronological visualization of supporting logs within a 12-hour window.
- **Pelacakan SLA**: Automatically calculates **MTTD** (*Mean Time to Detect*) dan **MTTR** (*Mean Time to Resolve*).
- **Sinkronisasi Dua Arah**: Case comments and statuses are automatically synchronized back to external SIEM consoles.

### 3. AI Assistant (SOCGPT) & Multi-Agent Framework
- **Function Calling (20+ Tools)**: Run QRadar AQL queries, search Wazuh and Stellar Cyber logs, check IP reputation through VirusTotal v3, search the web for the latest CVEs, and instantly generate Word investigation reports.
- **Multi-Agent Coordinator**: Splits long-running threat-hunting investigations (>3 hari) ke specialist sub-agents (`QRadarSpecialist`, `WazuhSpecialist`, `StellarCyberSpecialist`) into parallel, paginated specialist sub-agent tasks.
- **Multi-LLM Router & Failover**: Supports a primary provider (OpenRouter/OpenAI) with automatic failover to a local/compatible fallback provider (vLLM, LiteLLM, DeepSeek, GLM) when quotas are exhausted or rate limits are reached.

### 4. AI Auto-Handling & Quality Scoring Engine
- **3-Tier Decision Strategy**: Tier 1 (Playbook Match) $\rightarrow$ Tier 2 (Historical 90d Pattern) $\rightarrow$ Tier 3 (Direct LLM Reasoning).
- **Auto-Execution**: Automatically executes actions when the confidence level is (*confidence*) $\ge 85\%$.
- **10-Point Quality Assessment**: Evaluates attribute completeness (3 pt), playbook compliance (1 pt), and the depth of the analyst's technical analysis (6 pt) for every closed alert.

### 5. Tiered Escalation & Standalone Telegram Bot
- **Eskalasi Interaktif**: L1 analysts escalate to L2 via Telegram. L2 analysts simply reply to the bot message using the format `ANALYSIS`, `CONCLUSION`, `ACTION` to update the status directly in the web dashboard.
- **PM2 Independent Control Daemon**: The control bot runs as a separate process (`telegram-control-bot`) that remains active when the application is restarted and supports remote administrator commands: `/status`, `/restart`, `/stop`.
- **Telegram Chat Assistant**: AI Assistant dapat diundang ke grup Telegram SOC dan merespons mention `@botname` with real-time operational context.

### 6. Threat Intelligence & Offline Geolocation
- **VirusTotal v3 & PhishTank**: Checks the reputation of IP addresses, domains, and file hashes.
- **MaxMind GeoIP2 High-Capacity Streaming**: Middleware Busboy di `server.js` capable of receiving GeoIP database uploads `.mmdb` up to **500MB** without causing memory exhaustion.

---

## 💻 System Specifications & Requirements

### Hardware
| Component | Minimum Specifications | Production Recommendation |
| :--- | :--- | :--- |
| **CPU** | 2 Core vCPU (2.4 GHz) | 4 – 8 Core vCPU |
| **RAM** | 4 GB | 8 – 16 GB |
| **Disk** | 30 GB SSD | 80 GB NVMe SSD |
| **Network** | Outbound internet access for Telegram and LLM APIs | 1 Gbps LAN to SIEM servers |

### Software
- **Operating System**: Linux (Ubuntu 20.04/22.04 LTS, Debian 11/12, RHEL 8/9) atau macOS
- **Node.js**: Version `20.19.5` LTS or later
- **PostgreSQL**: Version 14, 15, atau 16
- **Package Manager**: `pnpm` v8+ (recommended) atau `npm` v10+
- **PM2**: Version 5.3+ (can be run directly using `pnpm dlx pm2` or installed globally `npm install -g pm2`)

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

## 📥 Step-by-Step Installation Guide

### Step 1: Clone the Repository
```bash
git clone https://github.com/rajaculaemas/soc-dashboard-license-version.git
cd soc-dashboard-license-version
```

### Step 2: Install Dependencies
Use `pnpm` (sangat recommended):
```bash
pnpm install
```
*Alternatively, use npm:*
```bash
npm install
```

### Step 3: Configure the PostgreSQL Database
Connect to PostgreSQL and create a dedicated database and user:
```bash
sudo -u postgres psql
```
Run the following SQL commands:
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

### Step 4: Prepare the Environment File
Copy the environment template:
```bash
cp .env.example .env.local
```
Update the contents of `.env.local` (see the configuration guide below).

### Step 5: Generate the Prisma Client & Run Database Migrations
Run the Prisma database schema migrations:
```bash
# Generate Prisma Client
pnpm prisma generate

# Terapkan migrasi ke database PostgreSQL
pnpm prisma migrate deploy
```

---

## ⚙️ Environment Configuration (`.env.local`)

Edit the file `.env.local` and complete the following configuration:

```env
# ==========================================
# 1. DATABASE & SERVER
# ==========================================
DATABASE_URL="postgresql://user:pass@localhost:5432/socdashboard?schema=public"
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
JWT_SECRET="replace-with-a-long-random-32-character-secret"
CRON_SECRET="replace-with-your-internal-cron-secret"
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
VIRUSTOTAL_API_KEY="your-virustotal-v3-api-key"
PHISHTANK_API_KEY="your-phishtank-api-key"

# ==========================================
# 5. SIEM INTEGRATIONS
# ==========================================
# Stellar Cyber
STELLAR_CYBER_HOST="https://stellar.your-domain.com"
STELLAR_CYBER_USERNAME="soc247"
STELLAR_CYBER_PASSWORD="stellar-password"

# Wazuh
WAZUH_HOST="https://wazuh.your-domain.com:55000"
WAZUH_USERNAME="wazuh-api-user"
WAZUH_PASSWORD="wazuh-password"

# IBM QRadar
QRADAR_HOST="https://qradar.your-domain.com"
QRADAR_USERNAME="admin"
QRADAR_PASSWORD="qradar-password"
```

---

## 🚀 Running the Application & Telegram Bot Control

### Development Mode (Local Testing)
```bash
pnpm dev
```
The web application will be available at `http://localhost:3000`.

---

### Production Mode with PM2 (Recommended)
The system uses a dual-daemon configuration in [ecosystem.config.js](ecosystem.config.js):
1. **`soc-dashboard`**: Next.js web server (port 3000) with socket streaming and internal cron jobs.
2. **`telegram-control-bot`**: Standalone Telegram long-polling daemon that runs independently.

#### 1. Build the Application
```bash
npm run build
```

#### 2. Start the Processes via PM2
Start both processes (`soc-dashboard` dan `telegram-control-bot`) at the same time using the ecosystem configuration:
```bash
pnpm dlx pm2 start ecosystem.config.js
```

Alternatively, start the `soc-dashboard` service directly:
```bash
pnpm dlx pm2 start soc-dashboard
```

#### 3. Save Processes to Auto-Start on Server Reboot
```bash
pnpm dlx pm2 save
pnpm dlx pm2 startup
```

#### 4. PM2 Management & Monitoring (Daily Commands)
```bash
# Check the status of the soc-dashboard
pnpm dlx pm2 status soc-dashboard

# List all running processes
pnpm dlx pm2 status
# atau:
pnpm dlx pm2 list

# Restart the dashboard application
pnpm dlx pm2 restart soc-dashboard

# Stop the soc-dashboard process if necessary
pnpm dlx pm2 stop soc-dashboard
```


---


---

## 🔑 First-Time Application Login via the UI

When installing the application for the first time with a new database, no users are registered yet. Follow these steps:

### Step 1: Create the First Administrator Account via the CLI
Use the provided account initialization script:

```bash
# Syntax: node scripts/create-admin-user.js [email] [password] [name]
node scripts/create-admin-user.js admin@soc-dashboard.local Admin1234! "Administrator"
```

A successful run will display:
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

*(Note: You can also provide your own preferred email address and password.*

---

### Step 2: Open the UI Login Page
1. Open a browser and navigate to: **`http://localhost:3000/login`**
2. Enter the credentials you just created:
   - **Email**: `admin@soc-dashboard.local`
   - **Password**: `Admin1234!`
3. Click the **Sign In**.

---

### Step 3: Initial Steps After Logging In
After accessing the dashboard:
1. **Update Profile & Password**: Click the profile avatar in the top-right corner $\rightarrow$ **Profile Settings** to update your password or link your **Telegram Chat ID**.
2. **Manage SOC Team Users**: Open the sidebar menu **User Management** (`/dashboard/admin`) to add analysts (Tier 1, Tier 2, Tier 3) and assign roles (*Administrator*, *Analyst*, atau *Read-Only*).
3. **Configure SIEM Integrations**: Open the sidebar menu **Integrations** (`/dashboard/integrations`) to verify connectivity to QRadar, Wazuh, Stellar Cyber, atau SOCFortress.
4. **Configure Shifts & Notifications**: Open **Settings** $\rightarrow$ **Shift Configuration** to configure team work schedules and the Telegram group that receives shift-change notifications.

---

## 🛠️ Operational Commands & Backup Scripts

This repository includes essential operational scripts in the [`scripts/`](scripts/):

### PostgreSQL Database Backup
```bash
# Run the automated daily backup
bash scripts/backup-daily.sh

# Check the status and integrity of the backup file
bash scripts/backup-check.sh

# Restore data from a backup file
bash scripts/restore-from-backup.sh <nama-file-backup.dump>
```

### QRadar Notes Synchronization
```bash
# Synchronize QRadar offense notes in both directions
node batch-sync-qradar-notes-enhanced.mjs
```

### Manual MaxMind GeoIP Database Upload
```bash
node scripts/upload-maxmind-direct.js /path/to/GeoLite2-City.mmdb
```

---

## 📁 Repository Directory Structure

```
soc-dashboard/
├── app/                                 # Next.js App Router (UI Pages & API Endpoints)
│   ├── api/                             # Backend REST API Routes
│   │   ├── alerts/                      # Alert Management & Scoring
│   │   ├── cases/                       # Cases & Tickets
│   │   ├── chat/                        # SOCGPT & Tool Calling Endpoints
│   │   ├── cron/                        # Internal Schedulers (X-Cron-Secret)
│   │   ├── incidents/                   # Incident Timeline & IoC Correlation
│   │   ├── integrations/                # SIEM Configuration & Health Checks
│   │   └── telegram/                    # Webhook & Update Processing
│   ├── dashboard/                       # Dashboard Module UI Pages
│   └── login/                           # Authentication Login Page
├── components/                          # Component React UI (shadcn & custom)
├── lib/                                 # Business Logic & Backend Services
│   ├── agents/                          # Multi-Agent Specialist Framework
│   ├── alert-scoring/                   # Alert Quality Evaluation Engine
│   ├── api/                             # SIEM Client Adapters (QRadar, Wazuh, Stellar)
│   ├── chat/                            # Tool Executor SOCGPT (20+ Tools)
│   ├── llm/                             # Multi-Model Router & Failover Chain
│   ├── services/                        # Escalation, Shift & Telegram Services
│   └── prisma.ts                        # Prisma Database Client
├── prisma/
│   ├── schema.prisma                    # Definitions for 22 Relational Database Tables
│   └── migrations/                      # PostgreSQL Migration History
├── public/                              # Static Assets & Logo
├── scripts/                             # Operational, Backup & Daemon Scripts
│   ├── backup-check.sh                  # Backup Verification
│   ├── backup-daily.sh                  # Daily Database Backup
│   ├── create-admin-user.js             # First Administrator Creation CLI
│   ├── telegram-control-bot.js          # PM2 Telegram Control Bot Daemon
│   └── ...
├── batch-sync-qradar-notes-enhanced.mjs # QRadar Notes Synchronization
├── ecosystem.config.js                  # PM2 Dual-Application Configuration
├── server.js                            # Custom Node.js Server (Busboy & Cron Workers)
├── middleware.ts                        # Edge Middleware (JWT & CORS)
├── package.json                         # Dependencies Manifest
├── .env.example                         # Template Environment Configuration
└── README.md                            # Main Documentation
```

---

## 🔧 General Troubleshooting

### 1. Database Connection Refused
- Make sure the PostgreSQL service is running: `sudo systemctl status postgresql`
- Check the format of `DATABASE_URL` di `.env.local`
- Test the connection from the terminal: `psql -U soc -d socdashboard -h localhost`

### 2. Telegram Bot Shows a 409 Conflict Error
- Make sure only **satu** polling process is running for your bot token.
- Run `pnpm dlx pm2 status` and make sure no other polling scripts are running in the background.
- Restart the bot daemon: `pnpm dlx pm2 restart telegram-control-bot`

### 3. MaxMind File Upload Fails (HTTP 413 Error)
- If you are using Nginx as a reverse proxy in front of port 3000, add the payload size configuration to the Nginx block:
  ```nginx
  client_max_body_size 500M;
  ```
  Then run `sudo nginx -t && sudo systemctl reload nginx`.

### 4. AI / SOCGPT Responses Are Slow
- Open **Settings** $\rightarrow$ **AI Assistant**, change *Reasoning Effort* menjadi **low**.
- Make sure the primary model is not being affected by a *rate limit* or that the system has switched to the fallback model.

---

## 📄 License & Contributions

This system was developed internally for **Security Operations Center (SOC)**.  
Copyright © 2026. *All Rights Reserved.*






