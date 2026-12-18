# Загрузка файла конфигурации `.cf` в информационную базу на Ubuntu VM

Процедура для **серверной** ИБ в кластере 1С на локальной виртуалке Parallels. Проверено: **июнь 2026**, платформа **8.3.27.2074** arm64, база `hhhrm_31_karasev`, файл `hhhrm_31_karasev_20260617.cf` (~704 МБ) с dev.

Связанные документы: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [macos-zagruzki.md](./macos-zagruzki.md), [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md).

---

## Когда использовать

- На Mac лежит `*.cf` (выгрузка конфигурации из dev / хранилища), его нужно **целиком** загрузить в существующую серверную ИБ на VM и **обновить конфигурацию БД** (применить к данным).
- **Не путать** с восстановлением ИБ из `.dt` ([vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./vosstanovlenie-ib-iz-dt-ubuntu-vm.md)) и с выгрузкой в файлы ([vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md)).

---

## Важно заранее

| Факт | Детали |
|------|--------|
| **Полная замена метаданных** | `/LoadCfg` перезаписывает конфигурацию в ИБ. Данные пользователей сохраняются, но структура БД меняется по новой конфигурации (`/UpdateDBCfg`). |
| **Сеансы** | По умолчанию **не** завершать (`rac session terminate`). Только по явной просьбе владельца или при блокировке ИБ. |
| **После загрузки** | **`/UpdateDBCfg -server` обязательно** (если владелец не сказал «без UpdateDBCfg»). Синтаксический контроль — только по запросу. |
| **Файл `.cf` на VM** | Через общую папку Parallels, прямой путь к шару ([macos-zagruzki.md](./macos-zagruzki.md)). Пример: `~/Yandex.Disk.localized/Загрузки/hhhrm_31_karasev_20260617.cf` → `/media/psf/Yandex.Disk.Downloads/hhhrm_31_karasev_20260617.cf`. |
| **Графический дисплей** | Конфигуратор в пакетном режиме на Linux требует X. На VM с рабочим столом Parallels достаточно `export DISPLAY=:0` (сокет `/tmp/.X11-unix/X0`). `xvfb-run` не понадобился. |
| **Учётная запись 1С** | Администратор ИБ с правом обновления конфигурации. Для `hhhrm_31_karasev` — см. `default.hhhrm_31_karasev.vrd` в `v8_SelfStorage_Acc` (логин/пароль для HTTP; тот же пользователь подходит для DESIGNER). Пароли в git **не дублировать**. |
| **Пароль PostgreSQL** | Для `ibcmd config load` нужен `--db-pwd` postgres. Если пароль не под рукой — используйте **DESIGNER** (подключение через кластер, без прямого доступа к PostgreSQL). |

---

## Рабочий способ: `1cv8 DESIGNER` (пакетный режим)

Проверено надёжнее, чем `ibcmd config load`, когда нет пароля `postgres` в неинтерактивном SSH.

### 1. Проверить файл и кластер

```bash
ssh ubuntu 'ls -lh /media/psf/Yandex.Disk.Downloads/hhhrm_31_karasev_20260617.cf'
ssh ubuntu '/opt/1cv8/arm64/8.3.27.2074/rac localhost:1545 cluster list'
```

### 2. Завершить сеансы (только по запросу)

По умолчанию сеансы **не** трогаем. Если владелец просит или ИБ заблокирована конфигуратором:

```bash
RAC=/opt/1cv8/arm64/8.3.27.2074/rac
CLUSTER=<uuid_кластера>    # rac cluster list
IB=<uuid_инфобазы>         # rac infobase summary list --cluster=$CLUSTER

ssh ubuntu "$RAC localhost:1545 session list --cluster=$CLUSTER --infobase=$IB"
# session terminate --cluster=$CLUSTER --session=<uuid>
```

Или скрипт: `./scripts/vm_full_load_config.sh --profile dev --mode cf --cf … --terminate-sessions`

### 3. Загрузить `.cf` и обновить конфигурацию БД

**Быстрый путь (скрипт, один DESIGNER):**

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_full_load_config.sh --profile dev --mode cf --cf ~/Yandex.Disk.localized/Загрузки/hhhrm_31_karasev_20260617.cf
```

Вручную — два шага в **одном** вызове DESIGNER (LoadCfg + UpdateDBCfg):

```bash
ssh ubuntu 'export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
CF="/media/psf/Yandex.Disk.Downloads/hhhrm_31_karasev_20260617.cf"
LOG=/tmp/hhhrm_loadcfg.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /LoadCfg "$CF" \
  /UpdateDBCfg -server \
  /Out "$LOG"
echo exit=$?
```

Флаги `/DisableStartupMessages` и `/DisableStartupDialogs` отключают диалоги («без лишних вопросов»).

**Строка подключения на Linux:** `/S"ubuntu:1541/hhhrm_31_karasev"` (слэш между портом и именем ИБ).

### 4. Проверка

```bash
ssh ubuntu 'grep -E "successfully|exit" /tmp/hhhrm_loadcfg.log | tail -5'
```

Успех: в логе `Database configuration successfully updated`, код возврата `0` у обоих шагов.

Ориентир по времени (704 МБ `.cf`): LoadCfg ~2 мин, UpdateDBCfg ~2 мин (июнь 2026, arm64 VM).

---

## Альтернатива: `ibcmd config load` + `config apply`

Если известен пароль PostgreSQL `postgres` — можно без DESIGNER и DISPLAY:

```bash
IBCMD=/opt/1cv8/arm64/8.3.27.2074/ibcmd
CF=/media/psf/Yandex.Disk.Downloads/hhhrm_31_karasev_20260617.cf

ssh ubuntu "$IBCMD config load $CF \
  --dbms=PostgreSQL --db-server=localhost --db-name=hhhrm_31_karasev \
  --db-user=postgres --db-pwd='<пароль_postgres>' \
  --user='<администратор_ИБ>' --password='<пароль_1С>'"

ssh ubuntu "$IBCMD config apply \
  --dbms=PostgreSQL --db-server=localhost --db-name=hhhrm_31_karasev \
  --db-user=postgres --db-pwd='<пароль_postgres>' \
  --user='<администратор_ИБ>' --password='<пароль_1С>'"
```

Без `--db-pwd`: `fe_sendauth: no password supplied`.

---

## Антипаттерны

| Не работает / риск | Почему |
|--------------------|--------|
| DESIGNER без `DISPLAY` | Конфигуратор не стартует или зависает |
| Кириллица в `/N` через кривую кодировку SSH | `The infobase user is not authenticated` — задавать `LANG=ru_RU.UTF-8`, скрипт на VM в UTF-8 |
| Только `/LoadCfg` без `/UpdateDBCfg` | Конфигурация в конфигураторе, БД не обновлена — **по умолчанию всегда делать UpdateDBCfg** |
| `ibcmd` без пароля postgres | `fe_sendauth: no password supplied` |
| Копировать `.cf` в `/home/parallels/` без нужды | Лишнее место на `/`; читать с шара `/media/psf/...` |

---

## Успешный кейс (июнь 2026)

| Факт | Значение |
|------|----------|
| ИБ | `Srvr=ubuntu:1541;Ref=hhhrm_31_karasev` |
| Источник `.cf` | dev, `hhhrm_31_karasev_20260617.cf` в Яндекс.Загрузках |
| Путь на VM | `/media/psf/Yandex.Disk.Downloads/hhhrm_31_karasev_20260617.cf` |
| Инструмент | DESIGNER, `DISPLAY=:0` |
| Результат | LoadCfg exit 0, UpdateDBCfg exit 0, `Database configuration successfully updated` |
| Следующий шаг | Выгрузка в файлы → [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md) |

---

*Документ в `~/Documents/Cursor/knowledgebase/docs/`. UUID кластера и ИБ при смене окружения уточнять через `rac`.*
