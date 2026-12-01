# Tachyon-UI

**English** | [Русский](README.ru.md)

A lightweight, self-contained control panel for `tachyon-core` written in pure Rust (`v0.4.16`): a single static binary with zero C dependencies or external runtimes, an embedded single-page UI (`ui.html`) with 16 built-in themes (13 dark and 3 light) plus a custom theme studio, a dual-protocol HTTP + HTTPS web server, built-in ACME automation, public website masking (`SiteEngine`), a `Unified 443 Front` profile, 4-level stealth subscriptions with Covert Knock, safe automated firewall reconciliation, a built-in Telegram bot + Mini App, and full parity with `tachyon-core` balancers, chains, routing, and runtime diagnostics.

> **New in `v0.4.14–v0.4.16`:** NGINX stealth subscription & Covert Knock routing (`location ^~ <sub_prefix>`, `location = <covert_knock_path>`, `:18080`/Caddy Covert Knock `404` isolation, standalone **`tachyon-stealth.conf`** snippet & unmanaged-NGINX sync banners), end-to-end MTProto (`mtproto`/`mtproxy` `tachyon-core` tunnel + 1-click **`Telegram WebSocket (KWS)`** bridge `POST /api/core/telegram-ws-setup`, `sub_client_telegram_ws` profile toggle, `tg://`/`mtproto://` import), 2-row **Compact (`1360px`)** topbar wrapping so all 9 tabs (`Settings`) stay visible, Unified Master ↔ Child cluster management (`Manage` button, `/api/nodes/:id/proxy/*`, 4-step Cluster & SSH Wizard), end-to-end IPv6 nodes, **Packet Strategy Fuzzer** (`desync` sandbox), and **AI Doctor v3.0**. See [Complete Guide](docs/en/00-complete-guide.md), [Complete UI Reference](docs/en/11-ui-every-tab-and-button-guide.md), and [27-Protocol Catalog](docs/en/protocols/README.md).

---

## Key Features (version `v0.4.16`)

| Subsystem | Capabilities |
| :--- | :--- |
| **Zero-C Pure Rust Stack, HTTP Cache & 16 Themes** | Single static binary (`linux-amd64`, `linux-arm64` `musl`, and `windows-amd64`) with embedded responsive SPA (`ui.html`). TLS powered 100% by pure Rust (`rustls`, `tokio-rustls`, `oxitls-rustcrypto-provider`, no `openssl-sys` or `ring`). HTTP `gzip` compression (honoring `Accept-Encoding` / `gzip;q=0`), precompressed `UI_HTML` cache (`~225 KB` vs `~1.05 MB`), `ETag`/`304 Not Modified`, and non-blocking read-API delivery. **16 built-in themes** (13 dark + 3 light: `Material Light`, `Apple Light`, `Gruvbox Light`) and custom theme editor. |
| **Dual HTTP + HTTPS & SiteEngine** | Simultaneous HTTP and HTTPS on a single port via first-byte inspection (`0x16`), dedicated `:80` + `:443`, hot port/cert rebinding, and clear active HTTPS URL / port conflict diagnostics in the TLS summary. 6 built-in multi-page site templates, custom `.zip` hosting (up to 15 MiB), and active Honeypot. |
| **Domains, ACME & Unified 443 Front** | **5 binding profiles** (`dual_single_port`, `native_80_443`, `reality_self_steal` on `127.0.0.1:8443`, `reverse_proxy`, and **`unified_443_front` — NGINX + Core on a single port `443` TCP/UDP with hidden L7 paths, REALITY SNI mux without `proxy_protocol`, `:18080` loopback masquerade blocking `/sub/*` & Covert Knock, and standalone `tachyon-stealth.conf` snippet with `^~ <sub_prefix>` + `= <covert_knock_path>`**). Built-in ACME HTTP-01 (temporary `:80` listener without external Caddy/Nginx), Cloudflare DNS-01, SAN Self-Signed with 30-day auto-renewal, and X.509 metadata caching (`read_cert_info_cached`) with `(mtime, size)` invalidation. |
| **Firewall Automation & Panel Isolation** | Safe `UFW` / `firewalld` (`firewall-cmd`) / `iptables` management tagged with `tachyon-ui:managed`, automatic rule cleanup when inbounds are deleted/changed, strict protection for manual admin rules and SSH, plus an `auto_firewall_enabled` toggle. Strict `web_base_path` prefix, neutral `nginx/1.26.2` headers, `sid` cookie, and 9-check Self-Audit (`0–100`). |
| **4-Level Stealth Subscriptions & Covert Knock** | 5-tab Subscription editor (`Nodes`, `Balancers`, `Devices & Limits`, `Entry Hosts / CDN`, `Node Rules` + `strict_routing_only`), independent HWID `device_limit` (bound slots) vs concurrent `ip_limit` (`ip_limit_explicit`, synced across Master → Child), 360° Inspector Drawer, Header Inspector, Subscription Profiles, polymorphic paths (`sub`, `static_feed`, `cdn_v2`, `rss_updates`), Zero-Oracle 404, scanner filter, Portal Guard (`?k=`), HMAC knock (`If-None-Match` / `X-Client-Digest` / `?v=`), separate multi-subscription accounting (`sub_online_ips`, `InboundUserNameResolver`, live `Online now: N IP`), in-place `sub_id` rename (`old_sub_id`), HWID/Anti-Share, dynamic query filters (`?format=`, `?country=`, `?mode=`), and export for `sing-box`/`tachyon` (`tachyon_json_profile`), `clash`/`mihomo`, `base64`/`raw`, `sip008`, `wg`/`awg`, `openwrt` + 1-click `curl -g` IPv6-ready installer. |
| **`tachyon-core` Balancers** | All 12 `urltest` modes, full `balancer` object (`pool`, `pool_tolerance`, `sticky_hash`, `quota_mib`, `tiers`), `selector` (`auto_failover`, live member switching), and multi-hop `chain` (`strip_evasion`, `strip`, `rewrite`). |
| **Protocols, Routing & Automation** | **TewFai Multi-Carrier** (`quic`/`tcp`/`http`, `salamander`/`gecko`, `xhttp`, `desync`, `sni_pool`, `server_ports`, `handover`), VLESS/REALITY, VMess, Trojan, Hysteria/Hy2, TUIC, AnyTLS, Naive, ShadowTLS, WireGuard/AWG (Port Hopping, automatic free `wg_client_ip` allocation), MASQUE (`keep_alive_period: 20s`, `idle_timeout: 50s`), FPTN, TrustTunnel, OpenConnect, Mieru, Snell, MTProto (`mtproto`/`mtproxy` + 1-click **`Telegram WebSocket (KWS)`** `telegram-ws`/`kws` & `sub_client_telegram_ws`), WDTT, Sudoku, Cloudflared, SSH, Tor, Bridge, Desync; country groups with zero-reload metadata edits & batch country actions; `.trs` lists, `time_window`, `udp_nat_mode`, `smart_queue`, SNI scanner, Auto-Healer, Unlock Probe, Cloudflare DNS Failover, Zero-Traffic Watchdog, and Smart Relay Failover. |
| **SmartDNS v2 / GeoHide & SNI Proxy** | Built-in pure-Rust DNS server (UDP/TCP `:53` with automatic `systemd-resolved` fallback), DoH (RFC 8484 `/dns-query`), DoT (`:853`), and transparent SNI proxy (`:443` / `:80`) over `direct` or `socks5` (including Child SOCKS5 bridge egress) for PS5, Xbox, Nintendo Switch, SmartTVs, desktops, and routers. 6 curated presets, built-in AdBlock, Open Resolver / Open Proxy protection (`allow_public=false`, `/dns-bind/<token>` DDNS link), live query log, and a 4-step Setup Wizard. |
| **Unified Cluster, Fuzzer, AI Doctor v3.0 & Bot** | **Unified Master ↔ Child** control (topbar/mobile context switcher `#topbar-node-switch`, **Manage** button, transparent `/api/nodes/:id/proxy/*`, auto Master/Child role promotion, `managed_tachyon_node`, `auto_export_outbounds`, `sub_configs`/HWID/limit sync, `cluster-link-*`), **4-step Cluster & SSH Wizard** (`--init-child`, `POST /api/cluster/probe`, starter `quick-preset`), end-to-end **IPv6** (`[ipv6]`, `curl -6`/`curl -g`, `tls_insecure` & SHA-256 cert pinning), **Packet Strategy Fuzzer** (isolated `tachyon-core` `desync` sandbox), **AI Doctor v3.0** (14 checks across 6 subsystems, 1-click fixes with rollback, RAG + LLM chat), NodeDrawer & cascade builder, built-in shop bot with plans, promo codes, vouchers (`/redeem`), Mini App & live simulator, 5-tab live core diagnostics, bottom **Live Connections Dock** (`` Ctrl+` ``), Privacy Mask (`Alt+P`), Command Palette (`Ctrl+K`), quick view switching (`Alt+1..9`), and 10-revision snapshot rollback ring. |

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

## Documentation Index (`v0.4.16`)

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
