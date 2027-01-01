<div align="center">

<img src="./assets/live-banner.svg" alt="PatchShield Tactical Radar Banner" width="100%"/>

<br/>

[![Bundle](https://img.shields.io/badge/IN_REPO_BUNDLE-FIREWALL.zip_(67.54_MB)-10B981?style=for-the-badge&logo=github)](./FIREWALL.zip)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React 19](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
![Tests](https://img.shields.io/badge/Pytest-33%2F33_Passing-22C55E?style=for-the-badge)

[![Author](https://img.shields.io/badge/BUILT_BY-mxcro--exe-0F172A?style=for-the-badge&logo=github)](https://github.com/mxcro-exe)
[![License](https://img.shields.io/badge/LICENSE-PROPRIETARY_%C2%A9_mxcro-EF4444?style=for-the-badge)](./LICENSE)

</div>

---

## Executive Threat Brief — Closing the 60-Day Patch Gap

When zero-day exploits drop (SQLi, XSS, Log4Shell, SSRF, CVE-2024-3400), SMB websites wait **45–60 days** for vendor patches while brittle WAF rules lock out real shoppers. **PatchShield** compresses mitigation lag down to **< 2 minutes** with **0.00% false-positive target** via an autonomous **Prove-then-Patch** sandbox pipeline bridging L7 DPI directly to **Windows WFP** and **Linux eBPF / XDP** kernel TCP drops.

<div align="center">
<img src="./assets/showcase.svg" alt="PatchShield Prove-then-Patch Pipeline" width="100%"/>
</div>

---

## Key Capabilities & Dual-Mode Interface

1. **Tri-Tier AI Detection Engine** — Combines linear-time **DFA signature matching** (ReDoS-proof), **Isolation Forest ML** anomaly detection (`data/models/iso_model.pkl`, `model.pkl`), and **Agentic AI** rule synthesis.
2. **20 Attack-Specific Defense Modules** — Seeded via `scripts/seed_20_modules.py` covering SQLi, XSS, Command Injection, SSRF, Path Traversal, ReDoS, Auth Abuse, Bot Floods & zero-day patterns.
3. **Hybrid OS Kernel Integration** — Drops malicious flows at **P99 < 0.84 ms** via Windows Filtering Platform (`WFP`) & Linux `eBPF / XDP` drivers.
4. **Multilingual Shopkeeper Simple Mode** — Built-in **English / தமிழ் / हिंदी** translation catalogs (`locales/en.json`, `ta.json`, `hi.json` + bundled `NotoSansTamil` & `NotoSansDevanagari` fonts) let non-technical SMB owners read crisp alerts without SecOps jargon.
5. **Interactive Demo Lab (`demo_lab/`)** — Real target store app (`demo_lab/app.py`, port `9000`) + `demo_lab/attack_simulator.py` to test live exploits and verify virtual patch enforcement.

---

## Deployment Options (Windows, Linux & Docker)

### Option A — One-Click Windows Launch
```powershell
# 1. Install backend & frontend dependencies
INSTALL_DEPENDENCIES.bat

# 2. Launch PatchShield gateway + dashboard
START_PATCHSHIELD.bat

# Or launch the native desktop shell:
start_patchshield_desktop.bat
```

### Option B — Full Docker Stack (Backend + Frontend + Demo Store)
```bash
docker compose up --build
```

| Container Service | Exposed Port | Purpose |
| :--- | :---: | :--- |
| `patchshield-backend` | `8000` | FastAPI WAF engine + SQLite (`patchshield.db`, `OFFLINE_MODE=true`) |
| `patchshield-frontend` | `3000` | React 19 + Vite + Tailwind dual-mode dashboard (`Nginx`) |
| `patchshield-demo-store` | `9000` | Vulnerable demo store (`demo_lab.app:app`) for live attack tests |

### Option C — Linux Shell / Benchmarks / Tests
```bash
chmod +x run_patchshield.sh
./run_patchshield.sh

# Inspect live kernel/WAF logs
python print_live_logs.py

# Run benchmark & full backend pytest suite (33 tests)
python test_benchmark.py
pytest backend/tests/
```

---

## Repository Directory & Bundle

| Path | Description |
| :--- | :--- |
| `backend/app/main.py` | FastAPI WAF engine, sandbox verifier & virtual patch API |
| `backend/tests/` | 9 test modules (`test_kernel_filter.py`, `test_multilingual.py`, `test_phase2..7.py`, `test_systems_tracks.py`) |
| `frontend/src/` | React 19 + TypeScript dashboard (`App.tsx`, `tailwind.config.js`) |
| `locales/` & `data/fonts/` | `en.json`, `ta.json`, `hi.json` + Tamil & Devanagari TTF fonts |
| `data/` | `nvd_cache.json`, `patchshield.db`, `models/*.pkl` |
| `demo_lab/` | Live demo store & attack simulator |
| `scripts/` | `build_catalogs.py`, `seed_20_modules.py`, `update_catalogs_20_modules.py` |
| `conf/` & `nginx.conf` | Edge reverse-proxy configurations |
| `TRANSLATION_REVIEW.md` | Full EN / தமிழ் / हिंदी review catalog |
| **`FIREWALL.zip` (67.54 MB)** | Complete packaged folder right inside repo root (also includes `_old_ids/` legacy AegisGate prototype) |

> **Security Note:** Copy `.env.example` to `.env` for local deployment and **replace** the default `SECRET_KEY` placeholder in `docker-compose.yml` before exposing to any network.

---

## License & Author

**Built & Maintained by [mxcro (`mxcro-exe`)](https://github.com/mxcro-exe)**  
**Copyright © 2026–2027 mxcro (mxcro-exe). All Rights Reserved.**

This project (*PatchShield Enterprise — AI WAF & Virtual Patching Gateway*) is distributed under a **Proprietary Software License — All Rights Reserved**. See [`LICENSE`](./LICENSE) for full terms, third-party exclusions, and authorization contact details.

<div align="center">
<br/>
<a href="./FIREWALL.zip"><img src="https://img.shields.io/badge/DOWNLOAD-FIREWALL.zip_(67.54_MB)-10B981?style=for-the-badge&logo=github" alt="Download FIREWALL.zip"/></a>
<br/><br/>
<img src="./assets/footer-wave.svg" alt="PatchShield Laser Perimeter Footer" width="100%"/>
</div>
