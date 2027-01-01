    <div align="center">

    <img src="./assets/live-banner.svg" alt="PATCHSHIELD Live Animated Banner" width="100%"/>

    <br/>

    [![Download](https://img.shields.io/badge/PACKAGE-DOWNLOAD-10B981?style=for-the-badge&logo=github)](./FIREWALL.zip)
    [![Owner](https://img.shields.io/badge/MAINTAINER-mxcro--exe-0F172A?style=for-the-badge&logo=github)](https://github.com/mxcro-exe)
    [![Status](https://img.shields.io/badge/STATUS-ENTERPRISE_WAF-10B981?style=for-the-badge)]()

    </div>

    ---

    ## Overview

    SMB-friendly, AI-assisted **Web Application Firewall (WAF) & Virtual Patching Gateway** built with **Python/FastAPI + React 19**. Shrinks zero-day patch exposure via an autonomous *Prove-then-Patch* pipeline bridging L7 DPI with OS kernel TCP drops (**Windows WFP & Linux eBPF/XDP**), plus a multilingual **Tamil / Hindi / English** Shopkeeper Simple Mode.

    > **Package Download:** [Download `FIREWALL.zip` (67.54 MB)](./FIREWALL.zip)

    ## Key Highlights

    - **Prove-then-Patch Sandbox** — Autonomous virtual patch synthesis & verification before hot-reload.
- **20 Defense Modules** — Covers SQLi, XSS, ReDoS, command injection, SSRF & zero-day patterns.
- **Hybrid Kernel + L7 DPI** — Sub-millisecond packet drops on Windows WFP & Linux eBPF/XDP.
- **Multilingual Control Deck** — Dual-mode UI tailored for both SecOps engineers and SMB owners.

    ## Architecture

    ```mermaid
    flowchart LR
  Req["Incoming Traffic"] --> L7["DFA + ML + Agentic AI"]
  L7 --> SB["Prove-then-Patch Sandbox"]
  SB --> KD["WFP / eBPF Kernel Drop"]
  L7 --> UI["React 19 + EN/தமிழ்/HI UI"]
    ```

    ## Structure

    | Component | Details |
    |---|---|
    | **Contents** | Source tree (`backend`, `frontend`, `locales`, `tests`), `FIREWALL.zip`, `assets/live-banner.svg` |
    | **Visuals** | `assets/live-banner.svg` & `assets/footer-wave.svg` |
    | **Release Package** | [Download `FIREWALL.zip` (67.54 MB)](./FIREWALL.zip) |

    ## Quick Start

    ```powershell
INSTALL_DEPENDENCIES.bat
START_PATCHSHIELD.bat
```

    ## Notes

    > Configure deployment credentials locally using `.env.example`.

    <div align="center">
    <br/>
    <img src="./assets/footer-wave.svg" alt="PATCHSHIELD Footer" width="100%"/>
    </div>
