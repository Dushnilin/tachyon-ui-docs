# Tachyon-UI

**English** | [Русский](README.ru.md)

A lightweight, self-contained control panel for `tachyon-core` written in pure Rust (`v0.4.23` + `tachyon-core 0.7.0-rc.1`): a single static binary with zero C dependencies or external runtimes, an embedded single-page UI (`ui.html`) with 16 built-in themes + **Setup Wizard**, a dual-protocol HTTP + HTTPS / **Dual-Stack IPv6 (`::`)** web stack, **Decoy Reverse Proxy**, **Multi-Domain Profiles (`SubOnly`, `CdnIpPool`, `ECH`, `Split xHTTP`)**, **RBAC & Scoped API Keys (`tyk_*`) + OpenAPI 3.1.0**, **`tachyon-panel ctl`** server CLI, multi-format subscription path suffixes + **Bulk Create** & CSV/JSON migration, and unified **`Master ↔ Child`** clustering with instant auto-sync and **Offline-First Delta Sync**.

> **New in `v0.4.21–v0.4.23`:** Role-based access control (**`Owner` / `Operator` / `Reseller`** with 60s traffic quota enforcement) & **`tyk_*` Scoped API Keys**, **OpenAPI 3.1.0** (`/api/openapi.json`), **Domain Profiles** (`Direct`, `Cdn`, `CdnIpPool` + `/probe-cdn`, `Worker`, `Relay`, strict HTTP-isolated **`SubOnly`**), **`decoy_upstream` HTTP reverse proxy**, **ECH & Split xHTTP (`downloadSettings`)**, **`tachyon-panel ctl`** CLI (`status`, `url`, `reset-pass`, `backup`, `restore`, `operators`, `menu`), **Setup Wizard**, **Bulk Create (up to 1000)** + CSV/JSON migration (**`Dry Run`**), `/sub/<id>/{auto,clash,singbox,wg,wireguard,raw,openwrt}` suffixes, **Preview / URI Inspector / Core Config Diff**, **Offline-First Delta Sync** + instant Child client auto-sync, end-to-end **Dual-Stack IPv6** (`[ipv6]:port` URL bracketing & `listen_addr = "::"`), and SHA-256 core reload skip + pre-flight `tachyon-core check`. See [Complete Guide](docs/en/00-complete-guide.md), [Full Cluster Setup Guide](docs/en/07-full-setup-and-cluster-guide.md), [Complete UI Reference](docs/en/11-ui-every-tab-and-button-guide.md), and [27-Protocol Catalog](docs/en/protocols/README.md).

---

## Key Features (version `v0.4.23`)

| Subsystem | Capabilities |
| :--- | :--- |
| **Zero-C Pure Rust Stack, CLI & 16 Themes** | Single static binary (`linux-amd64`, `linux-arm64` `musl`, and `windows-amd64`) with embedded responsive SPA (`ui.html`, zero `backdrop-filter` overhead). TLS powered 100% by pure Rust (`rustls`, `tokio-rustls`, `oxitls-rustcrypto-provider`). HTTP `gzip`, precompressed `UI_HTML` cache, `ETag`/`304`, Keep-Alive (up to 128 reqs/conn), first-run **Setup Wizard**, **`tachyon-panel ctl`** CLI, and **16 built-in themes**. |
| **Dual HTTP + HTTPS, Dual-Stack IPv6 & Decoy Proxy** | Simultaneous HTTP/HTTPS and **Dual-Stack IPv6 (`::`)** on one port, **Decoy Reverse Proxy (`decoy_upstream`)**, 6 built-in cover site templates, custom `.zip` hosting (`<= 15 MiB`), and active Honeypot. |
| **Domain Roles, ACME, ECH & Unified 443 Front** | Named **Domain Profiles** (`Direct`, `Cdn`, `CdnIpPool` with `probe-cdn`, `Worker`, `Relay`, and strict **`SubOnly`** blocking `/` & `/api/*` with `404`), **5 binding profiles** (`dual_single_port`, `native_80_443`, `reality_self_steal`, `reverse_proxy`, `unified_443_front`), built-in ACME HTTP-01 / Cloudflare DNS-01, **ECH (`ech=1`)**, and **Split xHTTP (`downloadSettings`)**. |
| **RBAC, Quotas, Scoped API Keys & Security** | **`Owner` / `Operator` / `Reseller`** roles with isolated subscriptions and 60s traffic quota checks, **`tyk_*` Scoped API Keys** (`read_only`, `billing`, `admin`), **OpenAPI 3.1.0** (`/api/openapi.json`), PBKDF2-HMAC-SHA256, `AuditLog`, automated `UFW` / `firewalld` / `iptables` / `ip6tables` rules (`tachyon-ui:managed`), strict `web_base_path`, and 9-check Self-Audit (`0–100`). |
| **Stealth Subscriptions, Child-Only & Bulk Tools** | Path suffixes (`/sub/<id>/{auto,clash,singbox,wg,wireguard,raw,openwrt}`), portal `?lang=ru|en`, **Child-Only** mode, **Preview / URI Inspector / Header Inspector / Core Config Diff**, **Bulk Create (<= 1000, `N × M <= 10,000` guard)**, bulk actions, CSV/JSON migration (**`Dry Run`**), pagination (`50 | 100 | All`), independent HWID `device_limit` vs `ip_limit`, polymorphic paths, Zero-Oracle 404, Covert Knock, and WireGuard/AmneziaWG `.conf` export. |
| **`tachyon-core` Balancers** | All 12 `urltest` modes, full `balancer` object (`pool`, `pool_tolerance`, `sticky_hash`, `quota_mib`, `tiers`), `selector` (`auto_failover`, live member switching), and multi-hop `chain` (`strip_evasion`, `strip`, `rewrite`). |
| **Protocols, Routing & Automation** | **TewFai Multi-Carrier** (`quic`/`tcp`/`http`, `salamander`/`gecko`, `xhttp`, `desync`, `sni_pool`, `server_ports`, `handover`), VLESS/REALITY, VMess, Trojan, Hysteria/Hy2, TUIC, AnyTLS, Naive, ShadowTLS, WireGuard/AWG (Port Hopping, automatic free `wg_client_ip` allocation), MASQUE (`keep_alive_period: 20s`, `idle_timeout: 50s`), FPTN, TrustTunnel, OpenConnect, Mieru, Snell, MTProto (`mtproto`/`mtproxy` + 1-click **`Telegram WebSocket (KWS)`** `telegram-ws`/`kws` & `sub_client_telegram_ws`), WDTT, Sudoku, Cloudflared, SSH, Tor, Bridge, Desync; country groups with zero-reload metadata edits & batch country actions; `.trs` lists, `time_window`, `udp_nat_mode`, `smart_queue`, SNI scanner, Auto-Healer, Unlock Probe, Cloudflare DNS Failover, Zero-Traffic Watchdog, and Smart Relay Failover. |
| **SmartDNS v2 / GeoHide & SNI Proxy** | Built-in pure-Rust DNS server (UDP/TCP `:53` with automatic `systemd-resolved` fallback), DoH (RFC 8484 `/dns-query`), DoT (`:853`), and transparent SNI proxy (`:443` / `:80`) over `direct` or `socks5` (including Child SOCKS5 bridge egress) for PS5, Xbox, Nintendo Switch, SmartTVs, desktops, and routers. 6 curated presets, built-in AdBlock, Open Resolver / Open Proxy protection (`allow_public=false`, `/dns-bind/<token>` DDNS link), live query log, and a 4-step Setup Wizard. |
| **Unified Cluster, Fuzzer, AI Doctor v3.0 & Bot** | **Unified Master ↔ Child** control (`#topbar-node-switch`, **Manage** button, `/api/nodes/:id/proxy/*`, instant client + `cached_remote_inbounds` auto-sync, **Offline-First Delta Sync** with `last_sync_seq` / `pending_delta_count` / `Sync Delta`), **4-step Cluster & SSH Wizard**, end-to-end **Dual-Stack IPv6 (`::`)** (`[ipv6]:port` URLs, `curl -6`/`curl -g`, `tls_insecure` & SHA-256 pinning), pre-flight **`tachyon-core check -c`** & SHA-256 config skip, **Packet Strategy Fuzzer**, **AI Doctor v3.0**, built-in Telegram bot + Mini App, `Live Connections Dock` (`Ctrl+\``), `Alt+P` Privacy Mask, and `Ctrl+K` Command Palette. |

---

## Quick Start

### One-Command Installer (Ubuntu / Debian / RHEL / Alpine Linux)

```bash
bash <(curl -Ls https://raw.githubusercontent.com/Dushnilin/tachyon-ui/main/install.sh)
```

The installer sets up the `tachyon-ui` binary, a `systemd` service, and the `tachyon-panel` CLI, opens the panel port in the firewall, and prints the panel URL and initial credentials (change them immediately in Settings after first sign-in).

### Docker Deployment

```bash
docker build -t tachyon-ui .
docker run -d --name tachyon-ui --restart unless-stopped \
  -p 2053:2053 -p 443:443 \
  -v /opt/tachyon-ui/data:/data \
  tachyon-ui
```

See [Chapter 1](docs/en/01-installation-and-cli.md) for environment flags (`ADMIN_PASS`, `PANEL_PORT`, `PUBLIC_IP`, `SERVER_COUNTRY`, `OPEN_WEB_PORTS`), static `x86_64`/`aarch64` `musl` cross-compilation, automated firewall management, and CLI tools (`tachyon-panel info`, `reset-pass`, `reset-path`, `open-web-ports`, `tachyon-ui --reset-creds`).

---

## Interface Overview

![Tachyon-UI Dashboard](docs/images/en/02-dashboard.png)

| Masking Wizard: Domain & Unified 443 Front | Balancer Builder (12 `urltest` Modes, `tiers`, `chain`) |
| :---: | :---: |
| ![Domain & Unified 443 Front Wizard](docs/images/en/28-wizard-domain-unified443.png) | ![Balancer Builder](docs/images/en/12-sub-modal-balancers.png) |
| **4-Step Cluster & SSH Wizard** | **Unified Child Context Banner** |
| ![Cluster & Server Wizard Step 1](docs/images/ui/en/ui-11-cluster-wizard-step1.png) | ![Unified Master-Child Context Banner](docs/images/ui/en/ui-14-child-context-banner.png) |
| **Packet Strategy Fuzzer (`desync` Sandbox)** | **AI Doctor v3.0 (14 Checks, 6 Subsystems)** |
| ![Packet Strategy Fuzzer Modal](docs/images/ui/en/ui-15-strategy-fuzzer-modal.png) | ![AI Doctor v3.0 Overview](docs/images/ui/en/ui-16-ai-doctor-overview.png) |

---

## Documentation Index (`v0.4.23`)

0. [Complete End-to-End Guide: From Fresh Server to Production](docs/en/00-complete-guide.md)
1. [Installation, Container Build, Source Build, Sign-In & CLI](docs/en/01-installation-and-cli.md)
2. [Public Website, Dual HTTP+HTTPS, Domain Profiles, ACME & Self-Audit](docs/en/02-stealth-web-domain-tls.md)
3. [Subscriptions, Web Portal, Vouchers & Tachyon Covert Knock](docs/en/03-subscriptions-and-covert-knock.md)
4. [Balancers (12 `urltest` Modes), `chain` Outbounds & Routing](docs/en/04-balancers-chain-and-routes.md)
5. [Protocols, Multi-Node Clusters, Cascades & Telegram Bot](docs/en/05-protocols-nodes-and-tgbot.md)
6. [Core Diagnostics, Privacy Mask (`Alt+P`) & REST API Reference](docs/en/06-diagnostics-privacy-and-api.md)
7. [Full Step-by-Step Guide: Panel Setup, Personal Cluster & Unified Subscription](docs/en/07-full-setup-and-cluster-guide.md)
8. [Self-Hosted SmartDNS / GeoHide, SNI Proxy, DoH/DoT & Setup Wizard](docs/en/08-smartdns-geohide-guide.md)
9. [Tachyon Protocol Encyclopedia: From Flagship TewFai to WireGuard, QUIC & Utility Transports](docs/en/09-protocols-encyclopedia.md)
10. [Tachyon 2.0 Router Subscription Guide: Country Groups, Balancers & Native JSON](docs/en/10-tachyon-router-subscription-guide.md)
11. [Complete UI Reference: Every Tab, Modal, Control & Button](docs/en/11-ui-every-tab-and-button-guide.md)
12. [27-Protocol & Transport Reference Catalog (`01..27`)](docs/en/protocols/README.md)
