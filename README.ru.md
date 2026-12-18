# Tachyon-UI

[English](README.md) | **Русский**

Лёгкая, полностью автономная панель управления движком `tachyon-core` на чистом Rust (`v0.6.4` + `tachyon-core 0.7.7-beta.14`): единый статический бинарник без C-зависимостей и внешнего рантайма, единый файл конфигурации **`tachyon-ui.yaml` (`schema: tachyon/v1`)**, встроенный веб-интерфейс с 16 темами (13 тёмных и 3 светлые) и **Универсальным Мастером настройки** (`Standalone` / `Master + Fleet` до 50 нод / `Child` + итоговый Vault паролей и токенов), TOTP 2FA и IP Allowlist, облачные бэкапы **S3 / R2 / WebDAV**, **Squads & SRR**, **VPS Billing + Host Bandwidth Guard (`80%`/`95%`) + Soft FUP**, встроенная **RRD-аналитика (`24h/7d/30d/90d`)**, **Event Webhooks (HMAC-SHA256)**, **1-Click Cloudflare WARP / WARP+**, нативный **Telegram MTProxy (Fake-TLS)** (`mode: "telegram"`, `ee...`), визуальный редактор балансировщиков (поиск, `@country:`/`@proto:`, L7-пинг, массовая сборка), двухпротокольный HTTP+HTTPS веб-стек, нативный ACME-менеджер, система маскировки под публичный сайт / `Decoy Reverse Proxy`, профиль `Unified 443 Front` (включая режим общего SNI на `443` для сайта, REALITY, Naive HTTPS и `HTTP/2` через пул `h2c`), многодоменные профили (`SubOnly`, `CdnIpPool`, `ECH`, `Split xHTTP`), 4-уровневая защита подписок с Covert Knock и мультиформатными суффиксами, точечный выбор инбаундов и фильтр протоколов подписки, динамические селекторы балансировщиков (`@all`, `@country:<CC>`, `@proto:<family>`, `@node:<id>`), RBAC + Scoped API Keys `tyk_*` + OpenAPI 3.1.0, CLI `tachyon-panel ctl`, безопасное автоуправление файрволом, встроенный Telegram-бот с Mini App и кластер `Master ↔ Child` со сквозным Dual-Stack IPv6 и Offline-First Delta Sync.

> **Новое в `v0.6.4`:** Восстановлена кодировка UTF-8 и переводы строк LF в `install.sh`; улучшена загрузка и разбор сторонних подписок (убран лишний `?format=raw` для внешних адресов, добавлены сжатые HTTP-ответы, таймаут 20 с, явные ошибки HTTP/HTML, смешанные Base64-списки, комментарии перед Base64, схемы `tuic5`/`socks5h`/`openvpn`/`trojan-go`, расширенный импорт JSON и YAML-подписки).
>
> **Ранее в `v0.6.3`:** Привязка устройств через Telegram-бота, клиентский API с привязкой к ключам устройства, независимый отзыв в кластере и резервная выдача зашифрованных конфигураций (`#17`): одноразовые приглашения с ограничением по времени и Telegram ID, подтверждение новых устройств по 6-значному коду сверки в боте или веб-панели (для смартфонов, ПК, ТВ и роутеров OpenWrt), три режима доставки (`HTTPS`, `HTTPS + резерв через Telegram`, `Только через Telegram`), зашифрованные файлы `.tachyon-bundle` для обновлений и первичной офлайн-привязки (`.tachyon-req` / `.tachyon-ack`), раздельные VPN-ключи для каждого устройства с отслеживанием частичного отзыва по узлам кластера и автоматическим доприменением, репликация в Master HA, серверная проверка Mini App, секция устройств в карточке 360 и кросс-клиентская спецификация в [docs/ru/13-device-enrollment-and-offline-bundles.md](docs/ru/13-device-enrollment-and-offline-bundles.md).
>
> **Ранее в `v0.6.2`:** Большое обновление UX управления кластером, наблюдаемости и диагностики маршрутов (`#16`): раздельный обзор управляемых дочерних серверов и внешних подписок с блоком «Требует внимания», колонки CPU/RAM, версий и возраста опроса в таблице «Ноды» (с отличием «Нет данных» от нуля), команды кластера и серверы в поиске `Ctrl+K` (окно предпросмотра обновления кластера без автозапуска) и индикатор области и фоновых операций в шапке, единая карточка балансировщика с разделением RTT пробы и задержки трафика, причиной выбора, оценкой участников и сессиями AnyTLS, диагностика пути маршрута в инспекторе 360, сохранение состояния обновлений кластера и журнала инцидентов между перезапусками с проверяемыми статусами версий, двухфазная очистка недоступных узлов, упрощённая строка подписки (**Открыть / Копировать ссылку / Ещё**) с режимом **«Скрыть коммерческие функции»**, а также контраст Default Dark по WCAG 2.2 AA (`>= 4,5:1`), видимый фокус и плотность таблиц.
>
> **Ранее в `v0.6.1`:** UX-улучшения для масштабирования парков серверов и фикс `u64::MAX`: текстовое поле узлов балансировщиков (`urltest` / `selector`) заменено на **визуальный мультиселект с поиском** (`@country:<CC>` / `@proto:<proto>`, флаги, L7-пинги, кнопка **«Собрать балансировщик»** и валидация на сервере), добавлен **точечный выбор инбаундов управляемых нод** (`managed_node_inbounds`) и **фильтр протоколов/транспортов на уровне подписки** (`protocol_filters` в URI/`sing-box`/`Clash`/`Xray`), добавлены **массовые действия и предупреждение о перекрытии правил маршрутизации** (`⚠ Перекрыто выше`), добавлен переключатель **отклонения запросов по IP / без SNI** в Nginx `full` mode (`default_server` + `return 444` на `:80` и `ssl_reject_handshake on` на `:443`), а также исправлена **ошибка десериализации `u64::MAX` / `float64` (`1.8446744073709552e+19`)** при редактировании инбаунда (`de_u64_safe_bytes` + сохранение серверных счётчиков трафика).
>
> **Ранее в `v0.6.0`:** Исправлена **выдача ссылок подписки в Telegram-боте с доменов Child-нод вместо Master-ноды** (в том числе при смене ключа): добавлена защита от Split-Brain polling (`evaluate_tg_bot_ha_decision` блокирует опрос на `child`-узлах вне роли `standby`, при смене/сбросе `standby_node_id` токен старого Standby автоматически отзывается, перевод в `child` отключает локального бота, а `spawn_tg_bot_loop` проверяет свежесть heartbeat, `check_master_reachability_independent` и HTTP `409 Conflict`), добавлена `resolve_master_subscription_origin()` (`SubOnly` → `sub_public_url` → origin Master без отката на локальный домен Child) и `derive_master_panel_api_url()` с пробросом `sub_public_url` / `master_panel_url` при HA/child sync, а в `sub_rotate` добавлено обновление `tg_bot.orders` и синхронизация дочерних серверов.
>
> **Ранее в `v0.5.19`:** Устранена **петля переполнения трафика нод кластера (`16777216.0 TB` / `u64::MAX`)**: локальный и удалённо-агрегированный трафик клиентов разделены (`remote_up` / `remote_down`), `GET /api/inbounds/client-stats` теперь отдаёт только локальный трафик, остановлен опрос нод на `Standby` (`Master HA`) и добавлена защита от self-loop (`instance_id`) + сохранение baseline при HA-репликации, добавлена автоочистка уже повреждённых счётчиков (`>= 1 EB`, включая `Host BW` guard) при загрузке `tachyon-ui.yaml` и отсечение аномальных значений (`> 100 TiB` за цикл / `u64::MAX` от необновлённых нод).
>
> **Ранее в `v0.5.18`:** Исправлена **вёрстка сетки наборов правил (`.trs` / `.srs` Rule-Sets) и инбаундов** в окне редактирования маршрута (карточки больше не сжимаются и не перекрываются, добавлен поиск и счётчик выбранных списков); переработано **централизованное обновление кластера** с живым прогрессом, этапами и версиями по узлам, остановкой при первом сбое, продолжением очереди, обновлением Master последним, историей и уведомлениями в Telegram (`#14`); добавлены **ретраи синхронизации узлов, раздельные статусы Панель / Ядро / VPN / Синк (`Онлайн` / `Деградация` / `Офлайн`) и кворум свидетелей Master HA для защиты от ложного failover и Split-Brain** (`#15`).
>
> **Ранее в `v0.5.17`:** Добавлена **отказоустойчивость главного узла (`Active/Standby Master HA`) с DNS-переключением** (Cloudflare, REG.RU API 2 и ручной режим, репликация подписок/пользователей/политик с сохранением локальной VPN-конфигурации Standby, проверка готовности и TLS, защита от Split-Brain, `#13`); **автоопределение кастомного `systemd`-сервиса, предварительная проверка бинарника и автоматический откат при самообновлении** (`#9`); **синхронизация CPU% и RAM дочерних нод** на Master (`#10`); **наследование исходящего маршрута API и режима «Только по приглашениям» в резервном Telegram-боте** с предупреждением об отсутствующем теге (`#11`); **автоустановка `mtr`/`traceroute` в `install.sh` и корректная проверка UDP-инбаундов** (`TUIC`, `Hysteria2`, `AmneziaWG` и др., `#12`).
>
> **Ранее в `v0.5.16`:** Добавлена **сортировка в таблице подписок** через кликабельные заголовки столбцов, быстрые переключатели в «Устройствах и Лимитах» (**Срок**, **Устр.**, **Трафик**) и селектор в панели фильтров (`#sub-sort-by`, `#sub-sort-dir`): поддерживается естественная алфавитная сортировка по клиентам и ID подписок, сортировка по времени окончания (сначала активные и истёкшие, затем «До 1-го входа», бессрочные всегда внизу), устройствам, использованному трафику, лимиту трафика, странам, узлам и балансировщикам; сортировка охватывает все страницы и сохраняется в `localStorage` (`ui_version: 20261215-v68`).
>
> **Ранее в `v0.5.15`:** Добавлена **автосинхронизация стоимости и параметров VPS** (`Host Bandwidth Guard`, провайдер, период оплаты) с дочерних серверов на Master с сохранением ручных переопределений (`#8`); **централизованные политики маршрутизации** для групп серверов и стран с dry-run diff, применением в один клик и контролем дрифта (`#7`); **последовательное обновление UI и ядра кластера** с проверкой доступности и автоматическим откатом (`#5`); а также **кластерное `/admin`-управление в едином Telegram-боте и отказоустойчивость Active/Standby HA** с защитой от Split-Brain (`#6`).
>
> **Ранее в `v0.5.14`:** Добавлена **маршрутизация запросов Telegram Bot API через выбранный исходящий канал** (`api_outbound_tag`) с автоматическим локальным SOCKS5-мостом (включая балансировщики и отправку резервных копий администраторам) и **режим бота «Только по приглашениям»** (`invite_only`), скрывающий оплату, тарифы, пробный период и реферальные разделы при сохранении активации инвайт-кодов.
>
> **Ранее в `v0.5.13`:** Добавлен **поисковый список выбора страны (`country-combo`)** при создании и редактировании inbound (фильтрация по коду и названию RU/EN, автофокус, управление стрелками и `Enter`); **импорт outbound по ссылке и подписке** (`vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://`, `tuic://`, `anytls://`, `naive*`, `wg/awg`, `http(s)://` с предзаполнением формы или выбором нескольких серверов); **неразрушающая автомаскировка панели и протоколов за Nginx (`drop-in`)** с автоподбором свободных портов `127.0.0.1`, переключателем в модалке inbound, профилями в мастере настройки и безопасным отключением (`disable-nginx`); **расширенный `XHTTP` `packet-up` (`GET`/заголовки)** + формат экспорта `?format=xray` и устойчивая **частичная регистрация WARP/MASQUE** (`ui_version: 20261214-v67`).
>
> **Ранее в `v0.5.12`:** Исправлена **изоляция контекста сертификатов `CertLookupCtx::remote()`** при экспорте подписок, JSON-профилей и Clash YAML для удалённых `Child`-нод: при совпадении пути `certificate_path` (например, `/opt/tachyon-ui/data/cert.pem`) Master больше не читает свой локальный файл с диска и сохраняет собственный `sni` дочернего инбаунда (`hysteria2` и других TLS-протоколов).
>
> **Ранее в `v0.5.11`:** Полное выравнивание и проверка **всех 23 протоколов** (143 поля формы исходящих + клиентский модал + санация `build_outbound_record_json`) относительно валидатора `tachyon-core`: устранено «залипание» селектов в `editOutbound()` (`out-tls-fp`, `amneziawg` `s1`/`s2`), добавлены поля для `vless` (`encryption`), `hysteria2`, `tuic`, `anytls`, `shadowtls` (+ TLS), `snell` (`psk`), `naive` (`quic`), `mieru`, `masque` (`standard`/`cloudflare`), `trusttunnel`, `openconnect` (строковый `mtu`), `fptn` (без `tls`), `wdtt` (`raw_port`), `amneziawg` 2.0 (`s3`/`s4`/`i1`–`i5`), `ech`, `support_x25519mlkem768` и `ws`/`http`/`quic` транспортов (`ui_version: 20261209-v66`).
>
> **Ранее в `v0.5.10`:** В форме исходящих (`VLESS` / `VMess` / `Trojan`) добавлен выбор **режима передачи `XHTTP`** (`auto`, `packet-up`, `stream-up`, `stream-one`) и `x_padding_bytes`, динамическое скрытие/показ полей транспорта и исправлено **сохранение `flow = none` для VLESS** (больше не сбрасывается обратно на `xtls-rprx-vision` при повторном открытии и автоматически очищается на не-TCP транспортах в UI и генераторе конфига, `ui_version: 20261209-v65`).
>
> **Ранее в `v0.5.9`:** Исправлен **экспорт клиентских конфигураций и QR-кодов для AmneziaWG / WireGuard** (в окне «Поделиться клиентом» по умолчанию показывается QR-код и текст `.conf` для AmneziaWG, добавлен переключатель в `vpn://` для AmneziaVPN, кнопка скачивания `.conf`, авто-вычисление публичного ключа сервера и проверка инвариантов отступов при создании пресетов).
>
> **Ранее в `v0.5.8`:** Добавлена автоматическая **синхронизация URL дочерней ноды на мастере при смене IP на домен, изменении `tls_domain`, `web_tls_mode` или веб-профиля** (`build_child_url_candidates`, возврат `panel_url` из `PUT /api/settings` и `POST /api/domain/apply-profile`, проверка доступности кандидатов в `handle_managed_node_proxy` без разрыва связи при ненастроенном DNS и с автопереключением при закрытии IP-доступа через `web_domain_only`/HTTPS, а также обновление `masterNodes` в UI).
>
> **Ранее в `v0.5.7`:** Исправлен встроенный **QR-генератор по стандарту ISO/IEC 18004** в портале подписки и админ-панели (Format Info, Alignment Patterns v1–v20, Version Info `BCH(18,6)` для v7+, зигзаг-размещение, multi-block Reed-Solomon интерливинг и Quiet Zone ≥ 4 модулей), а также добавлен проброс **`?k=<portal_key>`** в ссылку подписки, QR-код, deep-link'и, `/unbind-device` и модальное окно `showSubLinks` при `sub_portal_guard = secret_key`.
>
> **Ранее в `v0.5.6`:** Исправлена **синхронизация `web_base_path` дочерней ноды на мастере** (при смене пути на дочерней ноде мастер автоматически обновляет URL подключения и не перенаправляет своё окно), включён строгий **`301` редирект HTTP → HTTPS** на основном порту панели для профилей `Unified 443 Front` (`unified_443_native`) и `native_80_443` (без влияния на внутреннее проксирование с `:443`), а также исправлены **предпросмотр сайта и внешняя ссылка «Открыть» для дочерней ноды** (`iframe` через прокси мастера, внешний URL по домену/хосту/порту дочерней ноды и сквозная передача `site/preview`, `core/metrics`, `backup/*`).
>
> **Ранее в `v0.5.5`:** Строгий **`301` редирект HTTP → HTTPS** на основном порту панели в режиме `web_tls_mode = "https"` (с сохранением локального `127.0.0.1`, `X-Forwarded-Proto: https` и ACME HTTP-01); режим **`web_domain_only`** («Доступ только по домену / скрывать по IP») — скрытие панели за страницей-заглушкой при обращении по IP без утечки домена (`ui_version: 20261209-v60`); автовключение `web_tls_mode = "https"` и `web_domain_only` после выпуска ACME-сертификата, сохранение `"https"` в `unified_443_native` и возврат `panel_url`; автозагрузка бинарника `tachyon-ui` с GitHub Releases в `install.sh` и поддержка `tachyon-ui.yaml` в `tachyon-panel reset-path`.
>
> **Ранее в `v0.5.4`:** Полное покрытие пресетами для **всех 23 протоколов** (81 пресет в UI и 41 quick-пресет в API) с корректными параметрами по умолчанию; **исправление связки CDN + VLESS xHTTP на едином фронте `:443`** (маршрутизация `local_tls_domains` в `unified_front`, сохранение CDN SNI при origin-сертификатах, автоматическая очистка Vision `flow` на не-TCP транспортах VLESS в ядре и подписках); генерация ключей **SS-2022 128/256** по битности (`/api/generate/ss-key`); обновлённые каталоги Setup Wizard, кластера и каскадов `per_country` (`ui_version: 20261206-v59`).
>
> **Ранее в `v0.5.3`:** Dry-run индикатор **`reload-plan`** до применения настроек (показывает изменённые секции и применение без разрыва соединений); **живые WebSocket-потоки** `/traffic`, `/connections`, `/logs` (HTTP/1.1 и RFC 8441 HTTP/2); экспорт метрик **Prometheus (`/metrics`)** и генератор `prometheus.yml`; **`probe-tls --format json` (uTLS)** в TCP Probe и AI Doctor; генерация share-ссылок напрямую из ядра (`/proxies/{name}/link`); полноценный **mTLS** (`client_certificate*`, `client_key*`, `client_certificate_public_key_sha256`); **OpenConnect `globalprotect`**, **`override_address` / `override_port`** в правилах маршрутизации, редактор/валидатор **`--overlay`** и **`inline` `rule_set`**.
>
> **Ранее в `v0.5.2`:** Единый YAML-конфиг **`tachyon-ui.yaml` (`schema: tachyon/v1`)** для панели и `tachyon-core` с автомиграцией из `tachyon-ui.json`; **персональное включение/отключение внешних подписок и нод** на каждого пользователя (`remote_nodes_explicit` / `remote_node_ids`); **пул постоянных `h2c`-подключений** и HTTP/1.1 fallback в `Unified 443 Front`; уникальные ключи и разведение `short_id` для стартовых и `shared_sni` REALITY-входов; корректные URL с `web_base_path` в Мастере кластера/Универсальном Мастере, автовыпуск `node_api_token` при смене роли и сквозная привязка **Dual-Stack IPv6 (`::`)** на порту `:443` в профилях `unified_443_native` и `native_80_443`.

---

## Ключевые возможности (версия `v0.6.2`)

| Подсистема | Возможности |
| :--- | :--- |
| **Универсальный Мастер настройки и Vault доступов** | 6-шаговый мастер настройки для режимов `Standalone`, `Master + Fleet (1..50 нод)` и `Child`: параллельная SSH/API раскатка, Bulk Paste, поузловые переопределения протоколов/WARP, встроенная настройка домена/SSL/сайта-прикрытия (`Unified 443 Front`) с проверкой требований протоколов (`naive_https` требует сайт, `tewfai*`/`hysteria2*`/`tuic`/`anytls` рекомендуют домен), авто-балансировщики, Dry-Run, `retry-failed` и итоговый Vault доступов (URL, логины, пароли, токены, QR, строка Child-импорта, `.TXT`/`.JSON`, 30-мин TTL в RAM + сброс секретов). |
| **Стек без C-зависимостей, CLI и 16 тем** | Единый статический бинарник (`linux-amd64`, `linux-arm64` `musl` и `windows-amd64`) со встроенным адаптивным SPA `ui.html` (без ресурсоёмкого `backdrop-filter`). TLS на 100% pure-Rust (`rustls`, `tokio-rustls`, `oxitls-rustcrypto-provider`). HTTP `gzip`, кэш `UI_HTML`, `ETag`/`304`, Keep-Alive (до 128 запросов на соединение). **Setup Wizard** первого запуска, серверный CLI **`tachyon-panel ctl`** (`status`, `url`, `reset-pass`, `reset-2fa`, `backup`, `restore`, `operators`, `menu` с автоуправлением `systemd`) и **16 встроенных тем**. |
| **Dual HTTP + HTTPS, SiteEngine и Decoy Proxy** | Одновременный HTTP/HTTPS и Dual-Stack IPv6 (`::`) на одном порту, **Decoy Reverse Proxy (`decoy_upstream`)**, 6 шаблонов сайтов, загрузка `.zip` (до 15 МБ) и активный Honeypot. |
| **Домены (`DomainRole`), ACME и Unified 443 Front** | Реестр доменных профилей (`Direct`, `Cdn`, `CdnIpPool` с проверкой задержки `probe-cdn`, `Worker`, `Relay`, строгая изоляция **`SubOnly`** — `/` и `/api/*` возвращают `404`), **5 профилей привязки** (`dual_single_port`, `native_80_443`, `reality_self_steal` на `127.0.0.1:8443`, `reverse_proxy`, `unified_443_front`), нативный ACME HTTP-01 / Cloudflare DNS-01, ECH (`ech=1`) и Split xHTTP (`downloadSettings`). |
| **RBAC, 2FA, IP Allowlist, Cloud Backups и Webhooks** | Роли **`Owner` / `Operator` / `Reseller`** с изоляцией подписок, квотами (автоконтроль раз в 60с), **TOTP 2FA (RFC 6238)** + 8 кодов восстановления, **Admin IP/CIDR Allowlist**, уведомления о входе с нового IP, **Scoped API Keys (`tyk_*`: `read_only`, `billing`, `admin`)**, схема **OpenAPI 3.1.0** (`GET /api/openapi.json`), облачные бэкапы **S3 / Cloudflare R2 / WebDAV** (SigV4, `.tybk`, авторотация), **Event Webhooks** с HMAC-SHA256 (`json`/`discord`/`telegram` + защита от SSRF), PBKDF2-HMAC-SHA256, `AuditLog`, безопасное автоуправление `UFW` / `firewalld` / `iptables` / `ip6tables`, строгий `web_base_path` и 9-критериальный `Self-Audit` (`0–100`). |
| **Stealth-подписки, Squads, SRR и Биллинг трафика** | Группы доступа **Squads (`AccessGroupRecord`)** с автосинхронизацией, **Subscription Response Rules (`SRR`)** по ОС / `User-Agent` / странам, инфо-ноды квоты и срока, **VPS Billing (`NodeBillingConfig`)**, **Host Bandwidth Guard** (`80%` warn / `95%` auto-pause), множители трафика, Soft **`FUP`** и `speed_limit_mbps`, календарный сброс (`billing_day` + `PendingNodeReset`), встроенная **RRD-аналитика (`24h | 7d | 30d | 90d`)**, мультиформатные суффиксы (`/sub/<id>/{auto,clash,singbox,wg,wireguard,raw,openwrt}`), выбор языка портала `?lang=ru|en`, режим **Child-Only**, `Предпросмотр` / **URI Inspector** / **Header Inspector**, **Bulk Create** (до 1000 подписок, лимит `N × M ≤ 10 000`), импорт из **CSV / JSON (`Dry Run`)**, Covert Knock, раздельные лимиты `device_limit` (HWID) и `ip_limit`, экспорт в WireGuard/AmneziaWG `.conf`, `sing-box`, `clash`, `openwrt`. |
| **Балансировщики `tachyon-core` и WARP** | Все 12 режимов `urltest` (включая **динамические селекторы `@all`, `@country:<CC>`, `@proto:<family>`, `@node:<id>`** для JSON и Clash YAML, авто-регенерацию страновых `auto-de`, `auto-nl` и сервисных `svc-*`), объект `balancer` (`pool`, `pool_tolerance`, `sticky_hash`, `quota_mib`, `tiers`), `selector`, многохоповые цепочки `chain`, **1-Click Cloudflare WARP / WARP+** и ротация Anycast-эндпоинтов. |
| **Протоколы, маршрутизация и автоматика** | **TewFai Multi-Carrier** (пресеты TCP REALITY + QUIC `salamander`/`gecko`, `xhttp`, `desync`, `sni_pool`, `server_ports`, `handover`), VLESS/REALITY, VMess, Trojan, Hysteria/Hy2, TUIC, AnyTLS, Naive, ShadowTLS, WireGuard/AWG (Port Hopping, автовыделение свободного `wg_client_ip`), MASQUE (`keep_alive_period: 20s`, `idle_timeout: 50s`), FPTN, TrustTunnel, OpenConnect, Mieru, Snell, MTProto (нативный **`Telegram MTProxy Fake-TLS`** `mode: "telegram"` / `ee...` + туннели `mtproto`/`mtproxy` + 1-клик **`Telegram WebSocket (KWS)`**), WDTT, Sudoku, Cloudflared, SSH, Tor, Bridge, **Desync**; массовая разметка стран; списки `.trs`, `time_window`, `udp_nat_mode`, `smart_queue`, интерактивная карта потока, 2-уровневый симулятор маршрутов, SNI-сканер, Auto-Healer, Unlock Probe, Cloudflare DNS Failover и Zero-Traffic Watchdog. |
| **Tachyon DNS v2 / GeoHide + SNI-прокси** | Встроенный pure-Rust DNS-сервер (UDP/TCP `:53` с авто-фоллбэком от `systemd-resolved`), DoH (RFC 8484 `/dns-query`, копирование адреса **«Без https://»** для роутеров Keenetic/OpenWrt), DoT (`:853`) и прозрачный SNI-прокси (`:443` / `:80`) с выходом `direct`, `socks5` или через мост Child-ноды для PS5, Xbox, Nintendo Switch, SmartTV, ПК и роутеров. Каталог `tachyon-lists`, AdBlock, защита от Open Resolver/Open Proxy (`allow_public=false`, `/dns-bind/<token>`), живой лог и 4-шаговый Мастер настройки. |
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

| Универсальный Мастер (Шаг 0: Режим) | Мастер: Шаг 5 (Dry-Run и Vault) |
| :---: | :---: |
| ![Универсальный Мастер — Шаг 0](docs/images/ui/ru/ui-18-unified-wizard-step0.png) | ![Универсальный Мастер — Шаг 5](docs/images/ui/ru/ui-23-unified-wizard-step5.png) |

| Группы доступа (`Squads`) и `SRR` | Менеджер Cloudflare WARP (1-Click) |
| :---: | :---: |
| ![Squads](docs/images/ui/ru/ui-24-squads-modal.png) | ![1-Click Cloudflare WARP](docs/images/ui/ru/ui-26-warp-manager-modal.png) |

| Time-Series RRD-аналитика и стоимость VPS | Нативный Telegram MTProxy (Fake-TLS) |
| :---: | :---: |
| ![RRD-аналитика и Bandwidth Guard](docs/images/ui/ru/ui-28-webhooks-billing-analytics.png) | ![Telegram MTProxy Fake-TLS](docs/images/protocols/ru/proto-15-mtproto.png) |

---

## Оглавление документации (`v0.6.2`)

> Быстрый переход к полным справочникам:
> - **[Универсальный Мастер настройки и новые модули `v0.5.0`](docs/ru/12-unified-setup-wizard-and-v050.md)** — настройка `Standalone` / `Master Fleet (1..50 нод)` / `Child` с сайтом-прикрытием, динамическими балансировщиками, итоговым Vault паролей и разбором 2FA, S3/WebDAV бэкапов, Squads/SRR, RRD, Webhooks, WARP и Telegram MTProxy Fake-TLS.
> - **[Полный справочник по всем вкладкам и кнопкам UI](docs/ru/11-ui-every-tab-and-button-guide.md)** — разбор каждой кнопки, переключателя, модального окна, горячей клавиши и диалоговой формы панели.
> - **[Энциклопедия всех 27 протоколов (`01..27`)](docs/ru/protocols/README.md)** — детальные спецификации каждого протокола (поля UI, маппинг JSON в `tachyon-core`, пресеты, правила файрвола и форматы подписок).

0. [Сводный путеводитель: от чистого сервера до продакшена (архитектура, 5 сценариев, навигатор по 54 экранам)](docs/ru/00-complete-guide.md)
1. [Установка, сборка, CLI `tachyon-panel`, первый вход, топбар и меню «Инструменты»](docs/ru/01-installation-and-cli.md)
2. [Публичный сайт, Dual HTTP+HTTPS, домен, `Unified 443 Front`, ACME и Self-Audit](docs/ru/02-stealth-web-domain-tls.md)
3. [Подписки, быстрый инвайт, 360°-инспектор, веб-портал, профили и Tachyon Covert Knock](docs/ru/03-subscriptions-and-covert-knock.md)
4. [Балансировщики (12 режимов `urltest`, динамические селекторы `@all`/`@country`/`@proto`/`@node`), `chain` и маршрутизация](docs/ru/04-balancers-chain-and-routes.md)
5. [Протоколы (`TewFai Multi-Carrier`), кластер `Master → Child`, каскады и Telegram-бот](docs/ru/05-protocols-nodes-and-tgbot.md)
6. [Диагностика ядра, скрытие приватных данных (`Alt+P`) и REST API](docs/ru/06-diagnostics-privacy-and-api.md)
7. [Полное пошаговое руководство: настройка панели, личные серверы и единая подписка](docs/ru/07-full-setup-and-cluster-guide.md)
8. [Собственный Tachyon DNS / GeoHide, SNI-прокси, DoH/DoT и Мастер настройки](docs/ru/08-smartdns-geohide-guide.md)
9. [Энциклопедия протоколов Tachyon: от флагманского TewFai до WireGuard, QUIC и служебных транспортов](docs/ru/09-protocols-encyclopedia.md)
10. [Настройка единой подписки `tachyon-ui` для роутера Tachyon 2.0: страны, балансировщики и нативный JSON](docs/ru/10-tachyon-router-subscription-guide.md)
11. [Полный справочник по всем вкладкам, кнопкам и модалкам UI](docs/ru/11-ui-every-tab-and-button-guide.md)
12. [Универсальный Мастер настройки (все режимы, сайт, балансировщики, Vault доступов) и возможности `v0.5.0`](docs/ru/12-unified-setup-wizard-and-v050.md)
13. [Каталог всех 27 протокольных гайдов (`docs/ru/protocols/`)](docs/ru/protocols/README.md)

---

## Сообщество, экосистема и поддержка проекта

- **Telegram-канал и новости:** [`@tachyon_proxy`](https://t.me/tachyon_proxy)
- **GitHub разработчика:** [`@Dushnilin`](https://github.com/Dushnilin)

### Репозитории экосистемы Tachyon

| Репозиторий | Назначение |
| :--- | :--- |
| [tachyon-core](https://github.com/Dushnilin/tachyon-core) | Pure-Rust сетевое ядро маршрутизации, протоколов (`TewFai`, VLESS REALITY, Hysteria2, TUIC, AmneziaWG) и балансировщиков |
| [tachyon-ui](https://github.com/Dushnilin/tachyon-ui) | Панель управления, документация, установщик и мультинодовый кластер `Master ↔ Child` |
| [tachyon-lists](https://github.com/Dushnilin/tachyon-lists) | Актуальные списки маршрутизации РФ, подсетей, доменов, банков, сервисов и правил `.trs` |
| [tachyon-installer](https://github.com/Dushnilin/tachyon-installer) | Автоматический установщик и скрипты развёртывания экосистемы Tachyon на серверах и роутерах |
| [tachyon (OpenWrt)](https://github.com/Dushnilin/tachyon) | Клиент и прошивки для роутеров OpenWrt с маршрутизацией `nftables`/PBR и минимальным потреблением RAM |
| [tachyon-desync](https://github.com/Dushnilin/tachyon-desync) | Инструмент низкоуровневой десинхронизации пакетов и обхода DPI для Windows и Linux |

### Поддержать разработку

| Способ | Ссылка или адрес |
| :--- | :--- |
| **Boosty (Подписка и донат)** | https://boosty.to/tachyon |
| **СБП (Ozon Банк)** | https://finance.ozon.ru/apps/sbp/ozonbankpay/019af2ed-d158-77a9-a698-2805a5e61be5 |
| **Карты РФ и СБП (CloudTips)** | https://pay.cloudtips.ru/p/449c5ef9 |
| **Bitcoin (BTC)** | `bc1q9ehdv7y9g948jejyflkq7xmau3tytgunxgh35h` |
| **Ethereum (ETH / ERC-20)** | `0x6CB7a4547eD62EF64990D5C6B5D9fdA58EB223E6` |
| **TON (The Open Network)** | `UQDPhLRjMz5KltDLACAT3YXXHDVEtIDOHky2i33ZIOtsMEoR` |
| **Solana (SOL)** | `3csTGaNeU9KjhCKHEKAU3XLS5UfVjEeBVhXihpsETZwh` |
