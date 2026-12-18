# Сверка УФФ приход ↔ Jira worklog — заявки сентября 2026

Срез: **2026-10-04T12:04:21** · заявок сентября: 55 · пар с часами: 75

Формула: полный worklog наших по ключу = сумма прихода РН `ВыполненныеРаботы` тех же исполнителей.
Допуск: 0.011 н/ч. При FAIL — синк факта в УФФ из Jira по дням (`[jira-wl]`).

| До синка FAIL | После синка FAIL |
|---:|---:|
| 13 | 1 |

## Не сходилось (до синка) — по людям

### Аксенов Георгий Яковлевич (`g.aksenov`) — 1 заявок

| Заявка | Jira | УФФ до | Δ | УФФ после | OK после |
|---|---:|---:|---:|---:|---|
| [OCSSUP-11553](https://jira.hh.ru/browse/OCSSUP-11553) | 0.5 | 0 | +0.5 | 0 | ✗ |

### Карасев Евгений Сергеевич (`e.karasev`) — 12 заявок

| Заявка | Jira | УФФ до | Δ | УФФ после | OK после |
|---|---:|---:|---:|---:|---|
| [OCS-16900](https://jira.hh.ru/browse/OCS-16900) | 108.25 | 73.5 | +34.75 | 108.25 | ✓ |
| [OCS-17064](https://jira.hh.ru/browse/OCS-17064) | 27 | 11.5 | +15.5 | 27 | ✓ |
| [OCS-16485](https://jira.hh.ru/browse/OCS-16485) | 135 | 125.5 | +9.5 | 135 | ✓ |
| [OCS-16466](https://jira.hh.ru/browse/OCS-16466) | 104 | 95 | +9 | 104 | ✓ |
| [OCS-16933](https://jira.hh.ru/browse/OCS-16933) | 36.5 | 28.25 | +8.25 | 36.5 | ✓ |
| [OCS-17075](https://jira.hh.ru/browse/OCS-17075) | 7 | 1 | +6 | 7 | ✓ |
| [OCS-16953](https://jira.hh.ru/browse/OCS-16953) | 23.75 | 18.25 | +5.5 | 23.75 | ✓ |
| [OCS-17165](https://jira.hh.ru/browse/OCS-17165) | 8.25 | 3.25 | +5 | 8.25 | ✓ |
| [OCS-16880](https://jira.hh.ru/browse/OCS-16880) | 7 | 3 | +4 | 7 | ✓ |
| [OCS-17019](https://jira.hh.ru/browse/OCS-17019) | 18 | 15.5 | +2.5 | 18 | ✓ |
| [OCS-17053](https://jira.hh.ru/browse/OCS-17053) | 4 | 3.25 | +0.75 | 4 | ✓ |
| [OCS-17111](https://jira.hh.ru/browse/OCS-17111) | 1.5 | 1 | +0.5 | 1.5 | ✓ |

## Результат синка

| Логин | Заявка | Было | Записано | Проверка | Ожид | OK | Ошибка |
|---|---|---:|---:|---:|---:|---|---|
| g.aksenov | [OCSSUP-11553](https://jira.hh.ru/browse/OCSSUP-11553) |  |  |  | 0.5 | ✗ | заявка не найдена |
| e.karasev | [OCS-16466](https://jira.hh.ru/browse/OCS-16466) | 95 | 104 | 104 | 104 | ✓ |  |
| e.karasev | [OCS-16485](https://jira.hh.ru/browse/OCS-16485) | 125.5 | 135 | 135 | 135 | ✓ |  |
| e.karasev | [OCS-16880](https://jira.hh.ru/browse/OCS-16880) | 3 | 7 | 7 | 7 | ✓ |  |
| e.karasev | [OCS-16900](https://jira.hh.ru/browse/OCS-16900) | 73.5 | 108.25 | 108.25 | 108.25 | ✓ |  |
| e.karasev | [OCS-16933](https://jira.hh.ru/browse/OCS-16933) | 28.25 | 36.5 | 36.5 | 36.5 | ✓ |  |
| e.karasev | [OCS-16953](https://jira.hh.ru/browse/OCS-16953) | 18.25 | 23.75 | 23.75 | 23.75 | ✓ |  |
| e.karasev | [OCS-17019](https://jira.hh.ru/browse/OCS-17019) | 15.5 | 18 | 18 | 18 | ✓ |  |
| e.karasev | [OCS-17053](https://jira.hh.ru/browse/OCS-17053) | 3.25 | 4 | 4 | 4 | ✓ |  |
| e.karasev | [OCS-17064](https://jira.hh.ru/browse/OCS-17064) | 11.5 | 27 | 27 | 27 | ✓ |  |
| e.karasev | [OCS-17075](https://jira.hh.ru/browse/OCS-17075) | 1 | 7 | 7 | 7 | ✓ |  |
| e.karasev | [OCS-17111](https://jira.hh.ru/browse/OCS-17111) | 1 | 1.5 | 1.5 | 1.5 | ✓ |  |
| e.karasev | [OCS-17165](https://jira.hh.ru/browse/OCS-17165) | 3.25 | 8.25 | 8.25 | 8.25 | ✓ |  |

JSON: `Accounting/uff/HH_worklog_202609_uff_sverka_sync.json`
