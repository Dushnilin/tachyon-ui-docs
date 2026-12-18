# 13. Привязка устройств, DPoP API и офлайн-бандлы (`TACHYON-BUNDLE-V1`)

[English version](../en/13-device-enrollment-and-offline-bundles.md) | [Сводный путеводитель](00-complete-guide.md) | [Диагностика и API](06-diagnostics-privacy-and-api.md) | [Настройка роутера OpenWrt](10-tachyon-router-subscription-guide.md) | [К оглавлению](../../README.ru.md)

Настоящий документ определяет кросс-клиентскую спецификацию протокола привязки устройств, привязанной к ключу аутентификации API (DPoP, RFC 9449), изоляции учетных данных на уровне каждого устройства, отслеживания частичного отзыва в кластере и формата подписанных/зашифрованных офлайн-профилей `TACHYON-BUNDLE-V1` (реализация в панели: `src/device_auth.rs`, `PROTOCOL_VERSION = 2`).

Спецификация обязательна для всех клиентских приложений семейства Tachyon:
- **Tachyon Desktop** (Windows, macOS, Linux)
- **Tachyon Proxy** (Android, Android TV, iOS, iPadOS)
- **Tachyon** (маршрутизаторы OpenWrt)

---

## 1. Обзор архитектуры и разделение сущностей

Модель доступа v2 отказывается от передачи постоянных ссылок на подписку и статических секретов в приглашениях. Каждое устройство генерирует собственную криптографическую пару ключей в локальном защищенном хранилище и получает изолированные VPN-учетные данные.

```text
+------------------+          +-------------------------+          +--------------------+
|  Клиент Tachyon  |          |  Панель tachyon-ui      |          |   Telegram-бот     |
| (Desktop/Proxy/  |          |  (Master / Active HA)   |          |   (Primary / HA)   |
|     OpenWrt)     |          +-------------------------+          +--------------------+
+------------------+                       |                                  |
         | 1. Генерация ключей P-256/X25519|                                  |
         | 2. POST /api/device/enroll/start|                                  |
         |-------------------------------->|                                  |
         |    request_id + user_code       |                                  |
         |<--------------------------------|                                  |
         |                                 |   3. Подтверждение (enr_<id>     |
         |                                 |      или 6-значный user_code)    |
         |                                 |<---------------------------------|
         | 4. POST /api/device/enroll/poll |                                  |
         |    (PoP-подпись + single-use)   |                                  |
         |-------------------------------->|                                  |
         |    device_id + access_token     |                                  |
         |    (TACHYON-DEV-V1)             |                                  |
         |<--------------------------------|                                  |
         |                                 |                                  |
         | 5. POST /api/device/profile     |                                  |
         |    (Authorization: DPoP + DPoP) |                                  |
         |-------------------------------->|                                  |
         |    Изолированный профиль vN     |                                  |
         |<--------------------------------|                                  |
         | 6. POST /api/device/ack         |                                  |
         |-------------------------------->|                                  |
```

### Основные сущности и идентификаторы

| Сущность | Формат / Тип | Назначение | Область действия |
| :--- | :--- | :--- | :--- |
| **`invite_token`** | Алфавитно-цифровая строка (18 символов) | Токен приглашения администратора (`DeviceInvite`, `id: "inv_<12_hex>"`). Может ссылаться на существующий `sub_id` либо создавать подписку из `template_sub_id` и параметров тарифа. | Погашение через бота или `enroll/start`; ограничен по `max_uses`, `expires_at`, `allowed_tg_id` и `revoked`. |
| **`request_id`** | `"enr_<12_alnum>"` (онлайн) или строка (офлайн, например `"off_req_..."`) | Идентификатор конкретной сессии привязки (`EnrollmentRequest`). | Одноразовый цикл: `pending` / `awaiting_admin` -> `approved` -> `completed` (или `rejected` / `expired`). |
| **`user_code`** | 6 десятичных цифр (`100000..=999999`), отображается как `123 456` | Короткий код подтверждения для ручного ввода в Telegram-боте или админ-панели. Нормализуется отбрасыванием нецифровых символов (`normalize_user_code`). | Уникален среди активных запросов (`pending`, `awaiting_admin`, `approved`). |
| **`device_id`** | `"dev_<16_hex>"` | Постоянный идентификатор зарегистрированного устройства (`EnrolledDevice`). | Привязан к одному `sub_id` и публичным ключам устройства. |
| **`access_token`** | `TACHYON-DEV-V1.<payload_b64>.<sig_b64>` | Подписанный панелью токен доступа устройства, привязанный к отпечатку ключа `cnf_jkt` (`key_thumbprint`) и ротируемому `token_id`. | Используется только со схемой `Authorization: DPoP` и доказательством `DPoP` (RFC 9449). |
| **`bundle_id`** | `"bnd_<16_hex>"` | Уникальный идентификатор конкретного файла офлайн-бандла `TACHYON-BUNDLE-V1`. | Привязывается в `EncryptedBundleHeader` и в квитанции `OfflineVersionAck`. |
| **`profile_version`** | `u64` (начинается с `1`, монотонно растет) | Версия конфигурации устройства. Инкрементируется при обновлении профиля (`queue_device_update`) или ротации VPN-ключей (`rotate_device_credentials`). | Контроль отката на клиенте (`profile_version > installed_version`) и отслеживание статуса синхронизации (`last_issued_version`, `last_applied_version`). |

### Разделение сроков действия (TTL)

В протоколе строго разделены четыре независимых таймера:

| Таймер / Поле | Значение по умолчанию / Семантика | Где проверяется | Что происходит при истечении |
| :--- | :--- | :--- | :--- |
| **`ENROLL_REQUEST_TTL_SECS`** | `300` сек (5 мин) для онлайн-запроса; **`OFFLINE_REQUEST_TTL_SECS`** = `1800` сек (30 мин) для `created_at` в `OfflineEnrollRequest` | Панель при импорте, подтверждении и `poll` | Статус переходит в `"expired"` (HTTP `410` на `poll`). Клиент создает новый запрос. |
| **`bundle_expires_at`** | `issued_at + ttl` (`DEFAULT_BUNDLE_TTL_SECS = 86400`, т.е. 24 часа, если `ttl <= 0`) | Клиент в `open_device_bundle` (`now >= bundle_expires_at`) | Файл `.tachyon-bundle` отклоняется с `BundleExpired` (`"bundle_expired"`). Уже установленный рабочий профиль НЕ затрагивается. |
| **`sub_expires_at`** / `SubscriptionConfig.expiry_time` | UNIX-время в секундах (`0` = без срока) | Панель (`is_subscription_active_for_device`) и ядро `tachyon-core` | При истечении `authenticate_device_request` возвращает HTTP `403`, а прокси-узлы прекращают обслуживание трафика. |
| **`credentials_expires_at`** / `DeviceVpnCredentials.credentials_expires_at` | UNIX-время в секундах (`0` = наследовать срок подписки) | Панель (`authenticate_device_request`, `build_synthetic_device_client`) и ядро | Истекают только VPN-ключи конкретного устройства без влияния на другие устройства подписки. Применяется `min(client.expiry_time, credentials_expires_at)` при обоих ненулевых значениях. |

---

## 2. Режимы доставки и обратная совместимость

### Режимы доставки (`delivery_mode`)

Поле `delivery_mode` задается на уровне подписки (`SubscriptionConfig.delivery_mode`), приглашения (`DeviceInvite.delivery_mode`) и опционально переопределяется на устройстве (`EnrolledDevice.delivery_mode`). Значение по умолчанию: `https_tg_fallback`.

| Каноническое значение | Алиасы при нормализации | Описание поведения | Разрешенные переопределения на устройстве |
| :--- | :--- | :--- | :--- |
| **`https`** | `https`, `https_only` | Обмен профилями и подтверждения выполняются строго через HTTPS API панели (`/api/device/*`). Отправка офлайн-файлов через Telegram запрещена. | Только `https`. |
| **`https_tg_fallback`** | Любое иное значение (по умолчанию) | Основной канал: HTTPS API панели. При недоступности API клиент и панель переходят на обмен файлами/URI через Telegram-бота (`OfflineEnrollRequest`, `TACHYON-BUNDLE-V1`, `OfflineVersionAck`). | `https`, `https_tg_fallback`, `tg_only`. |
| **`tg_only`** | `tg_only`, `telegram_only`, `telegram` | Клиент не обращается к HTTPS API панели для получения профиля; вся доставка обновлений и подтверждений идет через подписанные/зашифрованные файлы и URI в Telegram-боте или локальном переносе. | Только `tg_only`. |

Если у устройства задано `delivery_mode == ""`, оно наследует политику подписки. Если запрашиваемое для устройства переопределение запрещено политикой подписки (`!is_delivery_mode_allowed(sub_mode, dev_mode)`), действует политика подписки (`effective_delivery_mode` возвращает `sub_norm`), а при явной попытке смены через API/UI возвращается ошибка.

Состояния синхронизации устройства (`EnrolledDevice.sync_state`) и канала (`last_sync_channel`):
- `sync_state`: `"idle"` | `"file_sent"` | `"awaiting_confirmation"` | `"applied"` | `"update_queued"`
- `last_sync_channel`: `"https"` | `"telegram_file"` | `"offline_file"`

### Обратная совместимость (`allow_legacy_sub_url` и `tachyon://ticket/` v1)

1. **Флаг `SubscriptionConfig.allow_legacy_sub_url` (по умолчанию `true`):**
   - Когда `true`, функция `effective_inbound_clients` сохраняет в таблице клиентов входов базовую запись подписки `ClientRecord` (для работы по классическому постоянному URL/QR подписки) одновременно с изолированными записями `dev:<device_id>` активных устройств.
   - Когда `false`, базовая запись подписки исключается из активных входов ядра; работают исключительно привязанные устройства (`dev:<device_id>`), что полностью устраняет утечку общих ссылок.
2. **Поддержка `tachyon://ticket/` v1:**
   - Существующие клиенты могут встретить устаревшие ссылки формата `tachyon://ticket/<...>` (v1), выдававшиеся до внедрения протокола v2 (`PROTOCOL_VERSION = 2`).
   - Клиенты обязаны отличать URI-схему по префиксу: `tachyon://invite/...` и `tachyon://enroll/...` запускают поток v2 с ключами устройства и DPoP, тогда как `tachyon://ticket/...` обрабатывается исключительно как legacy-импорт при активном `allow_legacy_sub_url` на стороне панели.
   - Рекомендуемый путь миграции для администратора: перевести пользователей на v2 (`tachyon://invite/`), убедиться в привязке всех устройств в панели и отключить `allow_legacy_sub_url = false` на подписке.

---

## 3. Криптографические примитивы

Во всех структурах используется **Base64url без дополнения `=`** (`RFC 4648 Section 5`, `URL_SAFE_NO_PAD`), если явно не указано иное. В `parse_offline_enroll_request` и `parse_offline_version_ack` допускается также стандартный Base64 в качестве резерва декодирования. Подписи ECDSA P-256 кодируются в фиксированном 64-байтном формате IEEE P1363 (`r || s`, `Signature::to_bytes()`).

### 3.1. Ключ идентичности панели (`PanelIdentityKey`)

- **Алгоритм:** ECDSA P-256 (`ES256`, кривая NIST P-256 / secp256r1).
- **Формат публичного ключа:** X.509 SubjectPublicKeyInfo (SPKI) DER, закодированный в `b64url` (`public_spki_b64`). Приватный ключ хранится на панели в PKCS#8 PEM (`private_pkcs8_pem`).
- **Вычисление `key_id` и `fingerprint` (`compute_panel_fingerprint`):**
  1. Вычисляется `digest = SHA-256(spki_der)` (32 байта).
  2. `key_id` = первые 16 шестнадцатеричных символов `digest` в нижнем регистре (8 байт).
  3. `fingerprint` (`panel_fp`) = первые 16 шестнадцатеричных символов `digest` в верхнем регистре, сгруппированные по 4 символа с префиксом `TP-`:
     `TP-XXXX-XXXX-XXXX-XXXX`.
- **Репликация в Master HA:** `PanelIdentityKey` реплицируется с активного Master на Standby, чтобы при аварийном переключении (failover) сохранялись `panel_fp` и доверие к подписям на уже привязанных устройствах.

### 3.2. Ключи клиента и защищенное хранилище

Каждое устройство при первой инициализации (или при сбросе привязки) генерирует две независимые пары ключей. Приватные ключи **никогда не покидают устройство**:

1. **Ключ подписи (ECDSA P-256):**
   - Публичный ключ передается в `sign_pub_b64` (SPKI DER, `b64url`).
   - Отпечаток ключа для привязки DPoP (`key_thumbprint`, `cnf_jkt`): `B64_URL(SHA-256(spki_der))`.
2. **Ключ шифрования (X25519):**
   - Публичный ключ передается в `enc_pub_b64` (ровно 32 байта в `b64url`; нулевой ключ из 32 нулевых байтов отвергается).

**Требования к платформенному хранилищу приватных ключей:**
- **Windows (`Tachyon Desktop`):** шифрование через Windows DPAPI (`CryptProtectData`) или Windows Credential/CNG Key Storage.
- **macOS / iOS (`Tachyon Desktop` / `Tachyon Proxy`):** Apple Keychain Services (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`, при возможности Secure Enclave для P-256).
- **Android (`Tachyon Proxy`):** Android Keystore System (аппаратный TEE/StrongBox для P-256 и зашифрованный `EncryptedSharedPreferences` / Keystore-обертка для X25519).
- **Linux (`Tachyon Desktop`):** Secret Service API (libsecret) или файл конфигурации с правами `0600` и привязкой к учетной записи пользователя.
- **OpenWrt (`Tachyon`):** постоянное хранилище во флеш-памяти (например, `/etc/tachyon/device-keys.json` с правами `0600`, владелец `root:root`, за пределами `/tmp`, чтобы ключи переживали перезагрузку).

### 3.3. Доказательство владения ключом (Proof-of-Possession, PoP)

Используется при регистрации и опросе статуса для криптографической привязки ключей и защиты от подмены метаданных устройства.

1. **Транскрипт старта привязки (`POP_ENROLL_DOMAIN`):**
   - Доменный разделитель: `"tachyon-enroll-pop-v1\n"`
   - Подписываемые байты (`canonical_enroll_pop_bytes`, все поля `trim()`, разделитель `0x0A` `\n`, без завершающего `\n`):
     ```text
     tachyon-enroll-pop-v1
     <nonce_b64>
     <enc_pub_b64>
     <platform>
     <device_name>
     ```
   - Ограничения: `nonce_b64` после декодирования должен содержать от `12` до `64` байт включительно; `platform` от `1` до `32` символов (в нижнем регистре); `device_name` от `1` до `80` символов.
   - Подпись: ECDSA P-256 (`r || s`) приватным ключом подписи устройства -> `pop_sig_b64`.

2. **Транскрипт опроса привязки (`POP_POLL_DOMAIN`):**
   - Доменный разделитель: `"tachyon-poll-pop-v1\n"`
   - Подписываемые байты (`canonical_poll_pop_bytes`, поля `trim()`, без завершающего `\n`):
     ```text
     tachyon-poll-pop-v1
     <request_id>
     <nonce_b64>
     ```
   - Подпись: ECDSA P-256 (`r || s`) тем же ключом подписи устройства -> `pop_sig_b64`.

3. **Транскрипт офлайн-квитанции (`OFFLINE_ACK_DOMAIN`):**
   - Доменный разделитель: `"tachyon-offline-ack-v1\n"`
   - Подписываемые байты (`canonical_offline_ack_bytes`, без завершающего `\n`):
     ```text
     tachyon-offline-ack-v1
     <device_id>
     <applied_version>
     <bundle_id>
     <applied_at>
     ```
   - Здесь `<applied_version>` и `<applied_at>` - десятичные ASCII-представления целых `u64` и `i64`.

### 3.4. Привязка токена и DPoP (RFC 9449)

**Формат `access_token` (`issue_device_access_token`):**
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

**Заголовки каждого защищенного HTTP-запроса клиента:**
- `Authorization: DPoP TACHYON-DEV-V1.<payload_b64>.<sig_b64>` (префикс `"DPoP "` или `"dpop "`)
- `DPoP: <hdr_b64>.<body_b64>.<sig_b64>`

**Структура DPoP JWS (`ES256`):**
- Заголовок (`hdr_b64`):
  ```json
  {
    "typ": "dpop+jwt",
    "alg": "ES256"
  }
  ```
- Тело (`body_b64`):
  ```json
  {
    "htm": "POST",
    "htu": "https://panel.example.com/api/device/profile",
    "iat": 1700000020,
    "jti": "unique-jti-min-8-chars",
    "ath": "<B64_URL(SHA-256(access_token_ascii_bytes))>"
  }
  ```
- Подпись (`sig_b64`): ECDSA P-256 (`r || s`) приватным ключом подписи устройства над ASCII-строкой `"{hdr_b64}.{body_b64}"`.

**Серверные проверки `verify_dpop_proof` и `authenticate_device_request`:**
1. Валидность подписи `TACHYON-DEV-V1` ключом панели, проверка `claims.v == 1`, непустых `device_id` и `token_id`.
2. Устройство существует; `status` равен `"active"` (при `"paused"` или `"revoked"` -> HTTP `403`).
3. Совпадение `device.token_id == claims.token_id` и `device.key_thumbprint == claims.cnf_jkt` (в постоянном времени; при несовпадении -> HTTP `401`).
4. Проверка заголовка DPoP (`typ` == `"dpop+jwt"` без учета регистра, `alg == "ES256"`) и подписи JWS публичным ключом `device.sign_pub_b64`.
5. `htm` совпадает с HTTP-методом без учета регистра; `htu` (без `?query`) оканчивается на ожидаемый путь (например, `/api/device/profile`).
6. `|now - iat| <= DPOP_SKEW_SECS` (`120` сек).
7. `ath` совпадает с `B64_URL(SHA-256(raw_token))` в постоянном времени.
8. `jti` имеет длину `8..=128` символов и не встречался ранее для данного `device_id` в окне `DPOP_SKEW_SECS * 2` (`240` сек, защита от replay).
9. Срок VPN-ключей устройства (`credentials_expires_at == 0 || now < credentials_expires_at`) и активность подписки (`is_subscription_active_for_device`, иначе HTTP `403`).

---

## 4. Форматы URI, QR-кодов и файлов обмена

Во всех URI приглашения и привязки **запрещено** передавать постоянные URL подписки (`sub_url`), UUID, пароли и приватные ключи VPN.

### 4.1. Приглашение: `tachyon://invite/<b64url>`

Кодируется функцией `encode_invite_uri`. Содержит только параметры обнаружения панели/бота, токен приглашения и якорь доверия панели:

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

Клиент обязан сохранить `panel_pub_key` и `panel_fp` из приглашения как **закрепленный якорь доверия** для последующей проверки бандлов и ответов панели.

### 4.2. Прямая привязка на том же устройстве: `tachyon://enroll/<b64url>`

Кодируется функцией `encode_enroll_deeplink` и отправляется ботом при нажатии кнопки привязки на текущем устройстве:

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

### 4.3. Офлайн-запрос на привязку: `tachyon://enroll-req/<b64url>` и файл `.tachyon-req`

Создается устройством в режиме `tg_only` или при недоступности HTTPS API панели. Парсер панели `parse_offline_enroll_request` принимает три равноправных представления:
- URI `tachyon://enroll-req/<b64url>`
- URI `tachyon://enroll-req?<b64url>` (часть до `#` или `?` после префикса)
- Содержимое файла `.tachyon-req` в виде чистого JSON (`OfflineEnrollRequest`, `TACHYON-REQ-V1`)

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

При импорте (`verify_offline_enroll_request`) панель проверяет:
1. `v == 1` и `kind == "offline_enroll_request"`.
2. Непустой `request_id` и 6-значный `user_code`.
3. Окно свежести `|now - created_at| <= OFFLINE_REQUEST_TTL_SECS` (`1800` сек, если `created_at > 0`).
4. Подпись PoP по схеме `POP_ENROLL_DOMAIN`.
5. Идемпотентность: повторный импорт той же пары `(request_id, nonce_b64)` возвращает уже существующий `EnrollmentRequest`.

### 4.4. Офлайн-подтверждение версии: `tachyon://ack/<b64url>` и файл `.tachyon-ack`

Создается устройством после успешного применения бандла `.tachyon-bundle` в режиме `tg_only` или когда HTTPS API недоступен. Парсер панели `parse_offline_version_ack` принимает:
- URI `tachyon://ack/<b64url>`
- URI `tachyon://ack?<b64url>`
- Файл `.tachyon-ack` в виде чистого JSON (`OfflineVersionAck`, `TACHYON-ACK-V1`)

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

### 4.5. Ссылки Telegram deep-link

Используются при наличии `bot_username` (без ведущего `@`):
- Погашение приглашения: `https://t.me/<bot>?start=inv_<token>`
- Подтверждение онлайн-запроса привязки в боте: `https://t.me/<bot>?start=enr_<request_id>`

---

## 5. HTTP API онлайн-привязки и обновлений

Все временные метки (`iat`, `expires_at`, `applied_at`, `created_at`) передаются в UNIX-времени (секунды, `i64`). Если активна нода в режиме Master HA `standby`, все операции выпуска привязок и свежих профилей отклоняются со статусом `503 Service Unavailable` (`assert_authoritative_issuer`).

### 5.1. `GET /api/device/info`

Публичная точка обнаружения параметров панели (не требует DPoP).

- **Ответ `200 OK`:**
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
- **Коды статуса:**
  - `200` - параметры панели получены.
  - `503` - узел является резервной копией Master HA (`standby`).

### 5.2. `POST /api/device/enroll/start`

Инициирует онлайн-сессию привязки устройства (`start_online_enrollment`). Ограничение частоты запросов: не более `20` запросов за `300` секунд с одного IP-адреса (`enroll_ip:<client_ip>`).

- **Тело запроса (JSON):**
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
  Поле `invite_token` опционально (может быть пустым или опущено при привязке к существующей подписке через Telegram-бота).
- **Ответ `200 OK` (или `201 Created`):**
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
- **Коды статуса:**
  - `200` / `201` - запрос создан.
  - `400` - некорректные поля (`device_name`, `platform`), неверная PoP-подпись, недействительное / просроченное / отозванное / исчерпанное приглашение.
  - `429` - превышен rate-limit по IP (`20` запросов за `300` сек).
  - `503` - панель находится в роли Master HA `standby`.

### 5.3. `POST /api/device/enroll/poll`

Опрашивает состояние запроса привязки с подтверждением PoP (`poll_online_enrollment`). При статусе `"approved"` финализация выполняется **атомарно и однократно**: запрос переходит в `"completed"`, создается `EnrolledDevice` и выпускается `access_token`.

- **Тело запроса (JSON):**
  ```json
  {
    "request_id": "enr_AbCdEf123456",
    "nonce_b64": "<same_nonce_b64_from_start>",
    "pop_sig_b64": "<B64_URL(POP_POLL_DOMAIN_sig)>"
  }
  ```
- **Ответ `200 OK` (ожидание подтверждения):**
  ```json
  {
    "status": "pending"
  }
  ```
  Возможен также `"status": "awaiting_admin"`, если политика подписки или приглашения требует ручного подтверждения администратором.
- **Ответ `200 OK` (успешное завершение, однократно):**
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
- **Коды статуса:**
  - `200` - получено текущее состояние (`pending`, `awaiting_admin` или финализация `completed`).
  - `400` - неизвестный статус запроса.
  - `401` - несовпадение `nonce_b64` или ошибка `verify_poll_pop` (увеличивает `failed_attempts`).
  - `403` - запрос отклонен (`"rejected"`) или подписка стала неактивной.
  - `404` - `request_id` не найден.
  - `409` - запрос уже завершен ранее (`"completed"`, защита от повторного использования) или достигнут `device_limit` подписки.
  - `410` - срок действия запроса истек (`"expired"`).
  - `429` - превышено `MAX_ENROLL_ATTEMPTS` (`5`) неудачных попыток (запрос автоматически переводится в `"rejected"`).
  - `503` - панель находится в роли Master HA `standby`.

### 5.4. `POST /api/device/profile`

Запрашивает актуальный профиль устройства. Требует заголовки `Authorization: DPoP <access_token>` и `DPoP: <jws>` (`authenticate_device_request`).

- **Тело запроса (JSON):**
  ```json
  {
    "installed_version": 0,
    "prefer_bundle": true
  }
  ```
- **Ответ `200 OK` (актуальный профиль или зашифрованный бандл):**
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
  Если `installed_version >= current_profile_version`, панель может вернуть `304 Not Modified` или `200 OK` с `"up_to_date": true`.
- **Коды статуса:**
  - `200` / `304` - профиль выдан или уже актуален.
  - `401` - отсутствует/невалиден `Authorization: DPoP` или `DPoP`, токен ротирован, не совпадает `cnf_jkt`, просрочен `iat`, либо повторно использован `jti`.
  - `403` - устройство отозвано (`revoked`), приостановлено (`paused`), истек `credentials_expires_at` либо отключена/просрочена подписка.
  - `503` - панель находится в роли Master HA `standby`.

### 5.5. `POST /api/device/ack`

Подтверждает применение версии профиля по HTTPS (`authenticate_device_request` + `record_device_https_ack`).

- **Тело запроса (JSON):**
  ```json
  {
    "applied_version": 1,
    "status": "applied",
    "channel": "https",
    "vpn_connected": true
  }
  ```
- **Ответ `200 OK`:**
  ```json
  {
    "ok": true,
    "device_id": "dev_0123456789abcdef",
    "last_applied_version": 1,
    "sync_state": "applied",
    "update_queued": false
  }
  ```
  Если `status` отличается от `"applied"` (без учета регистра), `sync_state` переводится в `"awaiting_confirmation"`.
- **Коды статуса:** `200`, `400`, `401`, `403`.

### 5.6. `POST /api/device/offline-ack`

Принимает подписанную устройством квитанцию `OfflineVersionAck` (например, загруженную с другого устройства или через вспомогательный ретранслятор). Заголовки DPoP не требуются, так как аутентификация обеспечивается подписью `ES256` самого устройства (`verify_and_apply_offline_ack`).

- **Тело запроса (JSON или строка URI `tachyon://ack/<b64url>`):**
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
- **Ответ `200 OK`:**
  ```json
  {
    "ok": true,
    "device_id": "dev_0123456789abcdef",
    "last_applied_version": 2,
    "sync_state": "applied",
    "last_sync_channel": "offline_file"
  }
  ```
- **Коды статуса:**
  - `200` - квитанция принята и проверена.
  - `400` - неверный формат (`v != 1` / `kind != "offline_version_ack"`) или недействительная подпись P-256.
  - `403` - устройство отозвано.
  - `404` - `device_id` не найден.

---

## 6. Формат зашифрованных офлайн-бандлов (`TACHYON-BUNDLE-V1`, `.tachyon-bundle`)

Файл `.tachyon-bundle` представляет собой JSON-объект `TachyonEncryptedBundle` в кодировке UTF-8. Профиль внутри зашифрован строго под X25519-ключ целевого устройства и подписан ECDSA P-256 ключом панели.

### 6.1. Структура `TachyonEncryptedBundle` и `EncryptedBundleHeader`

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
    "sub_remark": "Домашняя",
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

Точные значения `header.kind`:
- `"offline_enroll_response"` - первичный ответ на `OfflineEnrollRequest` (обязательно содержит `request_nonce_b64`).
- `"profile_update"` - последующее обновление профиля (поле `request_nonce_b64` пустое и при сериализации опускается за счет `skip_serializing_if = "String::is_empty"`).

### 6.2. Алгоритм запечатывания (`seal_device_bundle`)

1. Генерируется одноразовая эфемерная пара ключей X25519 (`eph_secret`, `eph_pub`) и случайный 12-байтный nonce (`nonce_12`).
2. Формируется `header` и сериализуется в компактный JSON `header_bytes = serde_json::to_vec(&header)`.
3. Полезная нагрузка профиля сжимается алгоритмом gzip (`Compression::default()`): `compressed = gzip(JSON(inner_profile))`.
4. Вычисляется общий секрет ECDH: `shared = X25519(eph_secret, recipient_x25519_pub)`.
5. Ключ шифрования выводится через HKDF-SHA256:
   - `salt = SHA-256(header_bytes)`
   - `ikm = shared` (32 байта)
   - `info = b"tachyon-device-bundle-v1"` (`BUNDLE_HKDF_INFO`)
   - `aead_key` = 32 байта результата `HKDF::expand`.
6. Шифрование выполняется алгоритмом `ChaCha20-Poly1305` с `nonce_12` и ассоциированными данными `AAD = header_bytes`:
   `ciphertext = ChaCha20Poly1305_Encrypt(key = aead_key, nonce = nonce_12, plaintext = compressed, aad = header_bytes)`.
7. Панель подписывает заголовок и шифротекст ключом `PanelIdentityKey` (ECDSA P-256):
   `sig_input = b"tachyon-bundle-sig-v1\n" || header_bytes || b"\n" || ciphertext`
   `panel_sig = ECDSA_P256_Sign(panel_sk, sig_input)`.

> **Важно для кросс-языковых клиентов (Go / Swift / Kotlin / Rust):** при проверке подписи и при вычислении `SHA-256(header_bytes)` / `AAD` необходимо использовать каноническую сериализацию `EncryptedBundleHeader` с тем же порядком полей, что в структуре Rust (без пробелов), либо сохранять сырые байты объекта `"header"` из исходного JSON без переупорядочивания ключей. В эталонной реализации `open_device_bundle` используется сериализация `serde_json::to_vec(&bundle.header)` с точным порядком полей структуры `EncryptedBundleHeader`.

### 6.3. Строгий чек-лист верификации на клиенте (`open_device_bundle`)

Клиенты обязаны выполнять проверки строго в указанном порядке и возвращать детерминированный код отказа (`BundleRejectReason`):

| Шаг | Проверка | Код отказа (`BundleRejectReason`) |
| :---: | :--- | :--- |
| **1** | `bundle.format == "tachyon-bundle-v1"` и `bundle.header.v == 1`. | `invalid_format` (`InvalidFormat`) |
| **2** | **Закрепленный якорь доверия панели (trust anchor):** вычислить отпечаток `trusted_panel_pub_b64` (из приглашения, завершенного онлайн-enrollment или независимой внеполосной сверки) и проверить в постоянном времени совпадение с `expected_panel_fp` И с `bundle.header.panel_fp`. **ЗАПРЕЩЕНО доверять ключу или отпечатку только из самого файла бандла (self-signed TOFU запрещен!).** | `untrusted_panel_fingerprint` (`UntrustedPanelFingerprint`) |
| **3** | Проверить ECDSA P-256 подпись `panel_sig_b64` публичным ключом панели над `tachyon-bundle-sig-v1\n<header_bytes>\n<ciphertext>`. | `invalid_signature` (`InvalidSignature`) |
| **4** | Проверить привязку получателя в постоянном времени: `header.recipient_enc_pub_b64 == local_enc_pub_b64` и `header.recipient_sign_pub_b64 == local_sign_pub_b64`. | `wrong_recipient` (`WrongRecipient`) |
| **5** | Если ожидается ответ на первичный офлайн-запрос (`expected_request_nonce` задан), проверить `header.request_nonce_b64 == expected_request_nonce` в постоянном времени. | `nonce_mismatch` (`NonceMismatch`) |
| **6** | Проверить срок годности самого файла: если `header.bundle_expires_at > 0` и `now >= header.bundle_expires_at`, отклонить. | `bundle_expired` (`BundleExpired`) |
| **7** | **Защита от отката (anti-rollback):** если `header.profile_version <= installed_version`, отклонить. | `rollback_rejected` (`RollbackRejected`) |
| **8** | Декодировать `ephemeral_x25519_pub_b64` (32 байта, не все нули) и `nonce_12_b64` (12 байт), вычислить X25519 ECDH, вывести `aead_key` через HKDF-SHA256 и расшифровать `ChaCha20-Poly1305` с `aad = header_bytes`. | `decryption_failed` (`DecryptionFailed`) |
| **9** | Распаковать gzip и разобрать внутренний JSON-профиль. | `corrupt_payload` (`CorruptPayload`) |
| **10** | Атомарно провалидировать профиль в `tachyon-core` перед переключением. **При любой ошибке шагов 1-9 или ошибке применения ядром последний рабочий профиль (Last Known Good, LKG) обязан остаться нетронутым и активным.** | - |

---

## 7. Изоляция учетных данных, протоколы с общим секретом, частичный отзыв и разделение ролей HA

### 7.1. Изоляция учетных данных на устройство (`DeviceVpnCredentials`)

Каждое привязанное устройство получает уникальный набор секретов, генерируемый функцией `generate_device_vpn_credentials`:
- `vpn_uuid` - уникальный UUIDv4
- `vpn_password` - уникальный 24-символьный пароль
- `wg_private_key`, `wg_public_key` - отдельная пара ключей WireGuard/AmneziaWG
- `wg_client_ip` - уникальный адрес из пула `10.66.10..250.2..254/32` (`allocate_next_wg_ip`)
- `credentials_version` (`u64`), `credentials_expires_at` (`i64`)

При синтезе конфигурации входов (`build_synthetic_device_client`, `effective_inbound_clients`):
- У каждого активного устройства создается отдельная запись с `id = "dev:<device_id>"` и именем `core_user_name = "<base> [dev:<device_id>]"` (или `"dev:<device_id>"`, если базовое имя пустое).
- Отзыв одного устройства (например, потерянного телефона) удаляет только его запись `dev:<device_id>` и НЕ затрагивает ключи других устройств той же подписки (ноутбука, роутера).

### 7.2. Матрица протоколов с общими учетными данными (`SHARED_CREDENTIAL_PROTOCOLS`)

Ряд протоколов в `tachyon-core` на стороне входа используют единый общий секрет вместо таблицы `users[]` / `peers[]`:

| Протокол (`SHARED_CREDENTIAL_PROTOCOLS`) | Изоляция на уровне пользователя в `tachyon-core` | Поведение при отзыве одного устройства |
| :--- | :--- | :--- |
| `shadowsocks` | Нет (единый пароль входа; исключение - многопользовательские режимы вне базового входа) | Панель фиксирует протокол в `RevocationPlan.shared_credential_protocols`. Требуется ротация общего секрета входа и перевыпуск профилей активным устройствам. |
| `snell` | Нет (единый PSK входа) | Требуется ротация общего PSK на входе и обновление активных устройств. |
| `openconnect` | Зависит от общего профиля/пароля входа в конфигурации `tachyon-core` | Помечается в `shared_credential_protocols` для принудительной ротации при отзыве. |
| `mtproto` | Нет (единый секрет прокси-входа) | Помечается в `shared_credential_protocols`; для полного отзыва необходима ротация секрета входа. |
| `masque` | Нет (единые параметры входа в базовом режиме) | Помечается в `shared_credential_protocols` для уведомления администратора и ротации. |

Все остальные протоколы с индивидуальными записями (`vless`, `vmess`, `trojan`, `hysteria2`, `tuic`, `anytls`, `naive`, `tewfai`, `wireguard`, `amneziawg`, `mieru` и др.) поддерживают немедленный точечный отзыв одного устройства без ротации соседних устройств.

### 7.3. Семантика частичного отзыва в кластере (`RevocationStatus`)

При вызове `initiate_device_revocation` устройство переводится в статус `"revoked"`, его `token_id` заменяется на `"revoked_<16_hex>"`, незавершенные заявки с той же парой ключей переводятся в `"rejected"`, а попытка разблокировки (`set_device_paused(..., false)`) отклоняется.

Для отслеживания применения отзыва по всему кластеру создается структура `RevocationStatus`:
- `target_nodes`: список всех затронутых узлов: локальный узел `"local"` (если есть локальные входы) и каждая включенная управляемая дочерняя нода (`RemoteNodeRecord` с `node_type == "managed"` и `role != "relay"`).
- Для каждого узла хранится `RevocationNodeEntry`: `node_id`, `node_name`, `inbound_tags`, `applied`, `applied_at`, `last_error`, `attempts`.
- Счетчики состояния:
  - `applied_count()` - число узлов с `applied == true`.
  - `total_count()` - общее число целевых узлов.
  - `is_complete()` - `total_count() > 0 && applied_count() == total_count()`.
- Если часть нод недоступна по сети, панель честно отображает частичный отзыв (`"Отзыв применён на X из Y входов"` вместо ложного успеха) и учитывает устройство в `count_partial_revocations`. Когда недоступная нода возвращается в строй и проходит полную синхронизацию, `reconcile_pending_revocations_for_node` переводит записи в `applied = true` и проставляет `completed_at`.

### 7.4. Разделение полномочий Master HA и Bot HA

1. **Авторитетность выпуска (`assert_authoritative_issuer`):**
   - Если `master_ha.enabled == true` и `master_ha.role == "standby"`, панель не имеет права выпускать приглашения, принимать или подтверждать привязки, ротировать VPN-ключи и инициировать отзывы, даже если Telegram Bot HA переключился на резервный узел.
   - При отказе возвращается ошибка `503 Service Unavailable`.
2. **Дедупликация событий Telegram (`record_tg_event_once`):**
   - Панель хранит ограниченный кольцевой буфер `processed_tg_events` (до `MAX_PROCESSED_TG_EVENTS = 2048` ключей).
   - Повторная доставка того же callback или update при переключении Bot HA игнорируется без дублирования устройств.
3. **Идентификация владельца:**
   - Принадлежность подписок пользователю (`user_accessible_sub_ids`, `can_tg_user_access_sub`) определяется исключительно по числовому `tg_id` (`i64`). Сопоставление по Telegram `username` строго запрещено.

---

## 8. Матрица режимов отказа и восстановления

| Сценарий | Состояние каналов | Поведение при первичной привязке | Поведение при обновлении профиля | Поведение уже подключенных устройств |
| :--- | :--- | :--- | :--- | :--- |
| **HTTPS работает, Telegram недоступен** | API панели доступен; бот недоступен | Клиент вызывает `/api/device/enroll/start` и получает `user_code`; администратор одобряет запрос прямо в веб-панели (`admin_approve_enrollment`), клиент завершает `/api/device/enroll/poll`. | Клиент обновляется и подтверждает версии штатно через `/api/device/profile` и `/api/device/ack` с DPoP. | Штатная работа без деградации. |
| **API панели недоступен, Telegram работает** | HTTPS до панели заблокирован или недоступен; бот на связи | В режиме `https_tg_fallback` или `tg_only` клиент генерирует `OfflineEnrollRequest` (`tachyon://enroll-req/...` или `.tachyon-req`), пользователь передает его боту, бот (через активный Master) выдает зашифрованный `.tachyon-bundle` (`offline_enroll_response`). | Панель (или админ) выдает обновленный `.tachyon-bundle` (`profile_update`) через бота; после импорта клиент формирует `tachyon://ack/...` или `.tachyon-ack`. | Существующие VPN-туннели работают непрерывно; обновление выполняется офлайн-файлами. |
| **Панель (Master) недоступна, Bot HA резервный активен** | Master offline; резервный бот отвечает | Новые привязки и выдача свежих профилей **заблокированы** политикой `assert_authoritative_issuer` (standby не выпускает ключи). Бот информирует о временной недоступности Master до его восстановления или промоута Master HA. | Выпуск новых версий приостановлен до восстановления активного Master или завершения failover Master HA. | Уже настроенные устройства продолжают работать по текущему профилю. |
| **Недоступны и панель, и Telegram** | Оба управляющих канала отключены | Новая привязка невозможна (включается локальный экран повтора/ожидания). | Обновления откладываются до появления любого из каналов. | Устройства продолжают работать на сохраненном профиле LKG до истечения `sub_expires_at` / `credentials_expires_at` (если они ненулевые). |
| **Поврежденный / просроченный / чужой / откатный бандл** | Передача `.tachyon-bundle` с ошибкой или атакой | Отклоняется на этапе `open_device_bundle` с кодом из `BundleRejectReason` (`invalid_format`, `untrusted_panel_fingerprint`, `invalid_signature`, `wrong_recipient`, `nonce_mismatch`, `bundle_expired`, `rollback_rejected`, `decryption_failed`, `corrupt_payload`). | Файл игнорируется, клиент показывает точную причину отклонения. | Профиль LKG и ключи устройства **не изменяются**; активное соединение не сбрасывается. |
