# DEV-21 — данные для ТЗ (повторное КП на Negotiations)

**Jira:** [DEV-21](https://drfintech.atlassian.net/browse/DEV-21) · протокол **CRM-14**  
**Дата пакета:** 20261214_140244 (Europe/Moscow)  
**Проект:** JuntoYa · Odoo 19 · модуль `addons/juntonia_crm/`  
**Паспорт стиля Odoo:** нет.

---

## Контекст

Приёмка фазы 1: отправили КП **S00010** (Send quotation) → стадия **Negotiations**. Повторное нажатие **Create quotation** вернуло ошибку `Create quotation is available from Qualification.` Второе КП не создалось. Штатная **New Quotation** открыла пустую форму без привязки к процессу.

Просмотрено: Jira, триаж, форвард; ТЗ §2.3; описание фазы 1 §5–7; `crm_lead.py` (gates стадий), `sale_order.py` (lock sent), views кнопок.

---

## Назначение (черновик)

Разрешить продавцу на стадии **Negotiations** формировать и отправлять **новое КП** теми же кнопками Juntonia, не затирая предыдущие предложения; при повторной отправке стадия **остаётся Negotiations**; актуальным считается **последнее отправленное** КП.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Create quotation** | `action_juntonia_create_quotation` — создаёт `sale.order` + строки из актуального профиля. |
| **Send quotation** | `action_juntonia_send_quotation` — draft → sent, `juntonia_sent_locked`, verbose, **первый** раз переводит на Negotiations. |
| **Актуальное КП** | Последнее отправленное (sent) предложение по продаже (§2.3 ТЗ). |

---

## Границы

**В scope:**

- Доступность Create quotation на **Negotiations** (минимум — сценарий CRM-14).
- Send quotation на Negotiations для **нового** draft-КП.
- Повторный Send **не** меняет `stage_id`, если продажа уже на Negotiations.
- Несколько `sale.order` на одной opportunity; sent-копии остаются locked.
- Выбор draft для Send: сейчас «последний по id» среди `state=draft` и не locked — сохранить или уточнить у архитектора при нескольких draft.

**Вне scope:**

- Изменение условий контракта / Sign.
- Поведение на **Contracting** и далее (до ответа Гены).
- Запрет или редизайн штатного меню Sales «New Quotation» (частично покрыт `sale.order.create` для juntonia users).
- Автовыбор «актуального» КП в UI (отчёты, expected revenue) — если не описано в ТЗ фазы 1.

---

## Исходные данные и источники

| Источник | Вывод |
|----------|--------|
| **ТЗ §2.3** | При смене условий — новое КП **теми же двумя кнопками**; продажа на Переговорах; повторная отправка **этап не меняет**; несколько предложений; актуально последнее отправленное. |
| **ТЗ §2.2** | Первый Send переводит Квалификация → Переговоры. |
| **`action_juntonia_create_quotation`** | `_ensure_opportunity_stage('stage_qualification', …)` — только Qualification. |
| **`action_juntonia_send_quotation`** | Gate **только Qualification**; при успехе всегда `write` → `stage_negotiations`. |
| **`sale_order.create`** | Juntonia user без `opportunity_id` → UserError (кроме context flag). |
| **Протокол CRM-14** | Ожидали новое КП + Send; получили отказ Create. |

---

## Допущения

- После первого Send на opportunity уже есть ≥1 sent order с `juntonia_sent_locked=True`.
- Новое Create всегда создаёт **новый** `sale.order`, не перезаписывает sent.
- Кнопки на форме сейчас видны для всех opportunities (`invisible="type != 'opportunity'"`) — без привязки к стадии в XML; фактический gate — только в Python.

---

## Черновик критериев приёмки

1. **Дано** opportunity **Negotiations**, есть отправленное КП S₁, **когда** Create quotation, **тогда** создаётся новый draft S₂, S₁ без изменений (sent, locked).

2. **Дано** draft S₂ на Negotiations, **когда** Send quotation, **тогда** S₂ → sent/locked, стадия остаётся **Negotiations**, в chatter verbose `quotation_send` без перехода Qualification→Negotiations.

3. **Дано** opportunity **Qualification**, **когда** первый Send quotation, **тогда** переход на **Negotiations** (регрессия §2.2).

4. **Дано** два sent-кП S₁ и S₂ (S₂ позже), **когда** смотрят историю order на opportunity, **тогда** оба присутствуют; бизнес-актуальность — **S₂** (до уточнения UX в ТЗ).

5. **Дано** Negotiations, **когда** Create quotation без обязательных полей (если общие правила), **тогда** те же ошибки валидации, что на Qualification (headcount, client type; после DEV-22 — payroll start month).

---

## Открытые вопросы

### К Гене

- [ ] Статус **предыдущего** sent КП после второго Send: остаётся sent / cancel / отдельный статус «superseded»?
- [ ] **Create/Send** на стадиях **Contracting** и позже — запрещены полностью?
- [ ] Штатную **New Quotation** в UI Sales нужно **скрыть/заблокировать** для Juntonia-воронок или достаточно серверного запрета?

### Владельцу

- [ ] Нужен ли явный индикатор «текущее КП» на форме opportunity в фазе 1 или достаточно списка заказов Odoo?
- [ ] При повторном КП пересчитывать **expected revenue** opportunity по последнему sent — входит в этот тикет или отдельно?

---

## Передаю архитектору

ТЗ на ослабление stage-gates Create/Send quotation: Negotiations + идемпотентность Send для стадии; модель «много КП / одно актуальное sent».