# DEV-28 — дотест Create contract seller vs admin (CRM-15) — ТЗ

**Jira:** [DEV-28](https://drfintech.atlassian.net/browse/DEV-28)  
**Дата:** 2026-12-14 (Europe/Moscow)  
**Роль:** architect  
**Вердикт тимлида:** недотест, не подтверждённый дефект  
**Приоритет Jira:** High (процесс приёмки)

---

## Назначение

Зафиксировать **проверяемый протокол** дотеста CRM-15 для ролей **Juntonia CRM User (seller)** и **Closer / Administrator**: who может заполнять **Contract Company**, что происходит при **Create contract** с пустым юрлицом, есть ли **activity** (S13 OUT), доступен ли stub **Mark contract signed**. По итогам протокола — однозначное решение: **закрыть DEV-28 без кода** или **открыть разработку** по [delta-ADR](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-28/docs/adr/20261214_DEV-28_ADR-crm-contract-workflow-branch-b.md).

**Разработчик в этой фазе не привлекается** до ветки B и подтверждения Gennady/владельца.

---

## Термины

| Терм | Определение |
|------|-------------|
| **Contract Company** | `juntonia_contract_company_id` (`res.company`) |
| **Create contract** | `action_juntonia_create_contract` (Negotiations) |
| **Seller** | `juntonia_crm.group_juntonia_crm_user` без Closer |
| **Admin / Closer** | Closer или `base.group_system` |
| **S13** | Авто-activity — **OUT** фазы 1 |

---

## Известное расхождение (факт кода, не вывод дотеста)

| Источник | Поведение |
|----------|-----------|
| ТЗ §§2.3–2.4, «Наша сторона контракта» | Продавец инициирует контракт **без** выбора нашего юрлица; админ выбирает на **Contracting** |
| `action_juntonia_create_contract` | Требует `juntonia_legal_notes` **и** `juntonia_contract_company_id`; иначе UserError, стадия **не** меняется |
| View | `juntonia_contract_company_id` без `groups` / `readonly` — теоретически редактируемо seller |
| CRM-15 первичный прогон | Под **Administrator**, seller **не** проверялся |

Наблюдение приёмки CRM-15 **согласуется с кодом**, но **может расходиться с нарративом ТЗ** — эталон выбирается после дотеста seller + ответов Gennady.

---

## Функциональные требования (фаза QA)

- **ФТ-QA1:** Выполнить матрицу дотеста (ниже) на `erp.juntoya.com` или TEST; для каждой строки — статус **pass / fail / N/A**, скрин или цитата chatter/ошибки.
- **ФТ-QA2:** Явно записать роли тестовых пользователей (login, группы).
- **ФТ-QA3:** Для строки «activity admin» зафиксировать **факт отсутствия** как N/A acceptable, если Gena подтверждает stub фазы 1 (S13 OUT).
- **ФТ-QA4:** По итогам заполнить **вердикт** (раздел «Decision tree»).

---

## Матрица дотеста (канон)

Стенд: opportunity в **Negotiations**, юр. данные клиента достаточны для кнопки (как в CRM-15). Legal Notes заполнены, если сценарий не проверяет их отсутствие.

| # | Роль | Предусловия | Действие | Зафиксировать |
|---|------|-------------|----------|----------------|
| M1 | Seller (`testuser` или аналог) | Contract Company **пусто**, Legal Notes OK | **Create contract** | Сообщение? Стадия? Видимость/RO поля Contract Company? |
| M2 | Seller | Contract Company пусто | Попытка **записать** Contract Company (если поле видно) | Сохранение? groups? |
| M3 | Seller | Seller заполнил Contract Company (если M2 разрешил) | **Create contract** | Стадия → Contracting? verbose? |
| M4 | Admin/Closer | Negotiations, Contract Company **пусто** (отдельная opp) | **Create contract** | То же, что CRM-15: блокировка? |
| M5 | Admin/Closer | Negotiations, Contract Company **заполнено** | **Create contract** | Contracting + verbose `contract_create` |
| M6 | Admin/Closer | Contracting, юрлицо выбрано | Панель **Activities** / chatter | Есть ли назначенная задача? (**ожидание фазы 1: нет**) |
| M7 | Seller | После M5/M3 (Contracting, юрлицо есть) | **Mark contract signed (stub)** | Доступность кнопки, verbose, Awaiting Payment |
| M8 | Seller | Negotiations | Заполнить только Legal Notes, юрлицо пусто | Соответствие §2.3: переход без юрлица или UserError? |

**Шаблон строки протокола:**

```text
M# | Роль | Результат (pass/fail/N/A) | Наблюдение | Скрин/файл
```

---

## Decision tree (после протокола)

| Ветка | Условие | Действие по DEV-28 |
|-------|---------|-------------------|
| **A** | Seller + пустое юрлицо: UserError; admin выбирает до перехода; **нет activity**; Gena/владелец: **приемлемо для stub фазы 1** | **Закрыть DEV-28** без кода; приложить протокол; при необходимости правка MD «известное отклонение от §2.3» |
| **B** | Gena подтверждает **эталон = ТЗ** (seller без юрлица → Contracting + задача admin) **или** seller не должен редактировать Contract Company | **Не закрывать**; создать/перевести задачу на разработку по [ADR branch B](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-28/docs/adr/20261214_DEV-28_ADR-crm-contract-workflow-branch-b.md); DEV-28 закрыть после отдельного DEV или подзадачи |
| **C** | Противоречивые ответы Gena / нет seller user | **STOP** → владелец + Gennady; DEV-28 blocked |

---

## Нефункциональные требования

- **НФТ1:** Не проектировать Sign, billing, S13 activities в рамках DEV-28.
- **НФТ2:** Протокол хранить в папке DEV-28: `*_QA-PROTOCOL-crm-contract-seller-admin.md` (создаёт QA/приёмка).

---

## Критерии приёмки DEV-28

1. Матрица M1–M8 заполнена с доказательствами.
2. Для M1/M8 явно указано: совпадение с **кодом** vs **§2.3 ТЗ**.
3. Для M6 зафиксировано отсутствие activity или описание задачи (если вдруг есть).
4. Заполнен вердикт **A**, **B** или **C** с подписью ответственного (Gena / владелец).
5. При ветке **A** — Jira DEV-28 можно закрыть как «дотест + документация».
6. При ветке **B** — есть ссылка на ТЗ/ADR для developer (отдельный запуск).

---

## Открытые вопросы (блокируют ветку B)

### К Gennady

- [ ] Contract Company на Negotiations: **только admin** редактирует?
- [ ] Seller жмёт Create contract с пустым юрлицом: ожидаете **переход** + работу admin **без** UserError?
- [ ] Для приёмки фазы 1 достаточно поля на форме **без** activity?

### К владельцу

- [ ] Учётки дотеста: `testuser` + кто admin?
- [ ] При ветке B: меняем код в фазе 1 или фиксируем отклонение?

---

## Связанные артефакты

- [Пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-28/20261214_140340_DEV-28_ANALYST-PACKAGE-crm.md)
- [Архитектура (рамка QA)](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-28/20261214_140645_DEV-28_ARCHITECT-ARCHITECTURE-crm.md)
- [DEV-1 QA seller](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261210_152321_DEV-1_QA-REPORT-seller-only-testuser.md)