# Частичная загрузка и выгрузка конфигурации (XML) на Ubuntu VM

Платформа **8.3.27.2074**, серверная ИБ в кластере.

**Каталог конфигурации** — любая папка с XML-выгрузкой (`Configuration.xml`, `CommonModules/`, …): `hrm_dev/`, `hrm_dubai/`, `hrm_coz/`, каталог расширения, другой проект на шаре `/media/psf/...`. Правило одно: не грузить и не выгружать **весь** каталог, если менялась только часть.

Связанные документы:

- [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md) — **полная** выгрузка в файлы
- [zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md) — загрузка `.cf` (всегда целиком)
- [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md) — выборочный захват/помещение в хранилище, partial + расширение, пустой пароль CLI
- [lokalnaya-virtualka.md](./lokalnaya-virtualka.md) — окружение VM

---

## Главное правило

Если менялась **часть** конфигурации, **не** гонять полный `/DumpConfigToFiles` или `/LoadConfigFromFiles` по **всему** каталогу выгрузки (для полной ЗУП ХХ это ~2.5 ГБ; для других конфигураций — пропорционально размеру каталога).

| Направление | Когда | Инструмент |
|-------------|-------|------------|
| git / Mac → ИБ на VM | точечные правки в каталоге XML на шаре | `/LoadConfigFromFiles` **`-partial`** + `-listfile` или `-files` |
| ИБ на VM → git / Mac | правки в конфигураторе на VM | `/DumpConfigToFiles` **`-listFile`** (имена объектов) или `-getChanges` |
| dev → VM | приехал новый `.cf` | полный `/LoadCfg` + полная выгрузка в файлы |

Частичная загрузка работает **только в пакетном режиме** DESIGNER (CLI). В меню конфигуратора «Загрузить конфигурацию из файлов» — полная загрузка.

---

## Правила по умолчанию (admin / агент)

При полной или частичной заливке конфигурации в ИБ на VM — **если владелец не сказал иначе**:

| Действие | По умолчанию | Исключение |
|----------|--------------|------------|
| Контроль сеансов / открытого конфигуратора (`rac session terminate`) | **не делать** | Явная фраза владельца («закрой сеансы», «конфигуратор мешает») или флаг `--terminate-sessions` в скрипте |
| `/UpdateDBCfg -server` после загрузки | **обязательно** (основная конфигурация) | Явная фраза «без UpdateDBCfg» / `--no-updatedbcfg`; для **расширения** — `/UpdateDBCfg -Extension <Имя>` **без** `-Server` (см. [hranilishche-zahvat-…](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md)) |
| `/CheckModules` (синтаксический контроль) | **не делать** | Явный запрос («синтаксический контроль», `--check-syntax`) — см. [1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](./1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md) |

**Быстрые скрипты** (Mac, один SSH, Load + UpdateDBCfg в одном DESIGNER):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dubai          # listfile из git diff
./scripts/vm_full_load_config.sh --profile dubai --mode xml   # весь каталог hrm_dubai
./scripts/vm_full_load_config.sh --profile dev --mode cf --cf ~/…/file.cf
```

Общая библиотека: `v8_SelfStorage_Acc/scripts/vm_config_load_common.sh`.

Оптимизация скорости: не ждать `CheckModules` (~2 мин), не трогать rac, не писать `-updateConfigDumpInfo` на шару (флаг `--dump-info` только по необходимости), цепочка `/LoadConfigFromFiles` + `/UpdateDBCfg` в **одном** вызове `1cv8 DESIGNER`.

---

## Частичная загрузка в ИБ (`/LoadConfigFromFiles`)

Ключи (официально: Приложение 7 к руководству администратора, `ibcmd config load-config-from-files`):

| Ключ | Смысл |
|------|--------|
| `<каталог>` | **корень** XML-выгрузки (любой путь: `.../hrm_dev`, `.../hrm_dubai`, staging на `/tmp/...`) |
| `-listfile` | UTF-8 файл: **один путь к файлу на строку** (относительно каталога) |
| `-files` | то же, но список через запятую (взаимоисключает `-listfile`) |
| `-partial` | загрузить только перечисленное |
| `-Format Hierarchical` | иерархический формат (по умолчанию у выгрузки ЗУП); для `-partial` формат указывать явно |
| `-Format Plain` | линейный формат |
| `-updateConfigDumpInfo` | обновить `ConfigDumpInfo.xml` после загрузки |

Пути в `-listfile` — **файлы**, не имена метаданных:

```text
CommonModules/ххИнтеграцияEDP.xml
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
```

### Пример: один общий модуль

Переменная `CFG` — **любой** каталог с `Configuration.xml`. Ниже — `hrm_dev` и ИБ `hhhrm_31_karasev`; для `hrm_dubai` подставить свой путь и строку подключения.

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
CFG="/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev"   # или hrm_dubai, hrm_coz, ...
LIST=/tmp/partial_load_list.txt
LOG=/tmp/partial_load.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

cat > "$LIST" <<EOF
CommonModules/ххИнтеграцияEDP.xml
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
EOF

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /LoadConfigFromFiles "$CFG" \
  -listfile "$LIST" \
  -Format Hierarchical \
  -partial \
  -updateConfigDumpInfo \
  /Out "$LOG"

echo exit=$?
tail -20 "$LOG"'
```

### Список из git (на Mac)

`<каталог_xml>/` — любая папка выгрузки в репозитории. Пути в listfile — **относительно корня** этой папки (без префикса `hrm_dev/`):

```bash
CFG_DIR=hrm_dev   # или hrm_dubai, hrm_coz, ...
cd ~/Documents/Cursor/ЗУПХХ
git diff --name-only HEAD -- "$CFG_DIR/" \
  | sed "s|^${CFG_DIR}/||" \
  | grep -E '\.(xml|bsl|html|bin)$' \
  > /tmp/partial_load_list.txt
# listfile на VM: те же относительные пути; каталог LoadConfigFromFiles = корень XML на шаре
```

После загрузки:

- **`/UpdateDBCfg -server`** — выполнять **всегда** после заливки (partial и полной), если владелец явно не отменил («без UpdateDBCfg»);
- **синтаксический контроль** `/CheckModules` — **только по запросу** владельца ([1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](./1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md));
- **завершение сеансов** перед заливкой — **не по умолчанию**; при блокировке ИБ конфигуратором — сообщить владельцу или использовать `--terminate-sessions`.

### Ограничения загрузки

- не поддерживается при работе с **несколькими расширениями** одновременно;
- при хранилище: все загружаемые объекты **захвачены**; на поддержке — **редактируемы**;
- **модуль формы** (`.../Forms/.../Ext/Form/Module.bsl`) может не загрузиться отдельно — добавить родительский `.xml` формы или XML объекта метаданных;
- при ошибке платформа откатывается к последней сохранённой конфигурации.

---

## Частичная выгрузка из ИБ (`/DumpConfigToFiles`)

Ключ `-listFile` здесь задаёт **имена объектов метаданных** (не пути к файлам):

```text
Configuration
CommonModule.ххИнтеграцияEDP
Document.КадровыйПеревод
```

Объект выгружается **целиком** вместе с подчинёнными (модули, формы), если они не указаны отдельно как самостоятельные объекты разработки.

### Пример

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
STAGE=/tmp/partial_dump
LIST=/tmp/partial_dump_objects.txt
LOG=/tmp/partial_dump.log
TARGET="/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev"   # целевой каталог XML в git
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

cat > "$LIST" <<EOF
CommonModule.ххИнтеграцияEDP
EOF

rm -rf "$STAGE" && mkdir -p "$STAGE"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /DumpConfigToFiles "$STAGE" \
  -listFile "$LIST" \
  /Out "$LOG"

cp -a "$STAGE"/CommonModules/ххИнтеграцияEDP "$TARGET/CommonModules/"
cp -a "$STAGE"/CommonModules/ххИнтеграцияEDP.xml "$TARGET/CommonModules/"
rm -rf "$STAGE"'
```

Другие полезные ключи полной команды:

| Ключ | Смысл |
|------|--------|
| `-getChanges <файл>` | список изменённых объектов относительно каталога с `ConfigDumpInfo.xml` |
| `-configDumpInfoForChanges` | сформировать файл изменений при выгрузке |

Первичная выгрузка конфигурации в git — **полная** ([vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md)); дальше — partial или `-getChanges`.

---

## ibcmd (альтернатива DESIGNER)

При известном пароле PostgreSQL — без `DISPLAY`:

```bash
IBCMD=/opt/1cv8/arm64/8.3.27.2074/ibcmd

# загрузка (partial + list-file)
$IBCMD config load-config-from-files \
  --dbms=PostgreSQL --db-server=localhost --db-name=hhhrm_31_karasev \
  --db-user=postgres --db-pwd='<пароль_postgres>' \
  --user='<администратор_ИБ>' --password='<пароль_1С>' \
  --dir="<корень_XML_на_шаре>" \
  --partial --list-file=/tmp/partial_load_list.txt \
  --format=hierarchical
```

На VM для кластерной ИБ без пароля postgres надёжнее **DESIGNER** ([zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md)).

---

## Антипаттерны

| Не делать | Почему |
|-----------|--------|
| Полный `/LoadConfigFromFiles` по всему каталогу XML после точечной правки | минуты лишней работы, риск затронуть чужие несохранённые изменения в ИБ |
| Полный `/DumpConfigToFiles` в весь каталог после правки одного объекта | долго + копирование всего дерева; достаточно `-listFile` |
| `-listfile` с именами `CommonModule.X` при **загрузке** | для load — пути к **файлам**; имена объектов — только для dump `-listFile` |
| Partial load без `-Format` | для частичной загрузки формат не определяется автоматически |
| Забыть `.xml` объекта при загрузке только `.bsl` | платформа может не связать модуль с метаданными |

---

## Типовой workflow разработчика

1. Правка в Cursor в каталоге XML (`<проект>/CommonModules/...`, любая выгрузка конфигурации).
2. Partial load из **этого** каталога в целевую ИБ на VM (путь `CFG` и `CONN` согласовать с базой).
3. Проверка через connectorapi или конфигуратор.
4. Коммит в git.

Обратный поток (правка в конфигураторе на VM): partial dump по `-listFile` → копирование затронутых файлов в **соответствующий** каталог XML на шаре → коммит.

Несколько каталогов в одном репозитории (`hrm_dev`, `hrm_dubai`, …) — partial load **отдельно** для каждого: свой `CFG`, своя ИБ, свой listfile.

---

*Документ в `~/Documents/Cursor/knowledgebase/docs/`. Источник: обсуждение workflow ЗУПХХ, платформа 8.3.27, июнь 2026.*
