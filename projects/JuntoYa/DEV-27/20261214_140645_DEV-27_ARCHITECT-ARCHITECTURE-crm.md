# DEV-27 — municipality ↔ state (CRM-23) — архитектура

**Jira:** [DEV-27](https://drfintech.atlassian.net/browse/DEV-27)  
**Дата:** 2026-12-14 (Europe/Moscow)

---

## Контур

```mermaid
flowchart TB
  subgraph Forms
    L[crm.lead form]
    P[res.partner Juntonia tab]
  end
  subgraph Model
    CL[crm.lead]
    RP[res.partner]
    M[juntonia.crm.municipality]
  end
  L --> CL
  P --> RP
  CL -->|state_id + juntonia_municipality_id| M
  RP -->|state_id + juntonia_municipality_id| M
```

**Диагноз:** после hotfix DEV-1 view **не** задаёт domain; onchange возвращает domain, но **Odoo 19 web не применяет** его для Many2one → полный каталог при любом State. Server **constraint отсутствует** → Santiago + Azua сохраняется.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead` | change | `@api.constrains`; очистка municipality в `write` при смене `state_id` |
| `res.partner` | change | то же |
| `juntonia.crm.municipality` | change | `_name_search` / контекстный фильтр (вариант B ADR) |
| `views/crm_lead_views.xml` | change | `context` + пустой domain `[]` на `juntonia_municipality_id` |
| `views/res_partner_views.xml` | change | то же |

Модель данных `juntonia.crm.municipality` **не** меняем (`state_id` already required).

---

## Слои

| Слой | Ответственность |
|------|------------------|
| **UI** | Поле `juntonia_municipality_id`: `domain="[]"`, `context="{'juntonia_municipality_state_id': state_id}"` (имя ключа — константа в модели municipality) |
| **Search** | `juntonia.crm.municipality._name_search`: если в context передан truthy `juntonia_municipality_state_id`, добавить `('state_id', '=', id)`; если ключ есть и False — без доп. фильтра (полный каталог) |
| **Onchange** | Сохранить `_onchange_juntonia_state_id` на lead/partner (очистка несовпадения в форме) |
| **Write** | Перед `super().write`: если меняется `state_id` и municipality не из новой провинции → сброс `juntonia_municipality_id` в vals |
| **Constraint** | `_check_juntonia_municipality_state` на lead/partner |

**Регресс DEV-1:** ключ context `False` при пустом `state_id` → **не** фильтровать (полный каталог). Статический `domain="[('state_id', '=', state_id)]"` **не** возвращать — ломает пустой State.

---

## Контракты

**ValidationError (EN), если:**

```text
state_id and juntonia_municipality_id
and juntonia_municipality_id.state_id != state_id
```

**Поведение при смене провинии (default):** auto-clear municipality в `write` / onchange; пользователь выбирает заново.

**Opportunity:** те же поля на `crm.lead`, отдельная view не нужна.

**Partner:** `state_id` на главной форме партнёра; municipality на вкладке Juntonia — связь по одной записи `res.partner`, domain/context работают.

---

## Точки расширения

- Если позже понадобится обязательный State перед Municipality — отдельная задача (не DEV-27).
- Импорт / API: constraint единственный gate.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Поиск municipality вне формы lead без context | Полный каталог | Ожидаемо; фильтр только с context |
| Odoo список M2O игнорирует `_name_search` edge case | Редко | Проверить на стенде CRM-23; fallback — computed domain field (не планируем без need) |
| State на partner не заполнен, municipality выбран | Constraint только при обоих полях | Соответствует §3.1 фазы 1 |

---

## Решение

[ADR-DEV-27-001](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-27/docs/adr/20261214_DEV-27_ADR-crm-municipality-ui-domain.md) — context + `_name_search`, не static view domain.