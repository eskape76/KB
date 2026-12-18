# Выгрузка конфигурации ИБ в файлы (XML) на Ubuntu VM

Процедура выгрузки метаданных серверной ИБ в каталог файлов (`Configuration.xml`, `CommonModules/`, …) для синхронизации с git-репозиторием на Mac. Проверено: **июнь 2026**, платформа **8.3.27.2074** arm64, база `hhhrm_31_karasev` → `ЗУПХХ/hrm_dev`.

Связанные документы: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md), [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md).

---

## Когда использовать

- После загрузки `.cf` или **массовых** правок в конфигураторе нужна **полная** выгрузка в файлы в проекте Cursor (`hrm_dev/`, `hrm_coz/` и т.п.).
- Если менялись **отдельные объекты** — частичная выгрузка (`-listFile`) в **любой** целевой каталог XML, см. [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md).
- Источник истины на VM — ИБ в кластере; локальные XML на Mac обновляются с сервера.

---

## Пути Parallels (Mac ↔ VM)

| На Mac | На VM |
|--------|-------|
| `~/Documents/Cursor/ЗУПХХ/hrm_dev` | `/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev` |

Кириллица в пути `ЗУПХХ` на шаре **работает**. Прямая запись в `hrm_dev` через FUSE медленнее, чем выгрузка на локальный диск VM — рекомендуется **промежуточный каталог** на VM.

---

## Рабочий способ: `DESIGNER /DumpConfigToFiles`

Как и при загрузке `.cf`, нужен `DISPLAY=:0` ([zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md)).

### Алгоритм

1. Выгрузить в **staging** на диске VM (`/tmp/...`).
2. Очистить целевой каталог на шаре (`hrm_dev`).
3. Скопировать staging → шар (`cp -a`).
4. Удалить staging.

### Команда (пример для `hhhrm_31_karasev` → `hrm_dev`)

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
STAGE=/tmp/hrm_dev_export_$(date +%Y%m%d)
TARGET="/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev"
LOG=/tmp/hrm_dump_files.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

rm -rf "$STAGE" && mkdir -p "$STAGE"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /DumpConfigToFiles "$STAGE" /Out "$LOG"

find "$TARGET" -mindepth 1 -maxdepth 1 -exec rm -rf {} +
cp -a "$STAGE"/. "$TARGET"/
rm -rf "$STAGE"

du -sh "$TARGET"'
```

Учётные данные 1С — как для DESIGNER (см. `default.hhhrm_31_karasev.vrd`, пароли не в git).

### Проверка на Mac

```bash
ls -la ~/Documents/Cursor/ЗУПХХ/hrm_dev/Configuration.xml
du -sh ~/Documents/Cursor/ЗУПХХ/hrm_dev
```

Успех: свежая дата `Configuration.xml` / `ConfigDumpInfo.xml`, объём порядка 2–2.5 ГБ для ЗУП ХХ.

---

## Альтернатива: `ibcmd config export`

Если известен пароль PostgreSQL — без DISPLAY (пример из `v8_Debet51_ControlCenter/docs/vm.md`):

```bash
IBCMD=/opt/1cv8/arm64/8.3.27.2074/ibcmd
STAGE=/tmp/hrm_dev_export

ssh ubuntu "$IBCMD config export \
  --dbms=PostgreSQL --db-server=localhost --db-name=hhhrm_31_karasev \
  --db-user=postgres --db-pwd='<пароль_postgres>' \
  --user='<администратор_ИБ>' --password='<пароль_1С>' \
  $STAGE"
```

Далее — копирование `$STAGE` в `/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev` и удаление staging.

---

## Место на диске

| Раздел | Назначение |
|--------|------------|
| `/tmp` на VM (`/`, ~39 ГБ свободно) | Staging выгрузки (~2.5 ГБ) |
| `/media/psf/Documents` (Mac) | Целевой `hrm_dev` |

Перед выгрузкой при нехватке места — [proverka-svobodnogo-mesta.md](./proverka-svobodnogo-mesta.md).

---

## Антипаттерны

| Не делать | Почему |
|-----------|--------|
| `/DumpConfigToFiles` сразу в `hrm_dev` на шаре | Долго; при сбое — битый каталог на Mac |
| Оставлять staging в `/tmp` после копирования | Лишние ~2.5 ГБ на VM |
| `find /media/psf` для поиска проекта | Грузит FUSE; путь задавать явно |
| Забыть очистить `hrm_dev` перед `cp -a` | Смесь старых и новых объектов |

---

## Успешный кейс (июнь 2026)

| Факт | Значение |
|------|----------|
| ИБ | `hhhrm_31_karasev` (после загрузки `hhhrm_31_karasev_20260617.cf`) |
| Staging | `/tmp/hrm_dev_export_20260617` |
| Цель | `/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev` |
| DumpConfigToFiles | exit 0, ~1.5 мин |
| Копирование staging → шар | ~3 мин |
| Итог на Mac | `hrm_dev` 2.3 ГБ, `Configuration.xml` от 17.06.2026 12:51 |
| Cleanup | staging удалён |

---

*Документ в `~/Documents/Cursor/knowledgebase/docs/`.*
