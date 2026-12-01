# 15. MTProto (`tachyon-core` Tunnel / Fast `mtproxy` / Telegram WebSocket KWS)

| Parameter | Value |
| :--- | :--- |
| **Role in `tachyon-ui`** | `Inbound` + `Outbound` + 1-click **Telegram WebSocket (KWS)** setup |
| **L4 Transport** | `TCP` only (UDP is not supported). Outbound supports `""` (`mtproto`), `mtproxy`, and `telegram-ws` / `kws` (`wss://kws{dc}.web.telegram.org/apiws`) |
| **TLS / REALITY / ACME** | TLS tab is hidden for `inbound` and classic `outbound` (`none`). `telegram-ws` / `kws` outbounds automatically append `tls: { enabled: true }` |
| **Status in `tachyon-core 0.6.9`** | Full schema (`check`) and runtime (`run`) support |

---

## Purpose and How It Works in `tachyon-core`

In `tachyon-ui v0.4.15+` / `tachyon-core 0.6.9`, the **`mtproto`** protocol serves two distinct workflows:

1. **Inbound + Outbound `mtproto` / `mtproxy` (`tachyon-core ↔ tachyon-core`):**
   - A server `inbound` (`type: "mtproto"`) in `tachyon-core` acts as an **encrypted `tachyon-core ↔ tachyon-core` relay tunnel** accepting **strictly 32 hexadecimal characters** (16 bytes) in `users[].secret` (with zero `tls`, `transport`, or `mode` fields inside the core `inbound` JSON).
   - It is built for core-to-core tunneling (or `Tachyon 2.0` router nodes in `Standard (mtproto)` or `Fast (mtproxy)` mode), **not** for pasting a `tg://proxy` link directly into a standalone Telegram messenger app.
2. **Native Unblocking for Standard Telegram Apps: `Telegram WebSocket (KWS)` (`telegram-ws` / `kws`):**
   - An `outbound` with `type: "mtproto"` and `"mode": "telegram-ws"` (or `"kws"` alias) acts as a transparent bridge for **standard Telegram apps** (on client `tachyon-core`, routers, or VPS egress cascades)—**no proxy settings are needed inside Telegram itself**.
   - The core intercepts outbound Telegram DC traffic (`DC1..DC5` CIDRs and Telegram domains), parses the `obfuscated2` target DC header, and tunnels traffic over `wss://kws{dc}[-1].web.telegram.org/apiws` with automatic direct TCP fallback.

> [!IMPORTANT]
> **Key `tachyon-core 0.6.9` invariants:**
> - **`inbound` JSON:** only accepts `listen`, `listen_port`, and `users: [{ "secret": "<32 hex>" }]` (plus optional listener sniffing fields). `transport`, `mode`, and `tls` are **not** valid on `inbounds[]`.
> - **`outbound` JSON in `telegram-ws` / `kws` mode:** `server`, `server_port`, and `secret` are **optional**—only `type`, `tag`, `mode`, and `tls: { "enabled": true }` (auto-injected by the panel) are required.
> - If you paste an `ee...` or `dd...` FakeTLS secret in UI inputs or external URIs, `tachyon-ui` automatically extracts the 32 raw hex characters when generating core JSON.

---

## Panel Form Screenshot

![MTProto protocol configuration form in tachyon-ui](../../images/protocols/en/proto-15-mtproto.png)

---

## Step-by-Step Setup in `tachyon-ui`

### Option A (Recommended for Regular Telegram Apps): 1-Click `Telegram WebSocket (KWS)`

1. Click **`Telegram WebSocket (KWS)`** on the **Dashboard** quick actions, in **Outbounds (`#outbounds`)**, or from the Command Palette (`Ctrl+K`).
2. The panel calls `POST /api/core/telegram-ws-setup` and provisions:
   - Outbound `telegram-ws` (`type: "mtproto"`, `mode: "telegram-ws"`, `tls: { enabled: true }`);
   - **2 separate route rules** inserted before `final`:
     1. `ip_cidr` matching Telegram data center ranges (`DC1..DC5`) → `telegram-ws`;
     2. `domain_suffix` matching Telegram domains (`telegram.org`, `t.me`, `tdesktop.com`, `telegram.me`, `telesco.pe`) → `telegram-ws`.
3. Click **`Apply`** so `tachyon-core` activates the route.
4. To automatically inject this KWS bridge into client `sing-box` / `tachyon` profiles exported via `GET /sub/{sub_id}?format=singbox` (so end-user Telegram Desktop/Mobile traffic goes over KWS as well), enable **`Telegram WebSocket (KWS) in Client Profiles`** (`sub_client_telegram_ws`) under **Settings → Default Subscription Profile**.

### Option B: `tachyon-core ↔ tachyon-core` Tunneling

#### Configuring an Inbound

1. Open **Inbounds → Add** and select the **`mtproto`** protocol.
2. Pick a built-in preset:
   - **`MTProto Standard`** — TCP port `8467`, `Standard (mtproto)` mode.
   - **`MTProto Fast (mtproxy)`** — TCP port `8467`, `Fast (mtproxy)` mode for low-overhead core-to-core relaying.
3. Generate or paste a 32-hex secret (`ee...`/`dd...` strings are normalized to 32 hex in core config).
4. Save and apply the configuration.

#### Configuring an Outbound

1. Go to **Outbounds → Add** and choose **`mtproto`**.
2. Select **`mode`**:
   - **`Standard (mtproto)`** or **`Fast (mtproxy)`**: provide the remote `tachyon-core` inbound **Server**, **Port**, and **Secret** (32 hex).
   - **`Telegram WebSocket (telegram-ws)`** / **`kws`**: leave **Server**, **Port**, and **Secret** blank if desired—the panel automatically appends `tls: { "enabled": true }` and forwards matched Telegram app traffic to `wss://kws{dc}.web.telegram.org/apiws`.

---

## Field, Toggle, and Parameter Reference

### Inbound

| Panel Field | `tachyon-core` JSON Key | Allowed Values / Default | Purpose |
| :--- | :--- | :--- | :--- |
| **Listen Address** (`inb-listen`) | `listen` | IPv4/IPv6; default `0.0.0.0` (or `::`) | Network interface listening for TCP |
| **Port** (`inb-port`) | `listen_port` | `1..65535`; preset `8467` | Inbound TCP port for the `tachyon-core` tunnel |
| **MTProto Secret** (`inb-mtp-secret`) | `users[].secret` | Strictly 32 hex characters (`[0-9a-f]{32}`) | Access secret; `ee`/`dd` prefixes and suffixes are automatically stripped to 32 hex when writing the core config |
| **Export Mode** (`inb-mtp-mode`) | *(client export only)* `""`, `mtproxy`, `telegram-ws`, `kws` | Default `""` (`Standard`) | Sets the `mode` injected when exporting this node to client JSON (`sing-box` / `tachyon`) |

### Outbound

| Panel Field | `tachyon-core` JSON Key | Allowed Values / Default | Purpose |
| :--- | :--- | :--- | :--- |
| **MTProto Mode** (`out-mtp-mode`) | `mode` *(when non-empty)* | `""` (`mtproto`), `mtproxy`, `telegram-ws`, `kws` | Selects core-to-core tunnel (`Standard` / `Fast`) vs native Telegram WebSocket bridge (`telegram-ws` / `kws`) |
| **Server** (`out-server`) | `server` | IP or domain (required for `mtproto`/`mtproxy`; optional for `telegram-ws`/`kws`) | Remote `tachyon-core` MTProto inbound host |
| **Port** (`out-port`) | `server_port` | `1..65535` (optional for `telegram-ws`/`kws`) | Remote `tachyon-core` TCP port |
| **Secret** (`out-mtp-secret`) | `secret` | Strictly 32 hex (optional for `telegram-ws`/`kws`) | Remote server secret (`ee...`/`dd...` auto-trimmed to 32 hex) |
| **TLS** *(auto for KWS)* | `tls` | `{ "enabled": true }` (auto-added) | Automatically enabled by the panel for `telegram-ws` and `kws` modes |

---

## Networking, TLS, and Firewall

- **TLS / REALITY / ACME:** An MTProto `inbound` requires neither your own TLS certificates nor an ACME domain. Under `telegram-ws`/`kws`, outbound TLS connects directly to `kws{dc}.web.telegram.org`.
- **Firewall:** The panel opens **only `TCP`** on `listen_port` (for example, `8467/tcp`). MTProto does not use UDP.
- **Application Scope:** `telegram-ws`/`kws` matches Telegram traffic only via the `ip_cidr` (`DC1..DC5`) and `domain_suffix` rules; other apps continue using your primary VPN outbound or `direct`.

---

## Subscription Export, Import, Compatible Clients, and Valid `tachyon-core` JSON

- **Subscription Export Formats (`GET /sub/{sub_id}?format=...`):**
  - **Client JSON (`singbox` / `tachyon` / `outbounds`):** exports `type: "mtproto"` outbounds and, when `sub_client_telegram_ws` is enabled in **Settings**, automatically injects the `telegram-ws` outbound plus its 2 split route rules (`ip_cidr` + `domain_suffix`).
  - **URI (`raw` / Base64):** `tg://proxy?server=...&port=...&secret=<32hex>` or `mtproto://...`.
  - **Clash Meta YAML and SIP008:** `mtproto` nodes are cleanly **skipped** (Clash/Mihomo does not support `mtproto` outbounds natively, preventing YAML parser errors).
- **External Node URI Import:** `#outbounds` / external node parsers accept `tg://proxy?...`, `https://t.me/proxy?...`, and `mtproto://...` URIs (normalizing `ee...` secrets and `telegram-ws` mode).
- **Compatible Clients:** `tachyon-core`, `Tachyon 2.0` router builds, and via `telegram-ws` (`KWS`) any official Telegram client (Desktop, iOS, Android, macOS) with zero in-app proxy config.

### Valid `tachyon-core` JSON Example

#### Inbound (`inbounds[]`, `tachyon-core` tunnel)

```json
{
  "type": "mtproto",
  "tag": "mtproto-in-8467",
  "listen": "::",
  "listen_port": 8467,
  "users": [
    {
      "secret": "0123456789abcdef0123456789abcdef"
    }
  ]
}
```

#### Outbound (`outbounds[]`, `mtproxy` mode to remote `tachyon-core`)

```json
{
  "type": "mtproto",
  "tag": "mtproto-out-fast",
  "server": "198.51.100.10",
  "server_port": 8467,
  "secret": "0123456789abcdef0123456789abcdef",
  "mode": "mtproxy"
}
```

#### Outbound (`outbounds[]`, native `telegram-ws` / `KWS` bridge)

```json
{
  "type": "mtproto",
  "tag": "telegram-ws",
  "mode": "telegram-ws",
  "tls": {
    "enabled": true
  }
}
```

---

## Diagnostics and Common Errors

| Symptom / Error | Cause | Resolution |
| :--- | :--- | :--- |
| Standard Telegram app cannot connect to an inbound `tg://proxy` link | `mtproto` inbound in `tachyon-core` is a `tachyon-core ↔ tachyon-core` relay tunnel, not a public Telegram client proxy | Use **1-click `Telegram WebSocket (KWS)`** on Dashboard / `#outbounds` or enable **`Telegram WebSocket (KWS) in Client Profiles`** in `#settings` |
| Error `unknown field 'transport'` or `secret must be 32 hex characters` | Extra keys (`transport`, `mode`) or an unstripped `ee...` secret were manually placed in `inbounds[]` JSON | Remove `transport`/`mode` from `inbounds[]` and keep strictly 32 hex chars in `users[].secret` (or save via UI) |
| Startup error when configuring `telegram-ws` / `kws` in manual JSON | Missing `tls: { "enabled": true }` block on the outbound | Add `"tls": { "enabled": true }` or create the outbound via **`Telegram WebSocket (KWS)`** |
| Telegram route fails to match after manual edits | Combined `ip_cidr` + `domain_suffix` in a single rule, or **Apply** was not pressed | Click **`Telegram WebSocket (KWS)`** to generate the 2 split route rules cleanly and press **`Apply`** |

---

## See Also

- [Complete Guide](../00-complete-guide.md)
- [Protocols Encyclopedia](../09-protocols-encyclopedia.md)
- [UI Every Tab and Button Guide](../11-ui-every-tab-and-button-guide.md)
- [Protocol Catalog](./README.md)
- [14. Snell](./14-snell.md)
- [16. FPTN](./16-fptn.md)
