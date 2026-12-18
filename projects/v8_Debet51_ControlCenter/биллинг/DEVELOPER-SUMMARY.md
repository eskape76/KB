# PROVMETH — DEVELOPER-SUMMARY (CheckModules escape `\"` → `""`)

**Дата:** 2026-12-04 20:03 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_200200_PROVMETH_ADMIN-FORWARD-DEVELOPER-checkmodules-escape.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_200200_PROVMETH_ADMIN-FORWARD-DEVELOPER-checkmodules-escape.md)  
**Форвард ADMIN:** [20261204_200300_PROVMETH_DEVELOPER-FORWARD-ADMIN-checkmodules-escape-fix.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_200300_PROVMETH_DEVELOPER-FORWARD-ADMIN-checkmodules-escape-fix.md)  
**listfile дельта:** [listfile_provmeth_checkmodules_escape.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_provmeth_checkmodules_escape.txt) (NFC)

## Изменения

- `КоннекторМодульПровайдеры` SelectOrganizations: в литерале запроса `\"\"` → `""` (5 вхождений). Локально `\"` = 0.

## Самопроверка connectorapi

**Не выполнялась** на ИБ; синтаксис — правка по канону BSL + ожидание `STEP=load` + `STEP=check` у admin.

Commit хранилища — **нет**.

---

# PROVMETH — DEVELOPER-SUMMARY (fix CR blocker)

**Дата:** 2026-12-04 19:52 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_195100_PROVMETH_CODEREVIEW-FORWARD-DEVELOPER-provmeth-blocker-proverka-metodov.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_195100_PROVMETH_CODEREVIEW-FORWARD-DEVELOPER-provmeth-blocker-proverka-metodov.md)  
**Форвард CR:** [20261204_195210_PROVMETH_DEVELOPER-FORWARD-CODEREVIEW-provmeth-fix-blocker.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_195210_PROVMETH_DEVELOPER-FORWARD-CODEREVIEW-provmeth-fix-blocker.md)  
**listfile:** [listfile_provmeth.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_provmeth.txt)  
**objects:** [provmeth_objects.xml](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/provmeth_objects.xml)

## Изменения (дельта CR)

- `КоннекторМодульПровайдеры`: реализована `ПроверитьМетодыТарифовКонтекста` (H2/H3) — вызов в `RunProvider` больше не мёртвый.
- ПВС форма списка: `OnGetDataAtServer` + `ПредставлениеМесяцаНачисленияПВС` (заглавная); Format локали убран.
- `provmeth_objects.xml` для Lock; listfile + `Form/Module.bsl`.

Commit хранилища — **нет**.

## Самопроверка connectorapi

**Не выполнялась**, причина: конфигурация с правками не загружена на VM (без commit/admin-заливки).

---

# PROVMETH — DEVELOPER-SUMMARY

**Дата:** 2026-12-04 19:42 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_193447_PROVMETH_ARCHITECT-FORWARD-DEVELOPER-provajder-metody-pvs-mesyac.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_193447_PROVMETH_ARCHITECT-FORWARD-DEVELOPER-provajder-metody-pvs-mesyac.md)  
**Форвард CR:** [20261204_194200_PROVMETH_DEVELOPER-FORWARD-CODEREVIEW-provajder-metody-pvs-mesyac.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_194200_PROVMETH_DEVELOPER-FORWARD-CODEREVIEW-provajder-metody-pvs-mesyac.md)  
**listfile:** [listfile_provmeth.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_provmeth.txt)

## Изменения

- Метаданные: `ПровайдерМетод` на БП; override `Провайдер`/`ПровайдерМетод` в `Организации.Тарифы`; `МесяцНачисления` на ПВС + формы.
- UX/валидация форм БП и орг.; ObjectModule БП/орг.
- `МетодыПровайдера` + диспетчеры `МетодПровайдера*` в ObjectModule обеих обработок (ADR-006); фасад без смены сигнатуры.
- `КоннекторМодульПровайдеры`: Select эффективный провайдер/метод; отсев пустого метода; tariffs; Run H2/H3.
- Интеграция: фильтр Acc по методу; HTTP-кэш прогона (ADR-007); логи.
- `БиллингСервер`: `ОпорнаяДатаНачисленияПВС`, `ПредставлениеМесяцаНачисленияПВС`, `МоментОстатковПВС`, каталог/проверки методов.
- ПВС: остатки от границы месяца начисления; 3 зоны проекта счёта.

Commit хранилища — **нет** (явный запрет владельца).

## Самопроверка connectorapi

**Не выполнялась**, причина: конфигурация с правками не загружена на VM (без commit/admin-заливки).

---

# TARIFPROV — DEVELOPER-SUMMARY (seed RunProvider Source=группа)

**Дата:** 2026-12-04 05:33 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_053134_TARIFPROV_TEAMLEAD-FORWARD-DEVELOPER-seed-runprovider-source-group.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_053134_TARIFPROV_TEAMLEAD-FORWARD-DEVELOPER-seed-runprovider-source-group.md)  
**Форвард TEAMLEAD:** [20261204_053311_TARIFPROV_DEVELOPER-FORWARD-TEAMLEAD-seed-runprovider-source-group.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_053311_TARIFPROV_DEVELOPER-FORWARD-TEAMLEAD-seed-runprovider-source-group.md)

## Изменения

- [connectorapi_seed_tarifprov.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_seed_tarifprov.bsl) — дельта владельца: участник #2 + append в `Биллинг.Провайдеры`; `Billing.Providers.RunProvider.Источник` = группа; клоны ADR-005 не трогаются.

## Самопроверка connectorapi

**Выполнена** 2026-12-04 05:33 MSK.

```bash
CONNECTOR_BASE='http://10.211.55.4/v8_Debet51_ControlCenter/hs/connectorapi/execquery' \
CONNECTOR_TOKEN=cursor \
python3 …/connectorapi_1c.py code-file биллинг/connectorapi_seed_tarifprov.bsl
```

| Метрика | Значение |
|---------|----------|
| code | 200 |
| created | `Биллинг.Провайдер.ИнтеграцияТарификация` |
| groupMembers | БезусловнаяПодстановка + ИнтеграцияТарификация |
| runProviderSource | `Биллинг.Провайдеры` (группа) |
| Initiative | `833341e1-38c8-4231-8f92-62d2b7e66891` |

---

# TARIFPROV — DEVELOPER-SUMMARY (listfile + objects, повтор CR)

**Дата:** 2026-12-04 05:07 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_050700_TARIFPROV_CODEREVIEW-FORWARD-DEVELOPER-listfile-load.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_050700_TARIFPROV_CODEREVIEW-FORWARD-DEVELOPER-listfile-load.md)  
**Форвард CR:** [20261204_050737_TARIFPROV_DEVELOPER-FORWARD-CODEREVIEW-listfile-objects.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_050737_TARIFPROV_DEVELOPER-FORWARD-CODEREVIEW-listfile-objects.md)

## Исправление (дельта заливки)

- [listfile_tarifprov.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_tarifprov.txt) — пути файлов + `Configuration.xml` + `Subsystems/Биллинг.xml` (формат `-listFile`).
- [tarifprov_objects.xml](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/tarifprov_objects.xml) — Lock: Configuration, Подсистема.Биллинг, обработка (+child), общий модуль (+child), документ (+child).
- Код провайдера / minor-nit CR — не трогались.

Commit хранилища — нет.

### Самопроверка connectorapi

**Не выполнялась**, причина: нужна ADMIN-заливка после CR (Lock → partial → UpdateDBCfg).

---

# TARIFPROV — DEVELOPER-SUMMARY (провайдер интеграции с тарификацией)

**Дата:** 2026-12-04 04:14 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261204_040951_TARIFPROV_ARCHITECT-FORWARD-DEVELOPER-provajder-integraciya-tarifikaciya.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_040951_TARIFPROV_ARCHITECT-FORWARD-DEVELOPER-provajder-integraciya-tarifikaciya.md)  
**Форвард CR:** [20261204_041444_TARIFPROV_DEVELOPER-FORWARD-CODEREVIEW-provajder-integraciya-tarifikaciya.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261204_041444_TARIFPROV_DEVELOPER-FORWARD-CODEREVIEW-provajder-integraciya-tarifikaciya.md)

## Реализация

- Обработка `БиллингПровайдерИнтеграцияТарификация` (`ВыполнитьПровайдера`: fail 0/>1, окно, skip, HTTP, группировка, watermark, атомарность).
- Реквизит `Процессы.ВидДокумента` + колонка на форме ОЗ.
- ADR-004: Export `ДозалитьСправочникиИзОтветаТарификации`, `КартаВидовДокументовПоИменамМетаданных`.
- ADR-005 seed: [connectorapi_seed_tarifprov.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_seed_tarifprov.bsl) (append, Source=участник).
- Listfile: [listfile_tarifprov.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_tarifprov.txt).
- Smoke: [connectorapi_tarifprov_smoke_metadata.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_tarifprov_smoke_metadata.bsl).

Commit хранилища — нет.

### Самопроверка connectorapi

**Не выполнялась**, причина: конфигурация с правками ещё не в ИБ на VM (нужен ADMIN partial load по listfile). После заливки — smoke metadata + seed.

Гейт `ё`: чисто в новых идентификаторах.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, A1 отображение Список — ПриОткрытии)

**Дата:** 2026-11-30 18:40 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_183843_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-a1-otobrazhenie-spisok.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_183843_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-a1-otobrazhenie-spisok.md)  
**Форвард CR:** [20261130_184026_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-a1-otobrazhenie-spisok.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_184026_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-a1-otobrazhenie-spisok.md)

## Исправление

Фикс-отбор `Тариф` появляется **после** `ПриСозданииНаСервере`. `УстановитьОтображениеСпискаПриВыбореТарифа` перенесена на `&НаКлиенте ПриОткрытии` (алгоритм тот же: `Параметры.Отбор` → FixedSettings; Список только при `Тариф = Истина`). В Form.xml — `OnOpen`.

Затронуто: `ФормаСписка` Module.bsl + Form.xml. Commit — нет.

### Самопроверка connectorapi

**Не выполнялась:** UI (`ПриОткрытии`); нужна ADMIN partial load → QA/CB A1/A2 (+ A3). Причина: правка ещё не в ИБ на VM. Скрипт: `clientbridge_tarify_interfejs_qa_a1_rerun.py`.

Гейт `ё`: чисто.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, A1 отображение Список)

**Дата:** 2026-11-30 18:24 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_182211_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-owner-fix-a1.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_182211_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-owner-fix-a1.md)  
**Форвард CR:** [20261130_182436_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-a1-otobrazhenie-spisok.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_182436_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-a1-otobrazhenie-spisok.md)

## Исправление

`УстановитьОтображениеСпискаПриВыбореТарифа`: при `РежимВыбора` `Параметры.Отбор` уже пуст (отбор в `ФиксированныеНастройки`); читаем `Тариф` через `НайтиЭлементыИГруппыОтбора` по фиксированному отбору ДС; `ОтображениеТаблицы.Список` только при `Тариф = Истина` (A3 сохранён).

Затронуто: только `ФормаСписка` Module.bsl. Commit — нет.

### Самопроверка connectorapi

**Не выполнялась:** UI (`Отображение` формы выбора); нужна ADMIN partial load → QA/CB A1/A2 (+ A3). Причина: правка ещё не в ИБ на VM.

Гейт `ё`: чисто.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, owner-fix)

**Дата:** 2026-11-30 18:05 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_175926_TARIFY_TEAMLEAD-FORWARD-DEVELOPER-tarify-interfejs-owner-fix.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_175926_TARIFY_TEAMLEAD-FORWARD-DEVELOPER-tarify-interfejs-owner-fix.md)  
**Форвард CR:** [20261130_180500_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-owner-fix.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_180500_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-owner-fix.md)

## Исправления

1. **Выбор тарифа (2 места):** `Отбор.ЭтоГруппа=false` в `ChoiceParameters`; при `РежимВыбора` и `Отбор.Тариф=Истина` форма списка открывается с `ОтображениеТаблицы.Список`.
2. **Колонка «Входит в тариф»:** обновление кэша через `Очистить`/`Добавить`; в `ПриПолученииДанных` индекс `Соответствие` + ключ строки ДС; `ThreeState=false`.
3. **VT «Входит в тарифы»:** явные кнопки Добавить/Удалить; `AutoInsertNewRow=false`; запрет пустого `Тариф` (`ПередОкончаниемРедактирования` + `AutoMarkIncomplete`).

Затронуто: ФормаСписка + ФормаЭлемента (Module.bsl, Form.xml). Состав на карточке тарифа / платность / Connector — не трогались. Commit — нет.

### Самопроверка connectorapi

**Не выполнялась:** UI; нужна partial load → Client Bridge / QA. Причина: правки ещё не в ИБ на VM.

Гейт `ё`: чисто.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, blocker Массив)

**Дата:** 2026-11-30 17:15 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_171144_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-blocker-massiv.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_171144_TARIFY_QA-FORWARD-DEVELOPER-tarify-interfejs-blocker-massiv.md)  
**Форвард CR:** [20261130_171510_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-blocker-massiv.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_171510_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-blocker-massiv.md)

## Исправление blocker

Реквизит формы `СоставВыбранногоТарифа`: `Массив` → `СписокЗначений` (`v8:ValueListType` в Form.xml).  
`ПриПолученииДанных`: `Найти` → `НайтиПоЗначению`.  
Затронуто только ФормаСписка (Form.xml + Module.bsl).

### Самопроверка connectorapi

**Не выполнялась:** UI (открытие формы списка); нужна partial load → Client Bridge. Причина: правки ещё не в ИБ на VM (ADMIN).

Гейт `ё`: чисто.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, refill VT)

**Дата:** 2026-11-30 16:54 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_164812_TARIFY_CODEREVIEW-FORWARD-DEVELOPER-tarify-interfejs-refill.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_164812_TARIFY_CODEREVIEW-FORWARD-DEVELOPER-tarify-interfejs-refill.md)  
**Форвард CR:** [20261130_165426_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-refill.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_165426_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-refill.md)

## Исправления по CR (refill)

Вариант A: `ДобавитьВТарифНаСервере` / `УдалитьИзТарифаНаСервере` → функции; в `Исключение` только текст ошибки; **всегда** `ЗаполнитьВходитВТарифы` перед `Возврат`; клиент при непустом тексте — `ВызватьИсключение` **после** успешного возврата сервера (VT доезжает). Major A не откатывался.

### Самопроверка connectorapi

**Не выполнялась:** UI; partial load ещё не в ИБ.

Гейт `ё`: чисто.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс, fix CR)

**Дата:** 2026-11-30 16:43 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_163857_TARIFY_CODEREVIEW-FORWARD-DEVELOPER-tarify-interfejs.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_163857_TARIFY_CODEREVIEW-FORWARD-DEVELOPER-tarify-interfejs.md)  
**Форвард CR:** [20261130_164330_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-fix.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_164330_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs-fix.md)

## Исправления по CR

1. **Major:** вариант A — `ВходитВТарифыПередНачаломИзменения`: отказ, если `Тариф` уже заполнен (только новая строка + удаление; смена A→B через edit запрещена).
2. **Обязательный minor:** `ДобавитьВТарифНаСервере` / `УдалитьИзТарифаНаСервере` — `ЗаполнитьВходитВТарифы` и после успеха, и в `Исключение` перед `ВызватьИсключение` (нет фантомных строк VT при ошибке `Записать()`).
3. Nit 3–4 не трогались.

Затронуто: `ФормаЭлемента` Module + Form.xml (событие `BeforeRowChange`). Listfile без изменений.

### Самопроверка connectorapi

**Не выполнялась:** UI-fix на форме элемента; нужна partial load. Причина: правки ещё не в ИБ на VM.

Гейт `ё`: в затронутом Module.bsl совпадений нет.

---

# TARIFY — DEVELOPER-SUMMARY (тарифы интерфейс)

**Дата:** 2026-11-30 16:29 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261130_162251_TARIFY_ARCHITECT-FORWARD-DEVELOPER-tarify-interfejs.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_162251_TARIFY_ARCHITECT-FORWARD-DEVELOPER-tarify-interfejs.md)  
**Форвард CR:** [20261130_162900_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261130_162900_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify-interfejs.md)

## Реализация

1. Форма списка: `ВыбранныйТариф`, `ВключитьВТариф` / `ИсключитьИзТарифа`, `MultipleChoice`, колонка `ВходитВТариф` (ADR-026: кэш + `ПриПолученииДанных` `&НаСервере`), запрос списка в стиле 1.7.
2. Форма элемента: VT `ВходитВТарифы` при `Не Тариф`; запись/удаление в чужой `СоставТарифа`; отказ для незаписанного (критерий 12); состав тарифа as-is.
3. `ObjectModule` БП: свёртка дублей `СоставТарифа` в `ПередЗаписью`.
4. Платность / константа / Биллинг орг. / WAVE4 / Connector / ManagerModule — не трогались.

Listfile: [tarify_interfejs_load_list.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/tarify_interfejs_load_list.txt)

### Самопроверка connectorapi

**Не выполнялась:** нужна partial load форм + ObjectModule; UI-критерии — после заливки (QA / Client Bridge). Причина: изменения ещё не в ИБ на VM.

Гейт `ё`: в затронутых `.bsl` совпадений нет.

---

# TARIFY — DEVELOPER-SUMMARY (константа источника платности)

**Дата:** 2026-11-29 17:40 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261129_173800_TARIFY_ARCHITECT-FORWARD-DEVELOPER-dopuslugi-iz-tarifov-konstanta.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261129_173800_TARIFY_ARCHITECT-FORWARD-DEVELOPER-dopuslugi-iz-tarifov-konstanta.md)  
**Форвард CR:** [20261129_174000_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-dopuslugi-iz-tarifov-konstanta.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261129_174000_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-dopuslugi-iz-tarifov-konstanta.md)

## Реализация

1. Константа `БиллингДопуслугиИзТарифов` (Булево), синоним «Биллинг: допуслуги из тарифов», `UseStandardCommands=true`, в `Configuration.xml` и подсистеме `Биллинг`. Дефолт платформы Ложь (обработчик обновления не писался).
2. `БиллингСервер`: ветка в `ЭтоПлатныйБизнесПроцесс` и `ПлатностьИСогласованиеПоБП` (константа один раз). Истина — алгоритм 1–4; Ложь — пакет `ДопУслугаПоУмолчанию`, без `КонтекстПлатностиОрганизации`.
3. Право Чтения/Просмотра константы у `ОператорКонтрольногоЦентра`; Изменение запрещено. ПолныеПрава — setForNewObjects.
4. Сигнатуры экспорта и структура строк пакета без изменений. Единица / вкладка Биллинг / WAVE4 не трогались.

Listfile: [tarify_konstanta_load_list.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/tarify_konstanta_load_list.txt)  
Smoke 16–19: [connectorapi_tarify_konstanta_k16_19.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_tarify_konstanta_k16_19.bsl)

### Самопроверка connectorapi

**Не выполнялась:** нужна partial load + UpdateDBCfg новой константы. Заливка — admin после CR. Критерий 18 (нет запросов тарифов при Ложь) — по коду early-return; QA после заливки.

Гейт `ё`: в затронутом `БиллингСервер` совпадение только в литерале «счёта» (не идентификатор).

---

# TARIFY — DEVELOPER-SUMMARY

**Дата:** 2026-11-28 23:50 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** [20261128_231417_TARIFY_ARCHITECT-FORWARD-DEVELOPER-tarify.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261128_231417_TARIFY_ARCHITECT-FORWARD-DEVELOPER-tarify.md)  
**Форвард CR:** [20261128_235026_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261128_235026_TARIFY_DEVELOPER-FORWARD-CODEREVIEW-tarify.md)

## Реализация

1. Метаданные: `БизнесПроцессы.Тариф` + ТЧ `СоставТарифа`; `Организации.Тарифы` + `Организации.БизнесПроцессы` (`ДопУслуга` 0/1/2, без перечисления).
2. Формы: состав тарифа (видимость по флагу); вкладка Биллинг; трёхсостоянийный чекбокс; новая строка → `ДопУслуга = 2`.
3. `БиллингСервер`: алгоритм платности 1–4; пакетная загрузка в `ПлатностьИСогласованиеПоБП`; `ЕдиницаИзмеренияДляКлиента` (+ пакет); цена ПВС по единице клиента.
4. ПВС: `ЗаполнитьПоОстаткам` и проект счёта — единица клиента. WAVE4 / ADR-017 / спецификация — не трогались.

Listfile: [tarify_load_list.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/tarify_load_list.txt)  
Smoke: [connectorapi_tarify_smoke.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_tarify_smoke.bsl)

### Самопроверка connectorapi

**Не выполнялась:** нужны partial load + UpdateDBCfg (новые ТЧ/реквизиты); заливка — после CR (admin). Smoke — QA после заливки.

---

# SPECS — DEVELOPER-SUMMARY (hotfix Контрагент + выбор в проекте)

**Дата:** 2026-10-10 15:00 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** `биллинг/20261010_145641_SPECS_QA-FORWARD-DEVELOPER-soderzhanie-proekt-scheta.md` + UI владельца (выбор БП/задачи в проекте)  
**Форвард CR:** `биллинг/20261010_150028_SPECS_DEVELOPER-FORWARD-CODEREVIEW-pvs-kontragent-i-vybor-proekta.md`

## Реализация

1. `ЗаполнитьПроектСчетаНаСервере`: контекст `Организация` ← `Объект.Контрагент` (блокер QA: `Object field not found (Организация)`).
2. Таблица `ПроектСчета`: событие `Selection` → `ПроектСчетаВыбор` — колонка Задача открывает ОЗ, колонка БП — `ПоказатьЗначение` (как на вкладке выполненных работ).
3. Listfile без изменений (`Forms/ФормаДокумента` уже в списке).

### Самопроверка connectorapi

**Не выполнялась:** partial load на VM — зона admin; клиентский Selection — UI после заливки. Smoke — QA (`connectorapi_specs_qa_k1_12.bsl` + вкладка проекта).

---

# SPECS — DEVELOPER-SUMMARY (содержание проекта счёта)

**Дата:** 2026-10-10 01:50 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** `биллинг/20261010_014503_SPECS_ARCHITECT-FORWARD-DEVELOPER-soderzhanie-proekt-scheta.md`  
**Форвард CR:** `биллинг/20261010_015049_SPECS_DEVELOPER-FORWARD-CODEREVIEW-soderzhanie-proekt-scheta.md`

## Реализация

1. Метаданные: `НаименованиеПолное` у `НоменклатураБухгалтерии`; РС `ШаблоныСодержанийСчета.БизнесПроцесс` — пустые значения; `ПроектСчета.Содержание` Length=1000.
2. `БиллингСервер`: каталог `…Краткое`/`…Полное`; поиск 4 уровней; пробел при пустом `&`; нет fallback; `ЗаполнитьДляСчетов` → `Содержание = ""`.
3. Форма ПВС: `ЗаполнитьПроектСчетаНаСервере` собирает контекст (орг ПВС, БП, номенклатура с БП, дата месяца = конец предыдущего) и вызывает `СформироватьСодержаниеСтрокиСчета`.
4. Миграция: `биллинг/connectorapi_specs_migrate_nomenklatura_ampersand.bsl`. Listfile: `биллинг/specs_soderzhanie_load_list.txt`.

### Самопроверка connectorapi

**Не выполнялась:** причина — нужны partial load + UpdateDBCfg (новый реквизит / флаги РС); готового профиля connectorapi для Debet51 ControlCenter в endpoints для автопрогона нет. Прогон — QA после заливки admin.

---

# PVS-VSCHET — DEVELOPER-SUMMARY (канон ВСчет после записи)

**Дата:** 2026-10-09 23:49 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** `биллинг/20261009_234807_PVS-VSCHET_ARCHITECT-FORWARD-DEVELOPER-pvs-vschet-clear-after-post.md`  
**Форвард CR:** `биллинг/20261009_234951_PVS-VSCHET_DEVELOPER-FORWARD-CODEREVIEW-pvs-vschet-clear-after-post.md`

## Реализация

В `ПодготовкаВыпискиСчета.ФормаДокумента`:

1. `Module.bsl` — добавлены `ПриЧтенииНаСервере` и `ПослеЗаписиНаСервере`; в каждом только `ЗаполнитьКолонкиФормыВСчет()`.
2. `Form.xml` — события `OnReadAtServer` / `AfterWriteAtServer`.
3. Вызов из `ПриСозданииНаСервере` оставлен. Парсер / XOR / сумма / проведение / InvoiceSync не менялись.

### Самопроверка connectorapi

**Не выполнялась:** lifecycle UI после записи с открытой формой; connectorapi — серверная HTTP-сессия. Smoke — QA после partial load.

---

# FORMKOM-HD — DEVELOPER-SUMMARY (радиокнопки «Отправлять в ХД»)

**Дата:** 2026-09-23 02:20 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** `биллинг/20260923_021549_FORMKOM-HD_TEAMLEAD-FORWARD-DEVELOPER-radioknopki-otpravlyat-v-hd.md`  
**Форвард CR:** `биллинг/20260923_022050_FORMKOM-HD_DEVELOPER-FORWARD-CODEREVIEW-radioknopki-otpravlyat-v-hd.md`

## Реализация

В `conf_main/CommonForms/ФормаКомментарий/Ext/Form.xml`:

1. Удалён корневой `InputField` `охдОтправлятьВХД` (над комментарием, ChoiceList Да/Нет).
2. Восстановлена `UsualGroup` `ГруппаОтправлятьВХД` с `RadioButtonField` и ChoiceList **Не выбрано / Да / Нет** — байт-в-байт как в `20260921_before_update`.
3. Позиция: после `ГруппаКомментарий`, перед `ГруппаСтрокаВложенияИИ`.

`Module.bsl` не менялся. Биллинговые дельты формы не трогались.

Listfile: `биллинг/formkom_hd_load_list.txt`

### Самопроверка connectorapi

**Не выполнялась:** правка только layout формы (клиент). UI smoke — после partial load (admin → QA).

---

# WAVE6 — DEVELOPER-SUMMARY (шаблоны содержаний счёта)

**Дата:** 2026-09-22 01:03 (Europe/Moscow)  
**Роль:** developer

---

**Вход:** `биллинг/20260922_005148_WAVE6_ARCHITECT-FORWARD-DEVELOPER-shablony-soderzhaniy-scheta.md`  
**Форвард CR:** `биллинг/20260922_010358_WAVE6_DEVELOPER-FORWARD-CODEREVIEW-shablony-soderzhaniy-scheta.md`

## Реализация

1. **РС** `ШаблоныСодержанийСчета` (непериодический): измерения `БизнесПроцесс` (ведущее), `Организация` (пустая = default); ресурс `Содержание` (неогр., многострочный). Формы записи/списка; `ПередЗаписью` набора — `ПроверитьШаблонСодержания`.
2. **Форма записи:** каталог v1 + двойной клик → вставка `&Имя` в курсор; блокировка записи при неизвестном `&` / префикс-конфликте каталога.
3. **Форма БП:** вкладка «Шаблоны содержаний» — динамический список с отбором по текущему БП; добавление с автозаполнением БП.
4. **БиллингСервер:** каталог, проверка, поиск (ADR-018), подстановка по длине (ADR-019), месяц `Мае 2026`, обрезка 1000 + предупреждение; `ЗаполнитьДляСчетов` → `СформироватьСодержаниеСтрокиСчета` с кэшем; `СформироватьСодержание` без смены контракта.

Listfile: `биллинг/wave6_shablony_load_list.txt`

### Самопроверка connectorapi

**Не выполнялась:** новый РС + формы требуют partial load + UpdateDBCfg (маршрут → admin после CR). База `v8_Debet51_ControlCenter` на VM; UI-конструктор — Client Bridge / ручной QA после заливки.

---

**Дата:** 2026-09-18 20:32 (Europe/Moscow)  
**Роль:** developer

## Итерация FT5 hotfix (Date vs DateTime)

**Вход:** `биллинг/20260918_203046_WAVE5_QA-FORWARD-DEVELOPER-dopusluga-ft5-date-vs-datetime.md`  
**Форвард CR:** `биллинг/20260918_203247_WAVE5_DEVELOPER-FORWARD-CODEREVIEW-ft5-nachalo-dnya-sync.md`

В `СинхронизироватьДопУслугуРабот` сравнение дат через `НачалоДня` с обеих сторон (вариант 1 QA). РН/время процессов не меняли.

Listfile: `биллинг/wave5_ft5_sync_load_list.txt`

### Самопроверка connectorapi (выполнена)

| | |
|--|--|
| База | `http://10.211.55.4/v8_Debet51_ControlCenter/` |
| Заливка | partial `БиллингСервер` + UpdateDBCfg Dynamic — exit 0 (developer self-check) |
| `ft5_repro` | `после_sync_флаг=true`, `blocker_ft5=false` (даты 0:00 vs 13:32 остаются разными) |
| smoke признака | `ok=true` |

---

## Итерация 1 — ADR-016/017 + ReadOnly комментария

**Вход:** `биллинг/20260918_201259_WAVE5_ARCHITECT-FORWARD-DEVELOPER-dopusluga-istoriya-kolichestvo.md`  
**Форвард CR:** `биллинг/20260918_201641_WAVE5_DEVELOPER-FORWARD-CODEREVIEW-dopusluga-istoriya-kolichestvo.md`

1. **ADR-017:** `ПризнакДопУслугиДляРабот` → `Возврат Платный;`
2. **ADR-016:** авто qty=1 для повремённых в `ФормаКомментарий`
3. **ФТ5 (первая попытка):** одна `ДатаВыполненияКомментария` — недостаточна из‑за DateFractions
4. ReadOnly на колонке `ПроцессыКомментарий`

Listfile: `биллинг/wave5_dopusluga_load_list.txt`  
Smoke: `биллинг/connectorapi_wave5_smoke_dopusluga_priznak.bsl`

---

# WAVE4 — DEVELOPER-SUMMARY (ФиксированнаяСумма)

**Дата:** 2026-09-18 (Europe/Moscow)  
**Роль:** developer  
**Вход smoke-fail:** `биллинг/20260918_183421_WAVE4_ADMIN-FORWARD-DEVELOPER-fiksirovannaya-summa-smoke-fail.md`  
**Форвард admin:** `биллинг/20260918_185133_WAVE4_DEVELOPER-FORWARD-ADMIN-fiksirovannaya-summa-smoke-ok.md`

## Итерация smoke-fix (2026-09-18 18:51)

**Причина `ok=false`:** баг сценария smoke, не продукта.

1. БП «Авансовый отчет/командировка» — **почасовой** (`ед=ч`) → ветка ролей, РС БП не читается → 0/false.
2. Корректировка +5 + диапазон `1–100`: двухпроход D8 обнуляет вклад БП с фиксом → база снова 0 → тир теряется.
3. Не было `S.Вставить("СтруктураОтвета", …)` → пустой `response`.

**Исправление smoke:** БП `Аванс (Без ЗП проекта)` (поштучный) + временно `Период=Месяц` + диапазон `0–0` цена 777 с фиксом; канон `S.Вставить`.

### Самопроверка connectorapi (выполнена)

| | |
|--|--|
| База | `http://10.211.55.4/v8_Debet51_ControlCenter/` |
| Заливка conf | не нужна (только `.bsl` smoke) |
| Результат | `ok=true`, `фикс_флаг=true`, `фикс_цена=777`, `без_фикса_флаг=false`, `почасовой_флаг=false` |

`conf_main` в этой итерации **не** менялся.

---

## Итерация 1 — реализация ADR-015

**Вход:** `биллинг/20260918_180423_WAVE4_ARCHITECT-FORWARD-DEVELOPER-fiksirovannaya-summa.md`  
**Форвард CR:** `биллинг/20260918_181244_WAVE4_DEVELOPER-FORWARD-CODEREVIEW-fiksirovannaya_summa.md`

1. РС `ЦеныБизнесПроцессов` — ресурс булево `ФиксированнаяСумма`.
2. `БиллингСервер`: флаг в срезе/подборе; двухпроход корректировок (D8).
3. ПВС: sort→price; носитель max(`НомерСтроки`).

Listfile: `биллинг/wave4_fiks_load_list.txt` (уже залит admin).
