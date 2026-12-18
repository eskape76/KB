# Тонкий клиент 1С: CLI на Ubuntu VM и `/Execute`

Запуск **тонкого клиента** (`1cv8c`) на локальной Ubuntu VM (Parallels) из командной строки и открытие **внешней обработки** (`.epf`) сразу после старта через `/Execute`.

Официально: [Приложение 7](./1c-cli-komandnaya-stroka/prilozhenie-7-parametry-komandnoy-stroki.html) — параметр `/Execute` (режим «1С:Предприятие»). Окружение VM: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md).

**Отдельно Client Bridge:** [connectorapi/client-bridge-zapusk-cli.md](./connectorapi/client-bridge-zapusk-cli.md).

---

## Когда нужно

| Задача | Этот runbook |
|--------|----------------|
| QA / агент должен открыть форму на **клиенте** (не только `executeCode` на сервере) | да |
| Запустить произвольную `.epf` в нужной ИБ без кликов в стартере | да |
| DESIGNER / загрузка конфигурации / CheckModules | нет — другие runbook'и CLI |

Без живого тонкого клиента клиентские шаги Client Bridge дают `busy` / таймаут (wait-ФЗ ждёт EPF).

---

## Бинарник и DISPLAY

| Параметр | Типичное значение |
|----------|-------------------|
| Платформа на VM | `8.3.27.2074` arm64 |
| Тонкий клиент | `/opt/1cv8/arm64/8.3.27.2074/1cv8c` |
| GUI | `DISPLAY=:0` (X-сессия на VM; сокеты `/tmp/.X11-unix/X0` …) |
| Список ИБ | `~/.1C/1cestart/ibases.v8i` (пользователь `parallels`) |

```bash
ssh ubuntu 'ls /opt/1cv8/arm64/8.3.27.2074/1cv8c; ls /tmp/.X11-unix | head'
```

Без `DISPLAY=:0` клиент часто падает на GTK / молча не поднимает окно.

---

## Параметры соединения

| Ключ | Смысл | Пример |
|------|--------|--------|
| `ENTERPRISE` | режим предприятия (не DESIGNER) | обязательно |
| `/S"<сервер>/<имя_ИБ>"` | серверная база кластера | `/S"localhost/v8_Debet51_ControlCenter"` |
| `/N"<пользователь>"` | имя пользователя 1С | из `ibases.v8i` → `AdditionalParameters` или `default.*.vrd` |
| `/P"<пароль>"` | пароль | **не** коммитить в git; брать локально |
| `/DisableStartupMessages` | без лишних диалогов старта | рекомендуется |
| `/Execute"<полный_путь.epf>"` | сразу открыть внешнюю обработку | см. ниже |

Альтернатива `/S`: `/IBName"<имя_в_списке>"`, если база есть в `ibases.v8i` на VM.

Учётку смотреть так (пароль в вывод агенту не копировать в ответы целиком без нужды):

```bash
ssh ubuntu 'grep -A12 "v8_Debet51_ControlCenter" ~/.1C/1cestart/ibases.v8i'
# или Usr/Pwd в ~/default.<имя_публикации>.vrd
```

---

## `/Execute` — внешняя обработка после старта

Из Приложения 7: `/Execute <путь_к_epf>` запускает внешнюю обработку **сразу после старта** предприятия. При указании `/Execute` параметр `/URL` игнорируется.

Важно:

1. Путь к `.epf` — **полный**, доступный процессу на VM (удобно shared Parallels: `/media/psf/Home/...`).
2. Если `/Execute` указан **без** параметров соединения с ИБ, платформа может открыть служебную EmptyIB — для рабочих задач **всегда** задавать `/S` (или `/IBName`) + `/N`/`/P`.
3. Кавычки: надёжный вариант — `/Execute"/полный/путь/file.epf"` (без пробела после `Execute`) либо отдельные argv в скрипте.

---

## Шаблон запуска (фон)

С Mac:

```bash
ssh ubuntu 'set -e
EPF="/media/psf/Home/Documents/cursor/clientbridge/ClientBridge.epf"   # или любая .epf
BIN=/opt/1cv8/arm64/8.3.27.2074/1cv8c
LOG=/tmp/1cv8c_execute.log
IB_REF="v8_Debet51_ControlCenter"   # подставить нужную ИБ
USER_1C="Карасев Евгений Сергеевич"
PASS_1C="…"                         # локально, не в git

nohup env DISPLAY=:0 LANG=ru_RU.UTF-8 \
  "$BIN" ENTERPRISE \
  /S"localhost/${IB_REF}" \
  /N"${USER_1C}" \
  /P"${PASS_1C}" \
  /DisableStartupMessages \
  /Execute"${EPF}" \
  >"$LOG" 2>&1 &
echo "pid=$!"
sleep 3
pgrep -af 1cv8c | head -5
cat "$LOG" 2>/dev/null || true
'
```

Проверка сеанса в кластере (`rac`):

```bash
ssh ubuntu 'RAC=/opt/1cv8/arm64/8.3.27.2074/rac
C=$($RAC localhost:1545 cluster list | awk "/^cluster /{print \$3; exit}")
# UUID ИБ — из rac infobase summary list
$RAC localhost:1545 session list --cluster=$C --infobase=<IB_UUID> | grep -E "app-id|session-id|user-name"
'
```

Ожидание: `app-id = 1CV8C` для нужного пользователя.

---

## Типичные сбои

| Симптом | Что сделать |
|---------|-------------|
| Нет окна / GTK | `DISPLAY=:0`, проверить `/tmp/.X11-unix` |
| Client Bridge `busy` / таймаут | нет живого `1CV8C` с открытой формой моста — поднять клиент + `/Execute` |
| Открылась «не та» база | забыли `/S` / `/IBName` при `/Execute` |
| Пустой `/P` съел следующий ключ | не оставлять пустой `/P` перед другим параметром (см. [hranilishche-zahvat…](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md)) |
| Несколько `1CV8C` | агенту достаточно одного; лишние не убивать без согласия владельца |

---

## Связанные документы

- [client-bridge-zapusk-cli.md](./connectorapi/client-bridge-zapusk-cli.md) — запуск Client Bridge
- [client-bridge.md](./connectorapi/client-bridge.md) — устройство моста
- [1c-cli-komandnaya-stroka/](./1c-cli-komandnaya-stroka/README.md) — Приложение 7
- [rac-upravlenie-klasterom-ubuntu-vm.md](./rac-upravlenie-klasterom-ubuntu-vm.md) — сеансы

*Практика: WAVE3 пакет A.1, ИБ `v8_Debet51_ControlCenter`, 2026-09-18.*
