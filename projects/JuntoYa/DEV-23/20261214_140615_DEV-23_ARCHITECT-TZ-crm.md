# DEV-23 — ТЗ (CRM-09: профиль клиента на opportunity read-only)

**Jira:** [DEV-23](https://drfintech.atlassian.net/browse/DEV-23)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**Архитектор:** crew/architect  
**Модуль:** `addons/juntonia_crm` (Odoo 19)  
**Паспорт стиля Odoo:** нет — канон: ТЗ CRM + существующий модуль.

**Пакет аналитика:** [20261214_140342_DEV-23_ANALYST-PACKAGE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-23/20261214_140342_DEV-23_ANALYST-PACKAGE-crm.md)

---

## Назначение

Восстановить правило **единого профиля клиента** (`res.partner`) на стадии opportunity: продавец видит на продаже актуальные данные компании и **не может** записывать «теневую» копию профиля на `crm.lead`. Согласовать UI с уже существующими проверками **Create quotation** (читают `partner_id`).

---

## Термины

| Термин | Определение |
|--------|-------------|
| Профиль клиента | Juntonia-атрибуты компании на `res.partner` (бренд, сегмент, численность, тип клиента и т.д.). |
| Profile Snapshot | Группа полей на вкладке **Juntonia Lead / Opportunity** формы `crm.lead`. |
| Источник истины | ТЗ §6 — карточка клиента после привязки компании к opportunity. |
| Лид | `crm.lead` с `type=lead`; профиль редактируется на лиде до конвертации (ТЗ §1.1). |

---

## Функциональные требования

- **ФТ-23.1:** Для `type=opportunity` с заполненным `partner_id` все поля группы **Profile Snapshot**, перечисленные в ФТ-23.2, на форме — **только чтение**, значения — с карточки клиента (`partner_id`), не с локальной копии на lead.
- **ФТ-23.2:** Перечень полей профиля на продаже (минимум приёмки CRM-09 + полная группа Profile Snapshot в текущем XML):
  - `juntonia_brand_id`
  - `juntonia_managing_family_ids`
  - `juntonia_segment_id`
  - `juntonia_park_zone_id`
  - `juntonia_municipality_id`
  - `juntonia_headcount`
  - `juntonia_turnover_pct`
  - `juntonia_key_specialty_ids`
  - `juntonia_client_type_id`
- **ФТ-23.3:** Запись профильных полей ФТ-23.2 в `create`/`write` для opportunity с `partner_id` **запрещена** (RPC, импорт, автоматизации) — `UserError` или тихое отбрасывание с логом **не** допускается; явная ошибка при попытке записи.
- **ФТ-23.4:** Для `type=lead` поля ФТ-23.2 остаются **редактируемыми** и сохраняются на лиде (буфер до **Create opportunity**).
- **ФТ-23.5:** При изменении профиля на `res.partner` связанные opportunity **без перезагрузки данных на lead** показывают новые значения на форме (отображение через partner, не устаревшую копию на lead).
- **ФТ-23.6:** **Create quotation** не меняется по смыслу: по-прежнему валидирует `partner_id.juntonia_headcount` и `partner_id.juntonia_client_type_id`; значения на opportunity не участвуют в проверке.
- **ФТ-23.7 (опционально UX):** Кнопка/ссылка «Открыть профиль клиента» — **вне scope** до ответа владельца; достаточно стандартного smart button Partner / поля Customer.

---

## Нефункциональные требования

- **НФТ-23.1:** Правки только в `addons/juntonia_crm` (модели `crm.lead`, views).
- **НФТ-23.2:** Не ломать конвертацию `_juntonia_company_vals` (копирование профиля на **новую** компанию).
- **НФТ-23.3:** Не трогать поля квалификации, Service/Source, RNC, Contract and Payments.
- **НФТ-23.4:** Без Studio и без миграции исторических расхождений lead vs partner (forward-only), если владелец не запросит отдельно.

---

## Ограничения и допущения

- Поля `juntonia_has_hourly_workers`, `juntonia_has_union`, `industry_id`, `juntonia_profile_notes` на opportunity **не выведены** — вне scope до расширения списка Геной.
- При привязке к **существующей** компании профиль partner не перезаписывается при конвертации (как сейчас) — ожидаемо.
- Legacy: в БД на opportunity могут остаться старые значения профильных полей на `crm.lead`; UI и валидация **игнорируют** их как источник истины.

---

## Зависимости

| Задача | Связь |
|--------|--------|
| DEV-24, DEV-25 | Нет пересечения по коду, кроме общего `crm.lead`. |
| DEV-1 | Паттерн stage guard — аналогичная «защита в глубину». |

---

## Критерии приёмки (QA)

1. **Дано** opportunity на Qualification с компанией-клиентом. **Когда** открыта вкладка Juntonia, поле Client Type. **Тогда** readonly и равно типу на карточке клиента.
2. **Дано** то же opportunity. **Когда** попытка изменить любое поле ФТ-23.2 (UI или RPC `write`). **Тогда** изменение не сохраняется на opportunity; пользователь видит понятную ошибку при server write.
3. **Дано** заполненный Client Type на клиенте. **Когда** сохранён partner. **Тогда** на открытой форме opportunity отображается новое значение.
4. **Дано** legacy: тип заполнен только на opportunity, на partner пусто. **Когда** Create quotation. **Тогда** блокировка по **partner** (как сейчас), UI opportunity **не** показывает «теневой» тип как редактируемый источник.
5. **Дано** лид `type=lead`. **Когда** сохранение профиля на лиде. **Тогда** успешно; поля ФТ-23.2 редактируемы.

---

## Открытые вопросы

### К Гене (не блокируют выбранную архитектуру; уточнить для QA)

- [ ] Расширить RO-перечень на hourly/union/industry на вкладке opportunity?
- [ ] Пустой Client Type на partner: оставить жёсткую блокировку Create quotation (текущее поведение)?
- [ ] Client Type на лиде до конвертации — без ограничений (по умолчанию **да**).

### К владельцу

- [ ] Одноразовая очистка legacy-копий профиля на opportunity в БД?
- [ ] UX-кнопка «Редактировать профиль клиента» на форме opportunity?

---

## Артефакты архитектора

- [20261214_140615_DEV-23_ARCHITECT-ARCHITECTURE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-23/20261214_140615_DEV-23_ARCHITECT-ARCHITECTURE-crm.md)
- [20261214_140615_DEV-23_ARCHITECT-ADR-partner-profile-readonly.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-23/20261214_140615_DEV-23_ARCHITECT-ADR-partner-profile-readonly.md)