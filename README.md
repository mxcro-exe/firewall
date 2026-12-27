<div align="center">

<img src="assets/banner.svg" alt="PatchShield Enterprise: Autonomous AI-Era WAF and Virtual Patching Gateway" width="100%">

<br>

**An AI-assisted Web Application Firewall (WAF) and autonomous Virtual Patching Gateway for SMBs.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Windows WFP](https://img.shields.io/badge/Windows-WFP_Kernel_Sync-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Linux eBPF](https://img.shields.io/badge/Linux-eBPF_%2F_XDP-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Pytest](https://img.shields.io/badge/Pytest-9_Test_Modules-22C55E?style=for-the-badge&logo=pytest&logoColor=white)

[**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**🖥️ Desktop & Modes**](#-desktop-app--dual-mode-ui) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture) &nbsp;•&nbsp; [**🧪 Testing**](#-testing--live-verification)

</div>

---

## 💡 Overview

Small and medium businesses (SMBs) run internet-facing storefronts and APIs that get probed within hours of public CVE disclosures, while upstream vendor fixes often take weeks to ship and test. Legacy regex WAFs can lock out legitimate shoppers through brittle rules or ReDoS backtracking stalls.

**PatchShield Enterprise** sits inline as a non-blocking reverse proxy gateway (`/proxy/{site_id}/` and `/_proxy/`). It combines deterministic linear-time rule matching, 20 attack-specific defense modules, an offline 23-feature ML fallback, an autonomous OODA virtual-patch synthesis loop with sandbox replay verification, and OS kernel IP synchronization across Windows Filtering Platform (`netsh`) and Linux Netfilter / eBPF XDP.

> [!TIP]
> Want to see live exploit blocking immediately? Run the vulnerable demo storefront (`:9000`), the PatchShield gateway (`:8000`), and `python print_live_logs.py` to compare unprotected breaches against HTTP `403` gateway blocks.

---

## 🧭 Inline Inspection & Virtual Patching Pipeline

```mermaid
flowchart LR
    A(["🌐 Incoming HTTP"]) --> B(["⚡ Streaming Proxy<br/>/proxy and /_proxy"])
    B --> C(["🛡️ Packet & GeoIP<br/>Socket + Honeypot"])
    C --> D(["⏱️ In-Memory KV<br/>O(1) Ban + Rate Limit"])
    D --> E(["🔎 ReDoS-Safe DFA<br/>+ 20 Attack Modules"])
    E --> F(["🤖 23-Feature ML<br/>RF + Isolation Forest"])
    F -->|"Malicious"| G(["🚫 HTTP 403 + Kernel Sync<br/>WFP netsh / eBPF XDP"])
    F -->|"Clean Traffic"| H(["🏪 Upstream Origin<br/>Demo Store :9000"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef red fill:#dc2626,stroke:#fca5a5,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class A,B blue
    class C,D amber
    class E,F violet
    class G red
    class H teal
```

---

## ✨ Features

### ⚙️ 5 Systems Tracks & Kernel Filtering

| Track | Module | Capability |
| :-: | --- | --- |
| **1** | `backend/app/gateway/streaming_proxy.py` | Non-blocking chunked streaming reverse proxy with `httpx` connection pooling and hop-by-hop header stripping |
| **2** | `backend/app/rules/redos_guard.py` & `engine.py` | Static AST ReDoS guard plus linear-time rule matching and payload obfuscation normalization |
| **3** | `backend/app/core/kv_cache.py` | Thread-safe in-memory TTL store for sliding-window rate limits, active bans, and fast lookups |
| **4** | `backend/app/pipeline/isolated_sandbox.py` & `replay.py` | "Prove-then-Patch" exploit replay and benign traffic verification before rule enforcement |
| **5** | `backend/app/gateway/packet_filter.py` & `network/` | Early scanner/bot rejection plus Windows `netsh` WFP and Linux `iptables` / `xdp_firewall.c` kernel sync |

### 🛡️ Defense Modules & Platform Capabilities

<table>
<tr>
<td width="50%" valign="top">

#### 🎯 20 Attack-Specific Defense Modules
Coordinated by `AttackDefenseManager` (`backend/app/modules/manager.py`): **SQLi**, **XSS**, **SSRF**, **Path Traversal**, **Command Injection**, **XXE**, **SSTI**, **Deserialization**, **NoSQLi**, **HTTP Smuggling**, **LDAPi**, **GraphQL Abuse**, **Mass Assignment**, **Open Redirect**, **DDoS**, **Brute Force**, **Bot Scraper**, **Recon**, **CSRF**, and **Protocol Abuse**.

</td>
<td width="50%" valign="top">

#### 🤖 Autonomous OODA Patch Loop
`backend/app/agent/loop.py` observes NVD/local CVE inventory (`data/nvd_cache.json`), synthesizes virtual patch rules, tests them in the sandbox (`api/prove_patch.py`), and deploys rules with owner-approval guardrails.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 Hybrid 23-Feature ML Fallback
`backend/app/ml/extractor.py` and `model_runner.py` run a serialized Random Forest + Isolation Forest pair (`data/models/model.pkl`, `iso_model.pkl`) to catch obfuscated and anomalous payloads.

</td>
<td width="50%" valign="top">

#### 🪤 Decoy Honeypots & GeoIP
`gateway/honeypot.py` traps probing requests to sensitive decoy paths, while `gateway/geoip.py` enforces policy filtering alongside header/body PII redaction in `proxy.py`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌐 Multilingual Dual-Mode UI
React 19 + Tailwind console (`frontend/`) with **Shopkeeper Simple Mode** vs **SecOps Advanced Mode**, plus English, Hindi, and Tamil translations (`locales/`, `frontend/src/i18n/`) and ReportLab PDF export with Devanagari/Tamil fonts.

</td>
<td width="50%" valign="top">

#### 🔔 Multi-Channel Alert Dispatch
`notifications/dispatcher.py` sends incident alerts via Telegram Bot (`python-telegram-bot`), SMTP email, and webhooks, backed by audit logging (`core/audit.py`).

</td>
</tr>
</table>

---

## 🖥️ Desktop App & Dual-Mode UI

PatchShield also ships with a standalone OS desktop wrapper (`desktop_app.py`) built on PyWebView / Edge WebView2 with optional system tray (`pystray`) and desktop toast notifications (`plyer`):

- **One-click desktop launch (Windows):** `start_patchshield_desktop.bat` or `python desktop_app.py`
- **Live web console:** `http://localhost:5173` (dev) or `http://localhost:3000` (Docker Nginx)
- **Swagger OpenAPI docs:** `http://localhost:8000/docs`

---

## 🚀 Quick Start

### 1️⃣ Prerequisites
- **Python 3.11+**
- **Node.js 18+ & npm** (for the React 19 Vite frontend, or use Docker)

### 2️⃣ Launch

**🪟 Windows, one click:**
1. Double-click **`INSTALL_DEPENDENCIES.bat`** to install backend Python packages and frontend npm dependencies.
2. Double-click **`START_PATCHSHIELD.bat`** (or **`RUN_PATCHSHIELD.bat`**) to start the Demo Store (`:9000`), Backend Gateway (`:8000`), and React UI (`:5173`).

> [!NOTE]
> `backend/app/main.py` seeds an initial demo admin (`admin` / `Admin@123!`) into `data/patchshield.db` on first boot. Update `SECRET_KEY` and rotate demo credentials via `.env` before any non-local deployment.

<details>
<summary><b>🐧 🍎 Manual & Docker setup</b></summary>

<br>

**Manual multi-terminal launch:**
```bash
git clone https://github.com/mxcro-exe/firewall.git
cd firewall
pip install -r backend/requirements.txt
npm --prefix frontend install

# Terminal 1: Deliberately vulnerable demo store (:9000)
python -m uvicorn demo_lab.app:app --port 9000

# Terminal 2: PatchShield WAF Gateway (:8000)
python -m uvicorn app.main:app --app-dir backend --port 8000

# Terminal 3: React Dashboard (:5173)
npm --prefix frontend run dev
```

**Docker Compose:**
```bash
# Development stack (backend :8000, frontend :3000, demo-store :9000)
docker-compose up -d --build

# Production HA cluster (Nginx edge + 3 gateways + PostgreSQL 16 + Redis 7)
docker-compose -f docker-compose.production.yml up -d --build
```

Or run `./run_patchshield.sh` on Linux/macOS (uses Docker Compose if available, otherwise launches local Uvicorn + Vite).

</details>

---

## 🧩 Architecture

```mermaid
flowchart LR
    UI["🖥️ React 19 Console /<br/>PyWebView Desktop :5173"] <-->|"JWT + REST API"| API["⚡ FastAPI Control & Proxy<br/>backend/app/main.py :8000"]
    API <--> DEF["🛡️ 20 Modules + DFA Rules<br/>+ 23-Feature ML Runner"]
    API <--> AGENT["🤖 OODA Agent &<br/>Prove-then-Patch Sandbox"]
    API --> KERNEL["🧱 OS Kernel Sync<br/>WFP netsh / eBPF xdp_firewall.c"]
    API <--> DB["💾 SQLite / PostgreSQL<br/>data/patchshield.db + NVD Cache"]
    API <-->|"Filtered Proxy"| UP["🏪 Upstream Target<br/>demo_lab/app.py :9000"]
    classDef ui fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef core fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef sec fill:#d97706,stroke:#fcd34d,color:#fff
    classDef ext fill:#0f766e,stroke:#5eead4,color:#fff
    class UI,API ui
    class DEF,AGENT core
    class KERNEL sec
    class DB,UP ext
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
firewall/
├── backend/
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py                # FastAPI entrypoint, seeding, /proxy & /_proxy routes
│   │   ├── agent/loop.py          # Autonomous OODA virtual patch synthesis loop
│   │   ├── api/                   # auth, sites, rules, prove_patch, cve, traffic, metrics, reports
│   │   ├── core/                  # config, database, security, kv_cache, audit, i18n
│   │   ├── gateway/               # streaming_proxy, proxy, packet_filter, honeypot, geoip, log_buffer
│   │   ├── intel/                 # cve_data, inventory, matching, sync
│   │   ├── ml/                    # extractor.py, model_runner.py
│   │   ├── models/                # SQLAlchemy ORM models
│   │   ├── modules/               # manager.py + 20 attack defense modules
│   │   ├── network/               # kernel_filter.py (WFP/Netfilter) & xdp_firewall.c (eBPF)
│   │   ├── notifications/         # dispatcher.py (Telegram, SMTP, Webhook)
│   │   ├── pipeline/              # isolated_sandbox.py, sandbox.py, replay.py, stepper.py
│   │   ├── reporting/             # pdf_generator.py (EN/HI/TA PDF reports)
│   │   ├── rules/                 # engine.py, normalizer.py, redos_guard.py, templates.py
│   │   └── schema_learning/       # validator.py
│   └── tests/                     # 9 pytest modules (33 test cases)
├── frontend/                      # React 19 + TypeScript + Tailwind CSS + Recharts
│   ├── package.json
│   └── src/pages/                 # Dashboard, AttackModules, DemoLab, ProvePatch, Traffic, Rules, ...
├── demo_lab/                      # Vulnerable target store (:9000) & attack_simulator.py
├── data/                          # patchshield.db, nvd_cache.json, models/*.pkl, NotoSans fonts
├── locales/                       # Multilingual locale catalogs (en, hi, ta)
├── scripts/                       # build_catalogs.py, seed_20_modules.py
├── desktop_app.py                 # Native PyWebView + system tray wrapper
├── print_live_logs.py             # Live terminal proxy interception verifier
├── test_benchmark.py              # Gateway latency benchmark script
├── docker-compose.yml             # Dev stack (backend, frontend, demo-store)
└── docker-compose.production.yml  # Edge Nginx + 3 gateway instances + PostgreSQL + Redis
```

</details>

---

## 🧪 Testing & Live Verification

```bash
python -m pytest backend/tests/ -v    # runs all 9 backend test modules (kernel, multilingual, systems tracks)
python print_live_logs.py             # sends benign & attack payloads through :8000 and inspects SQLite logs
python demo_lab/attack_simulator.py   # automated exploit simulation against the protected gateway
python test_benchmark.py              # gateway throughput & latency benchmark
```
