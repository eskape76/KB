# Тесты п.1: симметрия EDP ↔ 1С и связка employee → person

**Дата:** 2026-04-01. **УИД:** сравнение в нижнем регистре.

**Методика:** множества уникальных идентификаторов с обеих сторон; «только в 1С» = есть в выгрузке 1С, нет в CSV EDP; «только в EDP» = наоборот. Если срезы выгрузок сделаны в разное время, расхождения по сотрудникам/персонам, появившимся в 1С после выгрузки EDP, ожидаемы (см. отметки времени в TSV).

**Файлы с полными списками (TSV, табуляция):**

| Файл | Содержимое |
|------|------------|
| `п1_employee_only_in_employee_1c.tsv` | сотрудники только в `employee_1c` |
| `п1_employee_only_in_edp_csv.tsv` | сотрудники только в `employee.csv` |
| `п1_person_only_in_person_1c.tsv` | персоны только в `person_1c.csv` |
| `п1_person_only_in_person_csv.tsv` | персоны только в `person.csv` (ожидается 0 строк данных) |
| `п1_employee_person_edp_not_in_person_csv.tsv` | строки `employee.csv` с `person_edp_id`, которого нет в `person.csv` |
| `п1_employee_empty_person_edp_id.tsv` | пустой `person_edp_id` (ожидается 0 строк данных) |
| `п1_person_csv_without_employee.tsv` | `person_edp_id` из `person.csv`, не встречающиеся в `employee.csv` |

## 1. Сотрудники: `employee.csv` ↔ `employee_1c` (ключ `employee_edp_id` / `edp_id`)
| Показатель | Количество |
|---|---:|
| Уникальных `employee_edp_id` в `employee.csv` | 5862 |
| Уникальных `edp_id` в `employee_1c` | 5876 |
| **Только в 1С** (`edp_id` есть в выгрузке, нет в `employee.csv`) | **15** |
| **Только в EDP** (`employee_edp_id` нет в `employee_1c`) | **1** |

## 2. Персоны: `person.csv` ↔ `person_1c.csv` (ключ `person_edp_id` / `edp_id`)
| Показатель | Количество |
|---|---:|
| Уникальных `person_edp_id` в `person.csv` | 5197 |
| Уникальных `edp_id` в `person_1c.csv` | 5214 |
| **Только в 1С** | **17** |
| **Только в EDP** | **0** |

## 3. Связка `employee.csv` → `person.csv`
| Показатель | Количество |
|---|---:|
| Строк `employee.csv` с пустым `person_edp_id` | 0 |
| Строк с заполненным `person_edp_id`, которого **нет** в `person.csv` | 2 |

## 4. Персоны только в `person.csv` (ни разу не как `person_edp_id` в `employee.csv`)
| Показатель | Количество |
|---|---:|
| Таких `person_edp_id` | **436** |

## Краткие выводы

- **15** `edp_id` в `employee_1c` отсутствуют в `employee.csv`: по полям выгрузки это в основном записи с отметками **2026-04-01…2026-04-03** (новее типичного среза `employee.csv`). В краткие тезисы для переписки не выносилось: расхождение объясняется разными датами срезов.
- **1** сотрудник только в EDP — уже фиксировался: `c2bbd3ac-df41-4843-9c7f-42be27d9d5ac` (см. `п1_employee_only_in_edp_csv.tsv`).
- **Персоны:** каждый `person_edp_id` из `person.csv` встречается в `person_1c.csv`; **17** `edp_id` есть только в `person_1c.csv` (детали в TSV).
- **2** строки `employee.csv` ссылаются на `person_edp_id`, которых нет в `person.csv` — см. `п1_employee_person_edp_not_in_person_csv.tsv` (целостность EDP).
- **436** персон в `person.csv` ни разу не указаны как `person_edp_id` в `employee.csv` — **нормально**: в данных допустимы физлица, не являющиеся сотрудниками в EDP; список при необходимости в `п1_person_csv_without_employee.tsv`.
