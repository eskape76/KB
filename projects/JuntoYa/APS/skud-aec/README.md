# SKUD AEC — посещаемость

SpeedFace-V5L (новый терминал): мануалы и runbook — [`speedface-v5l/`](speedface-v5l/), регистрация fingerprint — [`speedface-v5l/01-registraciya-fingerprint.md`](speedface-v5l/01-registraciya-fingerprint.md).

- Устройство: `AECW214860177` (экспорт ZKTeco/совместимый)
- Период: **2025-10-28** … **2025-12-06** (34 дней с отметками)
- Сотрудников в терминале: **83**
- Из них с отметками: **69**
- Сырых отметок: **601**
- Человеко-дней: **412**

## Формат файлов (не шифрованы)

| Файл | Содержимое |
|---|---|
| `AECW214860177_attlog.dat` | Журнал отметок: `PIN \t datetime \t status \t verify \t workcode \t reserved` |
| `ecuser.txt` | Справочник: `id, first, last, pin, permission, face=<биометрия>` |
| `userphoto/N.jpg` | Фото лица по PIN |
| `log.txt` | Служебный лог USB (`md5 not found`) |

**Важно:** у всех 601 отметок `status=1` (OUT). Терминал, видимо, не разделяет вход/выход — приход = первая отметка дня, уход = последняя. Поле `verify`: 0=Password, 1=Fingerprint; `workcode=15` на всех записях (константа прошивки / лицо).

## Выгрузки

- `users.csv` — справочник сотрудников терминала
- `punches.csv` — все сырые отметки с ФИО
- `attendance_daily.csv` — свод по дням (приход/уход/часы)

## Сотрудники без отметок в периоде

- 19: Nayeli Ortiz Supervisora
- 25: Benito dorcin Maestro varillero
- 28: Solimán venes varillero
- 30: Cleri sien varillero
- 31: Guino noel varillero
- 33: senrain senevo varillero
- 34: Fanou loris varillero
- 35: Wendy destin varillero
- 47: 0 Jean Carlos Amaro Pintor
- 48: 2dinèlsonn  jevousaime Ayudante casa
- 49: (1) ceniel ceramiquero
- 66: Daury Carpintero Maestro
- 73: gusly milorin keke albañil
- 75: luicin lougens Robinson plomero

## Пример дня (2025-10-31)

| PIN | ФИО | Приход | Уход | Отметок | Часы |
|---:|---|---|---|---:|---:|
| 6 | Kervers faette Bloque B | 07:50:09 | 17:27:35 | 2 | 9.62 |
| 7 | Hermitha saint lot Bloque B | 07:59:41 | 17:22:23 | 2 | 9.38 |
| 8 | Rolin marcelus Bloque B | 07:59:29 | 17:22:03 | 2 | 9.38 |
| 11 | Robenson Ayudante casa | 07:58:27 | 17:06:43 | 2 | 9.14 |
| 12 | jean brelest Ayudante casa | 07:43:50 | 16:53:43 | 2 | 9.16 |
| 14 | Adely vilorio Ayudante casa | 07:57:43 | — | 1 | — |
| 15 | Enic joseph Ayudante casa | 07:43:40 | 17:03:29 | 2 | 9.33 |
| 16 | Natty normil Ayudante casa | 07:45:06 | 17:04:15 | 2 | 9.32 |
| 17 | Lucson codio Ayudante casa | 07:48:04 | 16:53:35 | 2 | 9.09 |
| 18 | Shnayder pierre Ayudante casa | 08:16:24 | 16:59:05 | 2 | 8.71 |
| 21 | Richard jean Eléctrico | 08:10:39 | 16:53:50 | 2 | 8.72 |
| 23 | Arianny Peralta | 17:28:50 | — | 1 | — |
| 24 | Mijael Mestro electrico | 11:17:12 | 17:01:57 | 2 | 5.75 |