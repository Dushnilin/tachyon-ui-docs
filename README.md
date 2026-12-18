# Tachyon-UI

**English** | [Русский](README.ru.md)

A lightweight, self-contained control panel for `tachyon-core` written in pure Rust (`v0.6.4` + `tachyon-core 0.7.7-beta.14`): a single static binary with zero C dependencies or external runtimes, unified `tachyon-ui.yaml` configuration (`schema: tachyon/v1`), an embedded single-page UI (`ui.html`) with 16 built-in themes + **Unified Setup Wizard** (`Standalone` / `Master + Fleet` up to 50 nodes / `Child` + Credentials Vault), **TOTP 2FA & Admin IP Allowlist**, **S3 / R2 / WebDAV Cloud Backups**, **Squads & SRR**, **VPS Billing + Host Bandwidth Guard (`80%`/`95%`) + Soft FUP + RRD Analytics (`24h/7d/30d/90d`)**, **HMAC Event Webhooks**, **1-Click Cloudflare WARP / WARP+**, native **Telegram MTProxy (Fake-TLS)** (`mode: "telegram"`, `ee...`), upgraded balancer drawer with visual checkbox node picker (`@country:` / `@proto:` + live L7 ping), dynamic balancer selectors (`@all`, `@country:<CC>`, `@proto:<family>`, `@node:<id>`), a dual-protocol HTTP + HTTPS / **Dual-Stack IPv6 (`::`)** web stack, **Decoy Reverse Proxy**, **Multi-Domain Profiles (`SubOnly`, `CdnIpPool`, `ECH`, `Split xHTTP`)**, **Unified 443 Front (shared SNI, Naive HTTPS, pooled `h2c` HTTP/2)**, **RBAC & Scoped API Keys (`tyk_*`) + OpenAPI 3.1.0**, **`tachyon-panel ctl`** server CLI, multi-format subscription path suffixes + **Bulk Create** & CSV/JSON migration, and unified **`Master ↔ Child`** clustering with instant auto-sync and **Offline-First Delta Sync**.

> **New in `v0.6.4`:** Restored UTF-8 encoding and LF line endings in `install.sh`; improved fetching and parsing of external subscriptions (stopped appending `?format=raw` to third-party URLs, enabled compressed HTTP responses, increased fetch timeout to 20s, added explicit HTTP/HTML error reporting, mixed Base64 and comment-prefixed payloads, `tuic5`/`socks5h`/`openvpn`/`trojan-go` schemes, extended JSON imports, and YAML subscriptions).
>
> **Previously in `v0.6.3`:** Telegram device enrollment, key-bound client API, per-device revocation across clusters, and signed/encrypted offline profile bundles (`#17`): one-time admin invites (`invite_only` safe, optional target Telegram ID and admin approval), 6-digit verification code pairing for phones, desktops, TVs, and OpenWrt routers (plus panel-side approval when Telegram is unavailable), DPoP key-bound client profile updates, three delivery modes (`HTTPS`, `HTTPS + Telegram fallback`, `Telegram only`), encrypted `.tachyon-bundle` delivery with first-time offline enrollment (`.tachyon-req`) and version receipts (`.tachyon-ack`), isolated per-device VPN credentials with partial cluster revocation tracking and automatic recovery sync, Master HA replication with standby issuer fencing, server-verified Mini App API, Client 360 device management card, and cross-client protocol specification in [docs/en/13-device-enrollment-and-offline-bundles.md](docs/en/13-device-enrollment-and-offline-bundles.md).
>
> **Earlier in `v0.6.2`:** Cluster management UX, observability, and route diagnostics upgrade (`#16`): separated managed child servers from external subscriptions on the Master overview with an explicit attention banner, added CPU/RAM/version/poll-age columns (distinguishing missing data from zero) to the Nodes table, added cluster actions and managed nodes to `Ctrl+K` command search (with non-executing cluster update preview) plus persistent topbar scope and background operation indicator, unified balancer strategy/live-type/selection telemetry (RTT vs real traffic latency, selection reason, member score, and AnyTLS sessions) and Client 360 route-chain diagnostics, persisted cluster update results and node incident history across restarts with verifiable version outcomes, split dead-node cleanup into preview and confirmed deletion, simplified subscription rows to **Open / Copy Link / More** with a **Hide commercial features** panel mode, and raised Default Dark contrast to WCAG 2.2 AA (`>= 4.5:1`) with keyboard focus outlines and table density toggle.
>
> **Earlier in `v0.6.1`:** UX scaling upgrades and serialization bugfix: replaced comma-separated balancer node input (`urltest` / `selector`) with a **visual searchable checkbox picker** (`@country:<CC>` / `@proto:<proto>` chips, flags, L7 ping, invalid-tag alerts, bulk **"Build Balancer"** button + backend validation in `POST/PUT /api/outbounds`), added **per-managed-node inbound selection** (`managed_node_inbounds`) and **subscription-level protocol/transport filtering** (`protocol_filters` across URI/sing-box/Clash/Xray), added **bulk route-rule actions** (assign outbound, enable/disable, delete) + **`⚠ Перекрыто выше` rule-shadowing detection**, added optional **Nginx `full` mode IP/missing-SNI scanner rejection** (`default_server` + `return 444` on `:80` and `ssl_reject_handshake on` on `:443`), and fixed **`u64::MAX` / `float64` (`1.8446744073709552e+19`) deserialization failure** when editing inbounds (`de_u64_safe_bytes` + authoritative traffic counter preservation).
>
> **Earlier in `v0.6.0`:** Fixed **Telegram bot subscription links leaking Child node domains instead of the Master node domain** (especially after key rotation): added Split-Brain polling protection (`evaluate_tg_bot_ha_decision` blocks non-standby `child` nodes, replacing or clearing `standby_node_id` automatically revokes the old Standby token via `/api/cluster/tg-ha/sync`, converting a node to `child` disables its standalone bot, and `spawn_tg_bot_loop` checks heartbeat freshness, `check_master_reachability_independent`, and Telegram `409 Conflict`), introduced `resolve_master_subscription_origin()` (`SubOnly` → `sub_public_url` → Master origin without falling back to a Child node's local domain) + `derive_master_panel_api_url()` with `web_base_path` & `sub_public_url` propagation across HA/child sync, and added order `sub_id` updates + `spawn_sync_managed_nodes_clients()` on Telegram bot `sub_rotate`.
>
> **Earlier in `v0.5.19`:** Fixed **node traffic saturation (`16777216.0 TB` / `u64::MAX`)** caused by cluster traffic feedback loops: split `ClientRecord` remote deltas (`remote_up` / `remote_down`) so `GET /api/inbounds/client-stats` exports only local traffic, halted managed-node polling on `Standby` (`Master HA`) nodes + added self-loop (`instance_id`) guards and `remote_client_traffic` baseline preservation across HA replication, added automatic startup cleanup (`sanitize_corrupted_traffic_counters`) for legacy `u64::MAX` / `Host BW` counters on `tachyon-ui.yaml` load, and capped anomalous unpatched child readings/poll deltas (`>= 1 EB` / `> 100 TiB`).
>
> **Earlier in `v0.5.18`:** Fixed **Route Rule-Sets & Inbounds checkbox grid overlap** in the Routing Rule Editor modal and added live search filtering + selected count; upgraded **Centralized Cluster Rolling Update** with live auto-polling progress, per-node stage/version/health reporting (panel + core), safe pause-on-first-error + resume queue, optional update-Master-last mode, rollback detection, history log, and Telegram summaries (`#14`); and added **resilient cluster sync retry policy, separated Panel / Core / VPN / Sync node statuses (`Online` / `Degraded` / `Offline`), and Master HA witness-quorum + replica-freshness Split-Brain guard** (`#15`).
>
> **Earlier in `v0.5.17`:** Added **Active/Standby Master HA with DNS failover** (Cloudflare, REG.RU API 2, and manual mode, continuous replication of subscriptions/users/policies while preserving the Standby node's own VPN config, readiness & TLS `:443` verification, and Split-Brain fencing, `#13`); **automatic custom `systemd` unit detection, pre-swap binary validation, and verified restart with auto-rollback** during panel self-update (`#9`); **Child CPU% and RAM telemetry sync** on Master (`#10`); **Telegram HA Standby sync of API outbound routing and invite-only mode** with missing-outbound warnings (`#11`); and **automatic `mtr`/`traceroute` installation in `install.sh` plus UDP-aware inbound probing** (`TUIC`, `Hysteria2`, `AmneziaWG`, etc., `#12`).
>
> **Earlier in `v0.5.16`:** Added **multi-column sorting in the Subscriptions table** via clickable column headers, quick metric pills (**Expiry**, **Dev.**, **Traffic** inside *Devices & Limits*), and a filter-bar sort selector (`#sub-sort-by`, `#sub-sort-dir`): supports natural alphabetical sorting for clients and subscription IDs, expiration-time sorting (placing active/expired subscriptions before pending first-use and keeping unlimited entries at the bottom), devices, traffic, traffic limits, countries, nodes, and balancers, applied across all pages with `localStorage` persistence (`ui_version: 20261215-v68`).
>
> **Earlier in `v0.5.15`:** Added **automatic VPS cost & Host Bandwidth Guard sync** from `Child` to `Master` with manual override preservation (`#8`), **centralized cluster routing policies** by server groups/countries with dry-run diff, 1-click rollout & drift detection (`#7`), **sequential cluster rolling updates** for `tachyon-core` and `tachyon-ui` with health checks & automatic rollback (`#5`), and **centralized cluster `/admin` Telegram bot management with Active/Standby HA** & Split-Brain protection (`#6`).
>
> **Earlier in `v0.5.14`:** Added **per-outbound routing for the Telegram Bot API** via an automatically provisioned loopback SOCKS5 bridge (supports any outbound, balancer, or tunnel, including admin backups) and an **invite-only bot mode** (`invite_only`) that hides billing, plans, trial, and referral UI/commands while keeping invite-code redemption (`/redeem`) active.
>
> **Earlier in `v0.5.13`:** Added **searchable country combobox** (`country-combo` with code/RU/EN filtering, autofocus & keyboard navigation) for inbound create/edit; **outbound import from share links & subscription URLs** (`vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://`, `tuic://`, `anytls://`, `naive*`, `wg/awg`, `http(s)://` with multi-select batch import & tag deduplication); **non-destructive Nginx auto-masking (`drop-in` mode)** (`tachyon-managed/{http.conf,stream.conf}`, `# BEGIN TACHYON MANAGED ...` markers, OS-checked free `127.0.0.1` port allocation, per-inbound masking toggle, setup wizard profiles & safe `disable-nginx` restore); **extended XHTTP `packet-up` (`GET`/headers)** + `?format=xray` subscription export; and **resilient WARP/MASQUE partial registration** (`ui_version: 20261214-v67`).
>
> **Earlier in `v0.5.12`:** Fixed **remote `Child` certificate context isolation (`CertLookupCtx::remote()`)** during subscription, JSON outbound, Clash YAML, and managed link generation: Master no longer reads its own local disk file at a matching `certificate_path` (such as `/opt/tachyon-ui/data/cert.pem`) and preserves the child inbound's `tls.server_name` SNI (`hysteria2` and other TLS protocols).
>
> **Earlier in `v0.5.11`:** Complete cross-check & alignment of **all 23 proxy protocols** (143 outbound UI fields + client modal + `build_outbound_record_json` sanitizer) against `tachyon-core` validator rules: explicit select/checkbox loading without stale defaults (`out-tls-fp`, `amneziawg` `s1`/`s2`), protocol-aware `extractExtraOutboundSettings()`, full UI fields for `hysteria2`, `tuic`, `anytls`, `shadowtls`, `snell` (`psk`), `naive` (`quic`), `mieru`, `masque` (`standard`/`cloudflare`), `trusttunnel`, `openconnect` (string `mtu`), `fptn` (no `tls`), `wdtt` (`raw_port`), `amneziawg` 2.0 (`s3`/`s4`/`i1`–`i5`), `ech`, `support_x25519mlkem768`, and `ws`/`http`/`quic` transports (`ui_version: 20261209-v66`).
>
> **Earlier in `v0.5.10`:** Added **XHTTP transfer mode (`auto`, `packet-up`, `stream-up`, `stream-one`) and `x_padding_bytes`** selection for VLESS / VMess / Trojan outbounds, dynamic transport-specific field visibility, and fixed **VLESS outbound `flow = none` persistence** (no longer resets back to `xtls-rprx-vision` when reopening or saving, and automatically clears Vision on non-TCP transports in both UI and core config generation).
>
> **Earlier in `v0.5.9`:** Fixed **AmneziaWG / WireGuard client sharing & QR export** (default `.conf` QR and text for AmneziaWG, switcher to `vpn://` for AmneziaVPN, one-click `.conf` download, automatic server public key derivation when missing, and valid handshake padding length invariants in quick presets).
>
> **Earlier in `v0.5.8`:** Added automatic **child-node URL sync on the master when switching from IP to domain or changing `tls_domain`, `web_tls_mode`, or web domain profile** (`build_child_url_candidates`, `panel_url` returned from `PUT /api/settings` and `POST /api/domain/apply-profile`, availability probing in `handle_managed_node_proxy` with non-disruptive fallback while DNS propagates and automatic switchover once IP access is cut off by `web_domain_only`/HTTPS, plus UI `masterNodes` refresh).
>
> **Earlier in `v0.5.7`:** Fixed the built-in **ISO/IEC 18004 QR encoder** across both the subscription portal and admin UI (Format Info, v1–v20 Alignment Patterns, v7+ Version Info BCH, zigzag placement, multi-block Reed-Solomon interleaving, and ≥ 4-module quiet zone) and preserved **`?k=<portal_key>`** in portal subscription URLs, QR codes, deep-links, `/unbind-device`, and admin `showSubLinks` when `sub_portal_guard = secret_key`.
>
> **Earlier in `v0.5.6`:** Fixed **child-node `web_base_path` sync & window routing** (updating `web_base_path` on a child node auto-updates its URL on the master without redirecting the master window), enforced **`301` HTTP → HTTPS redirect** on `Primary` for `Unified 443 Front` (`unified_443_native`) and `native_80_443` (while keeping loopback proxy requests from `:443` working seamlessly), and fixed **child-node site preview & external "Open" link routing** (`iframe` proxied via `/api/nodes/:id/proxy/api/site/preview`, external URL resolved from the child node's own domain/host/port, raw HTML/text/binary passthrough for `site/preview`, `core/metrics`, and `backup/*`).
>
> **Earlier in `v0.5.5`:** Strict **`301` HTTP → HTTPS redirect** on the primary panel port when `web_tls_mode = "https"` (preserving loopback `127.0.0.1`, `X-Forwarded-Proto: https`, and ACME HTTP-01); **`web_domain_only`** isolation mode to hide the panel behind the decoy site on bare IP or unknown `Host` requests without leaking the domain (`ui_version: 20261209-v60`); automatic activation of `web_tls_mode = "https"` and `web_domain_only` after ACME certificate issuance (`POST /api/tls/issue-acme`) plus preserving `"https"` in `unified_443_native`; automatic binary download from GitHub Releases in `install.sh` one-liner and YAML-aware `reset-path` recovery.
>
> **Earlier in `v0.5.4`:** Complete preset coverage for **all 23 protocols** (81 UI presets / 41 quick API presets) with validated defaults and clean field resets; **CDN + VLESS xHTTP / L7 unified `:443` front routing** (`local_tls_domains` SNI routing before REALITY, origin-cert SNI preservation in subscriptions, loopback auto-fronting, automatic stripping of TCP-only Vision `flow` on non-TCP VLESS transports); bit-exact **SS-2022 128/256 key generation** (`/api/generate/ss-key`); updated Setup/Cluster/Cascade (`per_country`) catalogs (`ui_version: 20261206-v59`).
>
> **Earlier in `v0.5.3`:** Dry-run **`reload-plan`** indicator before applying configuration changes; **live WebSocket streams** (`/traffic`, `/connections`, `/logs` over HTTP/1.1 and RFC 8441 HTTP/2); **Prometheus `/metrics`** export + `prometheus.yml` generator; **`probe-tls --format json` (uTLS)** in TCP Probe and AI Doctor; core-generated share links (`/proxies/{name}/link`); full **mTLS** (`client_certificate*`, `client_key*`, `client_certificate_public_key_sha256`) for inbounds, outbounds and cluster bridges; **OpenConnect `globalprotect`**, per-rule **`override_address` / `override_port`**, custom **`--overlay`** editor/validator, and **`inline` `rule_set`** support.
>
> **Earlier in `v0.5.2`:** Unified **`tachyon-ui.yaml` (`schema: tachyon/v1`)** configuration for both panel and `tachyon-core` with clean auto-migration from `tachyon-ui.json`; **per-user external node/subscription toggles** (`remote_nodes_explicit` / `remote_node_ids`); **persistent `h2c` connection pool** & HTTP/1.1 fallback in `Unified 443 Front`; unique per-inbound REALITY keys & automatic `short_id` deduplication under `shared_sni`; **`web_base_path`-aware Cluster/Setup Wizard URLs**, auto-generated `node_api_token` on role change, and end-to-end **Dual-Stack IPv6 (`::`)** binding on `:443` for `unified_443_native` and `native_80_443`.
>
> **Added in `v0.5.0`–`v0.5.1`:** **Unified Setup Wizard** (`Standalone`, `Master + Fleet 1..50 nodes` over SSH & existing panels, `Child`) with built-in **Domain / SSL / Stealth Web (`Unified 443 Front`)** setup, **TOTP 2FA**, **S3/R2/WebDAV Cloud Backups**, **Squads & `SRR`**, **VPS Billing + Host Bandwidth Guard + Soft `FUP` + RRD Analytics**, **HMAC-SHA256 Webhooks**, **1-Click Cloudflare WARP / WARP+**, **Native Telegram MTProxy (Fake-TLS)**, and UFW managed range cleanup. See [Unified Setup Wizard & `v0.5.0` Guide](docs/en/12-unified-setup-wizard-and-v050.md), [Complete Guide](docs/en/00-complete-guide.md), [Full Cluster Setup Guide](docs/en/07-full-setup-and-cluster-guide.md), [Complete UI Reference](docs/en/11-ui-every-tab-and-button-guide.md), and [27-Protocol Catalog](docs/en/protocols/README.md).

---

## Key Features (version `v0.6.2`)

| Subsystem | Capabilities |
| :--- | :--- |
| **Unified Setup Wizard & Credentials Vault** | 6-step wizard for `Standalone`, `Master + Fleet (1..50 nodes)`, and `Child`: parallel SSH/API rollout (`Semaphore(3)`), Bulk Paste, per-node protocol/WARP overrides, built-in Domain/SSL/Stealth Web (`Unified 443 Front`) setup with protocol site-requirement checks, dynamic balancers, Dry-Run preview, `retry-failed`, and a RAM-backed Credentials Vault (URLs, logins, passwords, Cluster Tokens, QR, Child bulk-import line, `.TXT`/`.JSON` export, 30-min TTL + manual clear). |
| **Zero-C Pure Rust Stack, CLI & 16 Themes** | Single static binary (`linux-amd64`, `linux-arm64` `musl`, and `windows-amd64`) with embedded responsive SPA (`ui.html`, zero `backdrop-filter` overhead). TLS powered 100% by pure Rust (`rustls`, `tokio-rustls`, `oxitls-rustcrypto-provider`). HTTP `gzip`, precompressed `UI_HTML` cache, `ETag`/`304`, Keep-Alive (up to 128 reqs/conn), first-run **Setup Wizard**, **`tachyon-panel ctl`** CLI (`status`, `url`, `reset-pass`, `reset-2fa`, `backup`, `restore`, `operators`, `menu`), and **16 built-in themes**. |
| **Dual HTTP + HTTPS, Dual-Stack IPv6 & Decoy Proxy** | Simultaneous HTTP/HTTPS and **Dual-Stack IPv6 (`::`)** on one port, **Decoy Reverse Proxy (`decoy_upstream`)**, 6 built-in cover site templates, custom `.zip` hosting (`<= 15 MiB`), and active Honeypot. |
| **Domain Roles, ACME, ECH & Unified 443 Front** | Named **Domain Profiles** (`Direct`, `Cdn`, `CdnIpPool` with `probe-cdn`, `Worker`, `Relay`, and strict **`SubOnly`** blocking `/` & `/api/*` with `404`), **5 binding profiles** (`dual_single_port`, `native_80_443`, `reality_self_steal`, `reverse_proxy`, `unified_443_front`), built-in ACME HTTP-01 / Cloudflare DNS-01, **ECH (`ech=1`)**, and **Split xHTTP (`downloadSettings`)**. |
| **RBAC, 2FA, IP Allowlist, Cloud Backups & Webhooks** | **`Owner` / `Operator` / `Reseller`** roles with isolated subscriptions and 60s traffic quota checks, **TOTP 2FA (RFC 6238)** + 8 recovery codes, **Admin IP/CIDR Allowlist**, new-IP login alerts, **`tyk_*` Scoped API Keys** (`read_only`, `billing`, `admin`), **OpenAPI 3.1.0** (`/api/openapi.json`), pure-Rust **S3 / Cloudflare R2 / WebDAV Cloud Backups** (SigV4, `.tybk`, retention), **Event Webhooks** with HMAC-SHA256 (`json`/`discord`/`telegram` + SSRF guard), PBKDF2-HMAC-SHA256, `AuditLog`, automated `UFW` / `firewalld` / `iptables` / `ip6tables` rules (`tachyon-ui:managed`), strict `web_base_path`, and 9-check Self-Audit (`0–100`). |
| **Stealth Subscriptions, Squads, SRR & Billing** | **Squads (`AccessGroupRecord`)** with auto-sync, **Subscription Response Rules (`SRR`)** by OS / `User-Agent` / countries, quota/expiry info pseudo-nodes, **VPS Billing (`NodeBillingConfig`)**, **Host Bandwidth Guard (`80%` warn / `95%` pause)**, traffic multipliers, Soft **`FUP`** & `speed_limit_mbps`, billing-day resets, **RRD Time-Series Analytics (`24h | 7d | 30d | 90d`)**, path suffixes (`/sub/<id>/{auto,clash,singbox,wg,wireguard,raw,openwrt}`), portal `?lang=ru|en`, **Child-Only** mode, **Preview / URI Inspector / Header Inspector**, **Bulk Create (<= 1000, `N × M <= 10,000` guard)**, CSV/JSON migration (**`Dry Run`**), independent HWID `device_limit` vs `ip_limit`, Covert Knock, and WireGuard/AmneziaWG `.conf` export. |
| **`tachyon-core` Balancers & WARP** | All 12 `urltest` modes, **dynamic balancer selectors (`@all`, `@country:<CC>`, `@proto:<family>`, `@node:<id>`)** across JSON and Clash YAML, auto-generated `country-*` / `proto-*` / `svc-*` rules, full `balancer` object (`pool`, `pool_tolerance`, `sticky_hash`, `quota_mib`, `tiers`), `selector` (`auto_failover`, live switching), multi-hop `chain`, and **1-Click Cloudflare WARP / WARP+** with Anycast endpoint rotation. |
| **Protocols, Routing & Automation** | **TewFai Multi-Carrier** (`quic`/`tcp`/`http`, `salamander`/`gecko`, `xhttp`, `desync`, `sni_pool`, `server_ports`, `handover`), VLESS/REALITY, VMess, Trojan, Hysteria/Hy2, TUIC, AnyTLS, Naive, ShadowTLS, WireGuard/AWG (Port Hopping, automatic free `wg_client_ip` allocation), MASQUE (`keep_alive_period: 20s`, `idle_timeout: 50s`), FPTN, TrustTunnel, OpenConnect, Mieru, Snell, MTProto (native **`Telegram MTProxy Fake-TLS`** `mode: "telegram"` / `ee...` + `mtproto`/`mtproxy` tunnels + 1-click **`Telegram WebSocket (KWS)`**), WDTT, Sudoku, Cloudflared, SSH, Tor, Bridge, Desync; country groups with zero-reload metadata edits & batch country actions; `.trs` lists, `time_window`, `udp_nat_mode`, `smart_queue`, SNI scanner, Auto-Healer, Unlock Probe, Cloudflare DNS Failover, Zero-Traffic Watchdog, and Smart Relay Failover. |
| **Tachyon DNS v2 / GeoHide & SNI Proxy** | Built-in pure-Rust DNS server (UDP/TCP `:53` with automatic `systemd-resolved` fallback), DoH (RFC 8484 `/dns-query`), DoT (`:853`), and transparent SNI proxy (`:443` / `:80`) over `direct` or `socks5` (including Child SOCKS5 bridge egress) for PS5, Xbox, Nintendo Switch, SmartTVs, desktops, and routers. 6 curated presets, built-in AdBlock, Open Resolver / Open Proxy protection (`allow_public=false`, `/dns-bind/<token>` DDNS link), live query log, and a 4-step Setup Wizard. |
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
| **Unified Setup Wizard (Step 0: Mode)** | **Unified Wizard Step 5 (Dry-Run & Vault)** |
| ![Unified Setup Wizard Step 0](docs/images/ui/en/ui-18-unified-wizard-step0.png) | ![Unified Setup Wizard Step 5](docs/images/ui/en/ui-23-unified-wizard-step5.png) |
| **Dynamic Access Groups (`Squads`)** | **1-Click Cloudflare WARP / WARP+** |
| ![Squads Modal](docs/images/ui/en/ui-24-squads-modal.png) | ![1-Click WARP Manager](docs/images/ui/en/ui-26-warp-manager-modal.png) |
| **RRD Analytics (`24h..90d`) & VPS Billing** | **Native Telegram MTProxy (Fake-TLS)** |
| ![RRD Analytics & Host Bandwidth Guard](docs/images/ui/en/ui-28-webhooks-billing-analytics.png) | ![Telegram MTProxy Fake-TLS](docs/images/protocols/en/proto-15-mtproto.png) |

---

## Documentation Index (`v0.6.2`)

0. [Complete End-to-End Guide: From Fresh Server to Production](docs/en/00-complete-guide.md)
1. [Installation, Container Build, Source Build, Sign-In & CLI](docs/en/01-installation-and-cli.md)
2. [Public Website, Dual HTTP+HTTPS, Domain Profiles, ACME & Self-Audit](docs/en/02-stealth-web-domain-tls.md)
3. [Subscriptions, Web Portal, Vouchers & Tachyon Covert Knock](docs/en/03-subscriptions-and-covert-knock.md)
4. [Balancers (12 `urltest` Modes, Dynamic `@all`/`@country`/`@proto`/`@node`), `chain` & Routing](docs/en/04-balancers-chain-and-routes.md)
5. [Protocols, Multi-Node Clusters, Cascades & Telegram Bot](docs/en/05-protocols-nodes-and-tgbot.md)
6. [Core Diagnostics, Privacy Mask (`Alt+P`) & REST API Reference](docs/en/06-diagnostics-privacy-and-api.md)
7. [Full Step-by-Step Guide: Panel Setup, Personal Cluster & Unified Subscription](docs/en/07-full-setup-and-cluster-guide.md)
8. [Self-Hosted Tachyon DNS / GeoHide, SNI Proxy, DoH/DoT & Setup Wizard](docs/en/08-smartdns-geohide-guide.md)
9. [Tachyon Protocol Encyclopedia: From Flagship TewFai to WireGuard, QUIC & Utility Transports](docs/en/09-protocols-encyclopedia.md)
10. [Tachyon 2.0 Router Subscription Guide: Country Groups, Balancers & Native JSON](docs/en/10-tachyon-router-subscription-guide.md)
11. [Complete UI Reference: Every Tab, Modal, Control & Button](docs/en/11-ui-every-tab-and-button-guide.md)
12. [Unified Setup Wizard (All Modes, Stealth Site, Balancers, Credentials Vault) & `v0.5.0` Modules](docs/en/12-unified-setup-wizard-and-v050.md)
13. [27-Protocol & Transport Reference Catalog (`01..27`)](docs/en/protocols/README.md)

---

## Community, Ecosystem & Support

- **Telegram Channel:** [`@tachyon_proxy`](https://t.me/tachyon_proxy)
- **GitHub Profile:** [`@Dushnilin`](https://github.com/Dushnilin)

### Tachyon Ecosystem Repositories

| Repository | Purpose |
| :--- | :--- |
| [tachyon-core](https://github.com/Dushnilin/tachyon-core) | Pure-Rust routing engine, protocol stack (`TewFai`, VLESS REALITY, Hysteria2, TUIC, AmneziaWG), and balancers |
| [tachyon-ui](https://github.com/Dushnilin/tachyon-ui) | Control panel, documentation, installer, and `Master ↔ Child` cluster management |
| [tachyon-lists](https://github.com/Dushnilin/tachyon-lists) | Curated `.trs` routing lists for domains, subnets, services, and selective delivery |
| [tachyon-installer](https://github.com/Dushnilin/tachyon-installer) | Automated deployment scripts for Linux servers and routers |
| [tachyon (OpenWrt)](https://github.com/Dushnilin/tachyon) | Low-RAM OpenWrt router client and firmware with transparent `nftables`/PBR routing |
| [tachyon-desync](https://github.com/Dushnilin/tachyon-desync) | Low-level packet desynchronization and DPI circumvention tool for Windows and Linux |

### Support Development

| Method | Link or Address |
| :--- | :--- |
| **Boosty (Subscription & Donations)** | https://boosty.to/tachyon |
| **SBP (Ozon Bank)** | https://finance.ozon.ru/apps/sbp/ozonbankpay/019af2ed-d158-77a9-a698-2805a5e61be5 |
| **RU Cards & SBP (CloudTips)** | https://pay.cloudtips.ru/p/449c5ef9 |
| **Bitcoin (BTC)** | `bc1q9ehdv7y9g948jejyflkq7xmau3tytgunxgh35h` |
| **Ethereum (ETH / ERC-20)** | `0x6CB7a4547eD62EF64990D5C6B5D9fdA58EB223E6` |
| **TON (The Open Network)** | `UQDPhLRjMz5KltDLACAT3YXXHDVEtIDOHky2i33ZIOtsMEoR` |
| **Solana (SOL)** | `3csTGaNeU9KjhCKHEKAU3XLS5UfVjEeBVhXihpsETZwh` |
