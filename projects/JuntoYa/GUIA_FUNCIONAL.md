# Guía funcional — JuntoYa desde Odoo

Esta guía explica cómo opera la plataforma desde el punto de vista del administrador en Odoo. Qué ves, qué configuras y qué pasa en la app cuando lo cambias.

---

## El modelo general

JuntoYa tiene dos lados:

- **Odoo** — es el cerebro. Aquí el admin configura todo, publica empleos, y ve las postulaciones.
- **La app web** (Next.js) — es lo que ve el trabajador en su teléfono. Consume todo desde Odoo.

Cada cambio que hagas en Odoo se refleja en la app automáticamente.

---

## Parte 1 — El menú JuntoYa en Odoo

Cuando instalas el módulo `genteya_base`, aparece un nuevo menú llamado **JuntoYa** en la barra de navegación superior de Odoo. Solo los administradores del sistema lo ven.

Tiene dos opciones:

```
JuntoYa
├── Configuración
└── Códigos OTP
```

---

## Parte 2 — Configuración

**Ruta:** JuntoYa → Configuración

Aquí controlas todo lo que la app le muestra y dice al trabajador durante el registro.

### Lo que ves al entrar

Una lista de configuraciones. Normalmente solo existe una: **"Configuración principal"**. La que está activa tiene una estrella y aparece marcada en verde.

**Solo una configuración puede estar activa a la vez.** La app siempre usa la activa.

### Para editar, abre la configuración. Tiene 4 pestañas:

---

### Pestaña 1 — Video

Aquí pones la URL del video de bienvenida para usuarios que no saben leer.

- Pega una URL de YouTube o Vimeo.
- Si lo dejas vacío, el paso del video se salta automáticamente en el registro.
- El video solo aparece cuando el trabajador responde "No sé leer" en el paso de alfabetismo.

**Ejemplo:** `https://youtube.com/watch?v=XXXXXXXXXXX`

---

### Pestaña 2 — Audio

Controla la voz que guía al trabajador en cada pantalla del registro.

**Idioma del audio** — elige entre:
- Español (República Dominicana) ← el predeterminado
- Español (España)
- Español (México)
- English (United States)

**Velocidad del audio** — número decimal. `0.9` es ligeramente más lento que normal. Recomendado para personas que no están acostumbradas a instrucciones por voz.

**Instrucciones por campo** — son los textos que la app lee en voz alta al trabajador cuando llega a cada pantalla:

| Campo | Cuándo se lee |
|-------|---------------|
| Instrucción: alfabetismo | Pantalla "¿sabes leer?" |
| Instrucción: teléfono | Cuando pide el número |
| Instrucción: PIN | Cuando pide crear el PIN |
| Instrucción: confirmar PIN | Cuando pide repetir el PIN |
| Instrucción: código OTP | Cuando pide el código SMS |
| Instrucción: términos | Cuando muestra los términos |

Puedes personalizar estos textos para que suenen más naturales en el habla dominicana.

---

### Pestaña 3 — Textos

**Título de bienvenida** — el título grande que ve el trabajador en la primera pantalla de la app.
Ejemplo: `"Bienvenido a JuntoYa"`

**Subtítulo de bienvenida** — la descripción debajo del título.
Ejemplo: `"Tu perfil laboral permanente. Trabaja, crece y accede a beneficios desde tu teléfono."`

**Términos y Condiciones** — editor de texto enriquecido (HTML). Lo que escribas aquí aparece en el paso de términos del registro. El trabajador debe aceptarlo antes de continuar.

---

### Pestaña 4 — OTP y SMS

**Expiración OTP (minutos)** — cuántos minutos tiene el trabajador para ingresar el código antes de que expire. Por defecto: 5 minutos.

**Longitud del OTP** — cuántos dígitos tiene el código. Por defecto: 6 dígitos.

**Activar Twilio** — aquí está el interruptor principal del envío de SMS:

- **Desactivado (modo desarrollo):** los códigos OTP NO se envían por SMS. En su lugar, el código aparece en el log del servidor Odoo y también en la respuesta JSON del API (campo `_dev_code`). Útil para probar sin gastar crédito Twilio.

- **Activado (modo producción):** el código se envía al teléfono del trabajador por SMS. Para esto necesitas llenar:
  - **Account SID** — lo encuentras en https://console.twilio.com
  - **Auth Token** — lo encuentras en el mismo Dashboard de Twilio
  - **Número de envío** — el número Twilio desde donde sale el SMS, en formato E.164. Ejemplo: `+18095550000`

> **Importante:** el número Twilio debe ser un número dominicano (+1 809/829/849) para que los operadores locales no lo filtren como spam.

### El botón "Activar para el sitio web"

Aparece en la parte superior del formulario cuando la configuración NO está activa. Al presionarlo, esa configuración se convierte en la activa y las otras se desactivan automáticamente. Los cambios llegan a la app en tiempo real (SSE).

---

## Parte 3 — Códigos OTP

**Ruta:** JuntoYa → Códigos OTP

Esta pantalla es solo de monitoreo. Muestra todos los códigos OTP que se han generado.

### Lo que ves

Una tabla con:

| Columna | Qué significa |
|---------|---------------|
| Teléfono | El número que pidió el código |
| Código | El código de 6 dígitos generado |
| Expira | Fecha y hora en que vence |
| Usado | Si ya fue verificado correctamente |
| Intentos fallidos | Cuántas veces ingresaron un código incorrecto (máximo 5 antes de bloquear) |
| Generado | Cuándo se creó |

**Los registros en rojo** son códigos vencidos. **Los en gris** son códigos ya usados.

### Para qué sirve esto

- **Soporte:** si un trabajador dice que no le llegó el código, puedes ver aquí si se generó y cuál fue.
- **Auditoría:** puedes ver si alguien está intentando muchos códigos incorrectos (intentos fallidos).
- **Debug:** en modo desarrollo, puedes ver el código directamente aquí en vez de buscar en los logs.

---

## Parte 4 — Empleos (módulo Reclutamiento de Odoo)

Los empleos que aparecen en la app NO vienen de JuntoYa — vienen del módulo estándar de **Reclutamiento** de Odoo (`hr_recruitment`). JuntoYa solo los lee y los expone vía API.

### Cómo crear un empleo que aparezca en la app

**Ruta:** Reclutamiento → Configuración → Puestos de trabajo

Presiona **Nuevo** y llena:

- **Nombre del puesto** ← este es el título que aparece en la tarjeta de empleo en la app
- **Vacantes esperadas** ← aparece como "X vacantes disponibles" en la tarjeta
- **Departamento** ← aparece como etiqueta verde en la tarjeta (opcional)
- **Empresa** ← aparece con icono 🏢 en la tarjeta (opcional)
- **Descripción del trabajo** ← se muestra en la página de detalle del empleo

El empleo aparece en la app automáticamente cuando está **activo**. Si lo archivas en Odoo, desaparece de la app.

> Solo aparecen empleos con `active = True`. Odoo los archiva automáticamente cuando cierras el proceso de reclutamiento.

---

## Parte 5 — Postulaciones

Cuando un trabajador se postula desde la app, Odoo crea una **Solicitud de empleo** (`hr.applicant`) vinculada al puesto.

### Dónde verlas

**Ruta:** Reclutamiento → Todas las solicitudes

Puedes verlas en vista Kanban (tablero por etapas) o en lista.

### Qué viene de la app

Cada postulación trae:
- Nombre del solicitante
- Correo electrónico
- Teléfono
- Puesto al que aplicó
- Mensaje opcional del candidato
- El `partner_id` del trabajador registrado (si estaba logueado al aplicar)

### Etapas del proceso

Las etapas son las del flujo estándar de reclutamiento de Odoo:
- **Nueva** — recién llegó
- **En proceso** — la app lo muestra como "En proceso"
- **Contratado** — la app lo muestra como "Contratado" 🎉
- **No seleccionado / Archivada** — la app lo muestra como tal

> El trabajador ve el estado actual de su postulación en tiempo real en su portal (`/portal/aplicaciones`). Cada vez que mueves una solicitud de etapa en Odoo, el trabajador lo ve actualizado la próxima vez que abre la app.

---

## Parte 6 — Usuarios registrados

Cuando un trabajador completa el registro en la app, Odoo crea automáticamente:

1. **Un contacto** (`res.partner`) — con su teléfono, correo (si lo dio), y el campo "No sabe leer" marcado si aplica.
2. **Un usuario portal** (`res.users`) — con login = teléfono y contraseña = PIN. Pertenece al grupo **Portal**.

### Dónde verlos

- **Contacto:** Contactos → buscar por número de teléfono
- **Usuario:** Ajustes → Usuarios y Empresas → Usuarios → filtrar por "Usuario portal"

### El campo "No sabe leer"

En la ficha del contacto, verás el campo personalizado `x_is_illiterate` (aparece como "No sabe leer"). Está marcado si el trabajador indicó que no sabe leer durante el registro. Esto puede usarse para filtrar o segmentar en futuros procesos.

---

## Parte 7 — Flujo completo desde los dos lados

Para que quede claro cómo se conecta todo:

```
ODOO (admin)                              APP (trabajador)
────────────────────────────────────────────────────────
1. Admin crea empleo en Reclutamiento  →  Aparece en /empleos
2. Admin configura textos/audio        →  Los ve en el wizard de registro
3. Trabajador se registra en la app    →  Odoo crea contacto + usuario portal
4. Admin activa Twilio                 →  OTP llega por SMS real
5. Trabajador se postula               →  Odoo crea hr.applicant en "Nueva"
6. Admin mueve a "En proceso"          →  Trabajador ve "En proceso" en su portal
7. Admin mueve a "Contratado"          →  Trabajador ve "Contratado" en su portal
```

---

## Resumen rápido — qué hace cada quién

| Tarea | Dónde |
|-------|-------|
| Publicar un empleo | Reclutamiento → Puestos de trabajo |
| Cambiar el texto de bienvenida | JuntoYa → Configuración → Textos |
| Cambiar las instrucciones de audio | JuntoYa → Configuración → Audio |
| Activar SMS real (Twilio) | JuntoYa → Configuración → OTP y SMS |
| Ver códigos OTP generados | JuntoYa → Códigos OTP |
| Ver postulaciones recibidas | Reclutamiento → Todas las solicitudes |
| Mover candidato a "Contratado" | Reclutamiento → tablero Kanban |
| Ver trabajadores registrados | Contactos (buscar por teléfono) |
| Cambiar etapa del candidato | Reclutamiento → arrastrar tarjeta |
