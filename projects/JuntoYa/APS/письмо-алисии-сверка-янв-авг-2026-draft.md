# Письмо Алисии — сверка Excel vs номине (янв–авг 2026)

| Поле | Значение |
|---|---|
| Статус | **черновик к согласованию** / не отправлять |
| Дата подготовки | 2026-10-15 |
| Кому | Alicia (автор *Relación Salarios APS 2026*) |
| Тема | APS 2026 — сверка расчёта номины янв–авг и уточнения |
| База | сверка начислений Excel ↔ система; фиксы модуля подтверждены 15.10.2026 |
| Тон | уважительный; факты + просьба подтвердить правила; без «лекций о законе»; без предложения созвона |

Связанные материалы: [ошибки-расчёта-алисии.md](./ошибки-расчёта-алисии.md), [verify-victor-fixes-2026-10-15.json](./verify-victor-fixes-2026-10-15.json), [письмо-алисии-otros-ingresos-fijos.md](./письмо-алисии-otros-ingresos-fijos.md).

---

## Русский

**Тема:** APS 2026 — сверка Excel (янв–авг) и несколько уточнений

```text
Алисия, здравствуйте.

Сверили Ваш Excel *Relación Salarios APS 2026* за январь–август 2026
с расчётом номины в нашей системе (те же начисления: оклад, otros
ingresos fijos — прочие фиксированные доходы, комиссии, бонусы,
prima vacacional — премия к отпуску, займы, ARS — частная медстраховка).

Хорошая новость: по начислениям (гросс — сумма до удержаний) мы совпали
практически до сентаво. Ставки AFP 2,87 % (пенсионный / vejez) /
SFS 3,04 % (медстраховка TSS) и шкала ISR 2026 (подоходный налог)
в файле — корректные. Расхождения почти целиком в базах удержаний
и в паре арифметических мест. Ниже — что нашли и что нужно от Вас
уточнить, чтобы дальше вести номину одинаково и без сюрпризов
для TSS (соцстрах) / DGII (налоги).

────────────────────────────────
1. Что совпало
────────────────────────────────

• Оклады, «otros ingresos fijos» (прочие фиксированные доходы),
  комиссии (Incentivo Cierre), bonificación (бонус),
  prima vacacional Kenia (премия к отпуску) — суммы в системе
  и в Excel совпали.
• Francis Bido, март (выход): после проверки ISR (подоходный)
  за месяц = 0, нетто 25 669 — как у Вас в Excel. По этому месяцу
  расхождений нет.
• Manuel (апрель) и Marvelis (июнь) по окладу на входе — тоже
  сошлись с Вашими суммами 18 666,67 и 7 200.

────────────────────────────────
2. Где расчёт в Excel, на наш взгляд, нужно поправить / уточнить
────────────────────────────────

A) База TSS (соцстрах: AFP — пенсионный, SFS — медстраховка) — комиссии

В Excel AFP/SFS почти всегда считаются только с оклада.
Комиссии (Incentivo Cierre) в базу TSS не попадают.

В системе комиссии входят в cotizable base (база взносов)
вместе с окладом (как ordinary salary + comisiones). Из‑за этого
за янв–авг у сотрудников в системе AFP выше примерно на RD$4 060,
SFS — примерно на RD$4 300 (крупнее всего у Kenia, особенно июнь
с комиссиями 57 190).

Просим подтвердить: комиссии APS должны входить в базу AFP/SFS?
Если да — в Excel база занижена; если нет — напишите, на каком
основании их исключаете (чтобы мы зафиксировали правило).

B) Kenia, июнь — prima vacacional (премия к отпуску) в базе TSS

В Excel в базу TSS июня у Kenia попала prima vacacional (~3 500),
а комиссии — нет. В системе наоборот: vacaciones cotizable
(оплачиваемый отпуск в базе взносов) — да, а bono de vacaciones /
prima (премия к отпуску) в TSS не идёт; комиссии — идут.

Просим подтвердить правильную классификацию для APS:
что именно из «prima / vacaciones» должно быть в AFP/SFS.

C) INFOTEP 0,5 % с bonificación (взнос на профобучение с бонуса,
   сторона сотрудника)

В Excel нет строки INFOTEP сотрудника с бонуса.
В системе при bonificación удерживается 0,5 % (Ley 116-80) —
например Mercedes, апрель: бонус 160 000 → RD$800;
из‑за этого её нетто в системе ниже Вашего примерно на эту сумму
(аналогично меньшие суммы у Kenia в апреле и июле).

Просим подтвердить: этот 0,5 % у сотрудника с bonificación
нужно удерживать в номине APS?

D) Kenia, январь — нетто

Начисления, AFP (пенсионный), SFS (медстраховка), ISR (подоходный)
и займ PRE в деталях совпали, но итоговое net_paid в Excel
на RD$500 выше — похоже, в нетто января не вычтен PRE 500
(две квоты займа). Проверьте, пожалуйста, формулу нетто за январь.

────────────────────────────────
3. Открытый вопрос: «otros ingresos fijos» (прочие фиксированные доходы)
────────────────────────────────

У Alicia Paulino, Mercedes Romero и Kenia Pacheco в файле каждый
период одна и та же сумма «otros» (16 500 / 25 000 / 10 000 в месяц;
у Francis при выходе — пропорционально, как оклад).

В Excel эти суммы:
• входят в доход и в базу ISR (подоходный);
• не входят в базу AFP/SFS (пенсионный / медстраховка TSS).

Это выглядит внутренне противоречиво, если по смыслу это постоянная
часть оплаты труда. Если же это именно переменный incentivo /
возмещение — тогда логика «в ISR, вне TSS» может быть верной,
но нам нужно Ваше подтверждение как автора расчёта.

Вопросы:

1) «Otros ingresos fijos» — это фиксированная часть компенсации
   по договорённости или переменный incentivo, который за эти
   8 месяцев просто вышел ровным?

2) Исключение из AFP/SFS в Excel — осознанное правило или упрощение
   файла?

3) Как считать дальше в номине APS?
   Вариант А — ordinary salary (обычная зарплата): в TSS
   (AFP/SFS — пенсионный / медстраховка) и в ISR (подоходный).
   Вариант Б — incentivo вне cotización: в ISR, но не в TSS.

4) Если верный вариант А: правим только будущие периоды или
   нужно пересчитать уже январь–август 2026?

────────────────────────────────
4. Просьба
────────────────────────────────

Ответьте, пожалуйста, коротко по пунктам 2A–2D и 3 (1–4) —
достаточно «да/нет» + одна фраза пояснения.
От этого зависит, какие базы мы зафиксируем как эталон для APS
и нужно ли ретро за янв–авг.

С уважением,
Evgeniy
```

---

## Español (República Dominicana)

**Asunto:** APS 2026 — conciliación del Excel (ene–ago) y algunas aclaraciones

```text
Alicia, buenos días.

Conciliamos su Excel *Relación Salarios APS 2026* de enero–agosto 2026
con el cálculo de nómina en nuestro sistema (mismos conceptos: sueldo,
otros ingresos fijos, comisiones, bonos, prima vacacional —
prima de vacaciones, préstamos, ARS — seguro médico privado).

Buena noticia: en devengos (bruto — total antes de retenciones)
coincidimos prácticamente al centavo. Las tasas AFP 2,87 %
(pensión / vejez) / SFS 3,04 % (seguro familiar de salud TSS)
y la escala ISR 2026 (impuesto sobre la renta) del archivo están
correctas. Las diferencias están casi todas en las bases de
retención y en un par de puntos aritméticos. Abajo — lo que
encontramos y lo que necesitamos que nos confirme, para llevar
la nómina de forma uniforme y sin sorpresas frente a TSS
(seguridad social) / DGII (impuestos).

────────────────────────────────
1. Lo que coincidió
────────────────────────────────

• Sueldos, «otros ingresos fijos», comisiones (Incentivo Cierre),
  bonificación (bono), prima vacacional de Kenia — los montos
  del sistema y del Excel coinciden.
• Francis Bido, marzo (salida): tras la revisión, el ISR
  (impuesto sobre la renta) del mes = 0 y el neto 25 669 —
  igual que en su Excel. En ese mes no hay diferencia.
• Manuel (abril) y Marvelis (junio) en el sueldo de ingreso
  también coinciden con sus montos 18 666,67 y 7 200.

────────────────────────────────
2. Donde, a nuestro criterio, el Excel conviene corregir / aclarar
────────────────────────────────

A) Base TSS (seguridad social: AFP — pensión, SFS — seguro de salud)
   — comisiones

En el Excel, AFP/SFS se calculan casi siempre solo sobre el sueldo.
Las comisiones (Incentivo Cierre) no entran en la base TSS.

En el sistema, las comisiones sí entran en la base cotizable
junto con el sueldo (salario ordinario + comisiones). Por eso,
ene–ago, AFP del empleado en el sistema es mayor en unos RD$4 060
y SFS en unos RD$4 300 (sobre todo Kenia; el pico es junio con
comisiones de 57 190).

¿Puede confirmar: las comisiones de APS deben entrar en la base
AFP/SFS? Si sí — en el Excel la base quedó baja; si no — indíquenos
el criterio para excluirlas (para dejar la regla documentada).

B) Kenia, junio — prima vacacional en la base TSS

En el Excel, en la base TSS de junio de Kenia entró la prima
vacacional (~3 500) y no las comisiones. En el sistema es al revés:
vacaciones cotizables (vacaciones en base de aportes) sí; el bono /
prima de vacaciones no va a TSS; las comisiones sí.

¿Puede confirmar la clasificación correcta para APS: qué parte de
«prima / vacaciones» debe ir en AFP/SFS?

C) INFOTEP 0,5 % sobre bonificación (aporte de capacitación
   profesional sobre el bono, lado empleado)

En el Excel no aparece la línea de INFOTEP del empleado sobre el bono.
En el sistema, con bonificación se retiene 0,5 % (Ley 116-80) —
ej. Mercedes, abril: bono 160 000 → RD$800; por eso su neto en el
sistema queda menor que el suyo en esa suma (montos menores en Kenia,
abril y julio).

¿Confirmamos que ese 0,5 % del empleado sobre bonificación debe
retenerse en la nómina APS?

D) Kenia, enero — neto

Los conceptos, AFP (pensión), SFS (seguro de salud), ISR
(impuesto sobre la renta) y el préstamo PRE coinciden en detalle,
pero el net_paid de enero en el Excel queda RD$500 más alto: parece
que el neto de enero no restó el PRE 500 (dos cuotas del préstamo).
¿Puede revisar la fórmula del neto de enero?

────────────────────────────────
3. Punto abierto: «otros ingresos fijos»
────────────────────────────────

En Alicia Paulino, Mercedes Romero y Kenia Pacheco el archivo trae
cada período el mismo monto de «otros» (16 500 / 25 000 / 10 000 al mes;
en la salida de Francis se prorrateó como el sueldo).

En el Excel esos montos:
• sí entran en el ingreso y en la base de ISR (impuesto sobre la renta);
• no entran en la base de AFP/SFS (pensión / seguro de salud TSS).

Eso resulta contradictorio si, por su naturaleza, son parte fija de
la remuneración. Si en cambio son un incentivo variable / reembolso,
la lógica «en ISR, fuera de TSS» puede ser correcta — pero necesitamos
su confirmación como autora del cálculo.

Preguntas:

1) ¿Los «otros ingresos fijos» son parte fija de la compensación
   acordada, o un incentivo variable que simplemente resultó igual
   en esos 8 meses?

2) ¿La exclusión de AFP/SFS en el Excel fue una regla consciente
   o una simplificación del archivo?

3) ¿Cómo deben calcularse de aquí en adelante en la nómina APS?
   Opción A — salario ordinario: en TSS (AFP/SFS — pensión / salud)
   y en ISR (impuesto sobre la renta).
   Opción B — incentivo fuera de cotización: en ISR, pero no en TSS.

4) Si la opción correcta es la A: ¿corregimos solo períodos futuros
   o también hay que recalcular enero–agosto 2026?

────────────────────────────────
4. Solicitud
────────────────────────────────

Por favor responda brevemente a los puntos 2A–2D y 3 (1–4):
basta con «sí/no» + una frase de contexto.
De eso depende qué bases dejamos como referencia para APS
y si hace falta retro de ene–ago.

Atentamente,
Evgeniy
```

---

## Заметки себе (не в письмо)

- Не упоминать Codeando / Victor / «баг модуля» — только факты сверки и вопросы.
- Francis март: у Alicia было верно; формулировка в письме нейтральная («после проверки совпали»).
- По ISR «месяц × 12» при разовом bono Mercedes апрель с системой совпал — **не** атакуем этот пункт в этом письме (слабая позиция).
- Цифры YTD TSS: AFP +4 059.89 / SFS +4 300.38 — округлили до «примерно 4 060 / 4 300».
- Созвон не предлагаем.
- После её ответа: решить Finding A и при необходимости отдельное письмо про ретро / counsel.
