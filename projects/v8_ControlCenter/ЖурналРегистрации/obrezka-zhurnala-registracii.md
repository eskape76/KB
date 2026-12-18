# Обрезка журнала регистрации 1С (накопленный опыт)

Дата актуализации: 2026-09-01.  
Кейс: Windows Server, кластер `nsi-vm-1c01:1541`, платформа **8.3.27.1688** arm64/x64.

Связано: официально — ИТС, **Приложение 7**, § 7.4.11 «Журнал регистрации» (`/ReduceEventLogSize`); локальная копия — `knowledgebase/docs/1c-cli-komandnaya-stroka/prilozhenie-7-parametry-komandnoy-stroki.html`.

---

## 1. Где лежит журнал на сервере Windows

| Путь | Что это |
|------|---------|
| `C:\Program Files\1cv8\srvinfo\reg_<порт>\` | Реестр кластера (порт RAS/ragent, у нас `reg_1541`) |
| `reg_1541\<UUID-ИБ>\1Cv8Log\` | Журнал регистрации **конкретной** ИБ |
| `1Cv8.lgd` | Монолитный журнал (часто сотни МБ) |
| `*.lgp` / `*.lgx` | Разрезанный журнал (неделя/день) |
| `reg_1541\<UUID>\1Cv8FTxt\` | Полнотекстовый поиск (**не** журнал регистрации) |
| `C:\Users\<svc>\AppData\Local\Temp\v8_*.tmp` | Temp rphost (~сотни МБ), **не** путать с журналом |

Сопоставление **UUID → имя ИБ (Ref)** — из дампа кластера (`1CV8Clst.lst` / выгрузка RAC). Пример для `nsi-vm-1c01`:

| Ref | UUID | Журнал (на момент анализа 2026-09-01) |
|-----|------|----------------------------------------|
| **v83_ArtStudio_Acc** | `96b03a38-9def-4e49-9d9d-87009bf60e9f` | **~694 МБ** `1Cv8.lgd` + **~1,66 ГБ** ППД |
| v83_NSI_HRM | `cbdf8172-8969-49ca-944f-13353e873909` | ~675 МБ дневные `.lgp` |
| v83_NSI_Acc | `23699b74-795d-42e4-9b7f-b9e6456c817a` | ~563 МБ `1Cv8.lgd` |
| v83_LR_HRM | `7fb29ee8-e402-46d8-a346-e7bf2f57ac2d` | ~279 МБ `.lgp` |
| v83_LR_Acc | `24e87bc8-3867-401b-af5b-d72dc7761da7` | ~277 МБ `.lgp` + ~814 МБ ППД |

Профиль службы `svc1c8`: AppData **~335 МБ** — temp rphost, не основной источник гигабайт.

---

## 2. Штатная обрезка через конфигуратор (CLI)

### Команда

`/ReduceEventLogSize <ГГГГ-ММ-ДД> [-saveAs <файл>] [-KeepSplitting]`

- **Date** — новая **граница** журнала: записи **старше** этой даты удаляются, с указанной даты — остаются.
- «Обрезать до сегодня» → дата **сегодня** в формате `ГГГГ-ММ-ДД` (пример: `2026-09-01`).
- **`-KeepSplitting`** — сохранить разбиение на файлы по периодам; нужно для ИБ с `.lgp`/`.lgx`, **не** для одного `1Cv8.lgd`.
- **`-saveAs`** — выгрузить удаляемые записи в файл (рекомендуется перед первой обрезкой).

### Пример: v83_ArtStudio_Acc (доменная auth, без диалогов)

Запуск на **сервере кластера** под доменной УЗ с правом **Администрирование** в ИБ.

```cmd
"C:\Program Files\1cv8\8.3.27.1688\bin\1cv8.exe" DESIGNER /DisableStartupDialogs /DisableStartupMessages /DisableSplash /WA+ /S"nsi-vm-1c01\v83_ArtStudio_Acc" /ReduceEventLogSize 2026-09-01 /Out"C:\Program Files\1cv8\srvinfo\reg_1541\reduce_v83_ArtStudio_Acc_eventlog.log"
```

С бэкапом вырезаемых записей:

```cmd
"C:\Program Files\1cv8\8.3.27.1688\bin\1cv8.exe" DESIGNER /DisableStartupDialogs /DisableStartupMessages /DisableSplash /WA+ /S"nsi-vm-1c01\v83_ArtStudio_Acc" /ReduceEventLogSize 2026-09-01 -saveAs "C:\Program Files\1cv8\srvinfo\reg_1541\v83_ArtStudio_Acc_eventlog_before_20260901.xml" /Out"C:\Program Files\1cv8\srvinfo\reg_1541\reduce_v83_ArtStudio_Acc_eventlog.log"
```

Альтернатива строки соединения на той же машине: `/S"localhost\v83_ArtStudio_Acc"`.

### Параметры пакетного режима

| Параметр | Назначение |
|----------|------------|
| `/WA+` | Аутентификация ОС (домен); `/N` и `/P` не нужны, если пользователь Windows сопоставлен с 1С |
| `/DisableStartupDialogs` | Без стартового и auth-диалогов |
| `/DisableStartupMessages` | Без «конфигурация БД не соответствует…» |
| `/DisableSplash` | Без заставки |
| `/Out"..."` | Лог операции (**UTF-8**) |

---

## 3. Проверка результата

### Лог операции

Файл `/Out` — **UTF-8**. Успех:

> Сокращение журнала регистрации успешно завершено

`chcp 65001` + `type` в cmd **часто всё равно** показывает кракозябры (RDP/OEM). Это не ошибка обрезки.

Читать нормально:

```cmd
powershell -NoProfile -Command "Get-Content -LiteralPath 'C:\Program Files\1cv8\srvinfo\reg_1541\reduce_v83_ArtStudio_Acc_eventlog.log' -Encoding UTF8"
```

Код возврата:

```cmd
echo Exit code: %ERRORLEVEL%
```

### Размер на диске

```cmd
dir "C:\Program Files\1cv8\srvinfo\reg_1541\96b03a38-9def-4e49-9d9d-87009bf60e9f\1Cv8Log\1Cv8.lgd"
```

или

```cmd
dir /-c /s "C:\Program Files\1cv8\srvinfo\reg_1541\96b03a38-9def-4e49-9d9d-87009bf60e9f\1Cv8Log" | findstr /i "File(s) bytes"
```

---

## 4. Если в логе «успешно», а место не освободилось

1. **rphost держит `1Cv8.lgd` открытым** — размер файла на диске может не уменьшиться до перезапуска процессов по этой ИБ (завершить сеансы / перезапуск rphost — по регламенту).
2. **Смотрите правильный UUID-каталог** — журнал привязан к ИБ, не к «папке кластера» в целом.
3. **ППД (`1Cv8FTxt`) не обрезается** этой командой — там отдельные гигабайты (`vocabularyMain.dat` и т.д.).
4. Повторить `dir` после окончания всех сеансов `v83_ArtStudio_Acc`.

---

## 5. Перед обрезкой (чеклист)

- [ ] Право **Администрирование** у доменного пользователя, под которым запускается DESIGNER.
- [ ] По возможности **нет активных сеансов** в целевой ИБ.
- [ ] Дата границы согласована (`ГГГГ-ММ-ДД`).
- [ ] Для первого раза — **`-saveAs`** в `srvinfo\reg_1541\`.
- [ ] Лог `/Out` — в `srvinfo\reg_1541\` (на диске C: может не быть `C:\temp`).
- [ ] После успеха — проверить размер `1Cv8Log`; служебные `.log`/`.xml` из `reg_1541` можно удалить вручную.

---

## 6. Анализ места на диске (cmd, без PowerShell)

Профиль службы 1С:

```cmd
dir /-c /s "C:\Users\svc1c8"
```

Кластер:

```cmd
dir /-c /s "C:\Program Files\1cv8\srvinfo\reg_1541" | findstr /i "File(s) bytes"
```

Подкаталоги ИБ первого уровня:

```cmd
for /d %D in ("C:\Program Files\1cv8\srvinfo\reg_1541\*") do @echo === %~nxD === & dir /-c /s "%D\1Cv8Log" 2>nul | findstr /i "File(s) bytes"
```

(В `.cmd`-файле: `%%D`.)

---

## 7. Ubuntu VM (Parallels) — кратко

На локальной VM журнал клиента/сервера — в `~/.1cv8`, логи ОС — `/var/log`. Обрезка журнала **ИБ в кластере** — та же `/ReduceEventLogSize` через DESIGNER с `/S"ubuntu:1541/<Ref>"` и `DISPLAY=:0` при необходимости.  
Runbook admin: `knowledgebase/docs/proverka-svobodnogo-mesta.md`, `team/crew/admin/PROMPT.md`.

---

## 8. История изменений

| Дата | Событие |
|------|---------|
| 2026-09-01 | Анализ `nsi-vm-1c01`: reg_1541 ~6 ГБ; обрезка `v83_ArtStudio_Acc` до `2026-09-01`, лог в `reg_1541\reduce_v83_ArtStudio_Acc_eventlog.log`, сообщение об успехе в UTF-8 |
