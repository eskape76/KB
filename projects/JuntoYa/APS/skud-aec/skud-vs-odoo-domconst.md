# SKUD AEC ↔ Odoo CONSTRUCTORA DOMCONST SRL

В Odoo у Domconst **21** сотрудник (`hr.employee`, company_id=6) — офисный штат.
В СКУД **83** человека — в основном бригады стройки (Bloque B/D/E, albañil, carpintero, varillero…).
Пересечение очень маленькое.

## Надёжные совпадения (2)

| PIN СКУД | Имя на терминале | Odoo ID | Сотрудник Domconst |
|---:|---|---:|---|
| 2 | Raysa Alvarado | 27 | Martinez Alvarado, Raysa Baleydi |
| 22 | Orquidea Rodriguez | 34 | Rodriguez Hidalgo, Orquidea |

## Возможное (1)

| PIN СКУД | Имя на терминале | Odoo ID | Сотрудник Domconst | Комментарий |
|---:|---|---:|---|---|
| 83 | Luisa Supervisora | 30 | Noesi Guzman, Luisa Fernanda | совпадает только имя + роль supervisora |

## Остальные 18 Domconst — в СКУД нет

- #14 Batista Javier, Soire
- #15 De Jesus Cooper, Daniela
- #16 De La Cruz Acosta, Juan Joel
- #17 Dominguez Diaz, Maria
- #18 Ferreira Gonzalez, Yarinerci
- #19 Garcia Peralta, Yaribel
- #20 Gutierrez Peña, Jennifer Beatriz
- #21 Heredia Pichardo, Cesarina
- #22 Jimenez, Marlin
- #23 Marte Guzman, Jennifer Carolina
- #25 Martinez Jimenez, Pedrito
- #24 Martinez Nuñez, Juana Iris
- #28 Martinez Quiñones, Juan Carlos
- #26 Martinez Santos, Rony Miguel
- #29 Mena, Alexa Marialis
- #31 Nuñez Melo, Yuleysi Margarita
- #33 Peralta Gonzalez, Alexandra
- #32 Peralta Gonzalez, Junior

## Вывод

Рабочие с терминала (~80 чел.) **не заведены** в Odoo Domconst как `hr.employee`.
В ERP сейчас только офис; СКУД — площадка. Для учёта посещаемости бригад их нужно либо
завести в Odoo, либо вести отдельно и не ждать матча по ФИО.
