<div align="center">

# VaultShare

**End-to-End Encrypted Zero-Knowledge File Collaboration Platform**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-vaultshare.runasp.net-0d9488?style=flat-square)](https://vaultshare.runasp.net)
[![ASP.NET Core 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](vaultshare-backend)
[![React 18](https://img.shields.io/badge/React-18.3-141a24?style=flat-square&logo=react&logoColor=61DAFB)](vaultshare-web-main)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](vaultshare-web-main)
[![Three.js](https://img.shields.io/badge/Three.js-PBR%203D-6366f1?style=flat-square&logo=threedotjs&logoColor=white)](vaultshare-web-main/src/components/VaultEmblem3D)
[![Zero-Knowledge](https://img.shields.io/badge/Crypto-AES--256--GCM%20%7C%20RSA--4096%20%7C%20Argon2id-2dd4bf?style=flat-square)](#cryptographic-trust-boundary)

*Files leave your browser already unreadable. The server stores only ciphertext, per-recipient wrapped keys, and a tamper-evident SHA-256 audit chain.*

</div>

---

## Overview

**VaultShare** is a zero-knowledge encrypted file collaboration and governance platform engineered for organizations that require both **strict client-side confidentiality** and **enterprise administrative visibility**.

Every file chunk, filename, and version note is encrypted inside the user's browser tab via the WebCrypto API before transmission. Administrators retain real-time oversight over accounts, sessions, quotas, MFA compliance, and cryptographic audit logs — without ever possessing the mathematical ability to decrypt user content.

### Key Highlights

- **Client-Side Zero-Knowledge Crypto** — Chunked **AES-256-GCM** (4 MiB streaming chunks with AAD binding), per-recipient **RSA-4096-OAEP** key wrapping, **Argon2id** (`64 MiB`) Web Worker key derivation, and **BIP-39 12-word** client recovery kits.
- **All-Format In-Tab Preview** — Decrypt and preview **PDFs, Images, MP4/WebM Videos, Audio, CSV/TSV Tables, JSON, Source Code, and ZIP Archives** directly from browser RAM without writing plaintext to disk.
- **Modern Design System & Interactive 3D** — Soft Slate-Navy Dark (`#141a24`) and Bright Mist Light (`#f5f7fc`) themes with an Indigo/Teal brand palette (`Plus Jakarta Sans` + `JetBrains Mono`) and a lazy-loaded PBR Three.js **Shield-V 3D emblem**.
- **Admin Command Center & Governance** — Vibrant live KPI sparkline cards, 14-day multi-series activity telemetry, per-vault storage donut chart, instant session revocation, and an append-only **SHA-256 hash-chained audit log** verified client-side.
- **Strong Identity & Step-Up Auth** — TOTP authenticator apps, WebAuthn/FIDO2 security keys & passkeys, rotating refresh token families, idle memory key wipe, and anti-account enumeration.
- **Zero-Friction Deployment** — Runs locally with one command (`run.cmd` / `./run.sh`) using SQLite + local storage, or in production with SQL Server 2022, S3-compatible object storage, MailKit SMTP, and Docker.

---

## Cryptographic Trust Boundary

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

| Class | Scope | Stored / Handled |
| :--- | :--- | :--- |
| **`C1`** | Client RAM only (never transmitted) | Passphrase, 12-word recovery phrase, unsealed RSA-4096 private key, unwrapped AES-256 keys, plaintext bytes & names |
| **`C2`** | Sealed ciphertext blobs | Sealed private/recovery keys, per-recipient RSA-OAEP envelopes, AES-256-GCM chunks, encrypted names & version notes |
| **`C3`** | Structural metadata | Account email, display name, RSA-4096 SPKI public key & fingerprint, vault memberships, chunk sizes, IVs & digests |
| **`C4`** | Governance telemetry | Active sessions, refresh token hashes, MFA factors, rate limits, signed append-only SHA-256 audit chain |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18 · TypeScript 5.6 · Vite 6 · React Router 7 · TanStack Query · Zustand · CSS Modules · Three.js |
| **Client Cryptography** | Web Crypto API (`AES-256-GCM`, `RSA-OAEP-4096`, `SHA-256`) · `hash-wasm` (`Argon2id` in Web Worker) · `@scure/bip39` · `@simplewebauthn/browser` |
| **Backend** | ASP.NET Core 10 Minimal API · Clean Architecture · Entity Framework Core 10 (SQL Server 2022 / SQLite) · MailKit SMTP |
| **Storage & DevOps** | S3-compatible Object Storage / Signed Local Store · Docker Multi-Stage Build · GitHub Actions CI |

---

## Repository Structure

```text
.
├── vaultshare-web-main/        # React 18 + TypeScript + Vite 6 + Three.js SPA
│   ├── public/                 # Favicon SVG & self-hosted Plus Jakarta Sans / JetBrains Mono
│   └── src/
│       ├── api/                # Typed HTTP client & TanStack Query hooks
│       ├── components/         # Design system primitives + PBR VaultEmblem3D
│       ├── crypto/             # Isolated WebCrypto & Argon2id Web Worker engine
│       ├── features/           # Auth, Vaults, Files, Sharing, Settings, Admin Dashboard
│       ├── layouts/            # AppShell, AuthSplit, PublicLayout, StepCard
│       └── styles/             # Soft Slate Dark / Bright Mist Light tokens & base styles
├── vaultshare-backend/         # ASP.NET Core 10 Clean Architecture API
│   ├── src/
│   │   ├── VaultShare.Domain/          # Persistence-agnostic entities & policy invariants
│   │   ├── VaultShare.Application/     # Identity, file protocol, collaboration & sharing use cases
│   │   ├── VaultShare.Infrastructure/  # EF Core, S3/FileSystem storage, audit signer & MailKit worker
│   │   └── VaultShare.Api/             # Minimal API endpoints, strict CSP & host bootstrap
│   ├── docs/                   # OpenAPI spec, route manifest, SQL migrations & operations runbook
│   └── scripts/                # Development bootstrap, audit verifier & free-hosting publisher
├── run.cmd / run.ps1 / run.sh  # One-command local launcher (Windows / macOS / Linux)
├── Dockerfile                  # Unified multi-stage container (React SPA + ASP.NET Core 10)
└── .github/workflows/          # Build, lint & audit workflow
```

---

## Run It Locally (One Command)

You only need two free tools installed (open a **new** terminal after installing):

| Tool | Download |
| :--- | :--- |
| **.NET 10 SDK** | https://dotnet.microsoft.com/download/dotnet/10.0 |
| **Node.js 20+ (LTS)** | https://nodejs.org |

No Docker, SQL Server, or external email server is required — the local launcher runs with an embedded SQLite database and a local encrypted storage folder.

```bash
git clone https://github.com/Fady519/vaultshare-web.git
cd vaultshare-web
```

| Windows | macOS / Linux | What you get |
| :--- | :--- | :--- |
| Double-click **`run.cmd`** | `./run.sh` | Full app (real backend + frontend) on **http://localhost:8080** |
| `run.cmd -Mock` | `./run.sh --mock` | Frontend only with demo data on **http://localhost:5173** |
| `run.cmd -Rebuild` | `./run.sh --rebuild` | Force a fresh frontend build |
| `run.cmd -Reset` | `./run.sh --reset` | Wipe local accounts/files and start fresh |

**First time in the full app:**
1. Click **Create account** — the **first verified account becomes the Admin**.
2. Copy the verification code from the on-page *test sandbox inbox* box.
3. Save your **12 recovery words** and finish **2FA** setup using any authenticator app.

**Demo mode** (`-Mock` / `--mock`) requires no setup: sign in with `jack@northgate.io` / `northgate-vault-2026` and click **Fill it in** on the mock authenticator box.

---

## Security & Secrets Policy

No secrets, passwords, private keys, certificates, or local databases are committed to this repository:
- Local runtime keys, SQLite database, and encrypted blobs are auto-generated inside git-ignored `App_Data/` or `secrets/` folders.
- Production SMTP credentials and host overrides are supplied exclusively via environment variables (`VAULTSHARE_SMTP_*`) or git-ignored `appsettings.Production.json` / `.env.local`.

---

## Manual Setup & Production Publishing

### Frontend (`vaultshare-web-main`)
```bash
cd vaultshare-web-main
npm ci
npm run dev       # development server
npm run build     # production bundle (VITE_USE_MOCKS=false)
```

### Backend (`vaultshare-backend`)
```bash
cd vaultshare-backend
dotnet restore VaultShare.slnx
dotnet build VaultShare.slnx -c Release --no-restore
dotnet run --project src/VaultShare.Api
```

For the full Docker stack (SQL Server + S3 Storage + TLS proxy), see [`vaultshare-backend/README.md`](vaultshare-backend/README.md).

---

## Team

| Role | Member |
| :--- | :--- |
| **Frontend Engineering & Client Cryptography UI (React + TypeScript)** | Fady Kaiser |
| **Backend Architecture & Infrastructure (ASP.NET Core 10)** | Amir Wael |
| **Application Security & Penetration Testing** | Ammar Hassan |

*Higher Technological Institute (HTI) — 10th of Ramadan City · Computer Science Graduation Project, 2026*
