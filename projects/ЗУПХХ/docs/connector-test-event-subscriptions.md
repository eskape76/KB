# Тест триггеров и Produce в коннекторе EDP

Два разных правила. Не путать.

| | Правило | Как запускается | Что делает |
|---|---|---|---|
| **Триггеры** | `EDP.Entities.Registration` | подписки `КоннекторПодпискиНаСобытия` (`beforeWrite` / `onWrite`) | ловит запись сущности, собирает пакет (локально / в `КоннекторПакеты`) |
| **Produce** | `EDP.Kafka.Produce` | `КоннекторCore.Initiative` по ключу правила Produce | берёт **неподтверждённые** пакеты и отправляет (Kafka / REST) |

Кнопка UI «Сериализовать» и голый `СериализоватьОбъектПоМоделиДанных` - третий путь, не Registration и не Produce.

---

## 1. Триггеры = Registration

События смотреть у участника топика (`КоннекторУчастники`), параметры `objectType` и `preprocess.*`.

Пример `edp_incoming_individual`:

| objectType |
|---|
| `СправочникОбъект.ФизическиеЛица` |
| `СправочникОбъект.РодственникиФизическихЛиц` |
| `СправочникОбъект.ОбразованиеФизическихЛиц` |
| `РегистрСведенийНаборЗаписей.ДокументыФизическихЛиц` |
| `РегистрСведенийНаборЗаписей.ФИОФизическихЛиц` |
| `РегистрСведенийНаборЗаписей.ГражданствоФизическихЛиц` |

Для ФЛ в preprocess участника:

```
objectPrefixies = "\, documents";
firstStack = "Кэш.Получить(\"Объект\"), Неопределено";
```

Второй слот `Неопределено` нужен: после pop корня стек не должен стать `""`, иначе `_ИзвлечьПодчиненные` для `documents` падает («Стек объектов пуст»), а `additional_info` через `_ИзвлечьТаблицу` документы всё равно заполняет.

### Имитация триггера

Модуль `КоннекторПодпискиНаСобытия` (это Registration, не Produce):

| Событие | Метод |
|---|---|
| beforeWrite объекта | `КоннекторПередЗаписью(Источник, Отказ)` |
| onWrite объекта | `КоннекторПриЗаписи(Источник, Отказ)` |
| beforeWrite набора РС | `КоннекторРегистрыНаборЗаписейПередЗаписью(...)` |
| onWrite набора РС | `КоннекторРегистрыНаборЗаписейПриЗаписи(...)` |

Смоук:

1. `ОбъектФЛ = Ссылка.ПолучитьОбъект()`.
2. `ОбъектФЛ.ДополнительныеСвойства.Вставить("КоннекторЭтоНовый", Ложь)`.
3. Не ставить `SkipEventSubscription`.
4. `КоннекторПодпискиНаСобытия.КоннекторПриЗаписи(ОбъектФЛ, Отказ)`.
5. Ожидаемое правило на типе: `КоннекторПовтИсп.ПодпискиНаСобытияПолучитьТипы("onWrite")` → `EDP.Entities.Registration`.
6. Проверить пакет / `sessionStorage`: `body.documents`, псевдонимы типов.

---

## 2. Produce = `EDP.Kafka.Produce`

Отдельное правило. Ищет пакеты с `Confirmed=False` (и условиями сценария: Type, Code=200, …) и **отправляет** их.

Запуск:

```
СтруктураПараметров = Новый Структура;
СтруктураПараметров.Вставить("Ключ", "<UUID ключа Initiative для EDP.Kafka.Produce>");
СтруктураПараметров.Вставить("ВернутьСтруктуруСессии", Истина);
Сессия = КоннекторCore.Initiative(СтруктураПараметров);
```

Ключ Produce на стенде смотреть в настройках / ранее использованные скрипты (`979d6594-03fd-4dc0-9574-ef34ecc5740e` и т.п. - сверять с ИБ).

Перед Produce пакеты должны существовать как неподтверждённые (их как раз готовит Registration или ручной `putPackage`).

---

## Антипаттерны

- Называть вызов `КоннекторПриЗаписи` «produce» - это Registration.
- Голый serialize / UI «Сериализовать» выдавать за путь Produce или Registration.
- Собирать `objectStack` из одного слота без `, Неопределено` из preprocess участника.

---

## Пайплайн УЗ → РФ (смысл шагов)

1. **УЗ Registration** - триггер записи ФЛ / регистра документов → пакет `edp_incoming_individual` (неподтверждённый).
2. **УЗ Produce** - `Initiative` по `EDP.Kafka.Produce` → отправка.
3. **РФ Consume** - приём в `edp_outgoing_individual`.
4. **РФ Process** - `ProcessPackages` / `Process_edp_outgoing_individual`.
5. Проверка регистра `ДокументыФизическихЛиц` и псевдонима вида.

Локально без Kafka шаги 2–3 иногда подменяют копией файла + `putPackage` на РФ - это суррогат, не сам Produce.

### Канон: mur/ans УЗ→РФ (не писать скрипты с нуля)

Обёртка: [`OCS-17217/scripts/run_uz_rf_mur_ans_pipeline.sh`](../OCS-17217/scripts/run_uz_rf_mur_ans_pipeline.sh)

```bash
# VM без Apache Basic: иначе OFFICE_EKARASEV_PASSWORD в env → HTTP 401
unset OFFICE_EKARASEV_PASSWORD CONNECTOR_HTTP_PASSWORD CONNECTOR_HTTP_USER
bash OCS-17217/scripts/run_uz_rf_mur_ans_pipeline.sh
```

| Шаг | Профиль | BSL | Ключ Initiative |
|---|---|---|---|
| Registration (+ fallback `Записать`) + Produce | `hhrm_uz_vm` | [`qa_uz_pipeline_reg_produce_mur_ans.bsl`](../OCS-17217/scripts/edp_setup/qa_uz_pipeline_reg_produce_mur_ans.bsl) | Produce `979d6594-03fd-4dc0-9574-ef34ecc5740e` |
| Peek УЗ пакеты / AI `ВидДокумента` | `hhrm_uz_vm` | [`qa_uz_peek_latest_individual_pkgs_ai.bsl`](../OCS-17217/scripts/edp_setup/qa_uz_peek_latest_individual_pkgs_ai.bsl) | - |
| Consume + Process + verify | `hhhrm_vm` | [`qa_rf_pipeline_consume_process_verify_mur_ans.bsl`](../OCS-17217/scripts/edp_setup/qa_rf_pipeline_consume_process_verify_mur_ans.bsl) | Consume `914a546f-…`, Process `091826fa-…` |
| Peek РФ документы сейчас | `hhhrm_vm` | [`qa_rf_peek_mur_ans_docs_now.bsl`](../OCS-17217/scripts/edp_setup/qa_rf_peek_mur_ans_docs_now.bsl) | - |

ФЛ mur/ans (УЗ uuid): `861c380e-6e0a-…` (Мурадова), `77e2adf6-6ee0-…` (Аншаков).  
edp_id: `e90f6dbc-7716-…`, `3bee1c6b-33db-…` (в РС РФ часто без дефисов).

**Produce:** всегда передавать `МассивИсточников` = `Эта база (настройки Kafka REST Proxy)`, `МассивПриемников` = `edp_incoming_individual`; пакету выставить тот же Источник/Приёмник, `Результат=200`, пустой `Подтвержден`. Иначе reason `There are no any packages`.

**Ожидаемо после alias-wave:** в пакете и `documents[].type`, и `additional_info.ДокументыФизическихЛиц.ВидДокумента` = `ПаспортУЗ` / `IDкартаУЗ`. На РФ после Process: вид «Паспорт гражданина РУз» / «ID карта», alias те же, серия/номер на месте.

Пакеты: `Справочник.КоннекторПакеты`, тип `edp_incoming_individual` (УЗ) / `edp_outgoing_individual` (РФ). Файлы: `/tmp/connector/<ib>/sessionStorage/Ok/yyyy/MM/dd/`.

Пример имитации только Registration: `OCS-17217/scripts/edp_setup/qa_uz_sub_onwrite_anshakov_docs.bsl`.  
Пример Produce с parties: `qa_uz_probe_produce_match.bsl` / `qa_uz_produce_eta_individual.bsl`.
