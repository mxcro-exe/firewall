<img src="assets/banner.svg" alt="PatchShield Enterprise: Autonomous AI Firewall and Prove-Patch Console" width="100%">

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.11%2B-061311?style=for-the-badge&logo=python&logoColor=34D399" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-0.115%2B-061311?style=for-the-badge&logo=fastapi&logoColor=34D399" alt="FastAPI">
  <img src="https://img.shields.io/badge/React_19.3-Vite_8_%2B_TS-061311?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19.3">
  <img src="https://img.shields.io/badge/ML-Scikit--Learn_23_Features-061311?style=for-the-badge&logo=scikit-learn&logoColor=F7931E" alt="ML">
  <img src="https://img.shields.io/badge/Kernel-WFP_netsh_%2B_eBPF_XDP-061311?style=for-the-badge&logo=linux&logoColor=FBBF24" alt="Kernel Sync">
  <img src="https://img.shields.io/badge/Tests-9_Pytest_Modules-061311?style=for-the-badge&logo=pytest&logoColor=22C55E" alt="Pytest">
</p>

> **🛡️ Autonomous WAF & Virtual Patching Gateway** — Protects storefronts and APIs inline (`/proxy/{site_id}/` and `/_proxy/`), combining linear-time **ReDoS-safe DFA** rules, **20 attack-specific defense modules**, a **23-feature ML** fallback, an **OODA Prove-then-Patch** sandbox, and OS kernel IP filtering (**Windows WFP `netsh`** + **Linux eBPF `xdp_firewall.c`**).

> [!TIP]
> **Live Exploit Blocking Demo:** Launch the vulnerable demo storefront (`:9000`) alongside PatchShield (`:8000`) and run `python print_live_logs.py` to compare unprotected hits against instant HTTP `403` virtual patch blocks.

---

## ⚙️ Autonomous OODA & Prove-Patch Loop

```mermaid
flowchart TD
    REQ["🌐 HTTP Ingress :8000<br/>/proxy and /_proxy"] --> EDGE["⚡ Streaming Proxy & Packet Filter<br/>GeoIP + Honeypot + KV O(1) Bans"]
    EDGE --> MODS["🛡️ ReDoS-Safe DFA Engine<br/>+ 20 Attack Defense Modules"]
    MODS --> ML["🤖 23-Feature ML Runner<br/>Random Forest + Isolation Forest"]
    ML -->|"Blocked"| KRN["🚫 HTTP 403 + Kernel Sync<br/>WFP netsh / Linux eBPF XDP"]
    ML -->|"Clean"| UP["🏪 Upstream Origin / Demo Store :9000"]

    CVE["🔎 NVD Cache & Site Inventory"] --> OODA["🧠 OODA Agent Loop<br/>backend/app/agent/loop.py"]
    OODA -->|"Synthesize Virtual Patch"| SBX["🧪 Isolated Sandbox Replay<br/>Exploit + Benign Verification"]
    SBX -->|"FP <= 2% Canary Verified"| MODS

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

## 🧰 Tools, Defense Tracks & Guardrails

<table>
<tr>
<th width="50%" align="left">⚡ Backend, ML & Kernel Tooling</th>
<th width="50%" align="left">🌐 Dual-Mode Console (`18` React Pages) & Alerts</th>
</tr>
<tr>
<td valign="top">

- 🚀 **Async Proxy & API:** `FastAPI >=0.115`, `Uvicorn`, `httpx` streaming connection pool, `SQLAlchemy 2 + aiosqlite` (`data/patchshield.db`)
- 🤖 **ML & Rules:** `Scikit-Learn 1.5` (RF + Isolation Forest), `joblib`, static AST `redos_guard.py`, thread-safe `kv_cache.py`
- 🧱 **Kernel & Sandbox:** Windows WFP `netsh` + Linux `iptables` / `xdp_firewall.c`, isolated replay (`isolated_sandbox.py`), `APScheduler 3.10`
- 🔐 **Auth & Reports:** `bcrypt`, `python-jose` HS256 JWT, `PyOTP` 2FA, `ReportLab 4.2` (EN/HI/TA PDFs)

</td>
<td valign="top">

- 🖥️ **18 React 19 + TS Pages:** `Dashboard`, `Sites`, `Traffic`, `Rules`, `AttackModules`, `ProvePatch`, `Vulnerabilities`, `AgentTimeline`, `Alerts`, `AuditLog`, `Reports`, `Metrics`, `DemoLab`, `Onboarding`, `Settings`, `Help`, `Login`
- 🎭 **Dual Experience:** Toggle **Shopkeeper Simple Mode** vs **SecOps Advanced Mode** in **English, Hindi, & Tamil**
- 🪟 **Native Desktop App (`desktop_app.py`):** PyWebView wrapper + `pystray` tray + `plyer` desktop alerts
- 🔔 **Alert Channels:** `python-telegram-bot 21`, SMTP email & webhooks

</td>
</tr>
</table>

### 🎯 20 Attack Modules & Configurable Guardrails (`.env.example`)

- **20 Modules (`AttackDefenseManager`):** `SQLi`, `XSS`, `SSRF`, `Path Traversal`, `CMDi`, `XXE`, `SSTI`, `Deserialization`, `NoSQLi`, `HTTP Smuggling`, `LDAPi`, `GraphQL Abuse`, `Mass Assignment`, `Open Redirect`, `DDoS`, `Brute Force`, `Bot Scraper`, `Recon`, `CSRF`, & `Protocol Abuse`.
- **Autonomous Safety Limits:** `OFFLINE_MODE=true` · `AUTO_ROLLBACK_FP_THRESHOLD=0.02` · `DEFAULT_CANARY_PERCENTAGE=5` · `REQUIRE_OWNER_APPROVAL_FOR_ENFORCE=true` · `AGENT_AUTO_PTP_SANDBOX_RUN=true`.

---

## 🔌 API Route Directory (`backend/app/api/`)

| Surface | Router Files | Sample Endpoints |
| --- | --- | --- |
| **🌐 Proxy & Traffic** | `traffic.py`, `sites.py`, `metrics.py`, `inventory.py` | Site onboarding, live request stream, latency & block stats |
| **🛡️ Rules & 20 Modules** | `rules.py`, `attack_modules.py`, `prove_patch.py`, `cve.py` | `PATCH /{module_key}/toggle`, `POST /ml/test-inference`, NVD `POST /sync` |
| **🤖 OODA Agent & Auth** | `agent.py`, `alerts.py`, `auth.py`, `audit.py`, `reports.py` | `POST /run-cycle/{site_id}`, `POST /approve/{action_id}`, `POST /totp/setup` |

---

## 🚀 Operations Quickstart

<details open>
<summary><b>🪟 Windows 1-Click, Manual Multi-Terminal & Production HA Docker</b></summary>

```powershell
# 🪟 Windows 1-Click (Demo Store :9000 + Gateway :8000 + React UI :5173)
.\INSTALL_DEPENDENCIES.bat
.\START_PATCHSHIELD.bat
# Optional Desktop App: python desktop_app.py  (or start_patchshield_desktop.bat)
```

```bash
# 💻 Manual Multi-Terminal
pip install -r backend/requirements.txt && npm --prefix frontend install
python -m uvicorn demo_lab.app:app --port 9000
python -m uvicorn app.main:app --app-dir backend --port 8000
npm --prefix frontend run dev

# 🐳 Docker Compose Stacks
docker-compose up -d --build                                 # Dev (:8000, :3000, :9000)
docker-compose -f docker-compose.production.yml up -d --build # HA Nginx + 3 Gateways + PG16 + Redis

# 🧪 Verification & Benchmarks
python -m pytest backend/tests/ -v
python print_live_logs.py
python demo_lab/attack_simulator.py
python test_benchmark.py
```

> [!CAUTION]
> First boot seeds a local demo admin (`admin` / `Admin@123!`) into `data/patchshield.db`. Change `SECRET_KEY` and demo credentials in `.env` before non-local deployment.

</details>
