# API Facturación Electrónica - República Dominicana
## Codeando SRL ECF API

**URL Base:** `https://api.codeando.cloud`

Esta documentación describe los 3 endpoints principales de la API basándose en el código real del módulo `l10n_do_ecf`.

---

## Tabla de Contenidos

1. [Autenticación](#autenticación)
2. [Endpoints](#endpoints)
   - [PUT /api/v1/empresas - Registro de Empresa](#1-registro-de-empresa)
   - [GET /a/api/v1/users - Validar Token](#2-validar-token)
   - [POST /api/v1/dgii - Enviar Factura](#3-enviar-factura-a-dgii)
3. [Tipos de Documentos](#tipos-de-documentos-ecf)
4. [Estructuras de Datos](#estructuras-de-datos-por-tipo-de-documento)
5. [Códigos de Respuesta](#códigos-de-respuesta)

---

## Autenticación

La API utiliza dos tipos de autenticación:

| Tipo | Uso | Header |
|------|-----|--------|
| **AuthorizationCode** | Registro inicial de empresa | `AuthorizationCode: TU_CODIGO` |
| **Bearer Token** | Todas las operaciones posteriores | `Authorization: Bearer TOKEN` |

El **AuthorizationCode** es proporcionado por Codeando SRL al contratar el servicio.  
El **Bearer Token** se obtiene en la respuesta del endpoint de registro.

---

## Endpoints

### 1. Registro de Empresa

Registra una empresa en el sistema ECF y obtiene el token de acceso.

**Método:** `PUT`  
**Endpoint:** `/api/v1/empresas`  
**Autenticación:** Header `AuthorizationCode`  
**Content-Type:** `multipart/form-data`

#### Request

**Headers:**
```http
AuthorizationCode: TU_CODIGO_AUTORIZACION
```

**Body (multipart/form-data):**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `archivo_p12` | **File** | Certificado digital P12 de la DGII |
| `data` | **Text** | JSON serializado con los datos de la empresa |

**Estructura del JSON en `data`:**

```json
{
  "data": {
    "rnc": "131793916",
    "razon_social": "MI EMPRESA SRL",
    "nombre_comercial": "MI EMPRESA",
    "direccion": "Calle Principal #123",
    "municipio": "010101",
    "provincia": "010000",
    "telefono": "8091234567",
    "email": "contacto@miempresa.com",
    "p12_pss": "contraseña_del_certificado_p12",
    "entorno": "prueba",
    "url_dir_service": "https://miodoo.com/facturas"
  }
}
```

> **IMPORTANTE:** El JSON debe ser un **string serializado en UNA SOLA LÍNEA** (sin saltos de línea).

**Campos del objeto data:**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `rnc` | string | Sí | RNC de la empresa (9 dígitos) |
| `razon_social` | string | Sí | Razón social registrada |
| `nombre_comercial` | string | Sí | Nombre comercial |
| `direccion` | string | Sí | Dirección completa |
| `municipio` | string | Sí | Código municipio ("010101") |
| `provincia` | string | Sí | Código provincia ("010000") |
| `telefono` | string | Sí | Teléfono de contacto |
| `email` | string | Sí | Email de contacto |
| `p12_pss` | string | Sí | Contraseña del archivo P12 |
| `entorno` | string | Sí | "prueba", "certificacion" o "produccion" |
| `url_dir_service` | string | No* | URL del sistema (*opcional solo en "prueba") |

#### Ejemplos

**cURL:**
```bash
curl -X PUT https://api.codeando.cloud/api/v1/empresas \
  -H "AuthorizationCode: TU_CODIGO_AUTORIZACION" \
  -F 'archivo_p12=@/ruta/al/certificado.p12' \
  -F 'data={"data":{"rnc":"131793916","razon_social":"MI EMPRESA SRL","nombre_comercial":"MI EMPRESA","direccion":"Calle Principal #123","municipio":"010101","provincia":"010000","telefono":"8091234567","email":"contacto@miempresa.com","p12_pss":"tu_contraseña","entorno":"prueba","url_dir_service":"https://miodoo.com"}}'
```

**Python:**
```python
import requests
import json

url = "https://api.codeando.cloud/api/v1/empresas"

headers = {
    "AuthorizationCode": "TU_CODIGO_AUTORIZACION"
}

data_empresa = {
    "data": {
        "rnc": "131793916",
        "razon_social": "MI EMPRESA SRL",
        "nombre_comercial": "MI EMPRESA",
        "direccion": "Calle Principal #123",
        "municipio": "010101",
        "provincia": "010000",
        "telefono": "8091234567",
        "email": "contacto@miempresa.com",
        "p12_pss": "tu_contraseña",
        "entorno": "prueba",
        "url_dir_service": "https://miodoo.com/facturas"
    }
}

with open('certificado.p12', 'rb') as cert_file:
    files = {
        'archivo_p12': ('certificate.p12', cert_file, 'application/x-pkcs12'),
        'data': (None, json.dumps(data_empresa), 'application/json')
    }
    
    response = requests.put(url, files=files, headers=headers, timeout=600)
    print(response.json())
```

#### Response

**Éxito (200 OK):**
```json
{
  "AuthorizationCode": true,
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
  "Mensaje": "Empresa registrada exitosamente"
}
```

> **GUARDAR:** El valor de `Authorization` es el **Bearer Token**. Lo necesitarás para todas las siguientes llamadas.

**Error - Código inválido:**
```json
{
  "AuthorizationCode": false,
  "Error": "Código de autorización inválido"
}
```

**Error - Datos faltantes:**
```json
{
  "AuthorizationCode": false,
  "Mensaje": "Faltan campos requeridos"
}
```

---

### 2. Validar Token

Valida que el token esté activo y obtiene información de los usuarios registrados.

**Método:** `GET`  
**Endpoint:** `/a/api/v1/users`  
**Autenticación:** Bearer Token

#### Request

**Headers:**
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

> **Nota:** El header `token` lleva el mismo valor que va después de "Bearer " en `Authorization`.

#### Ejemplos

**cURL:**
```bash
curl -X GET https://api.codeando.cloud/a/api/v1/users \
  -H "Authorization: Bearer TU_TOKEN_AQUI" \
  -H "Content-Type: application/json" \
  -H "token: TU_TOKEN_AQUI"
```

**Python:**
```python
import requests

url = "https://api.codeando.cloud/a/api/v1/users"
token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

headers = {
    "Authorization": f"Bearer {token}",
    "Content-Type": "application/json",
    "token": token
}

response = requests.get(url, headers=headers, timeout=600)
print(response.json())
```

#### Response

**Éxito (200 OK):**
```json
{
  "estado": "aceptado",
  "usuarios": [
    [
      1,
      "MI EMPRESA SRL",
      "131793916",
      "contacto@miempresa.com",
      "8091234567",
      "Calle Principal #123",
      "010101",
      "010000",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "...",
      "prueba"
    ]
  ]
}
```

**Índices importantes del array de usuario:**
- `[0]`: ID del usuario
- `[1]`: Nombre/Razón social de la empresa
- `[2]`: RNC de la empresa
- `[19]`: Ambiente (prueba/certificacion/produccion)

---

### 3. Enviar Factura a DGII

Envía un comprobante fiscal electrónico a la DGII para su validación.

**Método:** `POST`  
**Endpoint:** `/api/v1/dgii`  
**Autenticación:** Bearer Token  
**Content-Type:** `application/json`

#### Request

**Headers:**
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Body:**

El body varía según el tipo de documento ECF. Ver sección [Estructuras de Datos](#estructuras-de-datos-por-tipo-de-documento).

**Estructura general (todos los tipos):**
```json
{
  "iddoc": { /* Datos del comprobante */ },
  "comprador": { /* Datos del cliente */ },
  "totales": { /* Totales de la factura */ },
  "datos_adicionales": { /* Info adicional */ },
  "items": [ /* Líneas de la factura */ ]
}
```

**Campos adicionales según tipo:**
- **E31, E32, E41-E47** (facturas): Pueden incluir `otramoneda` si la moneda no es DOP
- **E33, E34** (notas de crédito/débito): Requieren `informacion_referencia`

#### Ejemplos

**Python - Factura E31:**
```python
import requests

url = "https://api.codeando.cloud/api/v1/dgii"
token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

headers = {
    "Authorization": f"Bearer {token}",
    "Content-Type": "application/json",
    "token": token
}

datos_factura = {
    "iddoc": {
        "encf": "E310000000001",
        "fecha": "2025-01-13",
        "tipoeingresos": "01",
        "tipoingresos": "01",
        "tablaformapagoreg606": "01",
        "indicadormontogravadonotificado": 0,
        "indicadormontonotificado": 0
    },
    "comprador": {
        "rnccedula": "131793916",
        "razonsocialonombrecomprador": "CLIENTE SRL",
        "correocomprador": "cliente@correo.com"
    },
    "totales": {
        "montogravadomonto_total": 1000.00,
        "itbis1monto_total": 180.00,
        "montogravadomonto_total_incluye_itbis": 1180.00
    },
    "datos_adicionales": {
        "fecha_pago": "2025-01-13",
        "tipo_pago": "Contado",
        "monto_total_pago": 1180.00
    },
    "items": [
        {
            "numerosecuencialineaitem": 1,
            "cantidaditem": 1,
            "nombreitem": "PRODUCTO O SERVICIO",
            "indicadoragentedefactretencion": 0,
            "indicadorbiengrabadoitbis_proporcional": 0,
            "indicadorbiengrabadoitbis": 1,
            "indicadorbiengrabadoisc": 0,
            "indicadorbiengrabadootroimpuesto": 0,
            "preciounitarioitem": 1000.00,
            "descuentoitem": 0.00,
            "recargoitem": 0.00,
            "montogravadototalitem": 1000.00,
            "valoritem_item_total": 1180.00,
            "tasaimpuesto": 18,
            "montoimpuesto": 180.00
        }
    ]
}

response = requests.post(url, json=datos_factura, headers=headers, timeout=600)
print(response.json())
```

#### Response

**Aceptado (200 OK):**
```json
{
  "estado": "aceptado",
  "mensajes": [
    {
      "valor": "Comprobante aceptado por la DGII y enviado al contribuyente."
    }
  ],
  "secuenciautilizada": true,
  "url": "https://dgii.gov.do/ecf/consulta/E310000000001",
  "codigoseguridad": "ABC123XYZ",
  "fechahorafirma": "2025-01-13T14:30:00",
  "xml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><eCF>...</eCF>"
}
```

**Aceptado Condicional (200 OK):**
```json
{
  "estado": "aceptado condicional",
  "mensajes": [
    {
      "codigo": "WARN001",
      "valor": "NCF aceptado con observaciones menores que deben corregirse"
    }
  ],
  "secuenciautilizada": true,
  "url": "https://dgii.gov.do/ecf/consulta/E310000000001",
  "codigoseguridad": "ABC123XYZ",
  "fechahorafirma": "2025-01-13T14:30:00",
  "xml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><eCF>...</eCF>"
}
```

**Rechazado (200 OK):**
```json
{
  "estado": "rechazado",
  "mensajes": [
    {
      "codigo": "ERROR001",
      "valor": "RNC del comprador no existe en la base de datos de la DGII"
    }
  ],
  "secuenciautilizada": false,
  "error": "Comprobante rechazado por validaciones"
}
```

> **IMPORTANTE - secuenciautilizada:**
> - `false`: La secuencia NO fue consumida. Puedes corregir y reenviar con el mismo número.
> - `true`: La secuencia YA fue consumida. Debes generar una nueva factura con otra secuencia.

---

## Tipos de Documentos ECF

| Código | Nombre | Descripción |
|--------|--------|-------------|
| **E31** | Factura de Crédito Fiscal | Para contribuyentes con derecho a crédito fiscal (RNC) |
| **E32** | Factura de Consumo | Para clientes finales (cédula o sin documento) |
| **E33** | Nota de Débito | Aumenta el monto de una factura existente |
| **E34** | Nota de Crédito | Disminuye o anula una factura existente |
| **E41** | Compras | Comprobante de compras |
| **E43** | Gastos Menores | Para gastos menores sin NCF |
| **E44** | Regímenes Especiales | Regímenes especiales de tributación |
| **E45** | Gubernamental | Comprobantes gubernamentales |
| **E46** | Exportaciones | Facturas de exportación |
| **E47** | Pagos al Exterior | Comprobantes de pagos al exterior |

---

## Estructuras de Datos por Tipo de Documento

### Estructura Común (Todos los Tipos)

Todos los documentos ECF comparten estos 5 bloques principales:

#### 1. `iddoc` - Identificación del Documento

```json
{
  "encf": "E310000000001",
  "fecha": "2025-01-13",
  "tipoeingresos": "01",
  "tipoingresos": "01",
  "tablaformapagoreg606": "01",
  "indicadormontogravadonotificado": 0,
  "indicadormontonotificado": 0
}
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `encf` | string | Número de e-CF secuencial |
| `fecha` | string | Fecha emisión (formato: YYYY-MM-DD) |
| `tipoeingresos` | string | Tipo de ingresos ("01"-"07") |
| `tipoingresos` | string | Categoría de ingresos |
| `tablaformapagoreg606` | string | Forma de pago para reporte 606 |
| `indicadormontogravadonotificado` | int | 0 o 1 |
| `indicadormontonotificado` | int | 0 o 1 |

#### 2. `comprador` - Datos del Cliente

```json
{
  "rnccedula": "131793916",
  "razonsocialonombrecomprador": "NOMBRE CLIENTE",
  "correocomprador": "cliente@correo.com"
}
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `rnccedula` | string | RNC (9 dígitos) o Cédula (11 dígitos) |
| `razonsocialonombrecomprador` | string | Nombre o razón social |
| `correocomprador` | string | Email del cliente |

#### 3. `totales` - Totales de la Factura

**Para facturas en DOP:**
```json
{
  "montogravadomonto_total": 1000.00,
  "itbis1monto_total": 180.00,
  "montogravadomonto_total_incluye_itbis": 1180.00,
  "montoexentosubtotal": 0.00,
  "montodescuento": 0.00,
  "montorecargo": 0.00
}
```

**Para facturas en moneda extranjera:** Además del bloque `totales`, debe incluirse `otramoneda`:

```json
{
  "otramoneda": {
    "tipootramoneda": "USD",
    "tasacambiootramoneda": 58.50,
    "montogravadomonto_total": 20.17,
    "itbis1monto_total": 3.63,
    "montogravadomonto_total_incluye_itbis": 23.80
  }
}
```

#### 4. `datos_adicionales` - Información Adicional

```json
{
  "fecha_pago": "2025-01-13",
  "tipo_pago": "Contado",
  "monto_total_pago": 1180.00
}
```

#### 5. `items` - Líneas de la Factura

```json
[
  {
    "numerosecuencialineaitem": 1,
    "cantidaditem": 10,
    "nombreitem": "PRODUCTO O SERVICIO",
    "indicadoragentedefactretencion": 0,
    "indicadorbiengrabadoitbis_proporcional": 0,
    "indicadorbiengrabadoitbis": 1,
    "indicadorbiengrabadoisc": 0,
    "indicadorbiengrabadootroimpuesto": 0,
    "preciounitarioitem": 100.00,
    "descuentoitem": 0.00,
    "recargoitem": 0.00,
    "montogravadototalitem": 1000.00,
    "valoritem_item_total": 1180.00,
    "tasaimpuesto": 18,
    "montoimpuesto": 180.00
  }
]
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `numerosecuencialineaitem` | int | Número de línea (1, 2, 3...) |
| `cantidaditem` | float | Cantidad |
| `nombreitem` | string | Descripción del producto/servicio |
| `indicadoragentedefactretencion` | int | 0 o 1 |
| `indicadorbiengrabadoitbis_proporcional` | int | 0 o 1 |
| `indicadorbiengrabadoitbis` | int | 1 si tiene ITBIS, 0 si no |
| `indicadorbiengrabadoisc` | int | 0 o 1 |
| `indicadorbiengrabadootroimpuesto` | int | 0 o 1 |
| `preciounitarioitem` | float | Precio unitario sin impuestos |
| `descuentoitem` | float | Descuento aplicado |
| `recargoitem` | float | Recargo aplicado |
| `montogravadototalitem` | float | Monto gravado total de la línea |
| `valoritem_item_total` | float | Total de la línea con impuestos |
| `tasaimpuesto` | int | Tasa de ITBIS (0, 16, 18) |
| `montoimpuesto` | float | Monto del impuesto |

### Estructura Específica: Notas de Crédito/Débito (E33, E34)

Las notas de crédito y débito requieren un bloque adicional `informacion_referencia`:

```json
{
  "iddoc": { /* ... */ },
  "comprador": { /* ... */ },
  "totales": { /* ... */ },
  "datos_adicionales": { /* ... */ },
  "items": [ /* ... */ ],
  "informacion_referencia": {
    "noreferenciaencf": "E310000000001",
    "fechafacturamodifica": "2025-01-10",
    "razonmodificacion": "03",
    "descripcionrazon": "Devolución de mercancía"
  }
}
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `noreferenciaencf` | string | NCF de la factura original |
| `fechafacturamodifica` | string | Fecha de la factura original (YYYY-MM-DD) |
| `razonmodificacion` | string | Código de razón ("01"-"06") |
| `descripcionrazon` | string | Descripción de la modificación |

**Códigos de razonmodificacion:**
- "01": Anulación
- "02": Corrección de datos
- "03": Devolución de mercancía
- "04": Descuento o bonificación
- "05": Intereses por mora
- "06": Otros

---

## Códigos de Respuesta

### Estados de Comprobantes

| Estado | Descripción | Acción |
|--------|-------------|--------|
| `aceptado` | Comprobante aceptado sin observaciones | La factura es válida |
| `aceptado condicional` | Aceptado con observaciones menores | Revisar mensajes y corregir en futuras facturas |
| `rechazado` | Comprobante rechazado | Verificar `secuenciautilizada` |

### Códigos HTTP

| Código | Significado |
|--------|-------------|
| 200 | Respuesta exitosa (revisar campo `estado`) |
| 400 | Request mal formado |
| 401 | Token inválido o expirado |
| 403 | Sin permisos |
| 500 | Error interno del servidor |

### Errores Comunes

| Error | Causa | Solución |
|-------|-------|----------|
| "Código de autorización inválido" | AuthorizationCode incorrecto | Verificar con Codeando SRL |
| "Token inválido" | Token expirado o incorrecto | Obtener nuevo token con PUT /empresas |
| "RNC no existe" | RNC del comprador no está en DGII | Verificar RNC en dgii.gov.do |
| "Secuencia duplicada" | e-CF ya fue enviado | Usar nueva secuencia |
| "Certificado P12 inválido" | Contraseña incorrecta o archivo corrupto | Verificar certificado y contraseña |

---

## Notas Finales

1. **Timeouts:** Se recomienda usar timeout de 600 segundos (10 minutos) para las peticiones.
2. **Retry:** En caso de error de conexión, esperar 5-10 segundos antes de reintentar.
3. **Logs:** Guardar todos los requests y responses para auditoría.
4. **Testing:** Usar ambiente "prueba" para pruebas antes de pasar a producción.
5. **Secuencias:** Las secuencias ECF son consecutivas y NO se pueden reutilizar si fueron aceptadas o aceptadas condicionales.

---

**Última actualización:** 2025-01-13  
**Basado en:** Código real del módulo `l10n_do_ecf` de Odoo 18.0
