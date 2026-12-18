# ЗУПХХ — конфигурации ЗУП и интеграция EDP

Репозиторий: выгрузки конфигураций (`hrm_dev`, `hrm_coz`, `conf_hhhrm_31_karasev_stage`, …), артефакты по интеграции **EDP**, зеркала Mattermost, задачи OCS.

**Cursor:** открывать [`ЗУПХХ.code-workspace`](ЗУПХХ.code-workspace), а не только каталог — в workspace подключена общая база знаний [`knowledgebase`](../knowledgebase) (инфра, VM, процедуры; отдельный git). Оглавление: `knowledgebase/README.md`.

## Терминология EDP: `incoming` / `outgoing`

Имена типов пакетов и топиков Kafka (`edp_incoming_*`, `edp_outgoing_*`, `КоннекторТипыПакетов`, `КоннекторПакеты`) заданы **с точки зрения мастер-системы EDP**, с которой связаны ЗУП этого проекта. Это не опечатка и не «перепутанные» префиксы в запросах Запросника.

| Имя в EDP / коннекторе | Смысл для ЗУП (направление сущностей) |
|------------------------|----------------------------------------|
| **`edp_incoming_*`** | **Исходящие** из ЗУП сущности (ЗУП отдаёт данные в EDP; для EDP это *incoming*) |
| **`edp_outgoing_*`** | **Входящие** в ЗУП сущности (EDP отдаёт данные в ЗУП; для EDP это *outgoing*) |

Примеры: `edp_incoming_individual`, `edp_outgoing_employee`, `edp_incoming_structure`.

При разборе запросов, логов Kafka REST и переписки в канале «Разработка EDP-1C» не переименовывать префиксы «под ЗУП» — в коде и настройках коннектора везде используется номенклатура EDP. В правилах ответа Kafka для исходящего топика как раз выполняется подстановка `incoming` → `outgoing` в имени топика (см. настройки коннектора в `hrm_dev/DataProcessors/КоннекторВсеСправочники`).

Подробнее по инфраструктуре и зеркалу канала: [`MM_EDP_1C/README.md`](MM_EDP_1C/README.md).

### Jira: комментарии и worklog

В Jira не писать про git/Cursor/выгрузки на диске — только **хранилище конфигурации 1С**, публикация по базам, имена модулей: [`docs/jira-kommentarii.md`](docs/jira-kommentarii.md). Запрос публикации в боевую (OCS, ХХ/ЦОЗ/Дубай): [`docs/publikaciya-boevaya-baza-zup.md`](docs/publikaciya-boevaya-baza-zup.md). Транспорт stage / хранилище `hhhrm_31_karasev_stage` (не боевое): [`docs/stage-hranilishche-hhhrm-31-karasev-stage.md`](docs/stage-hranilishche-hhhrm-31-karasev-stage.md). Оперативная диспозиция задач на день: [`_ToDo.md`](_ToDo.md), регламент для агента: [`docs/jira-hh-operativnaya-dispoziciya.md`](docs/jira-hh-operativnaya-dispoziciya.md).

### Модели данных individual (макеты Model / JSON)

Правила сериализации и десериализации пакета **`edp_incoming_individual`** (колонки Expression / Params, вложенный `additional_info`, регистры сведений при приёме из Kafka; **область печати** табличного Model): [`docs/edp-edp-incoming-individual-models.md`](docs/edp-edp-incoming-individual-models.md). Тест триггеров produce через подписки коннектора (не голый serialize): [`docs/connector-test-event-subscriptions.md`](docs/connector-test-event-subscriptions.md).

## Структура (кратко)

| Каталог | Назначение |
|---------|------------|
| `hrm_dev/`, `hrm_coz/` | XML/BSL выгрузки конфигураций ЗУП (эталон разработки) |
| `conf_hhhrm_31_karasev_stage/` | Выгрузка транспортной ИБ stage (хран заказчика); см. [`docs/stage-hranilishche-hhhrm-31-karasev-stage.md`](docs/stage-hranilishche-hhhrm-31-karasev-stage.md) |
| `MM_EDP_1C/`, `MM_1C_LK/` | Зеркала каналов Mattermost («Разработка EDP-1C», «1C_ЛК») |
| `OCS-*/` | Материалы по заявкам Jira (запросы, разбор `.sel`, вложения) |
| `watch/` | **Заявки на контроле** — Jira + MM, проверка по запросу (`scripts/watch/check_controlled.py`) |
| `team-members/` | Промпты ролей команды (`data-analyst/`, …) |
| `scripts/` | Jira, Mattermost API, утилиты |
| `.cursor/rules/` | Правила для агента (Jira, EXTCODE, Mattermost, **Экипаж** — `ekipazh.mdc`) |
