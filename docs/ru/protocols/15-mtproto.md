# 15. MTProto (Туннель `tachyon-core` / Fast `mtproxy` / Telegram WebSocket KWS)

| Параметр | Значение |
| :--- | :--- |
| **Роль в `tachyon-ui`** | `Inbound` + `Outbound` + авто-мастер **Telegram WebSocket (KWS)** (`1-click`) |
| **L4-транспорт** | Только `TCP` (UDP не поддерживается). Outbound поддерживает режимы `""` (`mtproto`), `mtproxy` и `telegram-ws` / `kws` (`wss://kws{dc}.web.telegram.org/apiws`) |
| **TLS / REALITY / ACME** | Вкладка TLS для `inbound` и классического `outbound` скрыта (`none`). Для `telegram-ws` / `kws` outbound автоматически включает `tls: { enabled: true }` |
| **Статус в `tachyon-core 0.6.9`** | Полная поддержка в схеме (`check`) и рантайме (`run`) |

---

## Зачем нужен и как работает в `tachyon-core`

В стеке `tachyon-ui v0.4.15+` / `tachyon-core 0.6.9` протокол **`mtproto`** разделяется на два практических сценария:

1. **Inbound + Outbound `mtproto` / `mtproxy` (`tachyon-core ↔ tachyon-core`):**
   - Серверный `inbound` `type: "mtproto"` в `tachyon-core` — это **зашифрованный прокси-туннель `tachyon-core ↔ tachyon-core`**, который принимает **строго 32 hex-символа** (16 байт) секрета в `users[].secret` (без параметров `tls`, `transport` или `mode` в JSON ядра).
   - Он предназначен для связки клиентского/роутерного `tachyon-core` с серверным `tachyon-core` (в режимах `Standard (mtproto)` или `Fast (mtproxy)`), а **не** для прямой вставки ссылки `tg://proxy` в обычное приложение Telegram.
2. **Нативный обход блокировок для обычного Telegram: `Telegram WebSocket (KWS)` (`telegram-ws` / `kws`):**
   - Выходящий `outbound` `type: "mtproto"` со значением `"mode": "telegram-ws"` (или алиас `"kws"`) работает как локальный мост для **стандартного приложения Telegram** (на клиенте `tachyon-core`, роутере или при каскаде) — **в самом Telegram никаких прокси настраивать не нужно**.
   - Ядро перехватывает исходящие MTProto-соединения на IP-диапазоны дата-центров Telegram (`DC1..DC5`) и домены Telegram, извлекает целевой DC из `obfuscated2`-заголовка и туннелирует трафик по стандартному защищённому WebSocket `wss://kws{dc}[-1].web.telegram.org/apiws` с откатом на прямой TCP.

> [!IMPORTANT]
> **Ключевой инвариант `tachyon-core 0.6.9`:**
> - Для **Inbound** допускаются только поля `listen`, `listen_port`, `users: [{ "secret": "<32 hex>" }]` (с необязательными полями слушателя вроде `sniff`). Поля `transport`, `mode` и `tls` в `inbound` JSON ядра **отсутствуют**.
> - Для **Outbound** в режиме `telegram-ws` / `kws` адрес `server`, порт `server_port` и `secret` **не обязательны** — достаточно `type`, `tag`, `mode` и `tls: { "enabled": true }` (панель добавляет `tls` автоматически).
> - Если вы вставляете FakeTLS/DD секрет вида `ee...` или `dd...`, панель при сохранении и генерации конфига автоматически извлекает из него ровно 32 raw hex-символа.

---

## Скриншот формы в панели

![Форма настройки протокола MTProto в tachyon-ui](../../images/protocols/ru/proto-15-mtproto.png)

---

## Пошаговая настройка в `tachyon-ui`

### Способ A (рекомендуется для обычного Telegram): `Telegram WebSocket (KWS)` в 1 клик

1. Нажмите кнопку **`Telegram WebSocket (KWS)`** на **Дашборде** (в быстрых действиях), во вкладке **Исходящие (`#outbounds`)** или через палитру команд (`Ctrl+K`).
2. Панель вызовет `POST /api/core/telegram-ws-setup` и автоматически создаст:
   - Outbound `telegram-ws` (`type: "mtproto"`, `mode: "telegram-ws"`, `tls: { enabled: true }`);
   - **2 отдельных правила маршрутизации** перед `final`:
     1. `ip_cidr`: подсети дата-центров Telegram `DC1..DC5` → `telegram-ws`;
     2. `domain_suffix`: домены Telegram (`telegram.org`, `t.me`, `tdesktop.com`, `telegram.me`, `telesco.pe`) → `telegram-ws`.
3. Нажмите **`Применить`** для активации маршрута в `tachyon-core`.
4. Чтобы клиентские профили `sing-box` / `tachyon` (из подписок `GET /sub/{id}?format=singbox` или `tachyon`), скачиваемые пользователями на Desktop/Mobile/Router, **тоже автоматически получали KWS-мост для обычного Telegram**, включите тумблер **`Telegram WebSocket (KWS) в клиентских профилях`** в **Настройки → Подписки по умолчанию** (`sub_client_telegram_ws`).

### Способ B: Входящее и исходящее туннелирование `tachyon-core ↔ tachyon-core`

#### Входящее подключение (`Inbound`)

1. Откройте **Входящие (`Inbounds`) → Добавить** и выберите протокол **`mtproto`**.
2. Выберите пресет:
   - **`MTProto Standard`** — TCP-порт `8467`, режим клиентского/серверного моста `Standard (mtproto)`.
   - **`MTProto Fast (mtproxy)`** — TCP-порт `8467`, режим `Fast (mtproxy)` для ускоренного релея между узлами `tachyon-core`.
3. Сгенерируйте 32-hex секрет кнопкой в форме (или введите свой — `ee...`/`dd...` будет нормализован до 32 hex при генерации).
4. Сохраните и примените конфигурацию.

#### Исходящее подключение (`Outbound`)

1. Перейдите во вкладку **Исходящие (`Outbounds`) → Добавить** и выберите **`mtproto`**.
2. Выберите **Режим MTProto (`mode`)**:
   - **`Standard (mtproto)`** или **`Fast (mtproxy)`**: заполните `Сервер`, `Порт` и `Секрет` (32 hex) удалённого inbound `tachyon-core`.
   - **`Telegram WebSocket (telegram-ws)`** / **`kws`**: поля адреса, порта и секрета можно оставить пустыми — панель автоматически добавит `tls: { "enabled": true }` и пробросит локальный трафик Telegram на `wss://kws{dc}.web.telegram.org/apiws`.

---

## Разбор всех полей, переключателей и параметров

### Входящее подключение (`Inbound`)

| Поле в панели | Ключ `tachyon-core` JSON | Допустимые значения / дефолт | Назначение |
| :--- | :--- | :--- | :--- |
| **Адрес прослушивания** (`inb-listen`) | `listen` | IPv4/IPv6; дефолт `0.0.0.0` (или `::`) | Сетевой интерфейс прослушивания TCP |
| **Порт** (`inb-port`) | `listen_port` | `1..65535`; пресет `8467` | Входящий TCP-порт MTProto-туннеля `tachyon-core` |
| **Секрет** (`inb-mtp-secret`) | `users[].secret` | Строго 32 hex-символа (`[0-9a-f]{32}`) | Ключ доступа к инбаунду; префиксы `ee`/`dd` автоматически срезаются до 32 hex при записи в конфиг ядра |
| **Режим экспорта** (`inb-mtp-mode`) | *(только экспорт клиента)* `""`, `mtproxy`, `telegram-ws`, `kws` | По умолчанию `""` (`Standard`) | Какой `mode` подставляется при экспорте данного узла в клиентский JSON (`sing-box` / `tachyon`) |

### Исходящее подключение (`Outbound`)

| Поле в панели | Ключ `tachyon-core` JSON | Допустимые значения / дефолт | Назначение |
| :--- | :--- | :--- | :--- |
| **Режим MTProto** (`out-mtp-mode`) | `mode` *(если непустой)* | `""` (`mtproto`), `mtproxy`, `telegram-ws`, `kws` | Выбор между туннелем к `tachyon-core` (`Standard` / `Fast`) и нативным мостом Telegram WebSocket |
| **Сервер** (`out-server`) | `server` | IP/домен (обязателен для `mtproto`/`mtproxy`; опционален для `telegram-ws`/`kws`) | Адрес удалённого `tachyon-core` MTProto inbound |
| **Порт** (`out-port`) | `server_port` | `1..65535` (опционален для `telegram-ws`/`kws`) | TCP-порт удалённого `tachyon-core` |
| **Секрет** (`out-mtp-secret`) | `secret` | Строго 32 hex (опционален для `telegram-ws`/`kws`) | Секрет удалённого сервера (если вставлено `ee...`/`dd...`, вырезаются 32 hex) |
| **TLS** *(авто для KWS)* | `tls` | `{ "enabled": true }` (добавляется автоматически) | Активируется панелью для режимов `telegram-ws` и `kws` |

---

## Сеть, TLS и файрвол

- **TLS / REALITY / ACME:** собственные сертификаты и домен с ACME для `mtproto` не нужны. При использовании `telegram-ws`/`kws` TLS-рукопожатие устанавливается в сторону `kws{dc}.web.telegram.org`.
- **Файрвол:** панель открывает **только `TCP`** на порту `listen_port` (например, `8467/tcp`). UDP для MTProto не используется.
- **Трафик приложений:** `telegram-ws`/`kws` перехватывает только трафик Telegram по правилам `ip_cidr` (DC1–DC5) и `domain_suffix` Telegram; остальные сайты продолжают идти через основной VPN-туннель или `direct`.

---

## Экспорт и импорт подписок, совместимые клиенты и валидный JSON `tachyon-core`

- **Экспорт подписок (`GET /sub/{sub_id}?format=...`):**
  - **Клиентский JSON (`singbox` / `tachyon` / `outbounds`):** генерируется outbound `type: "mtproto"` для нод и (при включённом тумблере `sub_client_telegram_ws` в `#settings`) автоматически инжектится outbound `telegram-ws` с 2 раздельными правилами маршрутизации (`ip_cidr` DC1–DC5 и `domain_suffix`).
  - **URI (`raw` / Base64):** `tg://proxy?server=...&port=...&secret=<32hex>` или `mtproto://...`.
  - **Clash Meta YAML и SIP008:** ноды `mtproto` корректно **пропускаются** (Clash/Mihomo не поддерживает тип `mtproto` нативно; так исключаются ошибки парсинга YAML).
- **Импорт внешних нод:** в `#outbounds` / внешних нодах поддерживается парсинг ссылок `tg://proxy?...`, `https://t.me/proxy?...` и `mtproto://...` (при этом режим `telegram-ws` и `ee...`-секреты нормализуются).
- **Совместимые клиенты:** `tachyon-core`, роутерные сборки `Tachyon 2.0`, а через `telegram-ws` (`KWS`) — любые официальные клиенты Telegram (Desktop, iOS, Android, macOS) без настройки прокси внутри самого мессенджера.

### Пример валидного JSON `tachyon-core`

#### Inbound (`inbounds[]`, туннель `tachyon-core`)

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

#### Outbound (`outbounds[]`, режим `mtproxy` к `tachyon-core`)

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

#### Outbound (`outbounds[]`, нативный мост `telegram-ws` / `KWS`)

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

## Диагностика и частые ошибки

| Симптом / ошибка | Причина | Решение |
| :--- | :--- | :--- |
| В обычном приложении Telegram не работает ссылка `tg://proxy` на `inbound` | `mtproto` inbound в `tachyon-core` является туннелем `tachyon-core ↔ tachyon-core`, а не классическим публичным MTProxy для мобильного Telegram | Для обычного приложения Telegram нажмите кнопку **`Telegram WebSocket (KWS)`** на дашборде / в `#outbounds` или включите `Telegram WebSocket (KWS) в клиентских профилях` в `#settings` |
| Ошибка `unknown field 'transport'` или `secret must be 32 hex characters` | В `inbounds[]` JSON вручную добавлены лишние поля (`transport`, `mode`) или ненормализованный `ee...`-секрет | Уберите `transport`/`mode` из `inbounds[]` и оставьте ровно 32 hex-символа в `users[].secret` (или пересохраните через UI) |
| Ошибка при запуске `telegram-ws` / `kws` в ручном JSON | Отсутствует блок `tls: { "enabled": true }` на outbound | Добавьте `"tls": { "enabled": true }` или создайте outbound кнопкой **`Telegram WebSocket (KWS)`** |
| Правило Telegram в маршрутах не срабатывает после старых правок | Использовано комбинированное правило вместо раздельных `ip_cidr` и `domain_suffix`, либо не нажата кнопка **`Применить`** | Нажмите **`Telegram WebSocket (KWS)`** для автосоздания 2 корректных правил и выполните **`Применить`** |

---

## См. также

- [Каталог протоколов](README.md)
- [Энциклопедия протоколов](../09-protocols-encyclopedia.md)
- [14. Snell](14-snell.md)
- [16. FPTN](16-fptn.md)
