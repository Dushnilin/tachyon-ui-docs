# Tachyon-UI

[English](README.md) | **Русский**

Лёгкая, полностью автономная панель управления движком `tachyon-core` на чистом Rust (`v0.4.23` + `tachyon-core 0.7.0-rc.1`): единый статический бинарник без C-зависимостей и внешнего рантайма, встроенный веб-интерфейс с 16 темами (13 тёмных и 3 светлые) и редактором тем, двухпротокольный HTTP+HTTPS веб-стек, нативный ACME-менеджер, система маскировки под публичный сайт / `Decoy Reverse Proxy`, профиль `Unified 443 Front`, многодоменные профили (`SubOnly`, `CdnIpPool`, `ECH`, `Split xHTTP`), 4-уровневая защита подписок с Covert Knock и мультиформатными суффиксами, RBAC + Scoped API Keys `tyk_*` + OpenAPI 3.1.0, CLI `tachyon-panel ctl`, безопасное автоуправление файрволом, встроенный Telegram-бот с Mini App и кластер `Master ↔ Child` со сквозным Dual-Stack IPv6 и Offline-First Delta Sync.

---

## Ключевые возможности (версия `v0.4.23`)

| Подсистема | Возможности |
| :--- | :--- |
| **Стек без C-зависимостей, CLI и 16 тем** | Единый статический бинарник (`linux-amd64`, `linux-arm64` `musl` и `windows-amd64`) со встроенным адаптивным SPA `ui.html` (без ресурсоёмкого `backdrop-filter`). TLS на 100% pure-Rust (`rustls`, `tokio-rustls`, `oxitls-rustcrypto-provider`). HTTP `gzip`, кэш `UI_HTML`, `ETag`/`304`, Keep-Alive (до 128 запросов на соединение). **Setup Wizard** первого запуска, серверный CLI **`tachyon-panel ctl`** (`status`, `url`, `reset-pass`, `backup`, `restore`, `operators`, `menu` с автоуправлением `systemd`) и **16 встроенных тем**. |
| **Dual HTTP + HTTPS, SiteEngine и Decoy Proxy** | Одновременный HTTP/HTTPS и Dual-Stack IPv6 (`::`) на одном порту, **Decoy Reverse Proxy (`decoy_upstream`)**, 6 шаблонов сайтов, загрузка `.zip` (до 15 МБ) и активный Honeypot. |
| **Домены (`DomainRole`), ACME и Unified 443 Front** | Реестр доменных профилей (`Direct`, `Cdn`, `CdnIpPool` с проверкой задержки `probe-cdn`, `Worker`, `Relay`, строгая изоляция **`SubOnly`** — `/` и `/api/*` возвращают `404`), **5 профилей привязки** (`dual_single_port`, `native_80_443`, `reality_self_steal` на `127.0.0.1:8443`, `reverse_proxy`, `unified_443_front`), нативный ACME HTTP-01 / Cloudflare DNS-01, ECH (`ech=1`) и Split xHTTP (`downloadSettings`). |
| **RBAC, квоты, API Keys и изоляция** | Роли **`Owner` / `Operator` / `Reseller`** с изоляцией подписок, квотами (автоконтроль раз в 60с), **Scoped API Keys (`tyk_*`: `read_only`, `billing`, `admin`)**, схема **OpenAPI 3.1.0** (`GET /api/openapi.json`), PBKDF2-HMAC-SHA256, `AuditLog`, безопасное автоуправление `UFW` / `firewalld` / `iptables` / `ip6tables`, строгий `web_base_path` и 9-критериальный `Self-Audit` (`0–100`). |
| **Stealth-подписки, Child-Only и Bulk** | Мультиформатные суффиксы (`/sub/<id>/{auto,clash,singbox,wg,wireguard,raw,openwrt}`), выбор языка портала `?lang=ru|en`, режим **Child-Only**, `Предпросмотр` / **URI Inspector** / **Header Inspector**, **Bulk Create** (до 1000 подписок, лимит `N × M ≤ 10 000`), массовые действия (`toggle`/`extend`/`delete`), импорт из **CSV / JSON (`Dry Run`)**, пагинация (`50 / 100 / Все`), полиморфные пути, Zero-Oracle 404, Covert Knock, раздельные лимиты `device_limit` (HWID) и `ip_limit`, экспорт в WireGuard/AmneziaWG `.conf`, `sing-box`, `clash`, `openwrt`. |
| **Балансировщики `tachyon-core`** | Все 12 режимов `urltest` (включая авто-регенерацию страновых `auto-de`, `auto-nl`, … и фильтрацию по реальным листьям), объект `balancer` (`pool`, `pool_tolerance`, `sticky_hash`, `quota_mib`, `tiers`), `selector` (`auto_failover`, живое переключение) и многохоповые цепочки `chain` (`strip_evasion`, `strip`, `rewrite`). |
| **Протоколы, маршрутизация и автоматика** | **TewFai Multi-Carrier** (пресеты TCP REALITY + QUIC `salamander`/`gecko`, `xhttp`, `desync`, `sni_pool`, `server_ports`, `handover`), VLESS/REALITY, VMess, Trojan, Hysteria/Hy2, TUIC, AnyTLS, Naive, ShadowTLS, WireGuard/AWG (Port Hopping, автовыделение свободного `wg_client_ip`), MASQUE (`keep_alive_period: 20s`, `idle_timeout: 50s`), FPTN, TrustTunnel, OpenConnect, Mieru, Snell, MTProto (`mtproto`/`mtproxy` + 1-клик **`Telegram WebSocket (KWS)`** `telegram-ws`/`kws` и `sub_client_telegram_ws`), WDTT, Sudoku, Cloudflared, SSH, Tor, Bridge, **Desync** (автомиграция `udp_fake_packets` → `udp_fake`/`quic_desync`, адаптивная память); массовая разметка стран; списки `.trs`, `time_window`, `udp_nat_mode`, `smart_queue`, интерактивная карта потока, 2-уровневый симулятор маршрутов, SNI-сканер, Auto-Healer, Unlock Probe, Cloudflare DNS Failover и Zero-Traffic Watchdog. |
| **SmartDNS v2 / GeoHide + SNI-прокси** | Встроенный pure-Rust DNS-сервер (UDP/TCP `:53` с авто-фоллбэком от `systemd-resolved`), DoH (RFC 8484 `/dns-query`, копирование адреса **«Без https://»** для роутеров Keenetic/OpenWrt), DoT (`:853`) и прозрачный SNI-прокси (`:443` / `:80`) с выходом `direct`, `socks5` или через мост Child-ноды для PS5, Xbox, Nintendo Switch, SmartTV, ПК и роутеров. Каталог `tachyon-lists`, AdBlock, защита от Open Resolver/Open Proxy (`allow_public=false`, `/dns-bind/<token>`), живой лог и 4-шаговый Мастер настройки. |
| **Единый кластер `Master ↔ Child` и Мастер подключения** | Единое управление кластером `Master ↔ Child`: переключатель серверов в шапке и мобильном меню, кнопка **«Управлять»**, синий контекст-баннер, мгновенная автосинхронизация клиентов и `cached_remote_inbounds` при добавлении ноды и прокси-инбаундов, **Offline-First Delta Sync** (`last_sync_seq`, `pending_delta_count`, кнопка **`Sync Delta`**), **4-шаговый Мастер кластера** (`modal-cluster-wizard`) с живой SSH авто-установкой (`--init-child`), сквозным **Dual-Stack IPv6 (`::`)** (`[ipv6]:port`, `curl -g`/`curl -6`, авто-подстановка скобок в URL, `tls_insecure` / SHA-256 пиннинг сертификата), pre-flight **`tachyon-core check -c`** и пропуск неизменного конфига по SHA-256. |
| **Packet Strategy Fuzzer, AI Doctor v3.0 и Telegram-бот** | **Packet Strategy Fuzzer** (`/api/fuzzer/*`) с анализом DPI Stage 0 и рейтингом `desync`-стратегий в песочнице ядра; **AI Doctor v3.0** (`/api/diagnostics/*`, 14 проверок по 6 подсистемам, 1-click исправления с откатом, RAG-база + LLM-чат); встроенный Telegram-бот с тарифами, промокодами, ваучерами (`/redeem`), Mini App и live-симулятором; 5-вкладочная живая диагностика ядра, **Live Connections Dock** (`Ctrl+\``), режим скрытия приватных данных (`Alt+P`), палитра команд (`Ctrl+K`), быстрая навигация (`Alt+1..9`) и кольцевой буфер откатов (до 10 снапшотов). |

---

## Быстрый старт

### Установка в одну команду (Ubuntu / Debian / RHEL / Alpine Linux)

```bash
bash <(curl -Ls https://raw.githubusercontent.com/Dushnilin/tachyon-ui/main/install.sh)
```

Скрипт устанавливает бинарник `tachyon-ui`, сервис `systemd`, консольную утилиту `tachyon-panel`, открывает порт панели в фаерволе и выводит адрес и временный пароль входа (после входа их сразу нужно сменить в разделе **Настройки → Учётные данные**).

### Запуск в Docker

```bash
docker build -t tachyon-ui .
docker run -d --name tachyon-ui --restart unless-stopped \
  -p 2053:2053 -p 443:443 \
  -v /opt/tachyon-ui/data:/data \
  tachyon-ui
```

Подробнее о флагах установки (`ADMIN_PASS`, `PANEL_PORT`, `PUBLIC_IP`, `SERVER_COUNTRY`, `OPEN_WEB_PORTS`), кросс-компиляции `x86_64`/`aarch64` `musl`, автоуправлении файрволом и CLI-командах (`tachyon-panel info`, `reset-pass`, `reset-path`, `open-web-ports`, `tachyon-ui --reset-creds`) — в [главе 1](docs/ru/01-installation-and-cli.md).

---

## Интерфейс панели

![Дашборд Tachyon-UI](docs/images/ru/02-dashboard.png)

| Мастер маскировки, домена и `Unified 443 Front` | Конструктор балансировщиков (`urltest`, `tiers`, `chain`) |
| :---: | :---: |
| ![Мастер домена и Unified 443 Front](docs/images/ru/28-wizard-domain-unified443.png) | ![Конструктор балансировщиков в подписке](docs/images/ru/12-sub-modal-balancers.png) |

| Карта потока трафика (`#routes`) | Кластер нод `Master ↔ Child` (`#nodes`) |
| :---: | :---: |
| ![Карта потока трафика](docs/images/ru/20-routes-topology.png) | ![Кластер нод Master ↔ Child](docs/images/ru/22-nodes-cluster.png) |

| Мастер кластера и SSH-установки | Единое управление дочерним сервером |
| :---: | :---: |
| ![Мастер кластера — Шаг 1](docs/images/ui/ru/ui-11-cluster-wizard-step1.png) | ![Единое управление Child-нодой](docs/images/ui/ru/ui-14-child-context-banner.png) |

| Packet Strategy Fuzzer (`desync`) | AI Doctor v3.0: диагностика и 1-click фиксы |
| :---: | :---: |
| ![Packet Strategy Fuzzer](docs/images/ui/ru/ui-15-strategy-fuzzer-modal.png) | ![AI Doctor v3.0](docs/images/ui/ru/ui-16-ai-doctor-overview.png) |

---

## Оглавление документации (`v0.4.23`)

> Быстрый переход к полным справочникам:
> - **[Полный справочник по всем вкладкам и кнопкам UI](docs/ru/11-ui-every-tab-and-button-guide.md)** — разбор каждой кнопки, переключателя, модального окна, горячей клавиши и диалоговой формы панели.
> - **[Энциклопедия всех 27 протоколов (`01..27`)](docs/ru/protocols/README.md)** — детальные спецификации каждого протокола (поля UI, маппинг JSON в `tachyon-core`, пресеты, правила файрвола и форматы подписок).

0. [Сводный путеводитель: от чистого сервера до продакшена (архитектура, 5 сценариев, навигатор по 34 экранам)](docs/ru/00-complete-guide.md)
1. [Установка, сборка, CLI `tachyon-panel`, первый вход, топбар и меню «Инструменты»](docs/ru/01-installation-and-cli.md)
2. [Публичный сайт, Dual HTTP+HTTPS, домен, `Unified 443 Front`, ACME и Self-Audit](docs/ru/02-stealth-web-domain-tls.md)
3. [Подписки, быстрый инвайт, 360°-инспектор, веб-портал, профили и Tachyon Covert Knock](docs/ru/03-subscriptions-and-covert-knock.md)
4. [Балансировщики (12 режимов `urltest`), `chain` и маршрутизация](docs/ru/04-balancers-chain-and-routes.md)
5. [Протоколы (`TewFai Multi-Carrier`), кластер `Master → Child`, каскады и Telegram-бот](docs/ru/05-protocols-nodes-and-tgbot.md)
6. [Диагностика ядра, скрытие приватных данных (`Alt+P`) и REST API](docs/ru/06-diagnostics-privacy-and-api.md)
7. [Полное пошаговое руководство: настройка панели, личные серверы и единая подписка](docs/ru/07-full-setup-and-cluster-guide.md)
8. [Собственный SmartDNS / GeoHide, SNI-прокси, DoH/DoT и Мастер настройки](docs/ru/08-smartdns-geohide-guide.md)
9. [Энциклопедия протоколов Tachyon: от флагманского TewFai до WireGuard, QUIC и служебных транспортов](docs/ru/09-protocols-encyclopedia.md)
10. [Настройка единой подписки `tachyon-ui` для роутера Tachyon 2.0: страны, балансировщики и нативный JSON](docs/ru/10-tachyon-router-subscription-guide.md)
11. [Полный справочник по всем вкладкам, кнопкам и модалкам UI](docs/ru/11-ui-every-tab-and-button-guide.md)
12. [Каталог всех 27 протокольных гайдов (`docs/ru/protocols/`)](docs/ru/protocols/README.md)
