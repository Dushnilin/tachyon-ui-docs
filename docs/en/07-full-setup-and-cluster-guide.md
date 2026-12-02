# 7. Full Step-by-Step Guide: From Fresh Server to Multi-Node Unified Subscription

[Back to Index](../../README.md) | [Chapter 6 — Diagnostics & API](06-diagnostics-privacy-and-api.md) | [UI Tab & Button Reference](11-ui-every-tab-and-button-guide.md) | [Protocol Guides Catalog](protocols/README.md) | [Русский](../ru/07-full-setup-and-cluster-guide.md) | [Next: Chapter 8 — SmartDNS / GeoHide](08-smartdns-geohide-guide.md)

This is a complete A-to-Z walkthrough for **`tachyon-ui v0.4.23`** + **`tachyon-core 0.7.0-rc.1`**: how to set up your primary server (`Master`) with the **Setup Wizard** and **`tachyon-panel ctl`** CLI, enable end-to-end **Dual-Stack IPv6 (`::`)**, configure stealth cover (`SiteEngine` / **Decoy Reverse Proxy**) and `Unified 443 Front`, provision or connect Child nodes with **instant auto-sync** and **Offline-First Delta Sync**, deliver unified or **Child-Only** subscriptions with multi-format path suffixes, **Bulk Create** & CSV/JSON migration, **Multi-Domain Profiles (`SubOnly`, CDN IP Pool, ECH, Split xHTTP)**, **RBAC & Scoped API Keys (`tyk_*`)**, and troubleshoot empty subscriptions or IPv6 issues.

---

## 1. Architecture & Operating Modes (What Works Without an Access Grant)

```text
                       ┌───────────────────────────────────────────┐
                       │         Client (Happ / v2RayTun /         │
                       │      Hiddify / Mihomo / OpenWrt etc.)     │
                       └─────────────────────┬─────────────────────┘
                                             │
            1) Fetches unified subscription  │  2) Connects directly to
               from Master                   │     Master and Child 1..N
               (/sub/<id>/auto|clash|raw)    │     (IPv4, [IPv6], or CDN/ECH)
                                             ▼
┌────────────────────────────────────┐               ┌───────────────────────────────────┐
│        Primary Server (Master)     │  Master→Child │     Personal Server 1 (Child DE)  │
│          tachyon-ui v0.4.23        ├──────────────►│         tachyon-ui v0.4.23        │
│                                    │  REST API     │                                   │
│ • Stores subscriptions (#subs)     │ /proxy/* +    │ • Managed inside 1 Master tab     │
│ • Instantly syncs clients +        │ Bearer Token  │ • Receives clients + sub_configs  │
│   sub_configs (HWID/IP limits)     │ + Delta Sync  │   (synced_from_master)            │
│ • Can build relays (Outbounds)     ├───────┐       │ • Reports traffic telemetry       │
└────────────────────────────────────┘       │       └───────────────────────────────────┘
                                             │
                                             │       ┌───────────────────────────────────┐
                                             └──────►│     Personal Server 2 (Child FI)  │
                                                     │         tachyon-ui v0.4.23        │
                                                     │ • IPv4 / IPv6: https://[...]:2053 │
                                                     │ • Or acts as relay / hybrid       │
                                                     └───────────────────────────────────┘
```

Before starting, distinguish between **two scenarios**:
1. **Managing your own `tachyon-ui` servers** — 100% available in **base mode without an access grant**.
2. **Importing and reselling third-party subscriptions** — requires a host-bound access grant configured under **Settings → Access Grant** (contact the developer directly to obtain one).

| UI Location | Mode / Action | Purpose | Access Grant Required? |
| :--- | :--- | :--- | :--- |
| **Nodes → Add Location** | `managed_tachyon_node` (**Personal Managed Node `Master → Child API`**) | Full control over your own `tachyon-ui` servers: edit child inbounds directly in Master's **Inbounds** tab, include/exclude servers per subscription, instant client/`sub_configs` sync, Offline-First Delta Sync, export inbounds to **Outbounds** | **No** (always available) |
| **Nodes → Add Location** | `tachyon_node` (**Remote Tachyon-UI Subscription**) | Read-only import of nodes from a specific subscription on another `tachyon-ui` server (accepts base panel URL + `remote_sub_id`, or a full `/sub/<id>` URL) | **No** (reseller cascade disabled) |
| **Nodes → Add Location** | `sub_url` (**External Subscription URL**) | External provider subscription URL with client header emulation (`User-Agent`, `x-hwid`, OS, model) | **Yes** |
| **Nodes → Add Location** | `manual_uris` (**Batch URI List**) | Manual import of arbitrary `vless://`, `hy2://`, `tuic://` URI lists | **Yes** |
| **Nodes → Re-wrap Subscription (Reselling)** | Cascade Reseller Wizard (`#modal-cascade`) | Pulls a third-party subscription and re-wraps it behind your own inbound protocol | **Yes** |
| **Subscriptions → Import External** | Import external link / URI into a subscription | Aggregates third-party URIs directly inside a subscription | **Yes** |

---

## 2. Step 1 — Preparing the Primary Server (`Master`)

### 2.1. Installation, Setup Wizard & Initial Login

On a clean VPS (Ubuntu / Debian / RHEL / Alpine Linux), run the one-command installer:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/Dushnilin/tachyon-ui/main/install.sh)
```

The script installs `/opt/tachyon-ui/tachyon-ui`, the `tachyon-ui.service` systemd unit, and `/usr/local/bin/tachyon-panel`, opens the panel port in the firewall (IPv4 and IPv6), and prints the login URL (auto-wrapping IPv6 hosts in `[...]`) and temporary admin password. Readiness checks probe `127.0.0.1` and fall back to `[::1]`.

Starting in `v0.4.23`, your very first login opens the guided **Setup Wizard** (`POST /api/setup/complete`):
1. **Change the admin password** and choose the UI language (**`RU` / `EN`**).
2. **Choose panel role (`panel_role`):** **`Master`** (primary subscription/cluster controller) or **`Child`** (cluster worker node).
3. **Set `public_host`:** your domain, IPv4, or IPv6 address used when generating subscription URLs and client URIs.

> Existing servers upgraded to `v0.4.23` automatically migrate `setup_completed = true` on startup so live installations are never interrupted by the wizard.

After completing the wizard, review **Settings**:
- Set a hidden `web_base_path` (e.g., `/adm-9x4k/`) so the admin panel is not exposed on `/`.
- Verify **Automated Firewall Management (`auto_firewall_enabled`)** is enabled (`UFW` / `firewalld` / `iptables` / `ip6tables`).
- Confirm on **Dashboard** that `tachyon-core` (`0.7.0-rc.1`) is **Running**.

### 2.2. Server CLI (`tachyon-panel ctl`)

Use the built-in server CLI (`tachyon-ui ctl`, wrapped by `/usr/local/bin/tachyon-panel`) over SSH for routine operations without manual JSON edits:

```bash
# Panel summary: role, TLS mode, listen_addr, public_host, URL, inbounds/subs/operators/nodes
tachyon-panel ctl status     # or: tachyon-panel status

# Print effective panel URL (handles [IPv6], HTTPS/port, web_base_path, and curl -6 fallback)
tachyon-panel url            # or: tachyon-panel ctl url

# Reset admin or RBAC operator password
tachyon-panel ctl reset-pass --user admin --pass 'NewStrongPass!2026'

# List configured RBAC operators and roles
tachyon-panel operators      # or: tachyon-panel ctl operators

# Full node backup & restore (.tar.gz / .tybk; ctl stops and restarts tachyon-ui cleanly)
tachyon-panel ctl backup /root/tachyon-backup.tar.gz
tachyon-panel ctl restore /root/tachyon-backup.tar.gz

# Interactive control menu
tachyon-panel menu
```

### 2.3. Enabling Dual-Stack IPv6 (`listen_addr = "::"`)

To accept both **IPv4** and **IPv6** traffic on the panel, `/sub/<id>` endpoints, and `tachyon-core` inbounds:

1. **Fresh installs on IPv6 hosts (`--reset-creds` / `--init-child`):** when `public_host` is an IPv6 address, `tachyon-ui` automatically sets both `settings.listen_addr` and default inbounds to `"::"`.
2. **Existing servers:**
   - Set **Panel Listen Address (`listen_addr`) = `::`** in **Settings**, switch inbounds to `:: (All IPv4 + IPv6)`, and run **Apply Core**.
   - Restart the panel service so the primary listener rebinds to `[::]:2053`: `systemctl restart tachyon-ui`.
3. **Verify kernel dual-stack, firewall, and sockets:**
   ```bash
   sysctl net.ipv6.bindv6only net.ipv6.conf.all.disable_ipv6   # both should be 0
   ufw allow 2053/tcp && ufw allow 8441/tcp                    # or ip6tables
   ss -tlnp | grep -E ':(2053|8441) '                          # expected: *:2053 / [::]:2053
   curl -sk -g -I "https://[::1]:2053/api/status"              # always pass -g for [...]
   ```

> [!TIP]
> As of `v0.4.23`, both `resolve_subscription_url` and the UI `getSubPublicOrigin` helper properly bracket bare IPv6 `public_host`/`tls_domain` values (`https://[2001:db8::1]:2053/sub/<id>`) without misinterpreting IPv6 colons as a port separator, and URI/outbound builders ignore `[::]`, `::1`, and `[::1]` when resolving public endpoints.

### 2.4. Base Inbounds on `Master` & the `NaiveProxy` / `MASQUE` TLS Rule

![Inbounds List on Master](../images/en/04-inbounds-list.png)

> [!IMPORTANT]
> **TLS Certificate Rule for `NaiveProxy HTTP/3 QUIC`, `MASQUE HTTP/3`, and `Trojan TLS`:**
> These protocols require a **bound domain and trusted TLS certificate (Let's Encrypt)** matching the client's SNI.
> - On a **bare-IP server with no domain** (or before issuing a certificate), disable or delete `NaiveProxy HTTP/3 QUIC` and `MASQUE HTTP/3` and use `VLESS + REALITY`, `TewfAI`, `Hysteria2`, `TUIC`, `ShadowTLS v3`, or `WireGuard / AmneziaWG` instead.

Assign a 2-letter ISO country code (`DE`, `FI`, `NL`, etc.) to each inbound so nodes display country flags and join per-country balancers automatically.

### 2.5. Stealth Cover (`SiteEngine`, `Decoy Reverse Proxy`), Domain, TLS & `Unified 443 Front`

If your `Master` has a domain (`A` / `AAAA` DNS record pointing to the VPS):
1. Open **Setup Wizard → SiteEngine** (see [Chapter 2](02-stealth-web-domain-tls.md)) to pick a multi-page cover site or upload a `.zip` bundle (`<= 15 MB`).
   - Optionally configure **Decoy Reverse Proxy (`decoy_upstream`)** in **Settings** (`PUT /api/settings`) to proxy unmatched HTTP requests transparently to a real external cover website instead of serving a static 404.
2. Open **Setup Wizard → Domain & TLS**, issue a Let's Encrypt certificate (`HTTP-01` or `Cloudflare DNS-01`), choose **`dual_single_port`**, **`unified_443_front`** (NGINX + Core on `:443` TCP/UDP with `ssl_preread` and loopback UDP masquerade `:18080`), or **`unified_443_native`**, and click **Apply to NGINX**.

> [!NOTE]
> Under **`unified_443_front`**, `REALITY` stream forwarding does not inject `proxy_protocol`, so L7 requests proxied via NGINX `:443` arrive at the panel from `127.0.0.1`. Use the direct panel port (`:2053`) when binding client external IPs via SmartDNS `/dns-bind/<token>`.

---

## 3. Step 2 — Adding Child Servers via the 4-Step Cluster Wizard

![4-Step Cluster Wizard — Step 1 Scenario Selection](../images/ui/en/ui-11-cluster-wizard-step1.png)

Open **Nodes (`#nodes`) → Cluster Wizard** (or **Dashboard → Cluster Wizard / SSH**, or `+ Cluster Wizard...` in the topbar switcher).

### Flow A (Recommended): Provision a Fresh VPS Over SSH

![Cluster Wizard — Flow A: SSH Auto-Provisioning](../images/ui/en/ui-12-cluster-wizard-ssh.png)

1. Select **New Clean VPS over SSH**.
2. Enter **VPS IP (IPv4 / IPv6) or Domain**, SSH credentials (held strictly in memory), **Child Panel Port** (`2053`), **Country**, **Cluster Role** (`direct`, `hybrid`, or `relay`), **Starter Inbound** (`vless_reality`, `vless_xhttp_reality`, `tewfai`, `hysteria2`, `tuic`), and toggle **Dual-Stack IPv6 (`::`)** (auto-enabled when an IPv6 address is entered).
3. Click **Install & Connect →** (`POST /api/cluster/ssh-provision/start`). Once finished, `Master` automatically syncs existing Master subscription clients onto the new Child node.

### Flow B: Connect an Existing Tachyon-UI Server (IPv4, `[IPv6]`, or Domain)

![Cluster Wizard — Flow B: Connect Existing Tachyon-UI Node](../images/ui/en/ui-13-cluster-wizard-existing.png)

1. On the Child server, copy the panel URL and `node_api_token` from **Cluster Wizard → Make Panel Child** (or **Settings → Cluster API Token**).
2. On `Master`, open **Existing Tachyon-UI**:
   - **Child Panel URL:** e.g. `https://198.51.100.20:2053`, **`https://[2001:db8::1]:2053`**, or `https://nl.example.com:2053/adm-9x4k` (base panel URL only — never `/sub/...`).
   - Enable **Trust self-signed TLS (`tls_insecure`)** or paste a 64-hex **`tls_cert_sha256`** pin.
3. Click **Test Connection** (`POST /api/cluster/probe`) → **Connect Server →** (`POST /api/nodes`).

### IPv6 Child Node Checklist

1. On the **Child** VPS: verify global IPv6 routing (`ip -6 addr show scope global`, `ip -6 route`), set `listen_addr = "::"`, set `public_host` to the Child's IPv6 if no domain is bound, and allow TCP/UDP ports in `ufw` / `ip6tables`.
2. From **`Master`**, verify reachability (note the `-g` flag for brackets):
   ```bash
   curl -gkI https://[2001:db8::1]:2053/api/status
   ```
3. On **`Master`**, enter `https://[2001:db8::1]:2053`, keep `tls_insecure = true` (or set `tls_cert_sha256`), and choose role **`direct`** or **`hybrid`** so its nodes export into subscriptions.

---

## 4. Step 3 — Manual Node Setup, Instant Auto-Sync & Offline-First Delta Sync

![Multi-Node Cluster Table](../images/en/22-nodes-cluster.png)

- **Recommended (`managed_tachyon_node`):** full `Master ↔ Child` management without an access grant.
- **Read-only (`tachyon_node`):** pulls an existing subscription from another `tachyon-ui` host without unified management or quota aggregation.

### Instant Auto-Sync & Offline-First Delta Sync (`v0.4.23`)

- **Zero-wait auto-sync:** `Master` immediately pushes clients and refreshes `cached_remote_inbounds` right after:
  1. SSH provisioning finishes;
  2. An online `direct`/`hybrid` node is added or saved (`POST /api/nodes`, `PUT /api/nodes/:id`);
  3. Any inbound is created or updated on a Child via Master's proxy (`POST`/`PUT /api/nodes/:id/proxy/inbounds*`, including `quick-preset`).
- **Offline-First Delta Sync:** if a Child node is temporarily unreachable, `Master` sets `pending_sync = true`, increments `pending_delta_count`, records `offline_since` and a redacted `last_sync_error`, and increments `last_sync_seq` on recovery. The **Nodes (`#nodes`)** tab displays a live **Cluster Health** banner (`total`, `online`, `offline`, `pending_deltas`, also exposed via `GET /api/status` under `cluster_health`) plus a **`Sync Delta`** button on each node row.

---

## 5. Step 4 — Managing Child Servers Inside One Browser Tab

![Blue Child Context Banner and Persistent Topbar Switcher](../images/ui/en/ui-14-child-context-banner.png)

Click **Manage** on any `managed_tachyon_node` row or select it from `#topbar-node-switch`. The blue **Child Context Banner** routes **Dashboard**, **Inbounds**, **Outbounds**, **Routes**, **SmartDNS**, and **Settings** through `/api/nodes/:id/proxy/*` on that Child, while **Subs**, **Nodes**, and **Bot & Billing** display a blue `Master` badge.

---

## 6. Step 5 — Unified Subscriptions, Child-Only Mode, Multi-Format Suffixes & Bulk Tools

![Subscriptions List with Live Online Counters](../images/en/10-subscriptions-list.png)

### 6.1. Creating Subscriptions & Child-Only Mode

1. Open **Subscriptions (`#subs`) → Create Subscription** (or **Edit**).
2. Configure `sub_id`, `client_name`, traffic quota/reset strategy, expiry / **Start on First Use**, and split **Device Limit (HWID)** + **Unique IP Limit (`ip_limit`)**.

![Subscription Modal — Split HWID & IP Limits](../images/en/13-sub-modal-devices-limits.png)

![Subscription Modal — Selecting Local Inbounds & Cluster Nodes](../images/en/11-sub-modal-nodes.png)

3. **Child-Only Mode:** uncheck all local `Master` inbounds (`inbound_ids: []`) while keeping one or more `direct`/`hybrid` Child nodes selected. `Master` retains the client's UUID/password in `SubscriptionConfig`, syncs them to the Child servers, and serves `200 OK` subscriptions with Child nodes only.

### 6.2. Multi-Format Path Suffixes, Portal Language & Inspection Tools

Standard URL: `https://<domain-or-[IPv6]-or-IP>:<port>/sub/<sub_id>`

In addition to `?format=...`, `?country=DE,NL`, `?mode=...`, and `?lang=ru|en`, `v0.4.23` supports clean **path suffixes**:
- `/sub/<id>/auto` — User-Agent/Accept auto-detection
- `/sub/<id>/clash` — Clash Meta / Mihomo YAML
- `/sub/<id>/singbox` — Sing-box / `tachyon-core` JSON
- `/sub/<id>/wg` & `/sub/<id>/wireguard` — WireGuard / AmneziaWG `.conf`
- `/sub/<id>/raw` — Plaintext URI list
- `/sub/<id>/openwrt` — OpenWrt router JSON

Use **Preview**, **URI Inspector**, **Headers** (Header Inspector), and **Core Config Diff** directly from the UI to verify every generated endpoint and header before distributing links.

### 6.3. Bulk Create, Pagination & CSV/JSON Migration

- **Pagination (`50 | 100 | All`)** on both `#subs` and `#inbounds`, backed by compact JSON storage on large stores.
- **Bulk Create (`POST /api/subs/bulk-create`):** creates up to **1000** subscriptions at once with inbound selection and an `N × M <= 10,000` entry safety guard.
- **Bulk Actions (`POST /api/subs/bulk-action`):** Shift-select checkboxes to batch `toggle`, `extend`, or `delete`.
- **CSV / JSON Import (`POST /api/subs/import`):** migrate existing subscribers with a non-destructive **`Dry Run`** preview (`dry_run: true`).

---

## 7. Step 6 — Relays, Cascades & `cluster-link-*` Service Tunnels

![Outbounds Pool & Latency Matrix](../images/en/08-outbounds-pool.png)

![Node Drawer & Cascade Controls](../images/en/23-node-drawer-cascade.png)

Export any Child inbound as a `Master` outbound via **`⇄ Outbound`** in `#inbounds`, **From Personal Node** in `#outbounds`, or `auto_export_outbounds` on **`relay` / `hybrid`** nodes. `Master` creates a protected `cluster-link-<master_id>` client on the Child (badged `Master → Child · ∞`, excluded from normal user syncs and device caps) and auto-syncs port/SNI changes.

---

## 8. Multi-Domain Profiles (`DomainRole`), `SubOnly`, CDN IP Pool, ECH & Split xHTTP

Manage named domain profiles via `GET/POST /api/domains` and `PUT/DELETE /api/domains/:id`:
- **`Direct`**, **`Cdn`**, **`CdnIpPool`** (expands a single inbound across clean Anycast/CDN IPs with latency/TLS probing via `POST /api/domains/:id/probe-cdn`), **`Worker`**, **`Relay`**.
- **`SubOnly`**: dedicated subscription-only domains forced into local TLS termination (never conflicting with `REALITY` passthrough) where `/`, `/login`, `/redeem`, and `/api/*` strictly return `404` while `/sub/*`, `/static/feed/*`, and Covert Knock routes remain active.
- **ECH & Split xHTTP:** enables `ech=1` / `tls.ech.enabled: true` and `extra={"downloadSettings":...}` / `transport.downloadSettings`.

---

## 9. RBAC (Operators & Resellers), Quotas, Scoped API Keys (`tyk_*`) & OpenAPI 3.1.0

1. **Roles (`/api/operators`, `tachyon-panel ctl operators`):** `Owner` (full admin), `Operator` (managed panel operator), and `Reseller` (isolated to own `owner_id` subscriptions, `allowed_inbounds`, `allowed_nodes`, and subscription/traffic quotas enforced every 60 seconds).
2. **Scoped API Keys (`/api/api-keys`):** `tyk_*` tokens stored as SHA-256 hashes with **`read_only`**, **`billing`**, or **`admin`** scopes (`X-API-Key: tyk_...` or `Authorization: Bearer tyk_...`).
3. **OpenAPI 3.1.0 Spec:** served at **`GET /api/openapi.json`**.

---

## 10. Maintenance, Pre-Flight Core Validation & Snapshots

![Core & Panel Update Center Modal](../images/ui/en/ui-04-core-update-modal.png)

Keep both `Master` and `Child` on **`tachyon-ui v0.4.23`** + **`tachyon-core 0.7.0-rc.1`**:
- Create checkpoints before changes via **Tools → Snapshots** or `tachyon-panel ctl backup`.
- On core apply/reload, `tachyon-ui` hashes `tachyon-core-config.json` with SHA-256 to skip redundant restarts and runs **pre-flight `tachyon-core check -c <tmp>`** before restarting the live core process.

---

## 11. Troubleshooting: Why Is a Node Subscription Empty or Returning 404?

### Empty / 404 Node Subscription Checklist

1. **Node role is `relay`:** `relay` nodes are gateway-only and are intentionally excluded from user subscriptions. Switch the node role to **`direct`** or **`hybrid`**.
2. **`managed_nodes_explicit` excludes the node:** Open **Subscriptions → Edit → Nodes & Locations** and check both local inbounds and the target **Personal Cluster Nodes**.
3. **Testing with bare `curl` while `sub_block_scanners` is enabled:** Scanner protection returns `404` for default `curl`/`wget` User-Agents. Always test with a supported client `User-Agent` and `-g` for IPv6:
   ```bash
   curl -sk -g -A "Happ/4.7.2" "https://[2001:db8::1]:2053/sub/<sub_id>?format=raw"
   ```
4. **Device limit (`device_limit`, e.g. `3/3`) or traffic/expiry exhausted:** Requests from an unregistered `x-hwid` / IP receive a single diagnostic dummy URI explaining the limit instead of server nodes. Clear old device slots in the subscription portal or **Devices & Limits**.
5. **Querying `/sub/<id>` directly on a `Child` node:** Master-synced subscriptions (`synced_from_master = true`) are intentionally disabled on `Child` (`404`) — always give users the `Master` (or `SubOnly`) URL.
6. **IPv6 misconfiguration:**
   - Panel/core bound to `0.0.0.0` instead of `"::"` (set `listen_addr = "::"` and restart `tachyon-ui`).
   - Node URL missing brackets (`https://[2001:db8::1]:2053`), `tls_insecure` disabled on self-signed HTTPS, `ip6tables`/`ufw` blocking the port, or missing IPv6 route between `Master` and `Child`.
7. **Child has zero enabled non-loopback inbounds or pending sync:** Switch into **Manage** on the Child, confirm active inbounds listen on `0.0.0.0` or `::`, and click **`Sync` / `Sync Delta`**.

### Other Common Errors

| Symptom / Error | Cause | Fix |
| :--- | :--- | :--- |
| Access Grant prompt when adding your own server | Selected `sub_url` / `manual_uris` / Reselling, or entered `/sub/...` in `managed_tachyon_node` | Use **Cluster Wizard** or `managed_tachyon_node` / `tachyon_node` with base panel URL; hard-refresh browser (`Ctrl+F5`). |
| `Cannot add node to itself (matching instance_id)` | Adding `Master` itself or cloned `tachyon-ui.json` | Do not add `Master` to `#nodes`; remove `instance_id` on cloned Child and restart `tachyon-ui`. |
| `HTTP 401` / `HTTP 403` on cluster probe | Wrong `node_api_token` or missing `web_base_path` | Re-copy `node_api_token` from Child **Settings → Cluster API** and append Child `web_base_path` if configured. |
| `NaiveProxy` / `MASQUE` cert error on bare-IP VPS | Domain + trusted CA cert required | Disable `NaiveProxy`/`MASQUE` on bare-IP hosts or bind a domain with Let's Encrypt. |
| Admin panel returns `404` on a `SubOnly` domain | Intended `SubOnly` isolation | Use the main panel domain or IP:port for admin login; `SubOnly` serves subscription routes only. |

---

## 12. Final Readiness Checklist

1. `Master` and all `Child` nodes run `tachyon-ui v0.4.23` + `tachyon-core 0.7.0-rc.1`, with `listen_addr = "::"` and IPv6 firewall rules open where IPv6 is used.
2. With a domain: `SiteEngine` (or `decoy_upstream`), Let's Encrypt TLS, `Unified 443 Front`, and any `SubOnly` / CDN profiles are configured; on bare-IP servers `NaiveProxy` and `MASQUE` are disabled.
3. All personal Child servers show **Online** (`pending_deltas = 0`), use `direct`/`hybrid` (or `relay` for gateways), and can be administered via **Manage**.
4. Subscriptions select the desired `Master` inbounds and/or Child nodes (including `Child-Only`), enforce split `device_limit` / `ip_limit`, and pass **Preview**, **URI Inspector**, and `curl -sk -g -A "Happ/4.7.2"`.
5. A backup (`tachyon-panel ctl backup`) is stored off-server and any operator/billing integrations use RBAC roles and `tyk_*` keys.

---

[Previous: Chapter 6 — Core Diagnostics, Privacy Mask (`Alt+P`) & REST API Reference](06-diagnostics-privacy-and-api.md) | [UI Tab & Button Reference](11-ui-every-tab-and-button-guide.md) | [Protocol Guides Catalog](protocols/README.md) | [Back to Index](../../README.md) | [Next: Chapter 8 — SmartDNS / GeoHide](08-smartdns-geohide-guide.md)
