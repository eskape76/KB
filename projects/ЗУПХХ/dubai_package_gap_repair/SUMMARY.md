# Dubai package gap repair — саммари чата

Дата среза: 2026-09-30.  
Каталог артефактов: `ЗУПХХ/dubai_package_gap_repair/`.  
Исходный список пропусков: `ЗУПХХ/ПропускиПакеты` (9477 строк + заголовок).

Чат-источник (агент): [dubai package gap repair](e26df350-c0c3-4be9-9da9-4a823528e416).

---

## Цель

На Дубае был выключен consume ~07.09–28.09. Retention Kafka ~7 дней — дыры из топиков не восстановить.  
Схема: **ЦОЗ (есть пакеты/файлы) → Дубай** (файлы + шапки пакетов + сессии), затем ProcessPackages продолжит хвост.

Типы / диапазоны offset (ориентир из диагностики):

| Тип | Пропуск (порядок) |
|-----|-------------------|
| `edp_outgoing_employee` | ~3183936–3189207 |
| `edp_outgoing_individual` | ~22683–23026 |
| `edp_outgoing_structure` | ~178295–181915 |
| `edp_outgoing_reference` | offset ≥8762 (часть в списке) |

Итого пакетов: **9477**.

---

## Сделано (статус)

1. **Файлы** скопированы ЦОЗ → Дубай  
   `D:\Connector\sessionStorageZupCoz` → `D:\Connector\sessionStorageZupDubai`  
   путь дня по **`Получен` пакета**: `...\Ok\yyyy\MM\dd\`  
   скрипты: `zaprosnik_create_dubai_day_dirs.bsl`, `zaprosnik_copy_files_coz_to_dubai.bsl`

2. **Шапки** `Справочник.КоннекторПакеты` + записи `РС.КоннекторСессии` созданы на Дубае  
   `zaprosnik_dubai_headers_diag.q1c` (огромный, хардкод из ПропускиПакеты) + `zaprosnik_dubai_headers_create.bsl`  
   **ТЧ Параметры не писались** (явно отложено как «проход 2»).

3. **Правила** на сессиях: `EDP.Kafka.Consume` (по наименованию)  
   `zaprosnik_dubai_sessions_set_rules.bsl`

4. **Переразнесение сессий по дням Получен** (критично для UI)  
   - Форма пакета ищет файл по **`Дата` сессии**, не по `Получен` пакета:  
     `КоннекторСервер.ХранилищеСессии` → `sessionStorage` + `ПолучитьПутьКФайлуВХранилище(Дата сессии)` + `ИмяФайла`  
     (см. `Catalogs/КоннекторПакеты/Forms/ФормаЭлемента`).  
   - ProcessPackages / JSON обычно читают путь по **`Получен` пакета**.  
   - Первая нарезка была «≤500 на тип» без дня → UI смотрел в `...\2025\10\01\` при файлах в `...\2026\09\08\`.  
   - Исправление: слоты **`Тип + НачалоДня(Получен)`**, лимит 500; reuse sessionId + создание новых.  
     `zaprosnik_dubai_sessions_redistribute.q1c` + `.bsl`  
   - Баг первого прогона: пул 42 = дубли UUID (строка vs `УникальныйИдентификатор`) → один sessionId в два слота. Починено дедупом по `ВРег(Строка(UUID))` + STOP на дубликатах в плане.  
   - Успешный прогон: **51 группа, 58 слотов, пул 37, новых 21**, ошибок 0.

5. **Проверка файлов как форма пакета**  
   `zaprosnik_dubai_packages_check_files.bsl`  
   Итог: **9477/9477 OK**, nosession=0, nofile=0, уникальных sessionId в кэше = **58**.

6. **ТЧ Параметры** с ЦОЗ на Дубай  
   CSV + импорт: **9477** пакетов, **276839** параметров, ошибок 0.  
   `zaprosnik_coz_package_params*.q1c/.bsl`, `zaprosnik_dubai_package_params_import_csv.bsl`

7. **Сверка UUID-параметров с телом файла**  
   `zaprosnik_dubai_params_in_file_check.bsl`  
   Итог: пакетов **9477/9477 OK**, missParam=0, проверено строк len=36: **149064**, все найдены в файле; пропуск (не строка/не 36): 127775; ошибок 0.

---

## Маркер ремонтных сессий

`РС.КоннекторСессии.reason = "dubai package gap repair"`

Правило на сессиях сейчас: **`EDP.Kafka.Consume`**.  
(Ранее обсуждали ProcessPackages для обработки; для UI/SessionStorage нужен параметр `SessionStorage` у правила — Consume его отдаёт.)

Метод сессии при создании: `putPackage`, транспорт `initiative` / `ws_rest`, `PackagesFormat = "REST"`, `code = 200`.

---

## Ключ связи пакета ЦОЗ ↔ Дубай

- **`ИД`** пакета (UUID) — тот же, что на ЦОЗ.  
- **`ИмяФайла`** — тот же.  
- **`sessionId` на Дубае другой** (ремонтные / перенарезанные сессии) — **не** копировать sessionId с ЦОЗ.  
- Связка для переноса параметров: по **`ИД`** (или `ИмяФайла`, если однозначно).

Список исходных sessionId ЦОЗ есть в `ПропускиПакеты` (колонка sessionId) — это **не** текущие dubai sessionId.

---

## Что НЕ сделано → следующий чат

### Проход 2: ТЧ `КоннекторПакеты.Параметры` — готово

1. **ЦОЗ выгрузка** — готово.  
   `zaprosnik_coz_package_params.q1c` + `zaprosnik_coz_package_params_export_csv.bsl`  
   Файл: `D:\Connector\sessionStorageZupCoz\ПараметрыПропущенныхПакетов.csv`  
   Итог: **276839** строк, пустых ИД 0; `offset`/`source_offset_1c` как число без разрядов: **18940**.

2. **Дубай загрузка** — готово.  
   `zaprosnik_dubai_package_params_import_csv.bsl`  
   Итог: пакетов найдено/записано **9477/9477**, не найдено 0, ошибок 0, параметров добавлено **276839**.  
   Диагностика среза: `zaprosnik_dubai_package_params_progress.q1c`.

Дальше — решение владельца по запуску **ProcessPackages** / продолжению consume с живого хвоста.

Сверка параметров с файлами тоже зелёная (шаг 7 в «Сделано»).

---

## Важные пути / окружение

| Что | Значение |
|-----|----------|
| Хранилище ЦОЗ | `D:\Connector\sessionStorageZupCoz` |
| Хранилище Дубай | `D:\Connector\sessionStorageZupDubai` |
| Подпапка OK | `Ok\yyyy\MM\dd\` (в коде коннектора `Ok`, регистр зависит от ФС) |
| Запросник | консоль кода: без `Функция`/`Процедура`/`Возврат`/`Продолжить`/`Прервать` |
| Стиль запросов | 1.7 (строчные ключевые слова, см. правило проекта) |

---

## Файлы в каталоге

| Файл | Назначение |
|------|------------|
| `zaprosnik_propuski_pakety.q1c` | выборка пропусков на ЦОЗ (offsets) |
| `zaprosnik_coz_package_params.q1c` | ЦОЗ: ТЧ Параметры пропусков (ИД, НомерСтроки, Имя, Значение; без confirmedBySession) |
| `zaprosnik_coz_package_params_export_csv.bsl` | ЦОЗ: запись CSV в `sessionStorageZupCoz\ПараметрыПропущенныхПакетов.csv` |
| `zaprosnik_dubai_package_params_import_csv.bsl` | Дубай: чтение CSV и запись ТЧ Параметры по ИД |
| `zaprosnik_dubai_package_params_progress.q1c` | Дубай: срез сколько ремонтных пакетов уже с параметрами |
| `zaprosnik_dubai_params_in_file_check.bsl` | Дубай: UUID-параметры (len=36) ищутся в тексте файла пакета |
| `ПропускиПакеты` (корень ЗУПХХ) | выгрузка 9477 строк |
| `_gen_headers_query.py` | генерация хардкод-запроса шапок |
| `zaprosnik_dubai_headers_diag.q1c` / `.bsl` | диагностика шапок |
| `zaprosnik_dubai_headers_create.bsl` | создание сессий+шапок (без ТЧ Параметры) |
| `zaprosnik_create_dubai_day_dirs.bsl` | каталоги дней на Дубае |
| `zaprosnik_copy_files_coz_to_dubai.bsl` | копирование файлов |
| `zaprosnik_dubai_sessions_set_rules.bsl` | Правила = Consume |
| `zaprosnik_dubai_sessions_set_date.bsl` | Дата = MIN(Получен) (устарело после redistribute) |
| `zaprosnik_dubai_fix_sessions.bsl` | ранний фикс Правила+Дата |
| `zaprosnik_dubai_sessions_redistribute.q1c` / `.bsl` | нарезка сессий тип+день |
| `zaprosnik_dubai_packages_check_files.bsl` | проверка файлов по методике формы |

---

## Промпт для нового чата (можно вставить)

```
Контекст: @ЗУПХХ/dubai_package_gap_repair/SUMMARY.md

Нужен запрос (и затем скрипт) для переноса ТЧ Параметры Справочник.КоннекторПакеты
с ЦОЗ на Дубай для 9477 ремонтных пакетов (связь по ИД; sessionId Дубая не менять).
Шапки и файлы уже на месте, проверка 9477/9477 OK.
Сначала запрос на ЦОЗ для выгрузки параметров.
```
