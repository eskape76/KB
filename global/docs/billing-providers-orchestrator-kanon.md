# Биллинг: провайдеры тарифов и оркестратор

**Дата снимка:** 2026-12-02  
**ИБ:** `v8_Debet51_ControlCenter` (Ubuntu VM, VPN dt51 для хранилища)  
**Назначение:** канон для соседних чатов / других провайдеров. Пакеты `ProcessedDate` **не используются**.

**Источник проекта:** `v8_Debet51_ControlCenter` — зеркало также в [биллинг/billing-providers-orchestrator-kanon.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/billing-providers-orchestrator-kanon.md).

Связанные материалы:

- [connector-linux-sessionstorage-paths.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connector-linux-sessionstorage-paths.md) — Linux paths / AllowLog / COM MSXML
- [docs/vm.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/docs/vm.md) — ИБ, хранилище, учётные данные
- KB: [1c-pometka-udaleniya-po-umolchaniyu.md](file:///Users/eskape/Documents/Cursor/knowledgebase/docs/1c-pometka-udaleniya-po-umolchaniyu.md) — **не** фильтровать `ПометкаУдаления` без явной просьбы

---

## 1. Архитектура

```
Billing.Providers.Orchestrator
  SS1  ВыполнитьМетодМодуля  Провайдеры.SelectOrganizations
  SS2  ВыполнитьДляВсехФайлов   (итератор .org в sessionStorage / ОбщиеПараметрыСессий)
  SS3  startInitiative       Billing.Providers.RunProvider (wait=true, SenderReceiver)

Billing.Providers.RunProvider
  SS1  ВыполнитьМетодМодуля  Провайдеры.RunProvider
       → Обработки.<Processing>.ВыполнитьПровайдера(...)
```

| Участник / правило | Значение |
|--------------------|----------|
| Группа | `Биллинг.Провайдеры` |
| Провайдер-участник | `Биллинг.Провайдер.БезусловнаяПодстановка` |
| Processing | `Обработка.БиллингПровайдерБезусловнаяПодстановка` |
| Приёмник | `Эта База` (`sessionStorage` = `/tmp/connector/v8_Debet51_ControlCenter/sessionStorage`) |
| PackagesFormat | `REST` |
| AllowLog | `File` |

Seed: [connectorapi_seed_providers.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_seed_providers.bsl)

---

## 2. SelectOrganizations (тарелка)

Модуль: `КоннекторМодульПровайдеры`.

- Окно: от `макс(вчера−62д, ДатаНачалаТарификации)` до вчера (дата сессии).
- Тарифы орг.: ТЧ `Организации.Тарифы` ∩ БП с `Тариф` и `Провайдер = Processing`.
- Эффективные даты тарифа: начало = `макс(ДатаНачалаТарификации, ДатаНачала)`; пустой конец → `2099-12-31`.
- Орг. с `НеАктуальна` отсекаются.
- Служебные ОЗ на тарелку: `СозданаАвтоматически` + `Комментарий = Processing` + дата в месяцах окна (без фильтра `ПометкаУдаления`).
- Итог: файлы-итераторы `.org` + контекст `{organization, organizationId, organizationName, tariffs, tasks}` в `OrganizationsByFile` / `Файлы`.

Хелперы экспорта: `ЭффективнаяДатаНачалаТарифа`, `ЭффективнаяДатаОкончанияТарифа`, `МесяцыПоТарифам`, `ТарифыМесяца`, `ОкноВыборкиПровайдера`, `ДатаНачалаТарификации`.

---

## 3. Модель служебной ОЗ (вместо пакетов)

Одна служебная **ОбработаннаяЗадача на организацию × месяц**:

| Поле | Правило |
|------|---------|
| `Дата` | `НачалоМесяца(месяц)` |
| `СозданаАвтоматически` | Истина |
| `Комментарий` | строка `Processing` (идентификатор провайдера) |
| `ВидОперации` | предопределённый `Справочники.ВидыОперацийЗадач.СлужебнаяЗадачаПровайдера` (код `000000264`, имя «Служебная задача провайдера») |
| `Приоритет` | `Приоритеты.Низкий` |
| `Статус` | `СтатусыОбработанныхЗадач.Выполнена` |
| `Срок` | `КонецМесяца(месяц)` |
| `охдНаименованиеЗадачи` | `Автоматический учет тарифов организации` |
| ТЧ `Процессы` | строки по тарифам месяца (БП, количество, дата выполнения = эффективное начало тарифа) |

Пакеты `Billing.Provider.ProcessedDate` / `processedDate_*.json` **сняты** с канона.

---

## 4. Общее vs специфика провайдера

### Общее (любой провайдер служебных ОЗ) — `БиллингСервер`

- `НаименованиеСлужебнойЗадачиПровайдера()`
- `ПривестиРеквизитыСлужебнойЗадачиПровайдера(ЗадачаОбъект, ДатаМесяца, Processing)` → массив текстов изменений
- `ДобавитьКомментарийКОбработаннойЗадаче(ЗадачаОбъект, Текст)` → строка ТЧ `Работы` (`ТолькоКомментарий`, источник КЦ)

Шапка (вид / приоритет / статус / срок / наименование / Processing / дата месяца) — **общая** специфика служебных задач провайдеров.

### Специфика `БиллингПровайдерБезусловнаяПодстановка`

- Сверка/выравнивание ТЧ `Процессы` с тарифами месяца.
- В процессах: `ДопУслуга = Истина`, `СогласованоСКлиентом = Истина`.
- Запись документа **только если есть изменения** (новая / реквизиты / процессы); иначе `skip ok` в лог.
- Имя «Безусловная» = подстановка ожидаемого состава тарифов, **не** безусловная перезапись документа.

---

## 5. Комментарии в `Работы` и РС «Обработанные задачи»

Провайдер пишет отдельные комментарии: создание / изменение реквизитов / изменение процессов (тексты: `количество`, `дата`, флаги — не `qty`).

**Ловушка дубля ключа РС** при проведении:

Измерения РС `ОбработанныеЗадачи`:  
`Дата` + `Организация` + `ВидОперации` + `Ответственный` + `ДатаКомментария` + `охдИДТрудозатрат`.

В ТЧ `Работы`:

| Реквизит | DateFractions |
|----------|---------------|
| `ДатаКомментария` | **DateTime** (есть секунды) |
| `ДатаВыполнения` | **Date** (без времени) |

Проведение кладёт в измерение `Дата` значение из `ДатаВыполнения` → у всех комментариев дня фактически `00:00:00`. Уникальность даёт только **`ДатаКомментария`**.

Канон хелпера: первый комментарий = `ТекущаяДатаСеанса()`, каждый следующий в той же ОЗ — не раньше занятого максимума `ДатаКомментария` + **1 секунда** (с доп. проверкой уникальности).  
`ДатаВыполнения` строки = `НачалоДня(Момент)`.

В модуле ОЗ уже есть прецедент: робот-комментарии «в одну секунду» специально пропускают при проведении, иначе тот же дубль измерений.

---

## 6. Версионирование ОЗ

- В метаданных документа: `DataHistory = Use` (раньше было `DontUse`).
- БСП: константа версионирования + `ВерсионированиеОбъектов.ВключитьВерсионированиеОбъекта("Документ.ОбработанныеЗадачи", ВерсионироватьПриЗаписи)`.
- Проверка: [connectorapi_enable_versioning_oz.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_enable_versioning_oz.bsl)

---

## 7. Хранилище и заливка (без commit)

| | |
|--|--|
| URL | `tcp://dt51-1c01.dt51.lan:1543/v82_ControlCenter` |
| Пользователь | `icpm-vm-esk02@v8_Debet51_ControlCenter`, пароль пустой |
| Можно | `ConfigurationRepositoryLock` |
| Нельзя | `ConfigurationRepositoryCommit` без явного «да» и согласованного комментария |

Скрипт: [vm_load_oz_provider_service.sh](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/scripts/vm_load_oz_provider_service.sh)  
Objects: [oz_provider_service_objects.xml](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/oz_provider_service_objects.xml)  
Listfile: [oz_provider_service_load_list.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/oz_provider_service_load_list.txt)

Типичный набор объектов: `Документ.ОбработанныеЗадачи`, `Справочник.ВидыОперацийЗадач` (+ Predefined), `БиллингСервер`, обработка провайдера.  
`Configuration.xml` в listfile без захвата корня → ошибка загрузки.  
Блокировка ИБ тонким клиентом → `rac session terminate` (только когда мешает UpdateDBCfg).

Предопределённый код вида: не `000000051` (занят «Я_Проведение банка»), канон **`000000264`**.

---

## 8. Linux / Коннектор: COM `msxml2.domdocument`

Кнопка «Выполнить сейчас» → `Коннектор.Initiative` → `ВыполнитьМетод` → в success REST обычно JSON; в **catch** сценария (~4944/4996) зовётся `ПолучитьXMLСтруктурыОтвета` → `Новый COMОбъект("msxml2.domdocument")` → на Linux падение и **маскировка** первопричины.

Потребители `РезультатМетода.ХМЛДОМ` / `Ответ`: `СформироватьОтветМетода` (SOAP), `putPackage` / getPackages / confirm (append package id), `ПоместитьОтветВХранилище`, `ПостОбработкаОтвета`.

Для initiative + `PackagesFormat=REST` DOM в happy-path почти не нужен. Лаконичный фикс ядра: fallback без COM внутри `ПолучитьXMLСтруктурыОтвета` (и по желанию `СоздатьXML`). Подробности — в linux-sessionstorage md §3.

Исходники расширения: `connector_extension/conf_ext_Коннектор/CommonModules/Коннектор/Ext/Module.bsl`.

---

## 9. Как добавить новый провайдер

1. Обработка с `ВыполнитьПровайдера(СтруктураСессии, КонтекстОрганизации, Processing, Месяцы, Окно) Экспорт`.
2. БП тарифов: `Тариф = Истина`, `Провайдер = "Обработка.<Имя>"`.
3. Участник + правило `Billing.Providers.*` / `RunProvider`-клон или общий RunProvider с Processing из параметров участника.
4. На ОЗ: общие методы `БиллингСервер` для шапки и комментариев; свою логику процессов/флагов — в обработке.
5. Не писать несколько комментариев с одной `ДатаКомментария` (хелпер уже разводит +1 сек).
6. Seed / оркестратор: при необходимости расширить SelectOrganizations-окно и список Processing.

---

## 10. Полезные артефакты

| Файл | Зачем |
|------|--------|
| [conf_main/.../КоннекторМодульПровайдеры/Ext/Module.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/conf_main/CommonModules/КоннекторМодульПровайдеры/Ext/Module.bsl) | Orchestrator / RunProvider API |
| [БиллингСервер/Ext/Module.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/conf_main/CommonModules/БиллингСервер/Ext/Module.bsl) | Общие методы служебной ОЗ |
| [БиллингПровайдерБезусловнаяПодстановка/Ext/ObjectModule.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/conf_main/DataProcessors/БиллингПровайдерБезусловнаяПодстановка/Ext/ObjectModule.bsl) | Эталон провайдера |
| [ВидыОперацийЗадач/Ext/Predefined.xml](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/conf_main/Catalogs/ВидыОперацийЗадач/Ext/Predefined.xml) | `СлужебнаяЗадачаПровайдера` |
| [connectorapi_oz_provider_service_smoke.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_oz_provider_service_smoke.bsl) | Smoke реквизитов + комментария |
| Логи sessionStorage | `/tmp/connector/v8_Debet51_ControlCenter/sessionStorage/Ok/yyyy/MM/dd/_SessionLog_*.txt` (права `usr1cv8`) |
| connectorapi | `CONNECTOR_BASE=http://10.211.55.4/v8_Debet51_ControlCenter/hs/connectorapi/execquery`, `CONNECTOR_TOKEN=cursor` |

---

## 11. Известные грабли (чеклист)

1. Несколько комментариев в одну секунду → дубль РС `ОбработанныеЗадачи` (см. §5).
2. COM MSXML на Linux в catch / SOAP-путях коннектора (см. §8).
3. `Configuration.xml` в partial load без захвата корня.
4. UpdateDBCfg при открытом тонком клиенте.
5. NFD/NFC имён папок (`й`) на macOS/psf — проверять пути listfile.
6. BOM/`ВерсияМодуля` в начале ObjectModule ломает компиляцию обработки.
7. Код предопределённого вида не пересекать с существующими элементами справочника.
8. Не отсекать `ПометкаУдаления` по умолчанию.
9. В хранилище не commit без разрешения владельца.

---

*Документ собран из рабочей сессии 2026-12-01…02 (оркестратор, безусловная подстановка, версионирование ОЗ, комментарии, Linux/COM).*
