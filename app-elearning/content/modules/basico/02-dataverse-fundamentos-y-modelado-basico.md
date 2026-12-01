---
moduleId: 2
title: "Dataverse - Fundamentos y Modelado Básico"
level: "basico"
certification: "PL-900"
estimatedMinutes: 15
practiceMinutes: 120
slug: "dataverse-fundamentos-y-modelado-basico"
lastVerified: "2026-11"
---
*Lectura: unos 15 min · Práctica: unos 120 min con el ambiente listo; la primera vez puede ser el doble o el triple*

### 🎯 Objetivo
Modelar en Dataverse los datos de un proceso de negocio: tablas, columnas, relaciones, reglas y vistas.

Al terminar tendrás:
- Tu solución con tu propio prefijo (`sit_`), que usarás en todo el curso.
- La tabla `Solicitud TI` con sus columnas, relaciones, dos reglas de negocio y dos vistas.
- 10 solicitudes de prueba y tu primera exportación de la solución.

### 📖 Conceptos Clave
- **Tabla (Table):** donde guardas un tipo de dato, como una hoja de Excel con estructura fija. Las **Standard** ya vienen con Power Apps o Dynamics 365 (como `Contact`); las **Custom** las creas tú (como `Solicitud TI`). Antes de crear una, mira si ya existe una estándar que sirva. Una **Virtual table** muestra datos que viven fuera de Dataverse sin copiarlos.
- **Registro (Row)** y **columna (Column):** un registro es una fila (una solicitud concreta); una columna es cada dato que guardas de ella.
- **Tipos de columna:** **Text** (texto de una línea) y **Multiline Text** (texto largo), **Whole Number** (entero), **Currency** (moneda), **Date and Time** o **Date Only**, **Yes/No** (dos valores), **Choice** (elección: lista fija de la que se elige una opción) y **Lookup** (apunta a un registro de otra tabla).
- **Relación (Relationship):** cómo se conectan dos tablas. *One-to-Many* (1:N) y *Many-to-One* (N:1) son la misma relación vista desde cada lado: una `Categoría` tiene muchas `Solicitudes` y cada `Solicitud` apunta a una sola `Categoría`. El Lookup vive en el lado "muchos" (el lado N). *Many-to-Many* (N:N) es cuando los dos lados pueden tener muchos. Cuántos registros de un lado se unen con cuántos del otro es la **cardinalidad**.
- **Primary Name Column (columna principal):** el dato que identifica a cada registro ante las personas; es lo que se ve cuando otra tabla lo apunta con un Lookup.
- **Ownership:** *User or team* = cada registro tiene un dueño (sirve para "mis solicitudes"); *Organization* = el registro es de todos (sirve para catálogos).
- **Solution y Publisher:** la solución es la carpeta donde guardas lo que construyes para llevarlo a otro ambiente (*Unmanaged* la editas; *Managed* se instala en pruebas o producción y no se edita). El Publisher pone su prefijo (`sit`) en el nombre interno de cada tabla y columna, y ese nombre interno no se puede cambiar después.
- **Business Rule:** lógica sin código del tipo "si pasa esto, haz aquello". Con **Scope** *Entity* se aplica también en el servidor (aunque el dato llegue por un flujo o una API); con *All Forms*, solo en los formularios (un **formulario** es la pantalla donde ves y editas un solo registro; lo construirás en el Módulo 4).
- **View (vista):** una lista guardada de registros, con su filtro, columnas y orden.

### 👨‍💻 Actividades Prácticas

Trabajas en [make.powerapps.com](https://make.powerapps.com) con tu ambiente del curso elegido arriba a la derecha. Los botones se nombran en inglés; si uno no aparece con ese texto, búscalo en la misma zona (barra de comandos de arriba o panel de la derecha) por lo que hace. Las microprácticas no necesitan tenant.

## 🧩 Microlección 1 — Tablas y columnas: elegir el tipo correcto

**¿Por qué existe esto?** El tipo de una columna decide qué puedes hacer después con el dato: filtrarlo, ordenarlo, validarlo o ponerlo en un reporte. Una Prioridad escrita como texto libre acaba con "Alta", "alta" y "ALTA"; como **Choice**, solo admite Baja, Media, Alta o Crítica.

**Ahora haz algo — micropráctica (6 min):** **[Elegir tipo de columna](/practica/ip-dv-002-elegir-tipo-columna)**.

**Práctica real en tu entorno (35 min):**

##### Práctica 2.1: Crear Tablas Personalizadas

*Caso: Sistema de Gestión de Solicitudes de TI*

**Paso 0 — Crear tu Solution y tu Publisher (antes de la primera tabla).**

1. En el menú de la izquierda selecciona **Solutions** (si no lo ves, está en **…More**) y luego **New solution**.
2. **Display Name**: `Solicitudes TI`. El campo **Name** se rellena solo.
3. Debajo de **Publisher**, selecciona **New publisher** y rellena **Display Name** `SIT`, **Name** `SIT` y **Prefix** `sit` (sin guion bajo: Dataverse lo agrega). No toques **Choice value prefix**. **Save**.
4. Comprueba que **Publisher** = **SIT** y marca **Set as your preferred solution**: así, lo que crees fuera de la solución también se guarda en ella.
5. Selecciona **Create** o **Save** (Learn usa los dos nombres para este panel: [crear una solución](https://learn.microsoft.com/power-apps/maker/data-platform/create-solution)) y abre la solución. A partir de aquí, **trabaja siempre dentro de ella**: tu ambiente caduca, y solo lo que está en la solución puedes exportarlo y llevarlo a otro.

**Paso 1 — Crear la tabla "Solicitud TI"**

1. Dentro de tu solución, **New** > **Table** > **Table (advanced properties)**.
2. **Display name** `Solicitud TI`; **Plural display name** `Solicitudes TI`.
3. Marca **Enable Attachments** (permite adjuntar notas y archivos a cada solicitud).
4. Pestaña **Primary column**: **Display name** `Título de Solicitud`. Al guardar la tabla, Dataverse le fija un nombre interno que ya no cambia (lo anotas en el punto 7).
5. En **Advanced options**, **Schema name** debe empezar por `sit_` (si ves otro prefijo, como `cr8a3_`, no estás en tu solución: cierra sin guardar y repite el Paso 0). **Record ownership**: **User or team**.
6. **Save**. Se abre la página de la tabla (su *hub*), con las zonas **Columns**, **Relationships**, **Views**, **Business rules**…
7. **Anota el nombre interno de la columna principal.** Dataverse lo genera al guardar. En **Columns** selecciona **Título de Solicitud**, despliega **Advanced options** y copia **Schema name** **en minúsculas** ([Learn: columnas](https://learn.microsoft.com/power-apps/maker/data-platform/create-edit-field-portal)). Los Módulos 5 y 6 lo usan con el ejemplo `sit_titulodesolicitud`; donde lo veas, escribe el tuyo.

**Paso 2 — Agregar las columnas.**

| Columna (Display name) | Data type | Detalle |
|---|---|---|
| Descripción | Multiline Text | — |
| Categoría | Choice | Hardware, Software, Red, Accesos, Otro · Business required |
| Prioridad | Choice | Baja, Media, Alta, Crítica · Default choice = Media |
| Estado | Choice | Nueva, En Proceso, Resuelta, Cerrada · Business required · Default choice = Nueva |
| Fecha Solicitud | Date and Time | — |
| Fecha Resolución | Date Only | — |
| SLA Horas | Whole Number | — |
| Solicitante | Lookup → Contact | Paso 3 |
| Asignado a | Lookup → User | Paso 3 |

1. En el hub, zona **Columns** > **New column** ([Learn](https://learn.microsoft.com/power-apps/maker/data-platform/create-edit-field-portal)).
2. Escribe el **Display name** y elige el **Data type** de la tabla (el menú los agrupa por familias: texto, número, fecha…).
3. **Si es Choice:** en **Data type** elige **Choice** > **Choice** (no *Choices*, que admite varias opciones a la vez). En **Sync with global choice?** elige **No** (una *global choice* es una lista compartida por varias columnas; esta solo la usa esta columna); escribe cada opción en **Label** y añade la siguiente con **New choice**, en el orden de la tabla (no cambies el **Value**). Pon el **Default choice** si la tabla lo indica.
4. **Required**: **Business required** donde la tabla lo dice (no deja guardar el registro sin ese dato); en las demás, **Optional**.
5. **Save** (si ves **Done**, pulsa **Done** y, al acabar todas, **Save Table**).

Una vez guardada la columna, su nombre interno y su **Data type** ya no se cambian (salvo excepciones, como convertir texto en Autonumber); **Required** sí.

> **No te confundas:** toda tabla trae una columna del sistema **Status** (Active/Inactive). Tu **Estado** es otra; usa siempre la tuya. Si tu ambiente está en español, la del sistema también se llama **Estado**: la tuya es la que tiene Nueva, En Proceso, Resuelta y Cerrada.

**Paso 3 — Crear las dos columnas Lookup.** Una Lookup crea a la vez una relación, así que se hace desde **Relationships**:

1. En el hub de **Solicitud TI**, zona **Relationships** > **New relationship** > **Many-to-one** ("muchas solicitudes apuntan a un mismo contacto").
2. **Related**: **Contact**; **Lookup column display name**: `Solicitante`; requisito **Optional**. **Done** y **Save table**.
3. Repite con **Related** = **User** y nombre `Asignado a`.
4. Comprueba en **Columns** que las dos aparecen con tipo **Lookup**.

**Ahora diagnostica — micropráctica (6 min):** **[Corregir modelo incorrecto](/practica/ip-dv-003-corregir-modelo-incorrecto)**.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Nombre interno (en minúsculas) de Título de Solicitud | ___ |
| Las 9 columnas con su tipo | ___ |
| Las dos columnas Required y los dos valores por defecto | ___ |

---

## 🧩 Microlección 2 — Relaciones: cómo se conectan las tablas

**¿Por qué existe esto?** En vez de repetir los datos de una categoría en cada solicitud, la guardas una vez y la apuntas desde cada solicitud: si cambia, cambia en un solo lugar (eso es una tabla **normalizada**). Al cargar datos relacionados, crea primero los registros del lado "uno" (las categorías) y después los del lado "muchos", que los apuntan.

**Ahora haz algo — micropráctica (6 min):** **[Decidir cómo relacionar clientes y pedidos](/practica/ip-dv-001-relacion-cliente-pedidos)**.

**Práctica real en tu entorno (20 min):**

##### Práctica 2.2: Establecer Relaciones

1. **Mira la relación desde el otro lado.** **Contact** no está en tu solución: en el menú, **Tables** > pestaña **All** > **Contact** > **Relationships**. Busca la que va hacia **Solicitud TI**: desde Contact aparece como **One-to-many**; desde Solicitud TI, como **Many-to-one**. Es la misma relación.
2. **Crea la tabla "Categoría Detallada"** en tu solución, como en el Paso 1: **Display name** `Categoría Detallada`, plural `Categorías Detalladas`, **Primary column** `Nombre` y **Record ownership** **Organization** (es un catálogo de todos). Agrégale `Descripción` (**Multiline Text**) y `SLA` (**Choice**, opciones `24h`, `48h`, `72h`).
3. **Relaciónala:** en **Solicitud TI** > **Relationships** > **New relationship** > **Many-to-one**, **Related** = **Categoría Detallada** y nombre `Categoría Detallada` (no `Categoría`, para no confundirla con tu Choice). **Done** y **Save table**.

Ya tienes dos formas de guardar la categoría: la Choice `Categoría` y la tabla `Categoría Detallada`, que además guarda datos propios como el SLA. En un modelo real elegirías una; aquí practicas ambas.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Tabla "uno", tabla "muchos" y dónde vive el Lookup de Categoría Detallada | ___ |
| Tus tres relaciones en Relationships de Solicitud TI (sin contar las del sistema) | ___ |

---

## 🧩 Microlección 3 — Reglas de negocio y vistas

**¿Por qué existe esto?** Una regla evita datos inválidos desde el origen, sin depender de que cada persona se acuerde. Una vista muestra a cada rol solo lo que necesita, sin duplicar datos.

**Práctica real en tu entorno (40 min):** la comprobación es probar tus reglas con registros reales.

##### Práctica 2.3: Implementar Business Rules

**Cómo funciona el diseñador:** una regla es un diagrama que empieza con una **Condition** (el rombo), con una salida **✓** (se cumple) y otra **✕** (no se cumple). Arrastras piezas desde la pestaña **Components** hasta un **+** del diagrama, las configuras en **Properties** y terminas cada una con **Apply**. Los operadores se eligen de una lista en inglés (**Equals**, **Does not equal**, **Contains data**, **Does not contain data**); si alguno no aparece escrito igual, elige el que signifique lo mismo ([Learn: filtros](https://learn.microsoft.com/power-apps/maker/model-driven-apps/create-edit-view-filters)).

*Regla 1: SLA según prioridad*

1. En **Solicitud TI** > **Business rules** > **Add business rule** ([Learn](https://learn.microsoft.com/power-apps/maker/data-platform/data-platform-create-business-rule)). Arriba, cambia *New business rule* por `SLA según prioridad` y escribe una **Description**.
2. **Scope**: **Entity**, para que la regla se aplique también al cargar datos directamente en la tabla (Práctica 2.5), donde aún no hay formulario.
3. Selecciona la condición: **Display Name** `Prioridad es Crítica`; **Source** **Entity**, **Field** **Prioridad**, **Operator** **Equals**, **Type** **Value**, valor **Crítica**. **Apply**.
4. Arrastra **Set Field Value** al **+** del **✓**: columna **SLA Horas**, **Type** **Value** (si lo pide) y valor `4`. **Apply**.
5. Cuelga una nueva **Condition** del **✕** ("si no es Crítica, revisa esto") con **Prioridad** = **Alta**, y en su **✓**, **SLA Horas** = `8`. Repite colgando cada condición del **✕** de la anterior: **Media** → `24` y **Baja** → `48`.
6. **Validate** y **Save**. La regla queda inactiva: ciérrala, selecciónala en la lista de **Business rules** y elige **Activate**.

*Regla 2: Exigir fecha de resolución*

1. **Add business rule**, nombre `Exigir fecha de resolución`, **Scope** **Entity**.
2. En la condición, primera regla: **Estado** (la tuya) **Equals** **Resuelta**. Con **New** añade una segunda unida por **AND**: **Fecha Resolución** **Does not contain data** (no lleva valor). **Apply**.
3. Arrastra **Show Error Message** al **✓**: **Field** **Fecha Resolución**, **Message** `Debe ingresar la fecha de resolución antes de resolver la solicitud.` **Apply**.
4. **Validate**, **Save** y **Activate** desde la lista.

> Para editar una regla activa, desactívala antes. Una regla no corrige los registros que ya existían: actúa al crear o guardar. Mostrar, ocultar o bloquear columnas solo funciona en formularios; por eso estas reglas usan **Set Field Value** y **Show Error Message**, que funcionan en todos los alcances.

##### Práctica 2.4: Crear Vistas Personalizadas

**Sobre el orden:** Dataverse ordena las Choice por el texto de la opción, no por el orden en que las creaste. Para ver primero lo urgente, ordena por **SLA Horas** de menor a mayor (Crítica = 4).

1. **Vista "Mis Solicitudes Abiertas"**
    1. En **Solicitud TI** > **Views** > **New view**, nombre `Mis Solicitudes Abiertas` > **Create**.
    2. Con **+ View column** añade Categoría, Prioridad, SLA Horas, Estado y Fecha Solicitud (además de Título de Solicitud).
    3. En el panel de la derecha, **Edit filters** > **Add** > **Add row**: **Estado** **Does not equal** **Cerrada**. Otra fila: **Owner** **Equals current user** (el usuario que usa la app; no lleva valor). Quedan unidas por **And**. **OK**. Se filtra por Owner y no por Solicitante porque el Solicitante es un Contact, no un usuario de la app.
    4. Encabezado de **SLA Horas** > **Sort ascending**; con **Shift** pulsado, encabezado de **Fecha Solicitud** > **Sort descending** (Shift añade un segundo criterio).
    5. **Save and publish**.
2. **Vista "Solicitudes Pendientes Atención"**
    1. **New view** `Solicitudes Pendientes Atención`, con Solicitante, Categoría, Prioridad, SLA Horas y Asignado a.
    2. **Edit filters**: dos filas, **Estado** **Equals** **Nueva** y **Estado** **Equals** **En Proceso**. Marca las dos, en **More commands** (**...**) elige **Make group** y cambia el grupo de **And** a **Or**. **OK**.
    3. **Sort ascending** por **SLA Horas** y **Save and publish**.

> Si un cambio no aparece, en tu solución selecciona **Publish all customizations**: publica todo lo que quedó sin publicar.

##### Práctica 2.5: Insertar Datos de Prueba

Abre **Solicitud TI** y, en la barra de comandos, **Edit** o **View data** para añadir filas. Crea 10 solicitudes con categorías, prioridades y estados variados y fechas de los últimos 30 días. Incluye al menos una **Crítica** (prueba la Regla 1) e intenta guardar una **Resuelta** sin Fecha Resolución (prueba la Regla 2; después ponle fecha).

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| SLA Horas de una solicitud Crítica al guardarla (si está vacío, recarga: lo pone el servidor) | ___ |
| El mensaje de error que viste con una Resuelta sin fecha | ___ |
| Cuántas de tus 10 solicitudes están en Nueva o En Proceso (las que mostrará "Solicitudes Pendientes Atención") | ___ |

##### 💾 Rutina de cierre: exporta tu solución (5 min, al terminar cada módulo)

1. En **Solutions**, selecciona **Solicitudes TI** sin abrirla y elige **Export**.
2. En **Before you export**, **Publish all changes** y **Next**.
3. **Export as** **Unmanaged** > **Export**.
4. Renombra el `.zip` con fecha y módulo (por ejemplo `SolicitudesTI_2026-11-20_M02.zip`) y guárdalo fuera del ambiente. Conserva las dos últimas versiones.

Las filas de datos y las conexiones no viajan en la solución; qué hacer con ellas está en [Entornos y trials](/recursos/entornos-y-trials).

---

## 🔁 Reto de transferencia — El modelo de una biblioteca, sin pasos

> **Requerimiento:** una biblioteca de barrio presta libros y tabletas a sus socios. Hoy lo lleva en una hoja de cálculo y a veces presta el mismo libro a dos personas. Diseña el modelo de datos mínimo para que eso no pase.
> **Criterios de aceptación:** (1) al menos 3 tablas con sus columnas y el tipo correcto (Choice donde la lista sea fija); (2) las relaciones, de qué lado vive cada Lookup y si son de uno a muchos o de muchos a muchos; (3) qué columna te dice si un ítem ya está prestado (por ejemplo, un Estado Disponible/Prestado) y quién la cambia. No hace falta implementarlo: una Business Rule solo ve el registro que se está guardando, no los demás.
> **Restricciones:** no copies el modelo de Solicitudes TI. Puedes hacerlo en papel.

**Ahora haz algo — transferencia guiada (8 min):** **[Transferir: una solicitud con varias categorías](/practica/ip-dv-007-transferir-categorias-multiples)**. Si una relación pasa a ser de muchos a muchos, el formulario ya no muestra un solo valor sino la lista de registros relacionados, en una **subcuadrícula** (subgrid).

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Tus tablas con sus columnas y tipos | ___ |
| Tus relaciones: Lookup y cardinalidad | ___ |
| Cómo evitas el préstamo doble | ___ |

### 💼 Caso Real de Negocio

**Empresa:** Empresa de Logística TransCargo — 120 vehículos, flota propia  
**Problema:** Los activos de la empresa (vehículos, equipos de bodega, herramientas especializadas) se registraban en Excel. Asignaciones duplicadas, equipos prestados sin registro de devolución, sin historial de mantenimiento por activo. Al momento de una auditoría interna no podían demostrar quién tenía qué equipo ni en qué estado.  
**Consecuencia:** 3 camiones con seguros vencidos operando activos, costos de mantenimiento no atribuibles por unidad de negocio.

**Solución con Dataverse:**
- Tabla `sit_activo` con tipo, serial, estado (Disponible/Asignado/En Mantenimiento/Dado de Baja), fecha vencimiento seguro, valor
- Tabla `sit_asignacion` con Lookup a Activo y a Empleado, fechas de inicio y devolución, estado
- Tabla `sit_mantenimiento` con historial de intervenciones por activo
- Business Rule: bloquea asignación si el activo está en estado "En Mantenimiento" o "Dado de Baja"
- Vista "Seguros próximos a vencer" filtra activos con vencimiento en los próximos 30 días

**Resultados:**
- Control total de 120 vehículos y 340 equipos adicionales — trazabilidad completa en tiempo real
- Costo de mantenimiento atribuible por unidad: ahorro del 22% al identificar equipos con mantenimiento excesivo
- Cero activos en operación con documentación vencida desde la implementación

### ✅ Buenas Prácticas
- Un solo idioma para los nombres, y siempre el prefijo de tu Publisher (`sit`), nunca el aleatorio por defecto ni `new_`.
- Choice para valores fijos; Required solo en los datos críticos; el ownership correcto desde el principio (afecta la seguridad).
- Pocas columnas por vista (8-10). Dataverse gestiona sus índices solo: filtra por columnas cortas (Choice, número, fecha, Lookup), no por texto largo.
- Una **Description** en cada tabla, columna y Business Rule.

### ⚠️ Errores Comunes
- **Lo que ves:** tus tablas tienen un prefijo que no es el tuyo (como `cr8a3_`).
  - **Causa probable:** las creaste antes del Publisher o fuera de tu solución.
  - **Qué hacer:** crea la solución con tu Publisher, márcala como preferida y trabaja dentro de ella.
- **Lo que ves:** una lista fija tiene variantes escritas a mano ("Alta", "alta") y los filtros no la agrupan.
  - **Causa probable:** usaste Text donde iba una Choice.
  - **Qué hacer:** crea una columna Choice y pasa a ella los valores limpios.
- **Lo que ves:** el mismo dato guardado en dos columnas que a veces no coinciden.
  - **Causa probable:** columnas redundantes.
  - **Qué hacer:** guárdalo una sola vez y calcula el resto (por ejemplo, con una columna calculada).
- **Lo que ves:** algo del sistema se comporta distinto tras cambiar una tabla estándar.
  - **Causa probable:** modificaste o borraste columnas del sistema.
  - **Qué hacer:** extiende lo estándar con columnas nuevas; no lo modifiques.

### 🧪 Criterios de Validación
- [ ] Solución con Publisher propio (prefijo `sit`) y la tabla "Solicitud TI" con sus columnas dentro de ella
- [ ] 3 relaciones personalizadas creadas (Contact, User y Categoría Detallada)
- [ ] 2 Business Rules activas y probadas con un registro
- [ ] 2 vistas personalizadas publicadas
- [ ] 10 registros de prueba y la solución exportada
- [ ] Explicar la diferencia entre tabla Standard y Custom
- [ ] Decidir cuándo usar One-to-Many y cuándo Many-to-Many

> **Después:** el [Lab 02](/labs/lab-02-dataverse-modelo-datos) construye este mismo modelo en la solución que usan los labs siguientes, con la categoría como tabla catálogo. Él te dice cómo renombrar tu tabla si lo haces en el mismo ambiente.
