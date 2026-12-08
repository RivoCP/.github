<div align="center">
  <img src="https://raw.githubusercontent.com/RivoCP/.github/main/assets/social-banner.png" alt="RivoCP Banner" width="100%" />

  # RivoCP

  **Modern, Modular Multi-Server Linux Hosting Control Panel**
  *Laravel 13 • Filament 5 • Native Go `rivocpd` Daemon • OpenAPI 3.1 • 100 % GDPR / DSGVO*

  [![Latest Beta](https://img.shields.io/github/v/release/RivoCP/rivocp?include_prereleases&label=Version&color=brightgreen&logo=github)](https://github.com/RivoCP/rivocp/releases)
  [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/RivoCP/rivocp/badge)](https://scorecard.dev/viewer/?uri=github.com/RivoCP/rivocp)
  [![PHP](https://img.shields.io/badge/PHP-8.2%20%7C%208.3%20%7C%208.4%20%7C%208.5-777bb4?logo=php&logoColor=white)](https://github.com/RivoCP/rivocp)
  [![Go](https://img.shields.io/badge/Go-1.27%20rivocpd-00ADD8?logo=go&logoColor=white)](https://github.com/RivoCP/agent)
  [![License](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](https://github.com/RivoCP/rivocp/blob/main/LICENSE)
  [![Support](https://img.shields.io/badge/Support-donate.goover.dev-ff69b4?logo=ko-fi&logoColor=white)](https://donate.goover.dev)
</div>

---

## ✨ What is RivoCP?

**RivoCP** is an open-source, modular, multi-server Linux Hosting Control Panel engineered for speed, security, and zero external CDN tracking. It combines a modern **Laravel 13 + Filament 5** interface with a single static **Go (`rivocpd`)** provisioning & monitoring daemon — supporting single servers as well as distributed multi-server clusters.

### 🧩 14 Modular Service Modules
`Web` · `Mail` · `DNS` · `Database` · `FTP` · `Certificates` · `CrowdSec (IPS)` · `phpMyAdmin` · `FileManager (WebFTP)` · `Docker & Compose` · `GitHub Auto-Deploy` · `Node.js Apps` · `Notifications & Alerts` · `Backup Storage Targets`

---

## 📦 RivoCP Ecosystem

| Repository | Description |
| --- | --- |
| **[RivoCP/rivocp](https://github.com/RivoCP/rivocp)** | Core Control Panel (`panel/` Laravel 13 + Filament 5 + OpenAPI 3.1), 14 service modules, SQL migrations & 8-distro Multi-OS Docker Test Matrix |
| **[RivoCP/agent](https://github.com/RivoCP/agent)** | Zero-dependency Go provisioning & realtime monitoring daemon (`rivocpd`, static `amd64`/`arm64` binary, 2-lane worker pool & native Auto-Heal) |
| **[RivoCP/autoinstaller](https://github.com/RivoCP/autoinstaller)** | Zero-config Bare-Metal & VM Installer for Debian 11–13, Ubuntu 22.04–26.04 LTS & Enterprise Linux 9–10 (`dnf`) |
| **[RivoCP/docker](https://github.com/RivoCP/docker)** | Official systemd container images (`ghcr.io/rivocp/*`), Compose V2 stack & E2E test harness |
| **[RivoCP/registry](https://github.com/RivoCP/registry)** | Official Extension, Module & Theme Store Registry (`registry.json` & starter templates) |

---

## 🚀 Quick Start (Bare-Metal / VM)

```bash
# Interactive TUI Setup Wizard (Debian 11–13, Ubuntu 22.04–26.04 LTS, AlmaLinux/Rocky 9–10)
curl -fsSL https://raw.githubusercontent.com/RivoCP/autoinstaller/main/rivocp-ai.sh | bash
```

---

## 🛡️ Security & Highlights
- **100 % GDPR / DSGVO Self-Hosted:** Zero external CDNs — fonts, icons, and avatars are bundled locally.
- **Enterprise Mail Suite:** Postfix, Dovecot, Domain-Scoped Rspamd, DKIM/ARC/DANE/MTA-STS/DMARC + RUA Analytics, GoBD Mail Archiving, Autoconfig/Autodiscover/Apple `.mobileconfig`, App Passwords & Sieve Builder.
- **Docker & GitHub PaaS:** 14 curated 1-click app templates with auto-generated secrets, live logs & `exec`, 1-click rollbacks, container cron jobs, S3/R2 backups, and HMAC-SHA256 GitHub Auto-Deploy.
- **Security Suite:** Integrated **CrowdSec IPS** (180+ Hub collections), **Lynis**, **Trivy**, **testssl.sh**, **Cloudflare Turnstile**, and **Beszel Zero-Login SSO** monitoring.

---

<div align="center">
  Made with ❤️ by the <strong>RivoCP</strong> community · <a href="https://rivocp.com">rivocp.com</a> · <a href="https://donate.goover.dev">Support Development</a>
</div>
