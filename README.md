<img src="assets/banner.svg" alt="PatchShield Enterprise: Autonomous AI Firewall and Prove-Patch Console" width="100%">

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.11%2B-061311?style=flat-square&logo=python&logoColor=34D399" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-0.115%2B-061311?style=flat-square&logo=fastapi&logoColor=34D399" alt="FastAPI">
  <img src="https://img.shields.io/badge/React_19.3-TypeScript-061311?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19.3">
  <img src="https://img.shields.io/badge/Kernel-WFP_netsh_%2B_eBPF_XDP-061311?style=flat-square&logo=linux&logoColor=FBBF24" alt="Kernel Sync">
  <img src="https://img.shields.io/badge/Tests-9_Pytest_Modules-061311?style=flat-square&logo=pytest&logoColor=22C55E" alt="Pytest">
</p>

> **Autonomous WAF & Virtual Patching Console** — Sits inline (`/proxy/{site_id}/` and `/_proxy/`) in front of storefronts and APIs, combining linear-time ReDoS-safe rules, **20 attack defense modules**, an offline **23-feature ML** model, an OODA **Prove-then-Patch** sandbox, and OS kernel IP blocking (**Windows WFP `netsh`** + **Linux eBPF `xdp_firewall.c`**).

---

## Autonomous OODA & Prove-Patch Loop

```mermaid
flowchart TD
    REQ["HTTP Ingress :8000<br/>/proxy and /_proxy"] --> EDGE["Streaming Proxy & Packet Filter<br/>GeoIP + Honeypot + KV O(1) Bans"]
    EDGE --> MODS["ReDoS-Safe DFA Engine<br/>+ 20 Attack Modules"]
    MODS --> ML["23-Feature ML Runner<br/>Random Forest + Isolation Forest"]
    ML -->|"Blocked"| KRN["HTTP 403 + Kernel Sync<br/>WFP netsh / Linux eBPF XDP"]
    ML -->|"Clean"| UP["Demo Store / Upstream :9000"]

    CVE["NVD Cache & Site Inventory"] --> OODA["OODA Agent Loop<br/>backend/app/agent/loop.py"]
    OODA -->|"Synthesize Virtual Patch"| SBX["Isolated Sandbox Replay<br/>Exploit + Benign Verification"]
    SBX -->|"Verified Safe"| MODS

    style REQ fill:#0f172a,stroke:#38bdf8,color:#e0f2fe
    style EDGE fill:#1e293b,stroke:#94a3b8,color:#f8fafc
    style MODS fill:#064e3b,stroke:#34d399,color:#ecfdf5
    style ML fill:#312e81,stroke:#818cf8,color:#eef2ff
    style KRN fill:#7f1d1d,stroke:#f87171,color:#fef2f2
    style UP fill:#134e4a,stroke:#2dd4bf,color:#ccfbf1
    style CVE fill:#1e1b4b,stroke:#a78bfa,color:#f5f3ff
    style OODA fill:#78350f,stroke:#fbbf24,color:#fef3c7
    style SBX fill:#065f46,stroke:#6ee7b7,color:#ecfdf5
```

---

## 5 Systems Tracks & 20 Defense Modules

| Track / Surface | Core Modules (`backend/app/`) | What Happens at Runtime |
| --- | --- | --- |
| **Streaming Proxy** | `gateway/streaming_proxy.py`, `proxy.py` | Non-blocking chunked `httpx` forwarding + header/body PII redaction |
| **20 Attack Modules** | `modules/manager.py` (`AttackDefenseManager`) | SQLi, XSS, SSRF, Path Traversal, CMDi, XXE, SSTI, Deserialization, NoSQLi, Smuggling, LDAPi, GraphQL, Mass Assignment, Open Redirect, DDoS, Brute Force, Bots, Recon, CSRF, Protocol Abuse |
| **ReDoS Guard & KV** | `rules/redos_guard.py`, `core/kv_cache.py` | Static AST ReDoS rejection + thread-safe O(1) rate limits & IP bans |
| **Prove-Patch Sandbox** | `pipeline/isolated_sandbox.py`, `replay.py` | Replays attack exploit + benign checkout probes before activating new virtual patches |
| **Kernel IP Sync** | `network/kernel_filter.py`, `xdp_firewall.c` | Pushes high-confidence attacker bans straight to Windows WFP (`netsh`) or Linux Netfilter/eBPF |

---

## API Route Directory (`backend/app/api/`)

<details open>
<summary><b>Grouped Endpoints, Dual-Mode Desktop & Multilingual UI</b></summary>

| Domain | Router Files | Capabilities |
| --- | --- | --- |
| **Proxy & Traffic** | `traffic.py`, `sites.py`, `metrics.py` | Protected site onboarding, live telemetry, latency & block metrics |
| **Rules & Patching** | `rules.py`, `attack_modules.py`, `prove_patch.py`, `cve.py` | Virtual patch synthesis, NVD cache correlation, sandbox proof runs |
| **AI Agent & Alerts** | `agent.py`, `alerts.py`, `audit.py`, `reports.py` | OODA loop control, Telegram/SMTP/Webhook alerts, EN/HI/TA PDF reports |
| **UI Modes** | `frontend/` & `desktop_app.py` | **Shopkeeper Simple Mode** vs **SecOps Advanced Mode**, plus PyWebView desktop tray app |

</details>

---

## Operations Quickstart

<details open>
<summary><b>Windows 1-Click vs Manual & Docker Clusters</b></summary>

```powershell
# Windows 1-Click (Demo Store :9000 + WAF Gateway :8000 + React UI :5173)
.\INSTALL_DEPENDENCIES.bat
.\START_PATCHSHIELD.bat
# Optional native desktop window: python desktop_app.py
```

```bash
# Manual Multi-Terminal
pip install -r backend/requirements.txt && npm --prefix frontend install
python -m uvicorn demo_lab.app:app --port 9000
python -m uvicorn app.main:app --app-dir backend --port 8000
npm --prefix frontend run dev

# Docker Stacks
docker-compose up -d --build                        # Dev stack
docker-compose -f docker-compose.production.yml up -d --build   # HA Nginx + 3 Gateways + PG16 + Redis

# Live Exploit Demo & Test Suite
python print_live_logs.py
python -m pytest backend/tests/ -v
```

> **Note:** Default local bootstrap seeds `admin` / `Admin@123!` into `data/patchshield.db`; rotate credentials and `.env` `SECRET_KEY` outside local testing.

</details>
