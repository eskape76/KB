# Материалы для смены иконок приложений в Odoo (Juntonia / JuntoYa)

Бриф для дизайнера + снимок текущих значков с **TEST** `erp.juntoya.com` (БД `odoo19db`).  
Цель: единый набор иконок под замену текущих (почти все — стандарт Odoo 100×100).

**Статус на TEST:** Евгений сделал **CRM** в примитиве в фирменном цвете (Forest). В меню приложений (Apps / Home Menu) плитка уже видна; на странице открытого приложения повторяется та же картинка, только уменьшенная. Остальные приложения — стандарт Odoo либо значки подрядчиков (см. ниже).

**Подрядчики Codeando:** колхозники не стали заморачиваться со значками и запердолили значки своих подсистем без подготовки и не масштабируя. В галерее это видно на кастомных модулях (DGII / Day Laborers / JuntoYa и т.п.) — размеры и качество как попало, единой сетки нет.

Превью текущих значков: папка [`current/`](./current/).

---

## 1. Где в Odoo показывается иконка приложения

Один файл `web_icon` на корневом меню приложения используется **в нескольких местах**. Отдельный «малый» файл для шапки **не нужен** — Odoo сам уменьшает тот же PNG. Как у CRM на TEST: в launcher — плитка, внутри приложения — **та же картинка, только уменьшенная**. Дизайнеру важно, чтобы glyph читался и крупно, и мелко.

| Место | Как выглядит | Размер на экране (ориентир) | Откуда берётся |
|---|---|---|---|
| **Home Menu / Apps** | Большая плитка в сетке приложений | ~**70×70 px** (`$o-home-menu-app-icon-max-width`) | `web_icon` → `webIconData` |
| **Navbar открытого приложения** | Малая иконка слева от названия app (CRM, Sales…) | ~**46×46 px** (высота navbar, класс `o_menu_brand_icon`) | **тот же** `webIconData` |
| **Кнопка «все приложения»** (рядом с brand) | При открытом app может показывать его значок | порядка высоты navbar | `currentApp.webIconData` |
| **Мобильный / burger sidebar** | Малая иконка + имя текущего app; в списке apps — чуть крупнее | ~**2em** / **3em** (~32–48 px) | тот же `webIconData` |

Следствие для макета:

- один PNG на приложение закрывает и launcher, и «малую» иконку в шапке;
- glyph должен оставаться узнаваемым при ~40–46 px (не тонкие линии, не мелкие детали);
- safe area / отступ от края важны именно из‑за мелкого режима в navbar.

**Не путать с этим пакетом:**

| Что | Зачем | Относится к app-icons? |
|---|---|---|
| Favicon вкладки браузера / PWA | Общий значок сайта Juntonia | Нет — отдельный бренд-пакет (`favicon`, `apple-touch`) |
| Картинка модуля в Apps → список модулей | `static/description/icon.png` модуля в каталоге Apps | Обычно другой контур; для CRM/меню приложений не источник |

Как подключаем в ERP (для справки, не задача дизайнера):

```text
web_icon = juntonia_brand,static/description/icons/<name>.png
```

на корневом `ir.ui.menu` приложения (пример CRM уже сделан).

---

## 2. Рекомендуемый формат сдачи

**Обновлено 2026-12-15** после установки коллажей на TEST: файлы должны быть **готовы к заливке** (один PNG на приложение), без нарезки из moodboard.

| Параметр | Значение |
|---|---|
| Сдача | **Один PNG на приложение** — не коллаж / moodboard |
| Формат файла | **PNG** (не JPG, не SVG в runtime `web_icon`) |
| Размер сдачи | **100×100 px** — как штатные иконки Odoo |
| Исходник в архив | SVG / Figma (чтобы потом можно было пересобрать PNG) |
| Цвет | RGB / RGBA |
| Фон | **Прозрачный** (без залитого бежевого / ivory / Forest-квадрата). Белую скруглённую плитку рисует Odoo — как у соседних стандартных иконок |
| Safe area | Glyph **крупный**, центрированный; небольшой отступ от края **~8–10%**, чтобы штрихи не срезало скругление Odoo |
| Подписи | **Без** названия app внутри картинки — подпись даёт Odoo под иконкой |
| Стиль | Плоский; цвета бренда Juntonia; без фиолетового Odoo |
| Читаемость | Проверить превью на **~46 px** (navbar) и **~70 px** (home) |
| Вес | ориентир ≤ 20–40 KB на файл 100×100 |
| Имя файла | латиница, kebab/snake: `payroll.png`, `employees.png`, `crm.png`, … |

Odoo на экране рисует плитку ~70px и navbar ~46px из того же PNG. Отдельный «ретина-размер» платформа не требует: канон addons — **100×100**. Больше 100 класть в `web_icon` смысла мало (Odoo всё равно сожмёт).

Бренд Juntonia (цвет):

- Канон Forest в ERP сейчас: **`#183E33`** (кнопка Log in / primary). На борде также фигурировал **`#0B3E37`**.
- Нужен **один** согласованный Forest hex для логотипа, кнопок и иконок — без трёх разных оттенков.
- Без фиолетового Odoo.

### 2.1. Delivery checklist (EN — for designer)

1. One ready-to-upload **PNG per app** (not a collage).  
2. **100×100 px**, PNG, RGB/RGBA.  
3. **Transparent background** (no filled beige/ivory/Forest plate).  
4. **No app name / label** inside the image.  
5. Glyph large and centered; small safe margin **~8–10%** from edges.  
6. Readable at ~70 px (home menu) and ~46 px (navbar).  
7. Flat style, Juntonia brand colors; no purple Odoo defaults.  
8. Latin file names, e.g. `payroll.png`, `employees.png`.  
9. Keep **SVG / Figma** source for later rebuilds.  
10. Confirm canonical **Forest** hex (`#183E33` vs `#0B3E37` vs logo wordmark).

---

## 3. Текущие приложения на TEST (галерея)

Порядок ≈ Home Menu (`sequence`).  
Колонки: UI-имя, xmlid меню, текущий `web_icon`, превью.

### Discuss

- **Имя:** Discuss  
- **xmlid:** `mail.menu_root_discuss`  
- **web_icon:** `mail,static/description/icon.png`  

![Discuss](current/mail-menu-root-discuss.png)

### Calendar

- **Имя:** Calendar  
- **xmlid:** `calendar.mail_menu_calendar`  
- **web_icon:** `calendar,static/description/icon.png`  

![Calendar](current/calendar-mail-menu-calendar.png)

### Appointments

- **Имя:** Appointments  
- **xmlid:** `appointment.main_menu_appointments`  
- **web_icon:** `appointment,static/description/icon.png`  

![Appointments](current/appointment-main-menu-appointments.png)

### To-do

- **Имя:** To-do  
- **xmlid:** `project_todo.menu_todo_todos`  
- **web_icon:** `project_todo,static/description/icon.png`  

![To-do](current/project-todo-menu-todo-todos.png)

### DGII (e-CF)

- **Имя:** DGII  
- **xmlid:** `l10n_do_ecf.menu_dgii`  
- **web_icon:** `l10n_do_ecf,static/description/ecf_logo.png`  

![DGII e-CF](current/l10n-do-ecf-menu-dgii.png)

### Knowledge

- **Имя:** Knowledge  
- **xmlid:** `knowledge.knowledge_menu_root`  
- **web_icon:** `knowledge,static/description/icon.png`  

![Knowledge](current/knowledge-knowledge-menu-root.png)

### Contacts

- **Имя:** Contacts  
- **xmlid:** `contacts.menu_contacts`  
- **web_icon:** `contacts,static/description/icon.png`  

![Contacts](current/contacts-menu-contacts.png)

### Frontdesk

- **Имя:** Frontdesk  
- **xmlid:** `frontdesk.frontdesk_menu_root`  
- **web_icon:** `frontdesk,static/description/icon.png`  

![Frontdesk](current/frontdesk-frontdesk-menu-root.png)

### CRM

- **Имя:** CRM  
- **xmlid:** `crm.crm_menu_root`  
- **web_icon:** `juntonia_brand,static/description/icons/crm.png` *(Евгений: примитив в фирменном цвете; сейчас 256×256 черновик — к сдаче лучше привести к 100×100 как у Odoo; в открытом CRM — та же картинка уменьшенная)*  

![CRM](current/crm-crm-menu-root.png)

### Sales

- **Имя:** Sales  
- **xmlid:** `sale.sale_menu_root`  
- **web_icon:** `sale_management,static/description/icon.png`  

![Sales](current/sale-sale-menu-root.png)

### Dashboards

- **Имя:** Dashboards  
- **xmlid:** `spreadsheet_dashboard.spreadsheet_dashboard_menu_root`  
- **web_icon:** `spreadsheet_dashboard,static/description/icon.png`  

![Dashboards](current/spreadsheet-dashboard-spreadsheet-dashboard-menu-root.png)

### Subscriptions

- **Имя:** Subscriptions  
- **xmlid:** `sale_subscription.menu_sale_subscription_root`  
- **web_icon:** `sale_subscription,static/description/icon.png`  

![Subscriptions](current/sale-subscription-menu-sale-subscription-root.png)

### Invoicing

- **Имя:** Invoicing  
- **xmlid:** `account.menu_finance`  
- **web_icon:** `account,static/description/icon.png`  

![Invoicing](current/account-menu-finance.png)

### DGII Reports

- **Имя:** DGII Reports  
- **xmlid:** `dgii_reports.menu_dgii`  
- **web_icon:** `dgii_reports,static/description/icon.png`  

![DGII Reports](current/dgii-reports-menu-dgii.png)

### Accounting

- **Имя:** Accounting  
- **xmlid:** `accountant.menu_accounting`  
- **web_icon:** `accountant,static/description/icon.png`  

![Accounting](current/accountant-menu-accounting.png)

### Documents

- **Имя:** Documents  
- **xmlid:** `documents.menu_root`  
- **web_icon:** `documents,static/description/icon.png`  

![Documents](current/documents-menu-root.png)

### Project

- **Имя:** Project  
- **xmlid:** `project.menu_main_pm`  
- **web_icon:** `project,static/description/icon.png`  

![Project](current/project-menu-main-pm.png)

### Timesheets

- **Имя:** Timesheets  
- **xmlid:** `hr_timesheet.timesheet_menu_root`  
- **web_icon:** `hr_timesheet,static/description/icon_timesheet.png`  

![Timesheets](current/hr-timesheet-timesheet-menu-root.png)

### Day Laborers

- **Имя:** Day Laborers  
- **xmlid:** `juntoya_jornaleros.menu_jornaleros_root`  
- **web_icon:** `juntoya_jornaleros,static/description/icon.png`  

![Day Laborers](current/juntoya-jornaleros-menu-jornaleros-root.png)

### Planning

- **Имя:** Planning  
- **xmlid:** `planning.planning_menu_root`  
- **web_icon:** `planning,static/description/icon.png`  

![Planning](current/planning-planning-menu-root.png)

### Helpdesk

- **Имя:** Helpdesk  
- **xmlid:** `helpdesk.menu_helpdesk_root`  
- **web_icon:** `helpdesk,static/description/icon.png`  

![Helpdesk](current/helpdesk-menu-helpdesk-root.png)

### JuntoYa

- **Имя:** JuntoYa  
- **xmlid:** `juntoya_base.menu_juntoya_root`  
- **web_icon:** `juntoya_base,static/description/icon.png`  
- **Превью:** файла иконки на диске TEST **нет** (`web_icon_data` пустой) — нужен новый значок с нуля.

### Website

- **Имя:** Website  
- **xmlid:** `website.menu_website_configuration`  
- **web_icon:** `website,static/description/icon.png`  

![Website](current/website-menu-website-configuration.png)

### Email Marketing

- **Имя:** Email Marketing  
- **xmlid:** `mass_mailing.mass_mailing_menu_root`  
- **web_icon:** `mass_mailing,static/description/icon.png`  

![Email Marketing](current/mass-mailing-mass-mailing-menu-root.png)

### Surveys

- **Имя:** Surveys  
- **xmlid:** `survey.menu_surveys`  
- **web_icon:** `survey,static/description/icon.png`  

![Surveys](current/survey-menu-surveys.png)

### Maintenance

- **Имя:** Maintenance  
- **xmlid:** `maintenance.menu_maintenance_title`  
- **web_icon:** `maintenance,static/description/icon.png`  

![Maintenance](current/maintenance-menu-maintenance-title.png)

### Sign

- **Имя:** Sign  
- **xmlid:** `sign.menu_document`  
- **web_icon:** `sign,static/description/icon.png`  

![Sign](current/sign-menu-document.png)

### Employees

- **Имя:** Employees  
- **xmlid:** `hr.menu_hr_root`  
- **web_icon:** `hr,static/description/icon.png`  

![Employees](current/hr-menu-hr-root.png)

### Payroll

- **Имя:** Payroll  
- **xmlid:** `hr_work_entry_enterprise.menu_hr_payroll_root`  
- **web_icon:** `hr_payroll,static/description/icon.png`  

![Payroll](current/hr-work-entry-enterprise-menu-hr-payroll-root.png)

### Attendances

- **Имя:** Attendances  
- **xmlid:** `hr_attendance.menu_hr_attendance_root`  
- **web_icon:** `hr_attendance,static/description/icon.png`  

![Attendances](current/hr-attendance-menu-hr-attendance-root.png)

### Recruitment

- **Имя:** Recruitment  
- **xmlid:** `hr_recruitment.menu_hr_recruitment_root`  
- **web_icon:** `hr_recruitment,static/description/icon.png`  

![Recruitment](current/hr-recruitment-menu-hr-recruitment-root.png)

### Time Off

- **Имя:** Time Off  
- **xmlid:** `hr_holidays.menu_hr_holidays_root`  
- **web_icon:** `hr_holidays,static/description/icon.png`  

![Time Off](current/hr-holidays-menu-hr-holidays-root.png)

### Live Chat

- **Имя:** Live Chat  
- **xmlid:** `im_livechat.menu_livechat_root`  
- **web_icon:** `im_livechat,static/description/icon.png`  

![Live Chat](current/im-livechat-menu-livechat-root.png)

### Data Cleaning

- **Имя:** Data Cleaning  
- **xmlid:** `data_recycle.menu_data_cleaning_root`  
- **web_icon:** `data_recycle,static/description/icon.png`  

![Data Cleaning](current/data-recycle-menu-data-cleaning-root.png)

### WhatsApp

- **Имя:** WhatsApp  
- **xmlid:** `whatsapp.whatsapp_menu_main`  
- **web_icon:** `whatsapp,static/description/icon.png`  

![WhatsApp](current/whatsapp-whatsapp-menu-main.png)

### Link Tracker

- **Имя:** Link Tracker  
- **xmlid:** `utm.menu_link_tracker_root`  
- **web_icon:** `utm,static/description/icon.png`  

![Link Tracker](current/utm-menu-link-tracker-root.png)

### Apps

- **Имя:** Apps  
- **xmlid:** `base.menu_management`  
- **web_icon:** `base,static/description/modules.png`  

![Apps](current/base-menu-management.png)

### Settings

- **Имя:** Settings  
- **xmlid:** `base.menu_administration`  
- **web_icon:** `base,static/description/settings.png`  

![Settings](current/base-menu-administration.png)

### Tests

- **Имя:** Tests  
- **xmlid:** `base.menu_tests`  
- **web_icon:** `base,static/description/exception.png`  
- Служебное меню (низкий приоритет для ребренда).

![Tests](current/base-menu-tests.png)

---

## 4. Сводная таблица (для чеклиста дизайнера)

Рекомендуемые имена файлов сдачи (`100×100` PNG):

| UI name (TEST) | xmlid | Suggested deliverable |
|---|---|---|
| Discuss | `mail.menu_root_discuss` | `discuss.png` |
| Calendar | `calendar.mail_menu_calendar` | `calendar.png` |
| Appointments | `appointment.main_menu_appointments` | `appointments.png` |
| To-do | `project_todo.menu_todo_todos` | `todo.png` |
| DGII | `l10n_do_ecf.menu_dgii` | `dgii-ecf.png` |
| Knowledge | `knowledge.knowledge_menu_root` | `knowledge.png` |
| Contacts | `contacts.menu_contacts` | `contacts.png` |
| Frontdesk | `frontdesk.frontdesk_menu_root` | `frontdesk.png` |
| CRM | `crm.crm_menu_root` | `crm.png` *(примитив Евгения в фирменном цвете — эталон подхода)* |
| Sales | `sale.sale_menu_root` | `sales.png` |
| Dashboards | `spreadsheet_dashboard.spreadsheet_dashboard_menu_root` | `dashboards.png` |
| Subscriptions | `sale_subscription.menu_sale_subscription_root` | `subscriptions.png` |
| Invoicing | `account.menu_finance` | `invoicing.png` |
| DGII Reports | `dgii_reports.menu_dgii` | `dgii-reports.png` |
| Accounting | `accountant.menu_accounting` | `accounting.png` |
| Documents | `documents.menu_root` | `documents.png` |
| Project | `project.menu_main_pm` | `project.png` |
| Timesheets | `hr_timesheet.timesheet_menu_root` | `timesheets.png` |
| Day Laborers | `juntoya_jornaleros.menu_jornaleros_root` | `day-laborers.png` |
| Planning | `planning.planning_menu_root` | `planning.png` |
| Helpdesk | `helpdesk.menu_helpdesk_root` | `helpdesk.png` |
| JuntoYa | `juntoya_base.menu_juntoya_root` | `juntoya.png` *(обязательно — сейчас битая ссылка)* |
| Website | `website.menu_website_configuration` | `website.png` |
| Email Marketing | `mass_mailing.mass_mailing_menu_root` | `email-marketing.png` |
| Surveys | `survey.menu_surveys` | `surveys.png` |
| Maintenance | `maintenance.menu_maintenance_title` | `maintenance.png` |
| Sign | `sign.menu_document` | `sign.png` |
| Employees | `hr.menu_hr_root` | `employees.png` |
| Payroll | `hr_work_entry_enterprise.menu_hr_payroll_root` | `payroll.png` |
| Attendances | `hr_attendance.menu_hr_attendance_root` | `attendances.png` |
| Recruitment | `hr_recruitment.menu_hr_recruitment_root` | `recruitment.png` |
| Time Off | `hr_holidays.menu_hr_holidays_root` | `time-off.png` |
| Live Chat | `im_livechat.menu_livechat_root` | `live-chat.png` |
| Data Cleaning | `data_recycle.menu_data_cleaning_root` | `data-cleaning.png` |
| WhatsApp | `whatsapp.whatsapp_menu_main` | `whatsapp.png` |
| Link Tracker | `utm.menu_link_tracker_root` | `link-tracker.png` |
| Apps | `base.menu_management` | `apps.png` |
| Settings | `base.menu_administration` | `settings.png` |
| Tests | `base.menu_tests` | optional / skip |

---

## 5. Лицензия: не нарушение ли замена штатных значков Odoo?

**Кратко: нет** — замена иконок приложений на **своём** инстансе с действующей подпиской Odoo Enterprise **не является нарушением** лицензии.

- Лицензия Enterprise прямо разрешает **использовать, модифицировать и запускать с модификациями** при валидной подписке (и не раздавать/не продавать сам Enterprise-код наружу).
- Смена `web_icon` / плиток Home Menu — штатный и широко описанный приём (форум Odoo, партнёрский white-label): свои PNG поверх меню, исходники Odoo из `/usr/lib` не патчим.
- Кастомные значки Codeando / Juntonia — вообще **наши** ассеты; их менять можно без оглядки на Odoo.
- Осторожнее другое (не про иконки apps): не ломать проверку подписки Enterprise; не выдавать продукт за «официальный Odoo» чужим клиентам под чужим брендом без учёта trademark «Odoo»; полное снятие attribution вроде «Powered by Odoo» — смотреть актуальный Enterprise Subscription Agreement, это уже не про launcher.

Это рабочая пометка для команды, **не** юридическое заключение. При сомнениях — сверка с текстом соглашения на odoo.com / юрист.

---

## 6. Заметки

1. Штатные иконки Odoo и формат сдачи — **100×100** PNG (не 256: платформа так не требует).  
2. **CRM:** Евгений сделал в примитиве в фирменном цвете; на странице открытого приложения повторяется та же картинка, только уменьшенная.  
3. Для каждой новой иконки достаточно **одного** PNG: launcher + navbar + mobile sidebar.  
4. Подрядчики Codeando колхозники не стали заморачиваться со значками и запердолили значки своих подсистем без подготовки и не масштабируя — при ребренде их кастомные плитки переделывать в первую очередь вместе со стандартом Odoo.  
5. **JuntoYa** — приоритет: в меню заявлен `icon.png`, файла на TEST нет.  
6. Invoicing и Accounting оба видны в меню TEST — уточнить у продукта, нужны ли оба значка или один бренд на finance.
