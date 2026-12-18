# OCS-16900 — результат QA (staff_available slice)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 15.10.2026 03:08 (Europe/Moscow)  
**Вход:** [20261015_030529_OCS-16900_CODEREVIEW-FORWARD-QA-staff-available-slice.md](./20261015_030529_OCS-16900_CODEREVIEW-FORWARD-QA-staff-available-slice.md)  
**Резолюция CR:** передаю QA  
**База:** `hhhrm_31_karasev` / `hhhrm_vm`  
**ТЗ:** [ARCHITECT-tz-staff-available-slice.md](./ARCHITECT-tz-staff-available-slice.md)  
**Скрипты:**  
- [connectorapi_staff_available_vt_selfcheck.bsl](./connectorapi_staff_available_vt_selfcheck.bsl) → [connectorapi_staff_available_vt_selfcheck.qa.out](./connectorapi_staff_available_vt_selfcheck.qa.out)  
- [connectorapi_qa_staff_available_acceptance.bsl](./connectorapi_qa_staff_available_acceptance.bsl) → [connectorapi_qa_staff_available_acceptance.out](./connectorapi_qa_staff_available_acceptance.out)  
- [connectorapi_qa_staff_available_booked_min_probe.bsl](./connectorapi_qa_staff_available_booked_min_probe.bsl) → [connectorapi_qa_staff_available_booked_min_probe.out](./connectorapi_qa_staff_available_booked_min_probe.out)

**Переименуй чат в `OCS-16900 qa`.**

---

## Резолюция: готово к приёмке

Критерии приёмки 1–5 закрыты на `hhhrm_vm`. Blocker/major/minor нет.  
Code review уже закрыл критерий 6 (EXTCODE / APPROVED / scope). Повторная заливка admin не нужна.

Семантический сдвиг интервал «на сегодня» vs плоский max Период: **4042** позиции с расхождением вида — ожидаемый риск ADR-007, не дефект.

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 ENUM + эталон APPROVED | ок | helper FREE/OCCUPIED/BOOKED; extract vs эталон max+минимум: 127/127 совпало, 0 расхождений |
| 2 нет строки ВТ → FREE | ок | 30 ШЕ без плоского РС → `ВидЗанятости` пусто → `FREE` |
| 3 Забронирована → BOOKED | ок | в эталоне 7 позиций с Забронирована на max-периоде; все 7 → `BOOKED` через extract |
| 4 только Занята/Подработка/Совмещена → OCCUPIED | ок | 80 подтверждений на выборке |
| 5 vacant / last_busy / строковый статус | ок | колонки `ВакантнаДней`, `ПоследняяДатаЗанятости`, `ВидЗанятостиПозиции` (Строка) на месте; контур `втЗанятостьШтатногоРасписания` вне дельты |
| 6 CR / EXTCODE / scope | ок | закрыто CR: byte-match APPROVED, helper/JSON/Model не трогались |

### BOOKED «вместе с Занята»

На max-периоде в базе нет позиций с **несколькими** видами, где `минимум` = Забронирована при наличии другого вида (`booked_min_probe`: 0 строк).  
Кейс «только Забронирована» закрыт живыми 7 позициями. Приоритет `минимум` (Забронирована выше Занята) — по ADR/владельцу; отдельный data-gap, не дефект кода.

### ADR: интервал vs max Период (не дефект)

| Метрика | Значение |
|---------|----------|
| Позиций с расхождением вида | 4042 |
| Примеры | ХХ0002989 и др.: плоский Занята→OCCUPIED, интервал пусто→FREE (asis) |

Зафиксировано как ожидаемый семантический сдвиг при выкладке.

---

## Прогон

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 600 \
  code-file OCS-16900/connectorapi_staff_available_vt_selfcheck.bsl

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 600 \
  code-file OCS-16900/connectorapi_qa_staff_available_acceptance.bsl
```

Selfcheck: `успех=true`, FREE=19 OCCUPIED=31 BOOKED=0 (узкая выборка 50), эталон 17/17.  
Acceptance: `успех=true`, `ошибки=[]`, BOOKED=7 на широкой выборке.

---

## Негативные / граничные кейсы

1. `_eNum_staff_available(Неопределено)` → `FREE`.
2. Пустой массив ссылок в `_ИзвлечьШтатноеРасписание` → таблица 0 строк, без исключения.
3. ШЕ без записей в плоском РС → `FREE` (критерий 2).
4. Неизвестный/пустой вид через helper — ветка as-is (пусто→FREE, иначе OCCUPIED); gap нет.

Вне scope (не гонялись): неверный HTTP token connectorapi, Duration, JSON round-trip правила (дельта только ВТ extract).

---

## Чеклисты

- общий QA: **13/15** (безопасность/RLS N/A для serialize extract; журнал регистрации N/A)
- эталон connector smoke: **2/5** применимых (happy-path extract+helper; token/неактивное правило/Duration вне scope среза)

---

## Дефекты

Нет.

---

## Возврат

- аналитику: нет  
- архитектору: нет  
- разработчику: нет  

Далее: тимлид / приёмка владельца.
