# JuntoYa — Mano de obra de jornaleros

Gestiona al personal que cobra **por jornada** (día, hora o destajo) y no por
salario fijo: desde el ponche del reloj hasta el asiento contable y el volante
que recibe el trabajador.

Portado de `manguana_hr` (Odoo 18, Manguana Tropical) y desacoplado de los
módulos agrícolas de ese proyecto.

## Cómo se paga

```
ponches del reloj  →  jornadas  →  liquidación  →  asiento contable
                                        │              y/o recibo oficial
                                        └──────────→  volante de pago
```

1. **Jornada**: un día de trabajo de un grupo de gente, en un **centro de
   trabajo**, haciendo una **labor**. Cada línea es un trabajador con sus días,
   horas, kg o unidades. El monto sale de la tarifa del trabajador (o de la
   global) más el incentivo por día y las horas extra.
2. **Liquidación**: junta las jornadas del período de un trabajador, le suma
   bonos y le resta anticipos y deducciones. Al aprobarla se contabiliza y las
   jornadas quedan congeladas.
3. **Pago**: se registra y genera el asiento de salida de caja o banco.

La liquidación es la **única fuente de verdad del bruto**. Cuando se usa la
nómina oficial, el recibo (`hr.payslip`) recibe ese monto ya calculado en el
input `JOR_BRUTO` y solo le aplica encima la TSS y el neto; nunca vuelve a
multiplicar cantidades por tarifas.

## Maestros

| Modelo | Para qué |
|---|---|
| `juntoya.centro.trabajo` | Dónde se trabaja. Jerárquico: la unidad grande arriba (finca, planta, obra) y debajo las unidades donde se mide el costo. Cada una lleva su cuenta analítica; si no tiene, hereda la del padre. |
| `juntoya.labor` | Qué se hizo. Las marcadas con **Desglosar en el volante** salen como su propia línea en el comprobante del trabajador. |
| `juntoya.cuadrilla` | Grupo que se mueve junto y se carga junto a la jornada. |
| `juntoya.reloj.departamento` | Traduce el departamento que trae el reloj a un centro y una labor. Se arma solo en la primera importación. |
| `juntoya.jornalero.documento.tipo` | Qué documentos exige la empresa y cuáles son obligatorios. |

## Tipos de pago

| Tipo | Fórmula |
|---|---|
| Por día | `días × tarifa_día + incentivo` |
| Por hora | `horas × tarifa_hora + horas extra × tarifa × multiplicador + incentivo` |
| Destajo kg | `kg × tarifa_kg + incentivo` |
| Destajo unidad | `unidades × tarifa_unidad + incentivo` |
| Mixto | horas + destajo + incentivo |

El incentivo es `días × incentivo_día`. La tarifa del trabajador gana; si está
en 0 se usa la global de la configuración. Si se pactó en otra moneda, se
convierte a la de la compañía con la tasa del día: la contabilidad siempre va en
moneda base.

## Contabilidad

**Devengo** (al aprobar la liquidación):

```
DR  Costo M.O. directa      por centro de costo de cada jornada
    CR  Anticipos a empleados          los anticipos que se cruzan
    CR  Otras deducciones              préstamos y descuentos
    CR  Nómina por pagar               el neto, por tercero
```

**Pago** (al registrarlo): `DR Nómina por pagar / CR Caja-Banco`.

Con **Contabilizar vía nómina oficial** activado, el devengo NO sale de acá: lo
genera el recibo de nómina, y el débito del bruto se reparte entre los mismos
centros de costo.

Las cuentas se cargan en **Jornaleros → Configuración** (o en Ajustes →
Contabilidad, es la misma configuración) y bajan a las reglas salariales con el
botón *Sincronizar cuentas de las reglas*. Las reglas no traen cuentas cableadas
a propósito: cada empresa tiene su plan.

## Regalía pascual

Un doceavo del salario ordinario devengado en el año (art. 219 del Código de
Trabajo), pagadero a más tardar el 20 de diciembre, exento de TSS e ISR. Qué
entra en la base —incentivo, horas extra, bonos— son banderas en la
configuración, porque es decisión del contador.

## Documentos

**Del trabajador**: cédula, contrato firmado, certificado médico y lo que la
empresa agregue, con archivo adjunto y control de vencimiento. Un cron diario
actualiza el estado; el trabajador aparece con la documentación incompleta
mientras le falte alguno obligatorio.

**Impresos**:

| Documento | Formato |
|---|---|
| Volante de pago | Sobre de 16 × 7 cm, impreso directo sobre el sobre |
| Volantes de pago | Hoja A4 con línea de corte |
| Recibo de liquidación | A4, con detalle de jornadas y firmas |
| Parte diario de jornada | A4, para que el supervisor firme el día |
| Volante de regalía | Sobre de 16 × 7 cm |

## Puesta en marcha

1. **Jornaleros → Configuración**: tarifas globales, incentivo, ciclo de pago
   (día de cierre y semanas por período) y las cuentas contables. Si el diario
   de nómina no existe todavía, el botón *Crear diario de nómina* lo crea.
2. **Maestros**: centros de trabajo con su cuenta analítica, labores y tipos de
   documento.
3. **Personal**: trabajadores con su tipo de pago y su tarifa. Los que van por
   nómina oficial necesitan contrato: el asistente *Contratos de jornaleros* les
   carga en lote la fecha de inicio, el salario y el tipo de estructura.
4. **Operación**: importar ponches → revisar y confirmar jornadas → generar
   liquidaciones del período → aprobar → pagar → imprimir volantes.

## Notas de la versión 19

* El contrato ya no es `hr.contract`: vive en la versión del empleado
  (`hr.version`). Estar contratado es tener `contract_date_start`.
* Los permisos se agrupan por **privilegio** (`res.groups.privilege`), no por
  categoría.
* En una base nueva el plan de cuentas se instala **después** de los módulos y
  arrasa con los diarios previos. Por eso el diario de nómina se crea al abrir
  la configuración y no solo en el instalador.
* La personalización de la forma de pago del recibo oficial se instala desde el
  hook con tolerancia a fallos: si la plantilla de `hr_payroll` cambia de
  estructura, se pierde esa mejora pero la instalación no se cae.

## Lo que quedó fuera del módulo de origen

* `manguana.finca` / `manguana.invernadero` → `juntoya.centro.trabajo`.
* `tipo_labor` (lista fija de labores agrícolas) → maestro `juntoya.labor`.
* `modulo_principal` (laboratorio/campo/empaque…) → `hr.department`, el nativo.
* Vínculos a siembra, lote de almácigo y corte: no aplican fuera del agro.
* `struct_formal` (nómina de administrativos): era código muerto; los
  administrativos van por la estructura de `l10n_do_hr_payroll`.
* Ajustes del reporte del lote de nómina específicos de aquel cliente.
