# 13. Device Enrollment, DPoP API, and Offline Bundles (`TACHYON-BUNDLE-V1`)

[Русская версия](../ru/13-device-enrollment-and-offline-bundles.md) | [Complete Guide](00-complete-guide.md) | [Diagnostics & API](06-diagnostics-privacy-and-api.md) | [OpenWrt Router Guide](10-tachyon-router-subscription-guide.md) | [Back to Index](../../README.md)

This document defines the cross-client protocol specification for device enrollment, key-bound client API authentication (DPoP, RFC 9449), per-device VPN credential isolation, partial cluster revocation tracking, and signed/encrypted offline profile bundles `TACHYON-BUNDLE-V1` (reference panel implementation: `src/device_auth.rs`, `PROTOCOL_VERSION = 2`).

This specification is normative for all Tachyon client applications:
- **Tachyon Desktop** (Windows, macOS, Linux)
- **Tachyon Proxy** (Android, Android TV, iOS, iPadOS)
- **Tachyon** (OpenWrt routers)

---

## 1. Architecture Overview & Separation of Entities

The v2 access model eliminates permanent subscription URLs and static secrets from invites and deep links. Each device generates its own cryptographic keypairs in local platform secure storage and receives isolated per-device VPN credentials.

```text
+------------------+          +-------------------------+          +--------------------+
|  Tachyon Client  |          |  tachyon-ui Panel       |          |   Telegram Bot     |
| (Desktop/Proxy/  |          |  (Master / Active HA)   |          |   (Primary / HA)   |
|     OpenWrt)     |          +-------------------------+          +--------------------+
+------------------+                       |                                  |
         | 1. Generate P-256 + X25519 keys |                                  |
         | 2. POST /api/device/enroll/start|                                  |
         |-------------------------------->|                                  |
         |    request_id + user_code       |                                  |
         |<--------------------------------|                                  |
         |                                 |   3. Confirm (enr_<id> or        |
         |                                 |      6-digit user_code)          |
         |                                 |<---------------------------------|
         | 4. POST /api/device/enroll/poll |                                  |
         |    (PoP signature + single-use) |                                  |
         |-------------------------------->|                                  |
         |    device_id + access_token     |                                  |
         |    (TACHYON-DEV-V1)             |                                  |
         |<--------------------------------|                                  |
         |                                 |                                  |
         | 5. POST /api/device/profile     |                                  |
         |    (Authorization: DPoP + DPoP) |                                  |
         |-------------------------------->|                                  |
         |    Isolated profile vN          |                                  |
         |<--------------------------------|                                  |
         | 6. POST /api/device/ack         |                                  |
         |-------------------------------->|                                  |
```

### Core Entities & Identifiers

| Entity | Format / Type | Purpose | Scope |
| :--- | :--- | :--- | :--- |
| **`invite_token`** | 18-character alphanumeric string | Administrator invite token (`DeviceInvite`, `id: "inv_<12_hex>"`). May bind to an existing `sub_id` or create a new subscription from `template_sub_id` and plan parameters. | Redeemed via bot or `enroll/start`; bounded by `max_uses`, `expires_at`, `allowed_tg_id`, and `revoked`. |
| **`request_id`** | `"enr_<12_alnum>"` (online) or client string (offline, e.g. `"off_req_..."`) | Identifier of a single enrollment session (`EnrollmentRequest`). | Single-use lifecycle: `pending` / `awaiting_admin` -> `approved` -> `completed` (or `rejected` / `expired`). |
| **`user_code`** | 6 ASCII digits (`100000..=999999`), rendered as `123 456` | Short human verification code for manual entry in the Telegram bot or admin panel. Normalized by stripping non-digits (`normalize_user_code`). | Unique across active requests (`pending`, `awaiting_admin`, `approved`). |
| **`device_id`** | `"dev_<16_hex>"` | Persistent identifier of an enrolled device (`EnrolledDevice`). | Bound to a single `sub_id` and device public keys. |
| **`access_token`** | `TACHYON-DEV-V1.<payload_b64>.<sig_b64>` | Panel-signed device access token bound to key thumbprint `cnf_jkt` (`key_thumbprint`) and rotatable `token_id`. | Accepted only with `Authorization: DPoP` and a matching `DPoP` proof (RFC 9449). |
| **`bundle_id`** | `"bnd_<16_hex>"` | Unique identifier of a specific `TACHYON-BUNDLE-V1` offline file. | Bound inside `EncryptedBundleHeader` and `OfflineVersionAck`. |
| **`profile_version`** | `u64` (starts at `1`, monotonically increasing) | Device configuration revision. Incremented on profile update (`queue_device_update`) or VPN credential rotation (`rotate_device_credentials`). | Client anti-rollback check (`profile_version > installed_version`) and sync tracking (`last_issued_version`, `last_applied_version`). |

### Separation of TTLs

Four independent expiration timers are enforced separately:

| Timer / Field | Default / Semantics | Enforced By | Expiration Behavior |
| :--- | :--- | :--- | :--- |
| **`ENROLL_REQUEST_TTL_SECS`** | `300` s (5 min) for online requests; **`OFFLINE_REQUEST_TTL_SECS`** = `1800` s (30 min) for `created_at` in `OfflineEnrollRequest` | Panel on import, confirmation, and `poll` | Request transitions to `"expired"` (HTTP `410` on `poll`). Client starts a fresh request. |
| **`bundle_expires_at`** | `issued_at + ttl` (`DEFAULT_BUNDLE_TTL_SECS = 86400`, 24 hours when `ttl <= 0`) | Client in `open_device_bundle` (`now >= bundle_expires_at`) | The `.tachyon-bundle` import fails with `BundleExpired` (`"bundle_expired"`). Any already-installed working profile remains intact. |
| **`sub_expires_at`** / `SubscriptionConfig.expiry_time` | UNIX timestamp in seconds (`0` = unlimited) | Panel (`is_subscription_active_for_device`) and `tachyon-core` | Expired subscription returns HTTP `403` in `authenticate_device_request` and stops proxy traffic. |
| **`credentials_expires_at`** / `DeviceVpnCredentials.credentials_expires_at` | UNIX timestamp in seconds (`0` = follow subscription expiry) | Panel (`authenticate_device_request`, `build_synthetic_device_client`) and core | Expires only this device's VPN credentials without affecting sibling devices. Effective expiry is `min(client.expiry_time, credentials_expires_at)` when both are non-zero. |

---

## 2. Delivery Modes & Backwards Compatibility

### Delivery Modes (`delivery_mode`)

`delivery_mode` is configured on `SubscriptionConfig.delivery_mode`, `DeviceInvite.delivery_mode`, and optionally overridden per device via `EnrolledDevice.delivery_mode`. Default: `https_tg_fallback`.

| Canonical Value | Accepted Normalization Aliases | Behavior | Allowed Per-Device Overrides |
| :--- | :--- | :--- | :--- |
| **`https`** | `https`, `https_only` | Profile delivery and acknowledgments use the panel HTTPS API (`/api/device/*`) exclusively. Offline Telegram file delivery is disabled. | `https` only. |
| **`https_tg_fallback`** | Any other value (default) | Primary channel: panel HTTPS API. When the API is unreachable, client and panel fall back to Telegram bot file/URI exchange (`OfflineEnrollRequest`, `TACHYON-BUNDLE-V1`, `OfflineVersionAck`). | `https`, `https_tg_fallback`, `tg_only`. |
| **`tg_only`** | `tg_only`, `telegram_only`, `telegram` | Client never calls panel HTTPS endpoints for profile sync; all enrollment, updates, and receipts travel via signed/encrypted files and URIs over Telegram or out-of-band transfer. | `tg_only` only. |

If `EnrolledDevice.delivery_mode` is empty (`""`), the device inherits the subscription mode. If a requested device override is disallowed by the subscription policy (`!is_delivery_mode_allowed(sub_mode, dev_mode)`), `effective_delivery_mode` falls back to the subscription mode and explicit API/UI changes are rejected.

Device sync states (`EnrolledDevice.sync_state`) and sync channels (`last_sync_channel`):
- `sync_state`: `"idle"` | `"file_sent"` | `"awaiting_confirmation"` | `"applied"` | `"update_queued"`
- `last_sync_channel`: `"https"` | `"telegram_file"` | `"offline_file"`

### Backwards Compatibility (`allow_legacy_sub_url` & `tachyon://ticket/` v1)

1. **`SubscriptionConfig.allow_legacy_sub_url` (default `true`):**
   - When `true`, `effective_inbound_clients` retains the legacy base subscription `ClientRecord` in active core inbounds alongside isolated `dev:<device_id>` synthetic records for enrolled devices.
   - When `false`, the legacy base `ClientRecord` is excluded from active core inbounds; only enrolled `EnrolledDevice` records (`dev:<device_id>`) are active, eliminating shared static subscription URLs.
2. **`tachyon://ticket/` v1 Support:**
   - Clients may still encounter legacy v1 ticket URIs (`tachyon://ticket/<...>`) issued prior to v2 (`PROTOCOL_VERSION = 2`).
   - Clients MUST dispatch strictly by URI prefix: `tachyon://invite/...` and `tachyon://enroll/...` enter the v2 key-bound enrollment + DPoP flow, whereas `tachyon://ticket/...` is handled solely as a legacy import when `allow_legacy_sub_url` is enabled on the panel.
   - Recommended migration path: onboard users with `tachyon://invite/` v2, verify all active devices are enrolled in the panel, and set `allow_legacy_sub_url = false`.

---

## 3. Cryptographic Primitives

All JSON fields and URIs use **base64url without padding** (`RFC 4648 Section 5`, `URL_SAFE_NO_PAD`) unless explicitly noted. `parse_offline_enroll_request` and `parse_offline_version_ack` also accept standard base64 as a decoding fallback. ECDSA P-256 signatures use fixed 64-byte IEEE P1363 `(r || s)` encoding (`Signature::to_bytes()`).

### 3.1. Panel Identity Key (`PanelIdentityKey`)

- **Algorithm:** ECDSA P-256 (`ES256`, NIST P-256 / secp256r1).
- **Public Key Encoding:** X.509 SubjectPublicKeyInfo (SPKI) DER, `b64url`-encoded (`public_spki_b64`). The private key is persisted on the panel in PKCS#8 PEM (`private_pkcs8_pem`).
- **`key_id` and `fingerprint` Derivation (`compute_panel_fingerprint`):**
  1. Compute `digest = SHA-256(spki_der)` (32 bytes).
  2. `key_id` = first 16 lowercase hex characters of `digest` (8 bytes).
  3. `fingerprint` (`panel_fp`) = first 16 uppercase hex characters of `digest`, grouped by 4 with prefix `TP-`:
     `TP-XXXX-XXXX-XXXX-XXXX`.
- **Master HA Replication:** `PanelIdentityKey` is replicated from Master Primary to Master Standby so failover preserves `panel_fp` and signature trust on already-enrolled devices.

### 3.2. Client Keys & Secure Storage

On first initialization (or enrollment reset), each client generates two independent keypairs. Private keys **never leave the device**:

1. **Signing Keypair (ECDSA P-256):**
   - Public key sent in `sign_pub_b64` (SPKI DER, `b64url`).
   - DPoP key thumbprint (`key_thumbprint`, `cnf_jkt`): `B64_URL(SHA-256(spki_der))`.
2. **Encryption Keypair (X25519):**
   - Public key sent in `enc_pub_b64` (exactly 32 raw bytes, `b64url`; all-zero public keys are rejected).

**Platform Secure Storage Requirements:**
- **Windows (`Tachyon Desktop`):** Windows DPAPI (`CryptProtectData`) or Windows CNG / Credential Locker.
- **macOS / iOS (`Tachyon Desktop` / `Tachyon Proxy`):** Apple Keychain Services (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`, Secure Enclave for P-256 where available).
- **Android (`Tachyon Proxy`):** Android Keystore System (TEE/StrongBox for P-256 and Keystore-wrapped `EncryptedSharedPreferences` for X25519).
- **Linux (`Tachyon Desktop`):** Secret Service API (libsecret) or user-owned keystore file with mode `0600`.
- **OpenWrt (`Tachyon`):** Persistent flash storage (e.g. `/etc/tachyon/device-keys.json` mode `0600`, `root:root`, outside `/tmp` so keys survive reboots).

### 3.3. Proof-of-Possession (PoP) Transcripts

Used during enrollment start and polling to bind the device's signing key, encryption key, and metadata.

1. **Enrollment Start Transcript (`POP_ENROLL_DOMAIN`):**
   - Domain separator: `"tachyon-enroll-pop-v1\n"`
   - Canonical signed bytes (`canonical_enroll_pop_bytes`, fields trimmed, separated by `0x0A` `\n`, no trailing `\n`):
     ```text
     tachyon-enroll-pop-v1
     <nonce_b64>
     <enc_pub_b64>
     <platform>
     <device_name>
     ```
   - Constraints: decoded `nonce_b64` MUST be `12..=64` bytes; `platform` `1..=32` chars (lowercase); `device_name` `1..=80` chars.
   - Signature: ECDSA P-256 `(r || s)` using device signing key -> `pop_sig_b64`.

2. **Enrollment Poll Transcript (`POP_POLL_DOMAIN`):**
   - Domain separator: `"tachyon-poll-pop-v1\n"`
   - Canonical signed bytes (`canonical_poll_pop_bytes`, fields trimmed, no trailing `\n`):
     ```text
     tachyon-poll-pop-v1
     <request_id>
     <nonce_b64>
     ```
   - Signature: ECDSA P-256 `(r || s)` using the same device signing key -> `pop_sig_b64`.

3. **Offline Receipt Transcript (`OFFLINE_ACK_DOMAIN`):**
   - Domain separator: `"tachyon-offline-ack-v1\n"`
   - Canonical signed bytes (`canonical_offline_ack_bytes`, no trailing `\n`):
     ```text
     tachyon-offline-ack-v1
     <device_id>
     <applied_version>
     <bundle_id>
     <applied_at>
     ```
   - `<applied_version>` and `<applied_at>` are decimal ASCII integers (`u64` and `i64`).

### 3.4. Token Binding & DPoP (RFC 9449)

**`access_token` Format (`issue_device_access_token`):**
```text
TACHYON-DEV-V1.<payload_b64>.<sig_b64>
```
- `payload_b64` = `B64_URL(JSON(DeviceTokenClaims))`:
  ```json
  {
    "v": 1,
    "device_id": "dev_0123456789abcdef",
    "sub_id": "sub_home",
    "token_id": "24_char_alnum_token_id__",
    "cnf_jkt": "<B64_URL(SHA-256(device_sign_spki_der))>",
    "iat": 1700000013
  }
  ```
- `sig_b64` = `B64_URL(ECDSA_P256_Sign(panel_sk, b"tachyon-dev-token-v1\n" || payload_b64.as_bytes()))`.

**Required Request Headers on Protected Device Endpoints:**
- `Authorization: DPoP TACHYON-DEV-V1.<payload_b64>.<sig_b64>` (`"DPoP "` or `"dpop "` prefix)
- `DPoP: <hdr_b64>.<body_b64>.<sig_b64>`

**DPoP JWS (`ES256`) Structure:**
- Header (`hdr_b64`):
  ```json
  {
    "typ": "dpop+jwt",
    "alg": "ES256"
  }
  ```
- Claims (`body_b64`):
  ```json
  {
    "htm": "POST",
    "htu": "https://panel.example.com/api/device/profile",
    "iat": 1700000020,
    "jti": "unique-jti-min-8-chars",
    "ath": "<B64_URL(SHA-256(access_token_ascii_bytes))>"
  }
  ```
- Signature (`sig_b64`): ECDSA P-256 `(r || s)` with the device signing key over ASCII `"{hdr_b64}.{body_b64}"`.

**Server Verification Rules (`verify_dpop_proof` & `authenticate_device_request`):**
1. Verify `TACHYON-DEV-V1` panel signature, `claims.v == 1`, and non-empty `device_id` / `token_id`.
2. Verify device exists and `status == "active"` (`"paused"` or `"revoked"` -> HTTP `403`).
3. Constant-time match `device.token_id == claims.token_id` and `device.key_thumbprint == claims.cnf_jkt` (mismatch -> HTTP `401`).
4. Verify DPoP header (`typ` == `"dpop+jwt"` case-insensitive, `alg == "ES256"`) and JWS signature against `device.sign_pub_b64`.
5. `htm` matches HTTP method case-insensitively; `htu` (with `?query` stripped) ends with expected endpoint path (e.g. `/api/device/profile`).
6. `|now - iat| <= DPOP_SKEW_SECS` (`120` s).
7. `ath` matches `B64_URL(SHA-256(raw_token))` in constant time.
8. `jti` length is `8..=128` chars and has not been seen for this `device_id` within `DPOP_SKEW_SECS * 2` (`240` s replay window).
9. Check `credentials_expires_at` (`0` or `now < credentials_expires_at`) and `is_subscription_active_for_device` (failure -> HTTP `403`).

---

## 4. URI, QR, and File Interchange Formats

Invite and enrollment URIs **MUST NEVER** contain permanent subscription URLs, UUIDs, passwords, or VPN private keys.

### 4.1. Invite URI: `tachyon://invite/<b64url>`

Encoded by `encode_invite_uri`. Carries only panel/bot discovery, invite token, and panel trust anchor:

```json
{
  "v": 2,
  "type": "invite",
  "panel_url": "https://panel.example.com",
  "bot_username": "my_tachyon_bot",
  "invite_token": "AbCdEf1234567890Xy",
  "panel_pub_key": "<B64_URL(panel_spki_der)>",
  "panel_fp": "TP-A1B2-C3D4-E5F6-0718",
  "delivery_mode": "https_tg_fallback",
  "expires_at": 1700604800
}
```

Clients MUST pin `panel_pub_key` and `panel_fp` from the invite as the **trusted panel identity anchor** for subsequent bundle verification.

### 4.2. Same-Device Enrollment Deep Link: `tachyon://enroll/<b64url>`

Encoded by `encode_enroll_deeplink` and sent by the Telegram bot for same-device pairing:

```json
{
  "v": 2,
  "type": "enroll",
  "panel_url": "https://panel.example.com",
  "bot_username": "my_tachyon_bot",
  "token": "AbCdEf1234567890Xy",
  "panel_pub_key": "<B64_URL(panel_spki_der)>",
  "panel_fp": "TP-A1B2-C3D4-E5F6-0718",
  "delivery_mode": "https_tg_fallback"
}
```

### 4.3. Offline Enrollment Request: `tachyon://enroll-req/<b64url>` & `.tachyon-req`

Exported by a device in `tg_only` mode or when panel HTTPS is unreachable. `parse_offline_enroll_request` accepts:
- URI `tachyon://enroll-req/<b64url>`
- URI `tachyon://enroll-req?<b64url>` (substring before `#` or `?`)
- Raw JSON file `.tachyon-req` (`OfflineEnrollRequest`, `TACHYON-REQ-V1`)

```json
{
  "v": 1,
  "kind": "offline_enroll_request",
  "request_id": "off_req_001",
  "user_code": "619284",
  "device_name": "ThinkPad",
  "platform": "linux",
  "app_name": "Tachyon Desktop",
  "app_version": "0.4.35",
  "sign_pub_b64": "<B64_URL(device_p256_spki_der)>",
  "enc_pub_b64": "<B64_URL(device_x25519_raw_32b)>",
  "nonce_b64": "<B64_URL(12..64_random_bytes)>",
  "pop_sig_b64": "<B64_URL(ECDSA_P256_Sign(POP_ENROLL_DOMAIN...))>",
  "created_at": 1700001000
}
```

Upon import (`verify_offline_enroll_request`), the panel enforces:
1. `v == 1` and `kind == "offline_enroll_request"`.
2. Non-empty `request_id` and 6-digit `user_code`.
3. Freshness window `|now - created_at| <= OFFLINE_REQUEST_TTL_SECS` (`1800` s when `created_at > 0`).
4. Valid `POP_ENROLL_DOMAIN` signature.
5. Idempotency: re-importing the same `(request_id, nonce_b64)` returns the existing `EnrollmentRequest`.

### 4.4. Offline Version Receipt: `tachyon://ack/<b64url>` & `.tachyon-ack`

Exported by the client after applying a `.tachyon-bundle` in `tg_only` mode or when HTTPS is unreachable. `parse_offline_version_ack` accepts:
- URI `tachyon://ack/<b64url>`
- URI `tachyon://ack?<b64url>`
- Raw JSON file `.tachyon-ack` (`OfflineVersionAck`, `TACHYON-ACK-V1`)

```json
{
  "v": 1,
  "kind": "offline_version_ack",
  "device_id": "dev_0123456789abcdef",
  "applied_version": 2,
  "bundle_id": "bnd_a1b2c3d4e5f60718",
  "applied_at": 1700001030,
  "sig_b64": "<B64_URL(ECDSA_P256_Sign(OFFLINE_ACK_DOMAIN...))>"
}
```

### 4.5. Telegram Deep Links

Used whenever `bot_username` is configured (leading `@` stripped):
- Redeem invite: `https://t.me/<bot>?start=inv_<token>`
- Confirm online enrollment request: `https://t.me/<bot>?start=enr_<request_id>`

---

## 5. Online Enrollment & Update HTTP API

All timestamps (`iat`, `expires_at`, `applied_at`, `created_at`) are UNIX seconds (`i64`). If the panel is in Master HA `standby` role, all enrollment and profile issuance endpoints MUST fail with `503 Service Unavailable` (`assert_authoritative_issuer`).

### 5.1. `GET /api/device/info`

Unauthenticated discovery endpoint returning panel capabilities and identity metadata.

- **Response `200 OK`:**
  ```json
  {
    "protocol_version": 2,
    "panel_pub_key": "<B64_URL(panel_spki_der)>",
    "panel_fp": "TP-A1B2-C3D4-E5F6-0718",
    "panel_key_id": "a1b2c3d4e5f60718",
    "bot_username": "my_tachyon_bot",
    "supported_delivery_modes": ["https", "https_tg_fallback", "tg_only"],
    "enroll_request_ttl_secs": 300,
    "offline_request_ttl_secs": 1800,
    "dpop_skew_secs": 120
  }
  ```
- **Status Codes:**
  - `200` - panel metadata returned.
  - `503` - node is Master HA `standby`.

### 5.2. `POST /api/device/enroll/start`

Creates an online enrollment request (`start_online_enrollment`). Rate-limited to `20` requests per `300` seconds per client IP (`enroll_ip:<client_ip>`).

- **Request Body (JSON):**
  ```json
  {
    "device_name": "Pixel 9",
    "platform": "android",
    "app_name": "Tachyon Proxy",
    "app_version": "0.2.6",
    "sign_pub_b64": "<B64_URL(device_p256_spki_der)>",
    "enc_pub_b64": "<B64_URL(device_x25519_32b)>",
    "nonce_b64": "<B64_URL(12..64_random_bytes)>",
    "pop_sig_b64": "<B64_URL(POP_ENROLL_DOMAIN_sig)>",
    "invite_token": "AbCdEf1234567890Xy"
  }
  ```
  `invite_token` is optional when enrolling against an existing subscription via Telegram.
- **Response `200 OK` (or `201 Created`):**
  ```json
  {
    "request_id": "enr_AbCdEf123456",
    "user_code": "482 916",
    "mode": "online",
    "status": "pending",
    "expires_at": 1700000300,
    "ttl_secs": 300,
    "tg_deep_link": "https://t.me/my_tachyon_bot?start=enr_AbCdEf123456",
    "panel_pub_key": "<B64_URL(panel_spki_der)>",
    "panel_fp": "TP-A1B2-C3D4-E5F6-0718"
  }
  ```
- **Status Codes:**
  - `200` / `201` - request created.
  - `400` - invalid `device_name` / `platform`, invalid PoP signature, or unknown/revoked/expired/exhausted invite.
  - `429` - per-IP rate limit exceeded (`20` per `300` s).
  - `503` - panel is Master HA `standby`.

### 5.3. `POST /api/device/enroll/poll`

Polls an online enrollment request with `POP_POLL_DOMAIN` proof (`poll_online_enrollment`). When `status == "approved"`, finalization is **atomic and single-use**: status transitions to `"completed"`, `EnrolledDevice` is created, and `access_token` is issued.

- **Request Body (JSON):**
  ```json
  {
    "request_id": "enr_AbCdEf123456",
    "nonce_b64": "<same_nonce_b64_from_start>",
    "pop_sig_b64": "<B64_URL(POP_POLL_DOMAIN_sig)>"
  }
  ```
- **Response `200 OK` (waiting):**
  ```json
  {
    "status": "pending"
  }
  ```
  Returns `"status": "awaiting_admin"` when subscription or invite policy requires explicit admin confirmation.
- **Response `200 OK` (finalized, single-use):**
  ```json
  {
    "status": "completed",
    "newly_created": true,
    "device_id": "dev_0123456789abcdef",
    "sub_id": "sub_home",
    "access_token": "TACHYON-DEV-V1.<claims_b64>.<sig_b64>",
    "delivery_mode": "https_tg_fallback",
    "panel_pub_key": "<B64_URL(panel_spki_der)>",
    "panel_fp": "TP-A1B2-C3D4-E5F6-0718",
    "profile_version": 1
  }
  ```
- **Status Codes:**
  - `200` - current status (`pending`, `awaiting_admin`, or finalized `completed`).
  - `400` - unknown request status.
  - `401` - `nonce_b64` mismatch or `verify_poll_pop` failure (increments `failed_attempts`).
  - `403` - request `"rejected"` or subscription became inactive.
  - `404` - `request_id` not found.
  - `409` - request already `"completed"` (replay blocked) or subscription `device_limit` reached.
  - `410` - request `"expired"`.
  - `429` - `failed_attempts >= MAX_ENROLL_ATTEMPTS` (`5`); request is marked `"rejected"`.
  - `503` - panel is Master HA `standby`.

### 5.4. `POST /api/device/profile`

Fetches the device's current isolated profile. Requires `Authorization: DPoP <access_token>` and `DPoP: <jws>` (`authenticate_device_request`).

- **Request Body (JSON):**
  ```json
  {
    "installed_version": 0,
    "prefer_bundle": true
  }
  ```
- **Response `200 OK`:**
  ```json
  {
    "up_to_date": false,
    "device_id": "dev_0123456789abcdef",
    "sub_id": "sub_home",
    "delivery_mode": "https_tg_fallback",
    "profile_version": 1,
    "sub_expires_at": 0,
    "credentials_expires_at": 0,
    "bundle": {
      "format": "tachyon-bundle-v1",
      "header": { "...": "..." },
      "ciphertext_b64": "...",
      "panel_sig_b64": "..."
    }
  }
  ```
  When `installed_version >= current_profile_version`, the server returns `304 Not Modified` or `200 OK` with `"up_to_date": true`.
- **Status Codes:**
  - `200` / `304` - profile returned or already current.
  - `401` - missing/invalid `Authorization: DPoP` or `DPoP`, rotated token, `cnf_jkt` mismatch, clock skew exceeded, or replayed `jti`.
  - `403` - device `"revoked"` or `"paused"`, `credentials_expires_at` expired, or subscription disabled/expired.
  - `503` - panel is Master HA `standby`.

### 5.5. `POST /api/device/ack`

Reports profile application over HTTPS (`authenticate_device_request` + `record_device_https_ack`).

- **Request Body (JSON):**
  ```json
  {
    "applied_version": 1,
    "status": "applied",
    "channel": "https",
    "vpn_connected": true
  }
  ```
- **Response `200 OK`:**
  ```json
  {
    "ok": true,
    "device_id": "dev_0123456789abcdef",
    "last_applied_version": 1,
    "sync_state": "applied",
    "update_queued": false
  }
  ```
  Any `status` other than `"applied"` (case-insensitive) sets `sync_state` to `"awaiting_confirmation"`.
- **Status Codes:** `200`, `400`, `401`, `403`.

### 5.6. `POST /api/device/offline-ack`

Accepts a device-signed `OfflineVersionAck` (for example submitted from another host or relay). Does not require DPoP headers because authenticity is verified via the device's `ES256` signature (`verify_and_apply_offline_ack`).

- **Request Body (JSON or `tachyon://ack/<b64url>` URI):**
  ```json
  {
    "v": 1,
    "kind": "offline_version_ack",
    "device_id": "dev_0123456789abcdef",
    "applied_version": 2,
    "bundle_id": "bnd_a1b2c3d4e5f60718",
    "applied_at": 1700001030,
    "sig_b64": "<B64_URL(OFFLINE_ACK_DOMAIN_sig)>"
  }
  ```
- **Response `200 OK`:**
  ```json
  {
    "ok": true,
    "device_id": "dev_0123456789abcdef",
    "last_applied_version": 2,
    "sync_state": "applied",
    "last_sync_channel": "offline_file"
  }
  ```
- **Status Codes:**
  - `200` - receipt verified and applied.
  - `400` - invalid format (`v != 1` / `kind != "offline_version_ack"`) or invalid P-256 signature.
  - `403` - device is revoked.
  - `404` - `device_id` not found.

---

## 6. Offline Encrypted Bundle Format (`TACHYON-BUNDLE-V1`, `.tachyon-bundle`)

A `.tachyon-bundle` file is UTF-8 JSON representing `TachyonEncryptedBundle`. Its payload is encrypted strictly to the target device's X25519 key and signed by the panel's ECDSA P-256 identity key.

### 6.1. `TachyonEncryptedBundle` & `EncryptedBundleHeader`

```json
{
  "format": "tachyon-bundle-v1",
  "header": {
    "v": 1,
    "kind": "offline_enroll_response",
    "bundle_id": "bnd_a1b2c3d4e5f60718",
    "panel_key_id": "a1b2c3d4e5f60718",
    "panel_fp": "TP-A1B2-C3D4-E5F6-0718",
    "device_id": "dev_0123456789abcdef",
    "device_name": "ThinkPad",
    "recipient_enc_pub_b64": "<B64_URL(device_x25519_32b)>",
    "recipient_sign_pub_b64": "<B64_URL(device_p256_spki_der)>",
    "platform": "linux",
    "sub_id": "sub_home",
    "sub_remark": "Home",
    "delivery_mode": "tg_only",
    "profile_version": 1,
    "issued_at": 1700001006,
    "bundle_expires_at": 1700087406,
    "sub_expires_at": 0,
    "credentials_expires_at": 0,
    "request_nonce_b64": "<nonce_b64_from_offline_enroll_request>",
    "ephemeral_x25519_pub_b64": "<B64_URL(ephemeral_x25519_32b)>",
    "nonce_12_b64": "<B64_URL(12_random_bytes)>"
  },
  "ciphertext_b64": "<B64_URL(ChaCha20Poly1305_ciphertext_with_16b_tag)>",
  "panel_sig_b64": "<B64_URL(ECDSA_P256_64b_sig)>"
}
```

Valid `header.kind` values:
- `"offline_enroll_response"` - initial response to an `OfflineEnrollRequest` (carries `request_nonce_b64`).
- `"profile_update"` - subsequent profile update (`request_nonce_b64` is empty and omitted on the wire via `skip_serializing_if = "String::is_empty"`).

### 6.2. Sealing Procedure (`seal_device_bundle`)

1. Generate a fresh ephemeral X25519 keypair (`eph_secret`, `eph_pub`) and random 12-byte AEAD nonce (`nonce_12`).
2. Populate `header` and serialize to compact JSON `header_bytes = serde_json::to_vec(&header)`.
3. Compress the profile JSON with gzip (`Compression::default()`): `compressed = gzip(JSON(inner_profile))`.
4. Compute ECDH shared secret: `shared = X25519(eph_secret, recipient_x25519_pub)`.
5. Derive the 32-byte AEAD key via HKDF-SHA256:
   - `salt = SHA-256(header_bytes)`
   - `ikm = shared` (32 bytes)
   - `info = b"tachyon-device-bundle-v1"` (`BUNDLE_HKDF_INFO`)
   - `aead_key = HKDF::expand(32)`.
6. Encrypt with `ChaCha20-Poly1305` using `nonce_12` and `AAD = header_bytes`:
   `ciphertext = ChaCha20Poly1305_Encrypt(key = aead_key, nonce = nonce_12, plaintext = compressed, aad = header_bytes)`.
7. Sign header and ciphertext with `PanelIdentityKey` (ECDSA P-256):
   `sig_input = b"tachyon-bundle-sig-v1\n" || header_bytes || b"\n" || ciphertext`
   `panel_sig = ECDSA_P256_Sign(panel_sk, sig_input)`.

> **Cross-language interoperability note (Go / Swift / Kotlin / Rust):** signature verification, `SHA-256(header_bytes)` HKDF salt, and AEAD `AAD` all consume exact `header_bytes`. Non-Rust clients MUST serialize `EncryptedBundleHeader` as compact JSON preserving exact struct field order and omitting empty `request_nonce_b64`, matching `serde_json::to_vec(&bundle.header)`.

### 6.3. Strict Client Verification Checklist (`open_device_bundle`)

Clients MUST execute the following checks in order and fail with the corresponding `BundleRejectReason`:

| Step | Check | Reject Code (`BundleRejectReason`) |
| :---: | :--- | :--- |
| **1** | Verify `bundle.format == "tachyon-bundle-v1"` and `bundle.header.v == 1`. | `invalid_format` (`InvalidFormat`) |
| **2** | **Pinned panel trust anchor:** compute fingerprint of `trusted_panel_pub_b64` (from invite, completed online enrollment, or independent out-of-band check) and compare in constant time against `expected_panel_fp` AND `bundle.header.panel_fp`. **NEVER accept a self-signed key/fingerprint embedded inside the bundle itself (no self-signed TOFU!).** | `untrusted_panel_fingerprint` (`UntrustedPanelFingerprint`) |
| **3** | Verify ECDSA P-256 `panel_sig_b64` over `tachyon-bundle-sig-v1\n<header_bytes>\n<ciphertext>` using the pinned panel key. | `invalid_signature` (`InvalidSignature`) |
| **4** | Verify recipient key binding in constant time: `header.recipient_enc_pub_b64 == local_enc_pub_b64` and `header.recipient_sign_pub_b64 == local_sign_pub_b64`. | `wrong_recipient` (`WrongRecipient`) |
| **5** | For first-time offline enrollment (`expected_request_nonce` provided), verify `header.request_nonce_b64 == expected_request_nonce` in constant time. | `nonce_mismatch` (`NonceMismatch`) |
| **6** | Check bundle file expiration: reject if `header.bundle_expires_at > 0 && now >= header.bundle_expires_at`. | `bundle_expired` (`BundleExpired`) |
| **7** | **Monotonic anti-rollback:** reject if `header.profile_version <= installed_version`. | `rollback_rejected` (`RollbackRejected`) |
| **8** | Decode `ephemeral_x25519_pub_b64` (32 bytes, non-zero) and `nonce_12_b64` (12 bytes), compute X25519 ECDH, derive `aead_key` via HKDF-SHA256, and decrypt `ChaCha20-Poly1305` with `aad = header_bytes`. | `decryption_failed` (`DecryptionFailed`) |
| **9** | Gzip-decompress and parse inner JSON payload. | `corrupt_payload` (`CorruptPayload`) |
| **10** | Atomically validate the decrypted config with `tachyon-core` before switching. **On any failure in steps 1-9 or core validation, preserve the Last Known Good (LKG) profile untouched.** | - |

---

## 7. Per-Device Credential Isolation, Shared-Credential Matrix, Partial Revocation & HA Authority

### 7.1. Per-Device Credential Isolation (`DeviceVpnCredentials`)

Each enrolled device receives distinct VPN credentials generated by `generate_device_vpn_credentials`:
- `vpn_uuid`: unique UUIDv4
- `vpn_password`: unique 24-character alphanumeric password
- `wg_private_key`, `wg_public_key`: dedicated WireGuard/AmneziaWG keypair
- `wg_client_ip`: unique IP allocated from `10.66.10..250.2..254/32` (`allocate_next_wg_ip`)
- `credentials_version` (`u64`), `credentials_expires_at` (`i64`)

When building inbound client tables (`build_synthetic_device_client`, `effective_inbound_clients`):
- Each active device receives a synthetic `ClientRecord` with `id = "dev:<device_id>"` and `name = "<base> [dev:<device_id>]"` (or `"dev:<device_id>"` if base is empty).
- Revoking a single device (such as a lost phone) removes only its `dev:<device_id>` record without rotating credentials of sibling devices (laptop, router) on the same subscription.

### 7.2. Shared-Credential Protocol Matrix (`SHARED_CREDENTIAL_PROTOCOLS`)

Five protocols in `tachyon-core` carry a single shared inbound credential instead of a per-client `users[]` / `peers[]` table:

| Protocol (`SHARED_CREDENTIAL_PROTOCOLS`) | Per-User Inbound Isolation in `tachyon-core` | Single-Device Revocation Semantics |
| :--- | :--- | :--- |
| `shadowsocks` | None (single shared inbound password) | Reported in `RevocationPlan.shared_credential_protocols`. Requires rotating the shared inbound secret and re-issuing profiles to remaining active devices. |
| `snell` | None (single shared inbound PSK) | Requires rotating the shared PSK and updating remaining active devices. |
| `openconnect` | Shared inbound credential profile in `tachyon-core` | Flagged in `shared_credential_protocols` for shared secret rotation on revocation. |
| `mtproto` | None (single shared proxy secret) | Flagged in `shared_credential_protocols`; full revocation requires rotating the inbound secret. |
| `masque` | None (shared base inbound parameters) | Flagged in `shared_credential_protocols` for admin notification and credential rotation. |

All per-user protocols (`vless`, `vmess`, `trojan`, `hysteria2`, `tuic`, `anytls`, `naive`, `tewfai`, `wireguard`, `amneziawg`, `mieru`, etc.) support immediate per-device revocation without affecting sibling devices.

### 7.3. Partial Cluster Revocation Semantics (`RevocationStatus`)

`initiate_device_revocation` permanently sets `device.status = "revoked"`, replaces `token_id` with `"revoked_<16_hex>"`, cancels any pending enrollment requests using the same keypair (`"rejected"`), and blocks reactivation (`set_device_paused(..., false)` returns an error).

Cluster propagation is tracked via `RevocationStatus`:
- `target_nodes`: includes `"local"` (when local inbounds exist) plus every enabled managed non-relay node (`RemoteNodeRecord` with `node_type == "managed"` and `role != "relay"`).
- Each `RevocationNodeEntry` tracks `node_id`, `node_name`, `inbound_tags`, `applied`, `applied_at`, `last_error`, `attempts`.
- Progress helpers: `applied_count()`, `total_count()`, `is_complete()` (`total_count > 0 && applied_count == total_count`).
- If any managed node is unreachable during revocation, the panel accurately reports partial completion (`applied_count` of `total_count`) and tracks it via `count_partial_revocations`. Once the offline node recovers and finishes a full sync, `reconcile_pending_revocations_for_node` marks pending entries `applied = true` and sets `completed_at`.

### 7.4. Master HA & Bot HA Authority Separation

1. **Issuance Authority (`assert_authoritative_issuer`):**
   - If `master_ha.enabled == true` and `master_ha.role == "standby"`, the standby node MUST NOT issue invites, accept/confirm/finalize enrollments, rotate credentials, or initiate revocations, even if Telegram Bot HA has failed over.
   - HTTP API calls against a standby return `503 Service Unavailable`.
2. **Telegram Event Deduplication (`record_tg_event_once`):**
   - `DeviceAuthState.processed_tg_events` maintains a bounded ring buffer (`MAX_PROCESSED_TG_EVENTS = 2048` keys) to prevent duplicate update or callback processing across Bot HA failovers.
3. **Owner Identification:**
   - Subscription ownership (`user_accessible_sub_ids`, `can_tg_user_access_sub`) is matched strictly by numeric Telegram `tg_id` (`i64`), never by Telegram `username`.

---

## 8. Failure Modes Matrix

| Scenario | Channel State | First-Time Enrollment Behavior | Profile Update Behavior | Already-Enrolled Devices |
| :--- | :--- | :--- | :--- | :--- |
| **HTTPS up, Telegram down** | Panel API reachable; bot down | Client calls `/api/device/enroll/start` and displays `user_code`; admin approves in the web UI (`admin_approve_enrollment`), and client finishes via `/api/device/enroll/poll`. | Updates and receipts flow normally over HTTPS + DPoP (`/api/device/profile`, `/api/device/ack`). | Normal operation without interruption. |
| **Panel API unreachable, Telegram up** | HTTPS blocked or down; bot reachable | Under `https_tg_fallback` or `tg_only`, client exports `OfflineEnrollRequest` (`tachyon://enroll-req/...` or `.tachyon-req`) to the bot; active Master returns encrypted `.tachyon-bundle` (`offline_enroll_response`). | Panel/admin sends updated `.tachyon-bundle` (`profile_update`) via Telegram; client emits `tachyon://ack/...` or `.tachyon-ack`. | Existing tunnels keep running; profile updates succeed via offline files. |
| **Master Panel down, Bot HA standby active** | Master offline; standby bot responding | New enrollments and profile minting are **blocked** by `assert_authoritative_issuer` (standby never mints). Bot returns a temporary unavailability notice until Master recovers or Master HA promotes standby. | New profile issuance pauses until an authoritative Master is active. | Already-enrolled devices keep running on their active local profiles. |
| **Both Panel and Telegram down** | Both control channels down | New enrollment cannot complete (client shows retry/wait state). | Updates defer until either channel recovers. | Enrolled devices continue operating on their cached LKG profile until `sub_expires_at` / `credentials_expires_at` (if non-zero). |
| **Corrupt, expired, wrong-device, untrusted, or rollback bundle** | Malformed or adversarial `.tachyon-bundle` | Rejected by `open_device_bundle` with deterministic `BundleRejectReason` (`invalid_format`, `untrusted_panel_fingerprint`, `invalid_signature`, `wrong_recipient`, `nonce_mismatch`, `bundle_expired`, `rollback_rejected`, `decryption_failed`, `corrupt_payload`). | Bundle is ignored and exact reason is surfaced to the user. | LKG profile and device keys remain **untouched**; active connection stays up. |
