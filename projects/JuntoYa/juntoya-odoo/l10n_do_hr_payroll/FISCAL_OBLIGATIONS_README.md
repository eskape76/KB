# Gestión de Obligaciones Fiscales de Nómina - República Dominicana

## 📋 Descripción

Este módulo implementa un sistema de **consolidación de obligaciones fiscales** para el módulo de nómina dominicano (`l10n_do_hr_payroll`), alineado con la normativa fiscal de República Dominicana.

### ⚠️ Importante

**Este módulo NO modifica:**
- ❌ El cálculo de salarios
- ❌ Los días trabajados
- ❌ Los recibos de nómina
- ❌ Los contratos o calendarios laborales
- ❌ La contabilidad base de la nómina

**Este módulo SÍ gestiona:**
- ✅ La consolidación de retenciones por institución y período
- ✅ Las fechas de vencimiento según normativa RD
- ✅ El control de pagos consolidados
- ✅ La trazabilidad de obligaciones fiscales

---

## 🎯 Problema que Resuelve

### Situación Anterior
Cuando se contabilizaba la nómina, el sistema generaba múltiples líneas contables de retención para:
- TSS (Seguridad Social)
- INFOTEP (Formación Técnica)
- DGII (IR-3 - Impuesto sobre la Renta)

Esto provocaba:
1. **Múltiples pagos** a una misma institución por el mismo período
2. **Desorden operativo** al gestionar retenciones
3. **No cumplía** con la práctica fiscal dominicana de pago consolidado

### Solución Implementada
El sistema ahora:
1. **Calcula y contabiliza** la nómina normalmente
2. **Consolida automáticamente** las retenciones por institución y período
3. **Calcula fechas de vencimiento** según normativa RD
4. **Controla que solo se pague** el total consolidado por institución
5. **Mantiene trazabilidad** completa de cada obligación

---

## 🔄 Flujo de Trabajo

### 1. Procesamiento de Nómina (Sin Cambios)
```
┌─────────────────┐
│  Crear Nómina   │
│  (Manual/Batch) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Calcular Nómina │ ← NO modificado
│  (Salarios,     │
│   Retenciones)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirmar      │
│  Nómina (Done)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Contabilizar   │ ← Genera asiento contable normal
│  (action_       │
│   accounting_   │
│   done)         │
└────────┬────────┘
         │
         ▼
```

### 2. Generación Automática de Obligaciones Fiscales (NUEVO)
```
┌─────────────────┐
│ Nómina          │
│ Contabilizada   │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│ Sistema Consolida Automáticamente│
│ - Agrupa por Institución         │
│ - Agrupa por Período              │
│ - Calcula Fecha de Vencimiento   │
│ - Vincula Líneas Contables       │
└────────┬─────────────────────────┘
         │
         ▼
┌──────────────────────────────────┐
│ Se Crean Obligaciones Fiscales:  │
│                                  │
│ ┌────────────────────────────┐  │
│ │ TSS                        │  │
│ │ Período: 01/01-15/01/2026  │  │
│ │ Monto: $125,000.00         │  │
│ │ Vence: 03/02/2026          │  │
│ └────────────────────────────┘  │
│                                  │
│ ┌────────────────────────────┐  │
│ │ INFOTEP                    │  │
│ │ Período: 01/01-15/01/2026  │  │
│ │ Monto: $18,500.00          │  │
│ │ Vence: 03/02/2026          │  │
│ └────────────────────────────┘  │
│                                  │
│ ┌────────────────────────────┐  │
│ │ DGII (IR-3)                │  │
│ │ Período: 01/01-15/01/2026  │  │
│ │ Monto: $45,200.00          │  │
│ │ Vence: 10/02/2026          │  │
│ └────────────────────────────┘  │
└──────────────────────────────────┘
```

### 3. Pago de Obligaciones Fiscales (NUEVO)
```
┌──────────────────┐
│ Obligación       │
│ Fiscal           │
│ (Confirmada)     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Registrar Pago   │ ← Un solo pago por institución
│ (Botón en Vista) │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Pago Consolidado │
│ - TSS: $125k     │
│ - INFOTEP: $18k  │
│ - DGII: $45k     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Obligación       │
│ Marcada como     │
│ "Pagada"         │
└──────────────────┘
```

---

## 📅 Fechas de Vencimiento (Normativa RD)

El sistema calcula automáticamente las fechas de vencimiento según la legislación dominicana:

| Institución | Fecha de Vencimiento | Ejemplo |
|-------------|---------------------|---------|
| **TSS** | 3 primeros días hábiles del mes siguiente | Nómina Ene → Vence 03 Feb |
| **INFOTEP** | 3 primeros días hábiles del mes siguiente | Nómina Ene → Vence 03 Feb |
| **DGII (IR-3)** | Día 10 del mes siguiente | Nómina Ene → Vence 10 Feb |

> **Nota:** El cálculo de días hábiles está simplificado. En producción, debe considerar días feriados dominicanos.

---

## 🔐 Seguridad y Permisos

### Grupos con Acceso

| Grupo | Lectura | Escritura | Crear | Eliminar |
|-------|---------|-----------|-------|----------|
| **Gerente de Nómina** | ✅ | ✅ | ✅ | ✅ |
| **Usuario de Nómina** | ✅ | ❌ | ❌ | ❌ |
| **Contador** | ✅ | ✅ | ✅ | ❌ |

### Estados de Obligación Fiscal

```
┌─────────┐     ┌───────────┐     ┌────────┐
│ Borrador│ ──→ │Confirmada │ ──→ │ Pagada │
└─────────┘     └───────────┘     └────────┘
     │                 │                │
     └─────────────────┴────────────────┘
                       ↓
                  ┌──────────┐
                  │Cancelada │
                  └──────────┘
```

---

## 📊 Menú y Navegación

### Ubicación en el Sistema

```
Nómina
├── Dashboard
├── Empleados
├── Nóminas
│   ├── Recibos de Nómina
│   ├── Lotes de Nómina
│   └── ...
└── Obligaciones Fiscales ← NUEVO
    └── Obligaciones Fiscales
        ├── Vista Lista
        ├── Vista Kanban
        ├── Vista Calendario
        ├── Vista Pivote
        └── Vista Gráfico
```

### Filtros Predefinidos

- ✅ **Confirmadas**: Obligaciones pendientes de pago
- ✅ **Mes Actual**: Del período actual
- ✅ **Vencidas**: Pasadas su fecha de vencimiento
- ✅ **Por Vencer (7 días)**: Próximas a vencer
- ✅ **TSS / INFOTEP / DGII**: Por tipo de institución

---

## 🔍 Trazabilidad

Cada obligación fiscal mantiene vínculos a:

1. **Recibos de Nómina** → Que originaron la obligación
2. **Líneas Contables** → Que componen el monto total
3. **Pagos** → Realizados para saldar la obligación
4. **Lotes de Nómina** → Batch que procesó las nóminas

### Ejemplo de Trazabilidad

```
Obligación Fiscal: TSS - Enero 2026
├─ Monto Total: $125,000.00
├─ Estado: Pagada
├─ Vencimiento: 03/02/2026
│
├─ Recibos de Nómina (45)
│   ├── REC/2026/00123 - Juan Pérez
│   ├── REC/2026/00124 - María García
│   └── ...
│
├─ Líneas Contables (45)
│   ├── L001: Cuenta 2103 - $2,500
│   ├── L002: Cuenta 2103 - $3,200
│   └── ...
│
└─ Pagos (1)
    └── PAY/2026/00050 - $125,000.00 (03/02/2026)
```

---

## 🚀 Uso Práctico

### Para el Usuario de Nómina

1. **Procesa la nómina normalmente** (sin cambios)
2. **Confirma y contabiliza** la nómina
3. El sistema **genera automáticamente** las obligaciones fiscales
4. **Revisa** las obligaciones en el menú "Obligaciones Fiscales"

### Para el Contador

1. **Accede** a "Nómina → Obligaciones Fiscales"
2. **Filtra** por "Confirmadas" para ver pendientes de pago
3. **Verifica** montos y fechas de vencimiento
4. **Registra el pago** desde el botón "Registrar Pago"
5. El sistema **marca como pagada** automáticamente

### Para Reportes

1. **Vista Pivote**: Análisis por institución/mes/año
2. **Vista Gráfico**: Tendencias de obligaciones fiscales
3. **Vista Calendario**: Fechas de vencimiento visuales
4. **Exportar**: A Excel para análisis externo

---

## 🔧 Configuración Técnica

### Datos Predefinidos

El módulo incluye los partners de las instituciones:

```xml
<record id="tss" model="res.partner">
    <field name="name">TESORERIA DE LA SEGURIDAD SOCIAL</field>
    <field name="vat">401517078</field>
</record>

<record id="infotep" model="res.partner">
    <field name="name">INSTITUTO NACIONAL DE FORMACION TECNICO PROFESIONAL</field>
    <field name="vat">401051788</field>
</record>

<record id="dgii" model="res.partner">
    <field name="name">DIRECCION GENERAL DE IMPUESTOS INTERNOS</field>
    <field name="vat">401506254</field>
</record>
```

### Clasificación Automática

El sistema clasifica automáticamente las líneas contables por institución basándose en:

| Institución | Códigos de Cuenta | Palabras Clave |
|-------------|-------------------|----------------|
| **TSS** | `2103*` | TSS, SEGURIDAD SOCIAL |
| **INFOTEP** | `21021*` | INFOTEP |
| **DGII** | `2104*` | DGII, ISR |

---

## 📝 Notas Importantes

### ✅ Lo que SÍ hace este módulo:

1. Consolida retenciones por institución y período
2. Calcula fechas de vencimiento automáticas
3. Controla que se pague solo el consolidado
4. Mantiene trazabilidad completa
5. Genera reportes y análisis

### ❌ Lo que NO hace este módulo:

1. NO modifica cálculos de salarios
2. NO cambia días trabajados
3. NO recalcula nóminas cerradas
4. NO altera la contabilidad base
5. NO modifica contratos ni calendarios

### ⚙️ Configuración Recomendada

1. **Revisar partners** de TSS, INFOTEP y DGII están correctos
2. **Verificar códigos de cuenta** coinciden con tu plan contable
3. **Ajustar clasificación** si usas códigos de cuenta diferentes
4. **Implementar cálculo** de días hábiles considerando feriados RD

---

## 🐛 Solución de Problemas

### Problema: No se generan obligaciones fiscales

**Causa**: Nóminas no están contabilizadas
**Solución**: Confirma las nóminas con `action_accounting_done()`

### Problema: Montos no coinciden

**Causa**: Clasificación incorrecta de cuentas contables
**Solución**: Revisa los códigos de cuenta en `_get_institution_partner()`

### Problema: Fechas de vencimiento incorrectas

**Causa**: Cálculo de días hábiles simplificado
**Solución**: Implementa lógica de días hábiles con calendar.py de RD

---

## 📚 Referencias Normativas

- **Ley 87-01**: Sistema Dominicano de Seguridad Social
- **Ley 116-80**: INFOTEP
- **Código Tributario RD**: Plazos de declaración y pago

---

## 👥 Créditos

**Desarrollado por**: Codeando SRL  
**Basado en**: l10n_do_hr_payroll v18.0.1.0.0  
**Fecha**: Enero 2026  
**Licencia**: LGPL-3

---

## 📞 Soporte

Para soporte técnico o consultas:
- **Email**: soporte@codeando.com.do
- **Web**: https://www.codeando.cloud
- **Teléfono**: (809) XXX-XXXX

---

**¡Importante!**: Este módulo está diseñado específicamente para la normativa fiscal de República Dominicana. Su uso en otros países puede requerir adaptaciones significativas.
