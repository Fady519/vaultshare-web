<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141a24,45:6366f1,100:2dd4bf&height=220&section=header&text=VaultShare&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Zero-Knowledge%20Encrypted%20File%20Collaboration%20%7C%20React%2018%20%2B%20ASP.NET%20Core%2010&descSize=16&descAlignY=58&descColor=e0e7ff" width="100%"/>

</div>

<div align="center">

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Platform-Visit%20Now-0d9488?style=for-the-badge)](https://vaultshare.runasp.net)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/Fady519/vaultshare-web)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fady%20Kaiser-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fady-kaiser/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Now-6366F1?style=for-the-badge)](https://fady519.github.io/Portfolio-Fady/)

</div>

---

<div align="center">

## 🔐 A zero-knowledge encrypted file platform — not just cloud storage.
**End-to-End Browser Encryption · AES-256-GCM · RSA-4096-OAEP · Argon2id Web Worker · React 18 + TypeScript · Three.js 3D · ASP.NET Core 10 · Admin Command Center · SHA-256 Audit Chain**

*Files leave your browser already unreadable. The server stores only ciphertext, per-recipient wrapped keys, and a tamper-evident audit chain.*

</div>

---

## 🎓 Graduation Project & My Role

**VaultShare** is our **Computer Science Graduation Project (2026)** at the **Higher Technological Institute (HTI) — 10th of Ramadan City**, built by a 3-engineer team combining **Frontend & Client Cryptography**, **Backend Architecture**, and **Application Security**.

> 👨‍💻 **My Role — Frontend Engineering & Client-Side Cryptography UI (Fady Kaiser):**
> - Designed and built the complete **React 18 + TypeScript + Vite** SPA (`vaultshare-web-main`) with a custom **Soft Slate-Navy Dark / Bright Mist Light** design system and a lazy-loaded **Three.js 3D Shield emblem**.
> - Implemented the client-side **Zero-Knowledge Crypto Engine** using the browser's **Web Crypto API** (`AES-256-GCM` 4 MiB chunked streaming, `RSA-4096-OAEP` key wrapping) and **`hash-wasm` (`Argon2id` 64 MiB)** inside a dedicated **Web Worker** so the UI never freezes.
> - Built **all-format in-tab previews** (PDF, Images, MP4/WebM Video, Audio, CSV/TSV Tables, JSON, Code, and pure-JS ZIP Archive inspection) rendered straight from RAM without touching disk.
> - Built the **Admin Command Center** with live KPI sparkline cards, 14-day multi-series activity telemetry, per-vault storage donut chart, session revocation, and client-side **SHA-256 audit chain** verification.

---

## 🖥️ Live Preview

<div align="center">

> 🔗 **Live Application:** [vaultshare.runasp.net](https://vaultshare.runasp.net)

</div>

### 1. Landing Page, Interactive 3D Shield & Live WebCrypto Lab
![VaultShare Landing](docs/screenshots/01_landing.png)

### 2. Admin Command Center — Real-Time KPIs & Telemetry
![Admin Command Center](docs/screenshots/02_admin_dashboard.png)

### 3. 14-Day Multi-Series Activity & Storage Distribution Charts
![Activity & Storage Charts](docs/screenshots/03_activity_storage.png)

### 4. Active Device Sessions & Zero-Knowledge Governance
![Active Sessions Governance](docs/screenshots/04_sessions_governance.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔒 **True Zero-Knowledge Encryption** | Every file, filename, and version note is encrypted inside the browser tab with a fresh **AES-256-GCM** key (4 MiB streaming chunks + AAD binding) before upload |
| 🔑 **Per-Recipient Key Wrapping** | Sharing wraps each file's data key to the recipient's **RSA-4096-OAEP** public key; revoking access deletes their wrapped copy immediately |
| 🧠 **Argon2id Web Worker & 12-Word Kit** | Password key derivation (`Argon2id`, 64 MiB) runs in a background Web Worker, paired with a **BIP-39 12-word** recovery kit so users never lose access |
| 👁️ **All-Format In-Tab Preview** | Decrypt and preview **PDF, Images, MP4/WebM Video, Audio, CSV/TSV, JSON, Code, and ZIP Archives** directly from memory via revocable `blob:` URLs |
| 🔗 **Secure Links (No Account Needed)** | Share files with external guests via expiring, password-protected links whose decryption key travels only in the URL `#fragment` (never sent to the server) |
| 📊 **Admin Command Center** | Live KPI sparklines, 14-day activity curves, per-vault storage donut, active session revocation, and role management — with zero plaintext visibility |
| ⛓️ **Tamper-Evident SHA-256 Audit Chain** | Every upload, download, share, revoke, and admin action links to the previous SHA-256 digest and is verified live inside the browser |
| 🛡️ **Strong 2FA & Passkeys** | Mandatory **TOTP Authenticator App** or **WebAuthn/FIDO2** security keys, rotating refresh token families, idle memory key wipe, and anti-enumeration |
| 🔍 **Private Client-Side Search** | Search decrypted filenames and notes locally in browser RAM — the server never sees what you search for |
| 🌓 **Dark & Light Design System** | Soft Slate-Navy Dark and Bright Mist Light themes with Indigo/Teal accents and full responsive layouts for desktop, tablet, and mobile |

---

## 🏗️ Architecture & Cryptographic Trust Boundary

```mermaid
flowchart LR
  subgraph C1["C1 · Browser RAM & Web Worker (Zero-Knowledge Boundary)"]
    U["Passphrase / 12-Word Kit"] --> K["Argon2id + RSA-4096 Private Key"]
    F["Plaintext Files & Names"] --> E["AES-256-GCM (4 MiB Chunks + AAD)"]
    K --> W["RSA-4096-OAEP Key Envelopes"]
  end

  subgraph C2["C2 · Opaque Ciphertext"]
    E --> S3["Versioned Object Storage"]
    W --> DB["Wrapped Key Envelopes"]
  end

  subgraph C34["C3 / C4 · ASP.NET Core 10 Governance Plane"]
    API["Minimal API + RBAC + MFA"] --> DB
    API --> AUD["Append-Only SHA-256 Audit Chain"]
    API --> SMTP["MailKit SMTP Outbox Worker"]
  end
```

| Zone | Scope | What Lives Here |
|---|---|---|
| **`C1`** | Client RAM only *(never sent)* | Passphrase, 12-word recovery phrase, unsealed RSA-4096 private key, unwrapped AES-256 keys, plaintext files & names |
| **`C2`** | Blind ciphertext storage | Sealed private/recovery keys, per-recipient RSA-OAEP envelopes, AES-256-GCM chunks, encrypted names & notes |
| **`C3`** | Structural metadata | Account email, display name, RSA-4096 public key & fingerprint, vault roles, chunk sizes, IVs & digests |
| **`C4`** | Governance telemetry | Active sessions, refresh token hashes, MFA factors, rate limits, signed append-only SHA-256 audit chain |

---

## 🛠️ Tech Stack

<div align="center">

![React 18](https://img.shields.io/badge/React_18-141a24?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge)
![WebCrypto](https://img.shields.io/badge/WebCrypto_API-0d9488?style=for-the-badge)

![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 📁 Repository Structure

```text
vaultshare-web/
│
├── vaultshare-web-main/                # Frontend SPA (React 18 + TypeScript + Vite 6 + Three.js)
│   ├── public/                         # Favicon SVG & self-hosted Plus Jakarta Sans / JetBrains Mono
│   └── src/
│       ├── api/                        # Typed HTTP client & TanStack Query hooks
│       ├── components/                 # Reusable UI primitives, portaled menus & 3D VaultEmblem3D
│       ├── crypto/                     # WebCrypto AES/RSA engine, Argon2id Web Worker & BIP-39
│       ├── features/                   # Auth, Vaults, Files & Previews, Sharing, Settings, Admin Dashboard
│       ├── layouts/                    # AppShell, AuthSplit, PublicLayout, StepCard
│       └── styles/                     # Soft Slate Dark / Bright Mist Light design tokens
│
├── vaultshare-backend/                 # Backend API (ASP.NET Core 10 Clean Architecture)
│   ├── src/
│   │   ├── VaultShare.Domain/          # Core entities & policy invariants
│   │   ├── VaultShare.Application/     # Identity, file protocol, collaboration & sharing use cases
│   │   ├── VaultShare.Infrastructure/  # EF Core, S3/FileSystem storage, audit signer & MailKit worker
│   │   └── VaultShare.Api/             # Minimal API endpoints, strict CSP & host bootstrap
│   ├── docs/                           # OpenAPI spec, route manifest, SQL migrations & operations runbook
│   └── scripts/                        # Dev bootstrap, audit verifier & hosting publisher
│
├── docs/screenshots/                   # README preview screenshots
├── run.cmd / run.ps1 / run.sh          # One-command local launcher (Windows / macOS / Linux)
├── Dockerfile                          # Unified multi-stage container (React SPA + ASP.NET Core 10)
└── .github/workflows/                  # Build, lint & audit workflow
```

---

## 🚀 Getting Started (One Command)

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Node.js (v20+ LTS) & npm](https://nodejs.org/)

No Docker, SQL Server, or external email server is required locally — the launcher runs with an embedded SQLite database and a local encrypted storage folder.

```bash
git clone https://github.com/Fady519/vaultshare-web.git
cd vaultshare-web
```

| Windows | macOS / Linux | What You Get |
|---|---|---|
| Double-click **`run.cmd`** | `./run.sh` | Full app (real backend + frontend) at **http://localhost:8080** |
| `run.cmd -Mock` | `./run.sh --mock` | Frontend demo mode (instant preloaded data) at **http://localhost:5173** |
| `run.cmd -Rebuild` | `./run.sh --rebuild` | Force a fresh frontend production build |
| `run.cmd -Reset` | `./run.sh --reset` | Wipe local accounts/files and start clean |

### 🔑 Demo Mode Credentials (`run.cmd -Mock`)

| Role | Email | Password | 2FA |
|---|---|---|---|
| **Administrator** | `jack@northgate.io` | `northgate-vault-2026` | Click **Fill it in** in the on-page mock authenticator box |
| **Team Members** | `maya@northgate.io` · `ilan@northgate.io` · `sam@northgate.io` | `northgate-vault-2026` | Same mock authenticator helper |

> 🔐 **Security & Secrets Policy:** No secrets, SMTP passwords, private keys, certificates, or local databases are committed to this repository. Runtime keys and local SQLite storage are auto-generated inside git-ignored `App_Data/` folders, and production SMTP settings are injected via environment variables or git-ignored `appsettings.Production.json`.

---

## 👥 Graduation Project Team

| Role | Member |
|---|---|
| **Frontend Engineering & Client Cryptography UI (React + TypeScript)** | **Fady Kaiser** |
| **Backend Architecture & Infrastructure (ASP.NET Core 10)** | **Amir Wael** |
| **Application Security & Penetration Testing** | **Ammar Hassan** |

*Higher Technological Institute (HTI) — 10th of Ramadan City · Computer Science Graduation Project, 2026*

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fady%20Kaiser-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fady-kaiser/)
[![GitHub](https://img.shields.io/badge/GitHub-Fady519-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Fady519)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live%20Now-6366F1?style=for-the-badge)](https://fady519.github.io/Portfolio-Fady/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141a24,45:6366f1,100:2dd4bf&height=100&section=footer" width="100%"/>

**⭐ If this project impressed you, drop a star on GitHub — it means a lot!**

</div>
