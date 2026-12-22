# Soty (DTM) — E2EE-мессенджер без сервера

**Русский** · [English](README.en.md)

[![Repository invariants](https://github.com/slavabars/soty/actions/workflows/invariants.yml/badge.svg)](https://github.com/slavabars/soty/actions/workflows/invariants.yml) [![Latest release](https://img.shields.io/github/v/release/slavabars/soty?label=release)](https://github.com/slavabars/soty/releases) [![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/slavabars/soty-app/blob/main/LICENSE)

Soty — децентрализованный текстовый мессенджер с end-to-end шифрованием. Устройства общаются напрямую: офлайн — через mesh (BLE / Wi-Fi Direct), онлайн — через libp2p. Аккаунтов и центрального сервера нет. Релейные хосты (`dtm_host`) — это операторские узлы для офлайн-доставки зашифрованных конвертов и публичного обнаружения пиров (tracker). Плейнтекст и ключи на хостах не хранятся.

## Что это и чем это не является

Soty — открытый local-first мессенджер: устройства соединяются напрямую, рядом работают через локальную сеть, а переписка хранится на устройстве. Проект развивает три вещи: открытость кода и протокола, автономность без обязательного сервера и доступность на обычных устройствах.

Soty не является VPN, прокси, анонимайзером или средством обхода блокировок. Он не открывает заблокированные сайты, не меняет IP-адрес и не обещает анонимность. Релеи — необязательные помощники офлайн-доставки, а не сервер переписки.

## Где что лежит

Код разделён на отдельные репозитории, чтобы у приложения, релея и сайта были свои границы видимости и свой ритм релизов:

| Репозиторий | Что это | Доступ |
| --- | --- | --- |
| **soty** (этот) | Описание проекта, установка и деплой релеев, релизы | публичный |
| [`soty-app`](https://github.com/slavabars/soty-app) | Исходный код клиента (Flutter: Android, Linux, macOS) | публичный |
| [`soty-relay`](https://github.com/slavabars/soty-relay) | Исходный код релей-хоста `dtm_host` | публичный |

Исходный код публикуется отдельно: он прошёл аудит безопасности и проверку на утечки секретов, поэтому приложение, релей и сайт живут в своих репозиториях с разной видимостью.

## Что лежит в этом репозитории

| Путь | Что это |
| --- | --- |
| `README.md` | Описание проекта и инструкция по деплою релей-хостов |
| `scripts/install-relay.sh` | Установка на Linux: автоопределение дистрибутива, root или пользователь |
| `scripts/install-relay-macos.sh` | Установка на macOS через Docker/Colima (без admin) |
| `scripts/install-relay-windows.ps1` | Установка на Windows через Docker Desktop (без admin) |
| `scripts/deploy-host.sh` | Установка/обновление релея на обычном Linux-сервере по SSH (systemd --user) |
| `scripts/host_probe.py` | Проверка живого релея тем же handshake, что делает приложение |

Исходного кода приложения и релея здесь нет: он лежит в [`soty-app`](https://github.com/slavabars/soty-app) и [`soty-relay`](https://github.com/slavabars/soty-relay). Готовые дистрибутивы (Android APK/AAB, Linux-десктоп, бинарник `dtm_host`) публикуются только в [Releases](https://github.com/slavabars/soty/releases). Этот репозиторий намеренно содержит только описание проекта и средства деплоя релей-хостов.

## Как устроена федерация

- `dtm_host` принимает WebSocket-подключения по пути `/ws` и хранит зашифрованные конверты в SQLite. Клиенты получают офлайн-сообщения, когда снова подключаются.
- Любой `dtm_host` одновременно работает трекером: запоминает адреса клиентов и по запросу отдаёт список пиров, чтобы устройства могли соединяться напрямую.
- Хосты объединяются в федерацию флагами `--peer` / `--seed`: гоняют живой релей и антиэнтропию (догоняют пропущенные конверты). Для двусторонней доставки каждый узел должен знать остальных (или выучить их из `NET`).
- Идентичность хоста — Ed25519-ключ, который генерируется при первом запуске и хранится в `host.db`. Клиенты пинят этот ключ, поэтому **базу при обновлении удалять нельзя**.

## Требования к серверу релея

- Linux x86_64 — основной вариант (root или обычный пользователь).
- macOS (Intel/Apple Silicon) и Windows — только через Docker: готовый `dtm_host.bin` собран под Linux x86_64. Установщики сами собирают маленький контейнер `debian:bookworm-slim` с `libsqlite3` и запускают релей.
- `libsqlite3` на Linux (Alma/RHEL: `dnf install -y sqlite-libs`; Debian/Ubuntu: `apt-get install -y libsqlite3-0`). Установщик Linux ставит зависимость сам, если запущен от root.
- Системный `systemctl --user` или root-режим с systemd. Если systemd нет, Linux-установщик использует shell-супервизор + `@reboot` в crontab.
- Открытый порт (обычно 3100) либо TLS-прокси в nginx на 80/443.
- Бинарник `dtm_host` из раздела Releases. В релизе он называется `dtm_host.bin`; переименовывать не нужно — установщики делают это сами.

## Быстрая установка на машине релея

Установщики скачивают актуальный `dtm_host.bin` из GitHub Releases, проверяют SHA-256 по GitHub API, ставят зависимости и запускают сервис. Повторный запуск обновляет бинарник, **`host.db` не трогается**, поэтому Ed25519-идентичность и пины клиентов сохраняются.

Linux — автоопределение дистрибутива (apt/dnf/yum/pacman/zypper) и архитектуры. Нужен glibc x86_64; для Alpine/musl и ARM готового бинарника нет. Root-режим ставит system-сервис от пользователя `soty`; пользовательский режим — `systemd --user`, а если его нет, супервизор в `~/.local/share/soty`:

```bash
# системная установка
curl -fsSL https://raw.githubusercontent.com/slavabars/soty/main/scripts/install-relay.sh \
  | sudo bash -s -- --port 3100 --announce wss://relay.example.com/soty-ws

# без root
curl -fsSL https://raw.githubusercontent.com/slavabars/soty/main/scripts/install-relay.sh \
  | bash -s -- --port 3100 --announce wss://relay.example.com/soty-ws
```

macOS — Docker Desktop или Colima, всё работает без admin. Если Docker ещё нет, поставьте его этим же скриптом через Homebrew:

```bash
curl -fsSL https://raw.githubusercontent.com/slavabars/soty/main/scripts/install-relay-macos.sh \
  | bash -s -- --install-docker --port 3100 \
      --announce wss://relay.example.com/soty-ws
```

Windows — Docker Desktop, без admin, если Docker уже стоит:

```powershell
$dst = "$env:TEMP\install-relay-windows.ps1"
iwr https://raw.githubusercontent.com/slavabars/soty/main/scripts/install-relay-windows.ps1 -UseBasicParsing -OutFile $dst
powershell -ExecutionPolicy Bypass -File $dst -Port 3100 -Announce wss://relay.example.com/soty-ws
# поставить Docker Desktop (нужен PowerShell от администратора):
powershell -ExecutionPolicy Bypass -File $dst -InstallDocker
```

Полезные флаги Linux/macOS (Windows — аналогичные параметры `-Port`, `-Announce`, `-Peer`, `-Version`, `-Uninstall`, `-Purge`):

| Флаг | Значение |
| --- | --- |
| `--port`, `--listen` | порт и адрес bind (default `3100`, `0.0.0.0`) |
| `--announce` | публичный `ws://…/ws` или `wss://…` для invite |
| `--peer SPEC` | пир федерации, можно повторять |
| `--version X.Y.Z+N` | конкретная версия вместо latest |
| `--url URL` | прямой URL на `dtm_host.bin` |
| `--no-verify` | не проверять SHA-256 |
| `--no-service` | только скачать/установить, без запуска |
| `--uninstall [--purge]` | удалить сервис; `--purge` — вместе с `host.db` |

После установки скрипт печатает `ed25519` и готовую invite-ссылку. На Linux root-режим: `systemctl status soty-host`, `journalctl -u soty-host -f`; без root: `systemctl --user status soty-host` (включите `loginctl enable-linger $USER`). На macOS/Windows: `docker logs -f soty-host`.

## Релей #1 — обычный Linux-сервер (systemd --user)

`scripts/deploy-host.sh` заливает новый бинарник рядом с работающим (`dtm_host.app.new`), заменяет его переименованием и перезапускает сервис — поэтому обновление не упирается в занятый файл (ETXTBSY) и не требует останавливать релей вручную. Скрипт проверяет `libsqlite3`, кладёт бинарник в `~/local/`, базу — в `~/soty/host.db`, создаёт user-systemd-сервис `soty-host.service` с `--announce` и печатает invite-ссылку.

```bash
# бинарник из Releases
mkdir -p build-artifacts
curl -L -o build-artifacts/dtm_host.app \
  https://github.com/slavabars/soty/releases/latest/download/dtm_host.bin
chmod +x build-artifacts/dtm_host.app

# пароль по SSH без sshpass — через SSH_ASKPASS:
cat > /tmp/askpass.sh <<'EOF'
#!/bin/sh
echo "ВАШ_ПАРОЛЬ"
EOF
chmod +x /tmp/askpass.sh
export SSH_ASKPASS=/tmp/askpass.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0

./scripts/deploy-host.sh \
  --user dtm --host 77.246.145.113 \
  --listen 0.0.0.0 --port 3100 \
  --app build-artifacts/dtm_host.app
```

Если SSH-ключ уже настроен, `SSH_ASKPASS` не нужен.

Флаги `deploy-host.sh`:

| Флаг | Значение |
| --- | --- |
| `--user`, `--host` | SSH-пользователь и сервер (обязательны) |
| `--app PATH` | локальный бинарник (по умолчанию `../build-artifacts/dtm_host.app`) |
| `--listen`, `--port` | адрес и порт bind (по умолчанию `0.0.0.0:3100`) |
| `--announce URL` | публичный `ws://…/ws` или `wss://…` (по умолчанию `ws://HOST:PORT/ws`) |
| `--name` | имя systemd-юнита (по умолчанию `soty-host`) |
| `--remote-dir` | каталог бинарника (по умолчанию `~/local`) |
| `--unit-only` | только пересоздать юнит, не заливать бинарник |
| `--restart-on-fail` | `Restart=on-failure` (по умолчанию) |
| `--no-restart` | не перезапускать сервис |
| `--invite-json` | вывести endpoint/ed25519/invite как JSON |

После установки:

```bash
ssh dtm@77.246.145.113 'systemctl --user status soty-host'
ssh dtm@77.246.145.113 'journalctl --user -u soty-host -n 50 --no-pager'
```

Чтобы user-сервис не останавливался после выхода из SSH, включите lingering (один раз, от root): `loginctl enable-linger dtm`.

Invite-ссылка выглядит так:

```text
soty://host?addr=ws%3A%2F%2F77.246.145.113%3A3100%2Fws&pk=<ed25519-hex>
```

Её можно вшивать в приложение или импортировать в настройках «Relay hosts». Ключ `ed25519` в invite обязателен: без него клиент не пинит релей.

## nginx перед своим релеем (TLS, без systemd)

Если на сервере нет systemd или релей слушает только `127.0.0.1:3100`, наружу его публикует nginx как `wss://`. Установщик Linux умеет поднимать shell-супервизор, а конфигурацию nginx для своего домена добавьте вручную.

### nginx для своего релея

Пример location для WebSocket, `/soty-status` и `/soty-directory`:

```nginx
location = /soty-ws {
    proxy_pass http://127.0.0.1:3100/ws;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_pass_header Upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}

location = /soty-status {
    limit_except GET { deny all; }
    proxy_pass http://127.0.0.1:3100/status;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
}

location = /soty-directory {
    limit_except GET { deny all; }
    proxy_pass http://127.0.0.1:3100/directory;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
}
```

`/soty-status` отдаёт агрегаты для публичной таблицы `soty.su/status`, а `/soty-directory` — каталог федерации, из которого сайт сам находит новые релеи. Без этих двух location релей виден в таблице, но без метрик и собственного каталога.

Типовой `server{}` с TLS-терминацией:

```nginx
server {
    listen 443 ssl http2;
    server_name relay.example.com;

    ssl_certificate     /etc/letsencrypt/live/relay.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/relay.example.com/privkey.pem;

    location = /soty-ws {
        proxy_pass http://127.0.0.1:3100/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_pass_header Upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}

server {
    listen 80;
    server_name relay.example.com;
    return 301 https://$host$request_uri;
}
```

Почему так:

- `proxy_read_timeout 3600s` обязателен: дефолтные 60 s рвут простаивающую подписку каждую минуту.
- `proxy_http_version 1.1` + `Upgrade`/`Connection` включают WebSocket.

- Если nginx стоит перед Apache/Hestia, шаблон vhost часто содержит `proxy_hide_header Upgrade;`: добавьте в `location = /soty-ws` строку `proxy_pass_header Upgrade;`. Иначе `curl`/`host_probe` видят `101`, а Dart-клиент приложения падает на `Null check operator` и релей выглядит неподключённым.
- Если :80 отвечает редиректом на :443, публичный адрес релея должен быть только `wss://`; `ws://` на :80 работать не будет.
- Если релей выключен, прокси вернёт 502 — сам сайт при этом не страдает.

## Федерация релеев

Для федерации несколько узлов запускают с `--peer` или `--seed` друг на друга. Узел узнаёт адреса пиров из `NET`-приветствия и хранит их в таблице `federated_hosts`. Пример для двух хостов:

```bash
# хост 1
./dtm_host.app --db /srv/host1.db --listen 0.0.0.0 --port 3100 \
  --announce ws://relay1.example.com/ws \
  --peer "ws://relay2.example.com/ws|<ed25519-relay2>"

# хост 2
./dtm_host.app --db /srv/host2.db --listen 0.0.0.0 --port 3100 \
  --announce ws://relay2.example.com/ws \
  --peer "ws://relay1.example.com/ws|<ed25519-relay1>"
```

- `--peer ws://url/ws` — без пина; `--peer "ws://url/ws|hex"` — с пином Ed25519. Несовпадение `WELCOME.identity` рвёт соединение.
- `--seed` — алиас `--peer` для «уже работающего» узла.
- Федерация строится на исходящих линках. Для полного меша каждый узел должен перечислить остальных; длинные цепочки ограничены потолком хопов, поэтому держите путь до получателя ≤ 2–3 хопов.
- Ключи хостов берутся из их баннеров (`ed25519 <hex>`) и не меняются, пока живёт `host.db`.

## Проверка релея

`host_probe.py` выполняет тот же WebSocket-handshake и проверяет Ed25519:

```bash
python3 scripts/host_probe.py \
  wss://soty.su/soty-ws \
  fad55cc762eda3f6cbc9c6522030ce8ec29e87143c9c78f452038d24143a4e82
```

Ожидаемый результат — `WELCOME` с тем же ключом.

## Обновление релеев

1. Проще всего повторить установщик на каждой машине: он скачает свежий `dtm_host.bin`, проверит SHA-256 и перезапустит сервис. `host.db` при этом не меняется, Ed25519-идентичность сохраняется:

```bash
# Linux
sudo ./scripts/install-relay.sh --announce wss://relay.example.com/soty-ws
# macOS
./scripts/install-relay-macos.sh --announce wss://relay.example.com/soty-ws
# Windows (PowerShell)
powershell -ExecutionPolicy Bypass -File .\install-relay-windows.ps1 -Announce wss://relay.example.com/soty-ws
```

2. Либо обновите по SSH старыми скриптами:

```bash
./scripts/deploy-host.sh --user dtm --host 77.246.145.113 --announce wss://soty.su/soty-ws --invite-json
```

3. Обновляйте все узлы, работающие в федерации, иначе они разойдутся по версии протокола, и проверяйте каждый через `host_probe.py`.

## Роутер-релей (OpenWrt)

В каждом релизе есть `dtm_relay-X.Y.Z+N-ipk.tar.gz` — набор для роутеров на OpenWrt 24.10+ (musl): пять `.ipk` релея и пять `.ipk` шлюза `dtm_lora_gw` для архитектур `aarch64_cortex-a53`, `arm_cortex-a7_neon-vfpv4`, `mips_24kc`, `mipsel_24kc`, `x86_64`, две noarch-панели LuCI (`luci-app-dtm-relay`, `luci-app-dtm-lora`), `SHA256SUMS` и `README.txt`. Это LAN-релей и трекер, а не замена серверному `dtm_host`: он обслуживает свою сеть, по умолчанию не открывает исходящих соединений и публикует тот же протокол. Отдельные `.ipk` в релиз не прикладываются.

**Сначала сделайте и проверьте бекап.** Установка на рабочий роутер без скачанной и сверенной копии бекапа недопустима.

```sh
sysupgrade -b /tmp/soty-backup.tar.gz
tar -czf /tmp/soty-overlay-backup.tar.gz -C / overlay/upper
scp root@192.168.1.1:/tmp/soty-backup.tar.gz /tmp/soty-overlay-backup.tar.gz .
sha256sum /tmp/soty-backup.tar.gz /tmp/soty-overlay-backup.tar.gz
```

Установка из bundle под архитектуру роутера (или `sh install-router.sh` для подписанного feed; флаг `--lora` добавляет шлюз и панель):

```sh
tar -xzf dtm_relay-X.Y.Z+N-ipk.tar.gz
sha256sum -c SHA256SUMS
opkg install dtm_relay_X.Y.Z+N-1_aarch64_cortex-a53.ipk
opkg install luci-app-dtm-relay_X.Y.Z+N-1_all.ipk
# радио на USB-узле Meshtastic (опционально):
opkg install dtm_lora_gw_X.Y.Z+N-1_aarch64_cortex-a53.ipk
opkg install luci-app-dtm-lora_X.Y.Z+N-1_all.ipk
```

Для OpenWrt 25.12 те же пакеты публикуются в apk-feed (`https://repo.soty.su/apk/25.12/<arch>/packages.adb`), версии там `X.Y.Z-rN`; установщик `install-router.sh --lora` сам выбирает opkg или apk. Настройки UCI и запуск:

```sh
uci set dtm_relay.relay.enabled='1'
uci set dtm_relay.relay.port='3100'
uci set dtm_relay.relay.identity='/etc/dtm-relay/identity'
uci set dtm_relay.relay.retention_days='30'
uci set dtm_relay.relay.storage='memory'
uci commit dtm_relay
/etc/init.d/dtm_relay enable
/etc/init.d/dtm_relay start
logread | grep 'soty://host'
```

Опции UCI: `enabled`, `port` (3100), `announce` (пусто — адрес `br-lan`), `identity` (`/etc/dtm-relay/identity`), `retention_days` (30), `max_connections` (128, максимум 512), `storage` (`memory` или `disk`), `path` (`/tmp/dtm-relay`), `federation` (`0` по умолчанию) и `seeds`. Очередь по умолчанию живёт в RAM и не изнашивает флеш; `storage=disk` включает журнал на USB.

Ключ `/etc/dtm-relay/identity` (права `0600`, каталог `0700`) — личность релея, клиенты пиннят Ed25519-ключ. Его нельзя удалять и нельзя генерировать новый поверх старого: потеря ключа означает `IDENTITY CHANGED` у всех, кто добавил релей, а повреждённый файл — ошибка запуска. Сохраните зашифрованную резервную копию ключа отдельно от роутера и при переустановке или откате возвращайте тот же файл.

Панель LuCI находится в **Services → Soty relay**: состояние службы, метрики, `Start`/`Stop`/`Restart` и настройки запуска. Приглашение `soty://host?...` из лога откройте на устройстве или отправьте контакту. Порт рассчитан на LAN; не пробрасывайте `ws://` в интернет без `wss://` (nginx). Шлюз радио слушает `4403` только в LAN: API Meshtastic не аутентифицирован и позволяет менять настройки узла. Федерация включается опцией `federation` и seed-адресами, по умолчанию выключена. Роутер за NAT работает как upstream-bridge: подписывает seed на X-ключи устройств LAN и публикует их сообщения наверх, поэтому публичный адрес роутера не нужен. Федерация только исходящая: входящий клиент не получает федеративных прав, даже зная публичный ключ seed, а seed видит только конверты для подписанных LAN-ключей. Инструкция по сборке, UCI и шлюзу: [`soty-relay/relay-owrt`](https://github.com/slavabars/soty-relay/tree/main/relay-owrt).

## Радио LoRa (Heltec / Meshtastic)

Soty умеет отправлять текст по LoRa через Meshtastic-совместимый узел (например, Heltec V4) — по USB, BLE, Wi-Fi или через шлюз `dtm_lora_gw` на роутере OpenWrt. Узел видит только непрозрачные кадры `PRIVATE_APP`, а конверт по-прежнему подписан и зашифрован. Нужны совместимый узел и одинаковые регион и пресет (проверено на EU_868, MediumFast). Радио включается в настройках приложения в режиме `fallback` (когда IP-каналы не приняли конверт) или `always`.

По радио передаётся **только текст**: фото, голосовые сообщения, видео и файлы через LoRa не уходят и ждут сети или прямого канала. Ограничение текста — 512 байт на сообщение, конверт режется на фрагменты с паузой между кадрами и собирается на приёмнике с ограничением числа фрагментов и памяти. Шлюз `dtm_lora_gw` не хранит конверты и не является релеем; его порт `4403` нельзя открывать в интернет.

Аппаратная проверка T-121 (2026-12-22): два реальных Heltec V4 (локальный USB-шлюз `dtm_lora_gw` и USB-шлюз на роутере OpenWrt, EU_868, MediumFast) обменялись текстом в обе стороны. В сценарии «только радио» входящие конверты сохранены с `source=lora` и `hops=3`, чек доставки вернулся по радио (статус `delivered`, канал `lora`). В сценарии «радио плюс релей-роутер» (`ws://192.168.1.1:3100/ws` и LoRa `always`) доставка шла через `source=host`, статус объединил `lora,host`, счётчики релея и обоих шлюзов выросли; радио тоже передавало копии, тексты расшифрованы на обоих устройствах.

## Тот же релей на обычном Linux

В каждом релизе есть `dtm_relay_linux.tar.gz` — тот же LAN-релей и трекер, но для Raspberry Pi, NAS, mini-PC, старого ТВ-бокса или тонкого клиента. Внутри четыре статических бинарника без зависимостей (`amd64`, `arm64`, `armv6`, `riscv64`), `install-linux.sh`, systemd unit, `SHA256SUMS` и `README.txt`.

```sh
curl -LO https://github.com/slavabars/soty/releases/latest/download/dtm_relay_linux.tar.gz
tar -xzf dtm_relay_linux.tar.gz
sha256sum -c SHA256SUMS
sudo ./install-linux.sh
```

Установщик определяет платформу, сверяет SHA-256 до записи на диск, ставит бинарь в `/usr/local/bin/dtm_relay`, создаёт пользователя `dtm-relay`, пишет `/etc/default/dtm_relay` и systemd unit, затем включает службу. Ключ Ed25519 лежит в `/var/lib/dtm-relay/identity`; переустановка его сохраняет, `--uninstall` тоже, и только `--uninstall --purge` удаляет. Артефакт не версионируется в имени намеренно: `releases/latest/download/dtm_relay_linux.tar.gz` всегда указывает на текущий релиз.

## Эксплуатация и безопасность

- Не удаляйте `host.db`: в нём Ed25519-ключ и история. Потеря базы = `IDENTITY CHANGED` и недействительные пины у всех клиентов.
- Релей хранит только зашифрованные конверты в ограниченном окне и tracker-таблицу; ключи и плейнтекст недоступны.
- TLS обязателен для публичного релея вне локальной сети. Используйте `wss://` и пин Ed25519 в invite-ссылке.
- Логи публичного релея: `journalctl --user -u soty-host`.
- Перезапуск публичного релея: `systemctl --user restart soty-host`.
