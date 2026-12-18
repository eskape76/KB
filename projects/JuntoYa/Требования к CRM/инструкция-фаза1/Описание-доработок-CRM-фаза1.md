# Juntonia CRM — описание доработок фазы 1

**Стенд:** https://erp.juntoya.com *(домен в процессе смены; бренд продукта — Juntonia)*  
**Модуль:** `juntonia_crm` (версия `19.0.1.1.0`)  
**Дата:** 10 Декабря 2026  

Что сделано в CRM для воронки продаж работодателям (payroll / лицензия / депозит): как выглядит в интерфейсе и как проходит жизненный цикл сделки.

---

## 1. Зачем модуль

Обычный Odoo CRM не закрывал процесс Juntonia:

- своя воронка с этапом **Launch** (после первой оплаты, до первой payroll-оплаты);
- подтверждение **RNC**, справочники по Доминикане (муниципалитеты, парки/зоны, сегменты и т.д.);
- коммерческое предложение из трёх строк (расчёт payroll + лицензия + депозит) с блокировкой после отправки;
- движение по стадиям **только кнопками Juntonia**, а не ручным Won/Lost/Convert;
- подробный журнал шагов в chatter с префиксом `[Juntonia CRM]`.

В фазе 1 часть шагов ещё «заглушки»: подпись договора, оплата счетов и сценарий «без платежа» делаются админ-кнопками роли Closer. Полноценный Sign, живые счета, портал и импорт партий — следующий инкремент.

---

## 2. Воронка и меню

Стадии канбана (слева направо):

`Qualification` → `Negotiations` → `Contracting` → `Awaiting Payment` → `Launch` → `Won` / `Lost`

Старые стадии Odoo спрятаны в конец и переименованы в `ZZZ Legacy …`, чтобы не путались с рабочей воронкой.

В верхней панели CRM появился пункт **Juntonia CRM**: партии загрузки и Configuration (Brands, Families, Segments, Parks and Zones, Municipalities, Services, Lead Sources, Client Types, Key Specialties, Batch Reliability).

![Воронка My Pipeline / Pipeline со стадиями Juntonia](screenshots/01-pipeline-stages.png)

*Рис. 1. Канбан CRM: стадии Qualification → Launch; справа свёрнуты Won/Lost. В шапке — меню «Juntonia CRM».*

![Меню Juntonia CRM со справочниками](screenshots/02-menu-juntonia-crm.png)

*Рис. 2. Меню «Juntonia CRM»: Upload Batches и справочники Configuration. Красным выделены Parks and Zones и Municipalities.*

---

## 3. Справочники

Откуда взялись списки. Муниципалитеты и парки/зоны **не придумали с нуля**: их перенесли из приложения к ТЗ (раздел «Приложение. Списки значений»). При установке модуля эти списки сразу попадают в базу — продавец выбирает готовые значения, а не набивает их руками.

### 3.1. Муниципалитеты

В систему загружены все **158** муниципалитетов Доминиканы из приложения ТЗ (официальное деление: провинция → муниципалитет). Каждый привязан к провинции (`State` в Odoo). На форме лида/контакта поле Municipality сужается по выбранной провинции; если провинция ещё не указана — виден весь каталог.

![Список Municipalities](screenshots/03-municipalities.png)

*Рис. 3. CRM → Juntonia CRM → Municipalities: колонки State, Name, Local Name, Active.*

### 3.2. Парки и зоны (в т.ч. зоны франко)

Справочник **Parks and Zones** — тоже из приложения ТЗ: промышленные парки / зоны франко и курортные зоны, которых нет в списке муниципалитетов. Сейчас в модуле **29** записей (тот стартовый набор из ТЗ; полный перечень CNZFE в стране больше — остальное добавят в эксплуатации).

У каждой записи есть флаг **Is Free Zone** («это зона франко»). Режим зоны франко висит на парке, а не отдельным полем у клиента.

![Список Parks and Zones](screenshots/08-parks-and-zones.png)

*Рис. 4. Parks and Zones: Name, Full Name, State, Is Free Zone, Active. Красным — примеры «Zona Franca…» и колонка Is Free Zone.*

Остальные словари (Services, Lead Sources, Client Types, Segments, Brands, Managing Families, Key Specialties, Batch Reliability) живут в том же меню Configuration и подставляются на вкладке **Juntonia Lead / Opportunity**.

---

## 4. Lead: RNC и создание opportunity

На лиде:

1. заполняются Service, Source, Unverified RNC, контактные данные;
2. **Confirm RNC** — проверка формата RNC ДР (`base_vat`), в chatter пишется `Step: rnc_confirm`;
3. **Create opportunity** — конвертация, стадия **Qualification**, при необходимости создаётся или связывается компания;
4. **Close lead (admin)** — только для группы **Juntonia CRM / Closer**.

Штатные кнопки Convert to Opportunity / Lost / Won на формах Juntonia скрыты.

![Форма лида с Create opportunity](screenshots/06-lead-create-opportunity.png)

*Рис. 5. Lead со стадией New: кнопки Create opportunity / Close lead (admin); блок SOURCE + RNC; в chatter — `[Juntonia CRM] RNC confirmed…` / `Step: rnc_confirm`.*

---

## 5. Opportunity: кнопки жизненного цикла

После конвертации на форме opportunity появляются кнопки процесса (видимость зависит от стадии и прав):

| Кнопка | Эффект |
|---|---|
| Create quotation | КП с 3 строками (calc / license / deposit) |
| Send quotation | КП → sent, стадия **Negotiations**, строки блокируются |
| Create contract | стадия **Contracting** (пока заглушка Sign) |
| Mark contract signed (stub) | дата подписи, стадия **Awaiting Payment** |
| Mark first invoice paid | стадия **Launch** (Closer) |
| Mark first payroll invoice paid | стадия **Won** (Closer) |
| Mark paid without payment | закрытие без реального платежа (Closer) |
| Mark lost (admin) | Lost + причины (Closer) |

Вкладка **Juntonia Lead / Opportunity** держит профиль (бренд, семья, сегмент, парк, муниципалитет, headcount), qualification и блок контракта/счетов.

![Opportunity Won с кнопками и полями Juntonia](screenshots/04-opportunity-buttons-fields.png)

*Рис. 6. Opportunity после полного прогона: лента Won, ряд кнопок Juntonia, поля SOURCE / RNC / PROFILE (в т.ч. Park or Zone и Municipality); справа — история переходов стадий.*

---

## 6. Журнал шагов в chatter

Каждый успешный шаг пишет заметку вида:

- `[Juntonia CRM] …` — понятный текст и кто нажал;
- `Step: <код>` — машинный код шага (`rnc_confirm`, `lead_convert`, `quotation_create`, `quotation_send`, `contract_create`, `contract_signed_stub`, `first_invoice_paid`, `payroll_invoice_paid`, …).

![Chatter с verbose-логом полного цикла](screenshots/05-chatter-verbose-log.png)

*Рис. 7. Тот же opportunity: в chatter видны переходы Qualification→Negotiations→…→Launch→Won и соответствующие Step-коды.*

---

## 7. Коммерческое предложение

Create quotation собирает три позиции:

1. **JN-PAY-CALC** — расчёт payroll: `headcount × ставка`;
2. **JN-PAY-LIC** — лицензия на именованное рабочее место (каталожная цена **US$160/год**);
3. **JN-PAY-DEP** — депозит = сумма одной полной калькуляции.

После **Send quotation**:

- статус КП **Quotation Sent**;
- флаг **Juntonia Sent Locked**;
- правка строк КП блокируется.

![КП Quotation Sent](screenshots/07-quotation-s00009.png)

*Рис. 8. Sales Order с тремя строками JN-*, статус Quotation Sent, чекбокс «Juntonia Sent Locked».*

---

## 8. Права доступа

| Группа | Назначение |
|---|---|
| **Juntonia CRM / User** | обычная работа продавца (лиды, КП, контракт-заглушка) |
| **Juntonia CRM / Closer** | закрытие: Lost/admin close, mark paid, paid without payment |

Без Closer нельзя «дожать» оплату и Lost-admin — это отдельный сценарий для будущего QA.

---

## 9. Сквозной сценарий фазы 1 (как в приёмке)

```text
Lead
  → Confirm RNC
  → Create opportunity          → Qualification
  → Create quotation
  → Send quotation              → Negotiations
  → Create contract             → Contracting
  → Mark contract signed (stub) → Awaiting Payment
  → Mark first invoice paid     → Launch
  → Mark first payroll invoice paid → Won
```

Эталонный прогон на стенде после ребрендинга: opportunity **DEV-1 Juntonia rebrand 20261210-1821**, КП **S00009**.
