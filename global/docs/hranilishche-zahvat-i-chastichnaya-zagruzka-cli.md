# Хранилище: выборочный захват и частичная заливка (DESIGNER CLI)

Платформа **8.3.27**, пакетный режим `1cv8 DESIGNER`. Официальные ключи — [1c-cli-komandnaya-stroka/](./1c-cli-komandnaya-stroka/README.md) (Приложение 7). Формат файла списка объектов — [1c-sluzhebnye-fayly/](./1c-sluzhebnye-fayly/README.md) §3.27.

Связано: [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md) (частичная XML-заливка основной конфигурации / скрипты `vm_*`), [admin PROMPT](../team/crew/admin/PROMPT.md).

Источник практики: задача OCS-16933 (расширение «Коннектор» на Ubuntu VM, август 2026).

---

## Когда что делать

| Цель | Команда |
|------|---------|
| Захватить **часть** объектов для правки | `/ConfigurationRepositoryLock -Objects <файл>` |
| Отменить захват | `/ConfigurationRepositoryUnLock -Objects <файл>` |
| Поместить изменения | `/ConfigurationRepositoryCommit -Objects <файл> -comment "…"` |
| Залить XML только по списку файлов | `/LoadConfigFromFiles … -partial -listFile …` |
| Обновить конфигурацию БД | `/UpdateDBCfg` (+ `-Extension` для расширения) |

Для расширения везде добавляй **`-Extension <Имя>`** (пример: `Коннектор`). Полная заливка расширения, подключённого к хранилищу, **не** поддерживается — только partial при захваченных объектах.

---

## Файл списка объектов (`-Objects`)

UTF-8 XML, пространство имён `http://v8.1c.ru/8.3/config/objects`, `version="1.0"`.

Корень конфигурации — элемент `<Configuration …/>` (не `ОбщийМодуль.…`). Модули — `<Object fullName="…" …/>`.

Пример: корень **без** подчинённых + два общих модуля **с** подчинёнными (модуль BSL):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Objects xmlns="http://v8.1c.ru/8.3/config/objects" version="1.0">
	<Configuration includeChildObjects="false"/>
	<Object fullName="ОбщийМодуль.КоннекторСервер" includeChildObjects="true"/>
	<Object fullName="ОбщийМодуль.КоннекторИнфраструктура" includeChildObjects="true"/>
</Objects>
```

`includeChildObjects="true"` у общего модуля нужен, чтобы в операцию попал текст модуля.

---

## Пустой пароль и разбор CLI (важно)

Платформа часто воспринимает командную строку как **плоский** список токенов. Пустой аргумент после `/P` или `/ConfigurationRepositoryP` **съедает следующий ключ** (тот становится «паролем»), DESIGNER зависает или ведёт себя странно, `/Out` остаётся пустым.

| Ситуация | Правильно | Неправильно |
|----------|-----------|-------------|
| Пароль пользователя ИБ пустой | `/P` **опустить** или передать так, чтобы следующий ключ не стал значением (в `subprocess` — отдельный `""` **только** если уверены, что 1cv8 не склеивает argv; на практике для хранилища надёжнее **не указывать** `…P`) | `/ConfigurationRepositoryP` + пустая строка перед `/ConfigurationRepositoryLock` |
| Пароль хранилища пустой | **Не указывать** `/ConfigurationRepositoryP` | `/ConfigurationRepositoryP "" /ConfigurationRepositoryLock …` |
| Пароль непустой | `/P`, `секрет` или `/ConfigurationRepositoryP`, `секрет` как отдельные argv | Склеивать `/Pсекрет` без нужды так, чтобы ломать кириллицу |

Рабочий минимум для хранилища с пустым паролем:

```text
/ConfigurationRepositoryF <url>
/ConfigurationRepositoryN <пользователь>
/ConfigurationRepositoryLock -Objects <файл> [-Extension <Имя>]
```

Без `/ConfigurationRepositoryP`.

Для пользователя ИБ с **непустым** паролем (как `jobDataTransfer` в публикации) — обычные `/N` + `/P` + значение пароля отдельным аргументом списка `subprocess` (не через shell).

Запуск через **Python `subprocess` + список argv** на VM предпочтительнее «одной строки» в bash: меньше сюрпризов с кавычками и кириллицей (`-Extension Коннектор`).

---

## Типовой конвейер (расширение + хранилище)

Порядок:

1. Правки в XML-выгрузке на шаре (`/media/psf/...`); при регламенте версий — bump в `Configuration.xml` **до** захвата/заливки.
2. **Lock** выбранных объектов (+ корень, если нужна версия).
3. **LoadConfigFromFiles** `-partial` (объекты должны быть захвачены).
4. **UpdateDBCfg** для расширения.
5. **Commit** тех же объектов с `-comment`.

В **каждой** сессии DESIGNER, где нужны операции хранилища или partial load привязанного расширения, передавай:

```text
/ConfigurationRepositoryF <url>
/ConfigurationRepositoryN <пользователь>
```

Иначе возможен лог: `Connection to the configuration repository is not established` (load/dump могут завершиться с пустым смыслом или ошибкой).

### Lock

```text
… /ConfigurationRepositoryF … /ConfigurationRepositoryN …
/ConfigurationRepositoryLock -Objects /tmp/objects.xml -Extension Коннектор
```

Ожидаемый хвост `/Out`: `Object locked for editing: …`, `Repository objects locked`, exit **0**.

### Partial load (listfile — пути файлов относительно корня выгрузки)

```text
Configuration.xml
CommonModules/ИмяМодуля.xml
CommonModules/ИмяМодуля/Ext/Module.bsl
```

```text
… /ConfigurationRepositoryF … /ConfigurationRepositoryN …
/LoadConfigFromFiles <корень_XML>
  -Extension Коннектор
  -listFile /tmp/partial.txt
  -Format Hierarchical
  -partial
```

Для `-partial` формат (**Hierarchical** / **Plain**) указывать **явно**.

Не смешивать в одном вызове «ломающие» комбинации ключей: при ошибке `Error in command-line options` — разнести **Load** и **UpdateDBCfg** на два запуска DESIGNER.

### UpdateDBCfg и расширение

| Конфигурация | Рабочий вариант | Замечание |
|--------------|-----------------|-----------|
| Основная (не расширение) | `/UpdateDBCfg -Server` (или `-server`) | Как в [chastichnaya-…](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md) |
| Расширение (`-Extension`) | `/UpdateDBCfg -Extension <Имя>` **без** `-Server` | С `-Server` на 8.3.27 наблюдали `Error in command-line options` |

После удачного UpdateDBCfg exit **0** (лог может быть почти пустым).

### Commit

```text
… /ConfigurationRepositoryF … /ConfigurationRepositoryN …
/ConfigurationRepositoryCommit
  -Objects /tmp/objects.xml
  -comment "OCS-… краткий смысл; версия …"
  -Extension Коннектор
```

> **Важно по ключу `-comment`:**
> - Ключ называется строго **`-comment "<текст>"`** (строка в кавычках).
> - Ключа `-CommentFile` в 1C CLI **не существует**. Если передать `-CommentFile /path/to/file`, парсер 1С выделит префикс `-Comment` и запишет строку `"File"` как комментарий к версии, а путь проигнорирует. Передавайте текст комментария напрямую параметром `-comment`.

Ожидаемо: `Object stored in the repository: …`, `Object changes stored to repository`, exit **0**.

---

## Проверка

- Partial `/DumpConfigToFiles -Extension … -listFile` с **именами метаданных** (`ОбщийМодуль.…`), не путями файлов; для корня отдельный полный dump или проверка `Configuration.xml` после полной выгрузки расширения.
- В сессии dump тоже желательны F/N хранилища, если расширение к нему подключено.
- Сеансы / `rac session terminate` и `/CheckModules` — **не** по умолчанию (только по запросу владельца).

---

## Антипаттерны

- Пустой `/ConfigurationRepositoryP` / `/P` так, что следующий ключ становится паролем.
- Полный `/LoadConfigFromFiles` всего каталога расширения, пока оно на хранилище.
- Забытый захват корня при bump версии.
- Путать имя ИБ в брифе и на кластере (`rac … infobase summary list`).
- Хардкодить пароли в git; в отчётах — только факт использования учётки, не секрет.

---

## Креды хранилища Коннектора (локальный регламент проекта)

Адрес / пользователь хранилища расширения — в репозитории `connector_extension`: `docs/hranilishche-i-versii-rasshireniya.md` (не дублировать секреты здесь).
