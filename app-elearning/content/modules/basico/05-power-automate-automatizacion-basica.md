---
moduleId: 5
title: "Power Automate - Automatización Básica"
level: "basico"
certification: "PL-900"
estimatedMinutes: 15
practiceMinutes: 105
slug: "power-automate-automatizacion-basica"
lastVerified: "2026-11"
---
*Lectura: unos 15 min · Práctica: unos 105 min con el ambiente listo; la primera vez puede ser el doble o el triple*

### 🎯 Objetivo
Automatizar tareas con flujos de nube que reaccionan a un evento o corren a una hora fija.

Al terminar tendrás:
- Un flujo que avisa cuando se crea una Solicitud TI y elige qué hacer según su prioridad.
- Un flujo programado que envía cada mañana un resumen de solicitudes pendientes.
- La costumbre de leer el historial de ejecuciones para saber qué pasó de verdad.

Aprobaciones, manejo de errores con Scopes y flujos de escritorio quedan en la profundización opcional del final.

### 📖 Conceptos Clave
- **Tipos de flujo de nube:** *Automated* (arranca solo con un evento), *Instant* (lo lanza alguien con un botón o desde una app) y *Scheduled* (corre a una hora fija). Los *Desktop flows* automatizan clics en un PC.
- **Trigger y acciones:** el trigger es el evento que arranca el flujo; cada acción, un paso que hace (leer o escribir datos, enviar un correo, pedir una aprobación).
- **Dynamic content:** los datos que dejan los pasos anteriores, que insertas en un campo sin escribirlos.
- **Expresiones:** fórmulas pequeñas para transformar datos (fechas, textos, números). Se insertan con el botón **fx**.
- **Control:** *Condition* (si pasa esto, rama Sí; si no, rama No), *Switch* (un caso por valor) y *Apply to each* (repite unas acciones por cada elemento de una lista; el diseñador lo añade solo cuando usas un dato de una lista).
- **Variables:** valores que el flujo guarda y cambia: *Initialize* (crearla, siempre en el nivel principal), *Set*, *Increment* y *Append*.
- **Aprobaciones:** la acción *Start and wait for an approval* envía la solicitud por correo y Teams y deja registrado quién respondió y cuándo.
- **Manejo de errores:** *Configure run after* hace que un paso corra solo si el anterior falló; la acción **Scope** agrupa pasos para tratar sus errores juntos. Ojo: "Scope" también es, en el trigger de Dataverse, de quién son las filas que vigila, y en una Business Rule, dónde se aplica.
- **Conexiones:** la cuenta con la que el flujo entra a cada servicio. Para flujos críticos, una cuenta de servicio, no la de una persona.
- **Run history:** el historial de ejecuciones, con el estado de cada acción.
- **Nombre interno, OData y GUID:** las expresiones usan el nombre interno de las columnas (`sit_prioridad`), no el visible. Dataverse filtra en OData (`sit_estado eq 723500000`; `eq` igual, `ne` distinto, `lt` menor que, `null` vacío). Cada fila tiene un identificador único, su GUID o *Row ID*.

### 👨‍💻 Actividades Prácticas

Construyes dos flujos, dentro de tu solución del Módulo 2, en tres bloques. Las microprácticas no necesitan tenant.

> **Cómo se usa el diseñador** ([Learn](https://learn.microsoft.com/power-automate/flows-designer)):
> - **Añadir una acción:** **+** bajo la última tarjeta > **Add an action**, busca por nombre y elígela bajo su conector (por ejemplo, *Microsoft Dataverse*). Se abre su panel a la izquierda; los campos opcionales están en **Advanced parameters**.
> - **Dynamic content:** clic en el campo y luego en el **rayo azul** (o escribe `/`); elige el dato y queda como una "pastilla".
> - **Expresión:** clic en el campo > **fx**, pega la expresión > **Add**. Pegada como texto normal no se calcula.
> - **Guardar y probar:** dentro de una solución verás **Save draft** y **Publish**. Un borrador no se prueba: **Publish** y luego **Test** > **Manually** > **Test** ([Learn: borradores](https://learn.microsoft.com/power-automate/drafts-versioning)).
> - La primera vez que uses un conector te pedirá iniciar sesión: usa tu cuenta del ambiente del curso.

## 🧩 Microlección 1 — Tu primer flujo automatizado: trigger y acciones

**¿Por qué existe esto?** Si eliges mal el trigger, el flujo no corre o corre cuando no debe: es el error más común del primer día. Todo lo demás depende de que arranque en el momento correcto.

**Ahora haz algo — micropráctica (6 min):** **[Elegir el disparador (trigger) correcto](/practica/ip-pa-001-elegir-trigger-correcto)**.

**Práctica real en tu entorno (25 min):**

##### Práctica 5.1: Flujo Automated - Notificación de Solicitudes

> **Prepara tus datos:** el correo va al **Solicitante**, que es un **Contact**. En tu app del Módulo 4 (página **Contact**) crea un contacto con tu nombre y tu correo de trabajo en **Email**, y elígelo como Solicitante en cada solicitud de prueba. Sin Solicitante, el Paso 2 falla.

**Paso 1: Crear el flujo dentro de tu solución**

1. En [make.powerautomate.com](https://make.powerautomate.com), con tu ambiente elegido: **Solutions** > **Solicitudes TI** > **New** > **Automation** > **Cloud flow** > **Automated** ([Learn](https://learn.microsoft.com/power-automate/create-flow-solution)).
2. **Flow name** `Notificar Nueva Solicitud TI`; trigger **When a row is added, modified or deleted** (Microsoft Dataverse) > **Create**.
3. En el trigger ([Learn](https://learn.microsoft.com/power-automate/dataverse/create-update-delete-trigger)): **Change type** Added, **Table name** Solicitudes TI, **Scope** Organization (las solicitudes de cualquier persona del ambiente).

**Paso 2: Obtener datos del solicitante.** **Add an action** > **Get a row by ID** (Dataverse), sin cambiarle el nombre. **Table name** Contacts; **Row ID**: con el rayo azul, el dato **Solicitante** del trigger que trae su identificador, no su nombre. Si la acción falla con "ID no válido", elegiste el otro.

**Paso 3: Enviar email de confirmación.** **Send an email (V2)** (Office 365 Outlook):
- **To:** **Email** de *Get a row by ID* (en tus pruebas, tu correo).
- **Subject:** `Nueva solicitud registrada: ` + **Título de Solicitud** del trigger.
- **Body** (texto normal; entre paréntesis, el dato a insertar):
   ```
   Hola (Full Name, de Get a row by ID):
   Tu solicitud se registró correctamente.
   Título: (Título de Solicitud, del trigger)
   Categoría: (expresión de Categoría)
   Prioridad: (expresión de Prioridad)
   ```

Categoría y Prioridad son Choice: el trigger trae el número de la opción (como `723500002`), no el texto. Para el texto, inserta con **fx**:
- `triggerOutputs()?['body/sit_categoria@OData.Community.Display.V1.FormattedValue']`
- `triggerOutputs()?['body/sit_prioridad@OData.Community.Display.V1.FormattedValue']`

`sit_categoria` y `sit_prioridad` son los nombres internos del Módulo 2; compruébalos en **Tables** > **Solicitud TI** > **Columns** (columna *Name* o *Schema name*; si Dataverse quitó una tilde, usa el tuyo). `FormattedValue` pide la versión en texto del valor ([Learn](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query/select-columns)).

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Tabla, Change type y Scope de tu trigger | ___ |
| El asunto del correo que recibiste | ___ |

---

## 🧩 Microlección 2 — Condiciones y el historial de ejecución

**¿Por qué existe esto?** Un flujo que falla en silencio es peor que no tenerlo. El Run history dice qué acciones corrieron, cuáles fallaron y con qué mensaje: lo que pasó de verdad, no lo que creías.

**Ahora diagnostica — micropráctica (6 min):** **[Diagnosticar una condición invertida](/practica/ip-pa-003-corregir-condicion-invertida)**.

**Práctica real en tu entorno (20 min):**

**Paso 4: Notificar a equipo TI.** En tu ambiente no hay equipo de TI, así que los dos avisos te llegan a ti: así ves qué rama corrió.

1. Debajo del correo, **Add an action** > **Condition**. Primer cuadro, con **fx**, la expresión de la **etiqueta** de Prioridad (no el dato `Prioridad`, que es un número); operador **is equal to**; segundo cuadro `Crítica`, con tilde.
2. **Rama True:** **Post message in a chat or channel** (Microsoft Teams): **Post as** Flow bot, **Post in** Chat with Flow bot, **Recipient** tu correo, **Message** `SOLICITUD CRÍTICA: ` + **Título de Solicitud** y **Descripción**. Si no tienes Teams o tu organización no permite la app **Workflows**, usa un **Send an email (V2)** a tu correo con ese asunto ([Learn](https://learn.microsoft.com/power-automate/teams/send-a-message-in-teams)).
3. **Rama False:** **Send an email (V2)** a tu correo, **Subject** `Solicitud no crítica: ` + **Título de Solicitud**.

**Paso 5: Probar flujo**

1. **Publish** > **Test** > **Manually** > **Test**: el diseñador queda esperando el evento.
2. En otra pestaña, en tu app del Módulo 4, crea una solicitud **Crítica** con tu contacto como Solicitante y con **Fecha Solicitud** (la usa el flujo de la Práctica 5.2).
3. En un minuto o dos verás la ejecución con una marca verde o una X roja en cada acción; después, en el **Run history** del flujo.
4. Comprueba que te llegaron el correo y el aviso de Teams. Repite con prioridad **Media**: debe correr la rama False.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Qué rama corrió con una solicitud Crítica y cuál con una Media | ___ |
| Estado y duración de la ejecución en el Run history | ___ |
| Si algo falló: la acción y el mensaje de error | ___ |

---

## 🧩 Microlección 3 — El flujo programado: el reloj en vez del evento

**¿Por qué existe esto?** Los reportes y recordatorios dependen del reloj, no de un evento. Y filtrar al leer la tabla trae solo lo necesario, en vez de traerlo todo y descartar después.

**Práctica real en tu entorno (40 min):**

##### Práctica 5.2: Flujo Scheduled - Reporte Diario

Necesitas al menos una solicitud **Nueva** y otra **En Proceso**. Todas las que estén en esos dos estados, también las que creaste para probar la 5.1, deben tener **Fecha Solicitud**: si a alguna le falta, rellénala o usa `createdon` en la expresión 5. El flujo terminado: Recurrence → List rows → Initialize variable → Condition (¿no hay filas?) → Sí: Terminate / No: Apply to each + correo.

**Paso 1: Crear el flujo con su horario**

1. En tu solución, **New** > **Automation** > **Cloud flow** > **Scheduled**. **Flow name** `Reporte Diario Solicitudes`, **Starting** mañana, **Repeat every** `1` **Day** > **Create**.
2. Abre el trigger **Recurrence** ([Learn](https://learn.microsoft.com/power-automate/run-scheduled-tasks)). Con **Frequency** en **Day** aparecen los campos de hora (si no, búscalos en los parámetros opcionales): **Time zone** la tuya, **At these hours** `8`, **At these minutes** `0`. **Save draft**.

**Paso 2: Consultar las solicitudes pendientes y ver los valores reales**

1. **Add an action** > **List rows** (Dataverse), **Table name** Solicitudes TI. No le cambies el nombre: las expresiones la llaman `List_rows`.
2. Sin filtro todavía, **Publish** > **Test** > **Manually** > **Test** > **Run flow** > **Done**.
3. En la ejecución, abre **List rows** > **Show raw outputs** (el detalle técnico, en JSON, de lo que devolvió la acción) y busca (Ctrl+F) el título de una solicitud. Anota los nombres internos de las columnas (`sit_estado`, `sit_fechasolicitud`, y los Lookup como `_sit_solicitante_value` y `_sit_asignadoa_value`) y el número de `sit_estado` en tu solicitud Nueva y en la En Proceso (al lado, `...FormattedValue` dice el texto). Las Choice se filtran por su número, que depende de tu Publisher: por eso lo lees de tu ejecución.
4. Vuelve a **Edit** y, en **Advanced parameters** de **List rows**:
   - **Filter rows** (con tus números): `sit_estado eq 723500000 or sit_estado eq 723500001`
   - **Sort By:** `sit_prioridad desc, sit_fechasolicitud desc`

   En OData una Choice se ordena por su número ([Learn](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query/order-rows)). Como creaste las opciones en el orden Baja → Media → Alta → Crítica, Dataverse les dio números crecientes y `desc` pone primero las Críticas (compruébalo en tus raw outputs). Las vistas del Módulo 4, que usan FetchXML, ordenan por el texto.

**Paso 3: Preparar la tabla HTML.** **Initialize variable** debajo de **List rows**, en el nivel principal (no se puede dentro de una condición ni de un bucle): **Name** `htmlTable`, **Type** String, **Value**:
```html
<table border="1">
  <tr><th>Título</th><th>Categoría</th><th>Prioridad</th><th>Solicitante</th><th>Días Abierta</th></tr>
```

**Paso 4: No enviar nada si no hay solicitudes.** **Condition**: primer cuadro, con **fx**, `empty(outputs('List_rows')?['body/value'])`; **is equal to**; segundo cuadro, con **fx**, `true`. En la rama **True**, **Terminate** con **Status** Succeeded.

**Paso 5: Llenar la tabla y enviar el correo (todo en la rama False)**

1. **Apply to each**: en **Select an output from previous steps**, con el rayo azul, elige **value** de *List rows* (la lista de filas).
2. Dentro, **Append to string variable** a `htmlTable`, con este texto y, en cada *(N)*, la expresión N insertada con **fx**:
   ```html
   <tr><td>(1)</td><td>(2)</td><td>(3)</td><td>(4)</td><td>(5)</td></tr>
   ```
   | # | Columna | Expresión |
   |---|---|---|
   | 1 | Título | `item()?['sit_titulodesolicitud']` (ejemplo: usa el nombre interno que anotaste en el Módulo 2, Práctica 2.1, Paso 1, punto 7) |
   | 2 | Categoría | `item()?['sit_categoria@OData.Community.Display.V1.FormattedValue']` |
   | 3 | Prioridad | `item()?['sit_prioridad@OData.Community.Display.V1.FormattedValue']` |
   | 4 | Solicitante | `item()?['_sit_solicitante_value@OData.Community.Display.V1.FormattedValue']` |
   | 5 | Días abierta | `div(sub(ticks(utcNow()), ticks(item()?['sit_fechasolicitud'])), 864000000000)` |

   `item()` es la fila que recorre el bucle. En un Lookup, `FormattedValue` da el nombre del registro (el contacto), no su GUID; si una columna no aparece así en tus raw outputs, usa el nombre que sí aparezca. La expresión 5 resta dos fechas en *ticks* (unidades de 100 nanosegundos) y divide por los de un día.
3. Debajo del bucle, aún en la rama False, otro **Append to string variable** con `</table>`.
4. **Send an email (V2)** a tu correo. **Subject**, con **fx**: `concat('Reporte Diario Solicitudes - ', formatDateTime(utcNow(), 'yyyy-MM-dd'))`. En **Body**, cambia a la vista de código (botón **</>**) y escribe `<h2>Solicitudes Pendientes</h2><p>Total: (expresión)</p>(variable htmlTable)`, con `length(outputs('List_rows')?['body/value'])` por **fx** y **htmlTable** desde el contenido dinámico, insertados ya en la vista de código. Si no ves **</>**, escribe igual y prueba: si llegan las etiquetas `<td>` a la vista, mira Errores Comunes.
5. **Publish** > **Test** > **Manually** > **Test** > **Run flow** > **Done**. Revisa el correo y el Run history. Para probar la otra rama, cambia el filtro a un número que no exista (`sit_estado eq 1`): debe terminar en **Terminate** sin correo. Luego vuelve a tu filtro.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Hora y zona horaria de la recurrencia | ___ |
| El filtro exacto de List rows | ___ |
| Cuántas filas devolvió la prueba y qué hizo el flujo | ___ |

---

## 🔁 Reto de transferencia — Aviso de solicitudes sin asignar, sin pasos

> **Requerimiento:** el gerente de TI quiere un aviso solo cuando haya solicitudes **sin técnico asignado desde hace más de 3 días**. Si no hay ninguna, no quiere recibir nada.
> **Criterios de aceptación:** (1) el flujo corre solo, una vez al día; (2) el filtro trae solo las solicitudes sin asignar y con más de 3 días; (3) si no hay ninguna, termina sin enviar correo.
> **Restricciones:** un solo flujo, sin un Apply to each dentro de otro, y sin el trigger de Dataverse (**When a row is added, modified or deleted**): lo que buscas depende del tiempo, no de un evento.
> **Pistas si te atoras:** la recurrencia, List rows y el "no enviar si está vacío" están en la Práctica 5.2. Un Lookup vacío se filtra con su nombre entre guiones bajos y `eq null` (`_sit_asignadoa_value eq null`). "Más de 3 días" es Fecha Solicitud **menor que** (`lt`) hace 3 días: escribe en Filter rows `_sit_asignadoa_value eq null and sit_fechasolicitud lt ` (con espacio final) e inserta después, con **fx**, `addDays(utcNow(), -3)` ([Learn: addDays](https://learn.microsoft.com/azure/logic-apps/expression-functions-reference), [Learn: filtrar con OData](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query/filter-rows)).

**Ahora haz algo — transferencia guiada (8 min):** **[Transferir: avisar solo cuando haga falta](/practica/ip-pa-007-transferir-aviso-sin-asignar)**.

**Si aún no tienes tenant:** escribe el filtro, dónde evitas el correo vacío y por qué un trigger de evento no sirve aquí.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| El filtro de List rows de tu flujo | ___ |
| Qué viste en el Run history con y sin solicitudes que cumplan | ___ |

#### 🔧 Profundización opcional

> No es requisito para avanzar. Hazla cuando tengas un flujo automatizado y uno programado con ejecuciones correctas.

##### Práctica 5.3: Flujo Instant - Aprobación de Cambios

*Objetivo: Proceso de aprobación para cambios de prioridad*

**Paso 1: Trigger manual**

1. En tu solución **Solicitudes TI**: **New** → **Automation** → **Cloud flow** → **Instant**.
2. Nombre: `Aprobar Cambio Prioridad`
3. Trigger: **PowerApps (V2)** (búscalo escribiendo "Power Apps" y elige el que termina en **V2**; Learn lo llama también *Power Apps V2 trigger*). No uses "Manually trigger a flow": ese trigger es para lanzar el flujo a mano, y la Canvas App del Paso 5 necesita un trigger de Power Apps para poder llamarlo. Tampoco el de V1: el diseñador nuevo pide usar el V2 ([Learn: limitaciones del diseñador nuevo](https://learn.microsoft.com/power-automate/flows-designer#limitations-and-known-issues-in-the-new-designer))
4. En el trigger, agrega tres inputs de tipo **Text**:
    - Solicitud ID
    - Nueva Prioridad
    - Justificación

> Fuente: [Create a canvas app that can trigger a Power Automate flow](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/how-to/trigger-flow) (trigger PowerApps (V2) e inputs) y [Use Power Automate pane](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-flows) (el flujo debe tener un trigger de Power Apps).

**Paso 2: Obtener registro actual**

1. Action: "Get a row by ID" (Dataverse). No le cambies el nombre: la expresión del Paso 3 la llama `Get_a_row_by_ID`.
    - Table name: Solicitudes TI
    - Row ID: con el rayo azul, el input **Solicitud ID** del trigger

**Paso 3: Enviar aprobación**

1. Action: "Start and wait for an approval" (Approvals)
    - Approval type: Approve/Reject - First to respond ([Learn: aprobaciones](https://learn.microsoft.com/power-automate/get-started-approvals))
    - Title: `Cambio de Prioridad Solicitud: ` + **Título de Solicitud** (rayo azul, sección *Get a row by ID*)
    - Assigned to: **tu propio correo de trabajo** (para probar, la aprobadora eres tú; en un caso real sería el gerente de TI)
    - Details: escribe las tres líneas e inserta en cada una el dato indicado:
   ```
   Prioridad actual: (expresión con fx, ver abajo)
   Nueva prioridad: (input Nueva Prioridad, rayo azul)
   Justificación: (input Justificación, rayo azul)
   ```
   Para la **prioridad actual** (el texto de la opción que tiene ahora la solicitud) inserta con **fx**: `outputs('Get_a_row_by_ID')?['body/sit_prioridad@OData.Community.Display.V1.FormattedValue']` (confirma el nombre interno `sit_prioridad`, como en la Práctica 5.1).

**Paso 4: Procesar respuesta**

1. Condition: Si `Outcome = Approve`
    - **Yes**:
     - Action: **Switch** sobre `{Nueva Prioridad input}`, con un caso por prioridad (`Crítica`, `Alta`, `Media`, `Baja`). Dentro de cada caso:
       - Action: "Update a row" (Dataverse)
       - Table: Solicitudes TI
       - Row ID: `{Solicitud ID input}`
       - Prioridad: elige en la lista la opción de ese caso. Una columna Choice guarda el número de la opción, no el texto, así que no puedes pegar el input de texto directamente
     - Action: Send an email (V2) de confirmación (en la prueba, a tu propio correo)
    - **No**:
     - Action: Send an email (V2) de rechazo a tu propio correo, con los comentarios de la respuesta de la aprobación (búscalos con el rayo azul en la sección *Start and wait for an approval*)

**Paso 5: Integrar con Power Apps**

1. En Power Apps Studio, abre **Power Automate** en el menú de creación de la app, selecciona **Add a flow** y elige `Aprobar Cambio Prioridad`
2. Agrega un Drop down `drpNuevaPrioridad` con Items `["Crítica", "Alta", "Media", "Baja"]`, un Text input `txtJustificacion` y un Button "Cambiar Prioridad"
3. OnSelect del botón:
   ```javascript
   AprobarCambioPrioridad.Run(                       // usa el nombre que te proponga IntelliSense al escribir "Aprobar"
       Text(galSolicitudes.Selected.'Solicitud TI'), // la columna de clave (GUID) lleva el nombre de la tabla; confírmalo con IntelliSense
       drpNuevaPrioridad.Selected.Value,             // texto de la lista: coincide con los casos del Switch
       txtJustificacion.Text
   );
   Notify("Solicitud de cambio enviada", NotificationType.Success)
   ```
   > En los ejemplos de Learn el flujo se llama desde Power Fx con su nombre **sin espacios** (por ejemplo `PowerAppsbutton.Run()`), por eso aquí aparece `AprobarCambioPrioridad`. No lo escribas de memoria: empieza a escribir y elige el nombre que te sugiere la barra de fórmulas. Si cambias el flujo desde Power Automate, vuelve al panel **Power Automate** de la app, haz clic en **...** junto al flujo y elige **Refresh** ([Learn: panel Power Automate](https://learn.microsoft.com/power-apps/maker/canvas-apps/working-with-flows)).

##### Práctica 5.4: Error Handling y Reintentos

*Mejorar flujo con manejo robusto de errores*

> Lo harás sobre el flujo **Notificar Nueva Solicitud TI** de la Práctica 5.1, que no usa variables (una variable no se puede inicializar dentro de un Scope, así que el reporte diario no sirve para esto). Patrón *Try-Catch*: el Scope `Main Process` es el "intento" y el Scope `Error Handler` es el que "captura" el error ([Learn: manejo de errores](https://learn.microsoft.com/azure/logic-apps/error-exception-handling)).

**Paso 1: Agregar un Scope para las acciones principales**

1. Abre el flujo. Justo debajo del trigger, **+** → **Add an action** → busca **Scope** (en *Control*).
2. Arrastra dentro del Scope, una por una, las acciones **Get a row by ID**, **Send an email (V2)** y **Condition** (al arrastrar verás líneas azules punteadas donde puedes soltarlas).
3. Selecciona el Scope y cámbiale el nombre a `Main Process`. Por dentro, las expresiones lo llaman `Main_Process` (los espacios se convierten en guiones bajos).

**Paso 2: Configurar reintentos**

1. Selecciona **Get a row by ID** → pestaña **Settings** → **Networking** → **Retry Policy**:
    - Tipo: **Fixed interval** (intervalo fijo)
    - **Count:** 3 (número de reintentos)
    - **Interval:** `PT10S` (10 segundos, en formato de duración ISO 8601; el mínimo es 5 segundos)
2. Ten en cuenta que los reintentos solo se hacen cuando el servicio responde con un error temporal (como "tiempo agotado" o "demasiadas peticiones"), no cuando la fila no existe ([Learn: políticas de reintento](https://learn.microsoft.com/azure/logic-apps/error-exception-handling#retry-policies)).

**Paso 3: Agregar el Scope que captura el error**

1. Debajo de `Main Process` (fuera de él, no dentro), **+** → **Add an action** → **Scope**. Nombre: `Error Handler`.
2. Con `Error Handler` seleccionado → **Settings** → **Run after**: despliega **Main Process**, marca **Has failed** y **Has timed out**, y después desmarca **Is successful** (primero marca otro estado: siempre debe quedar al menos uno marcado).
3. Dentro de `Error Handler`:
    - Action **Compose** (en *Data operations*). En **Inputs** inserta con **fx**: `result('Main_Process')`. Esta función devuelve una **lista** (no un solo mensaje) con el resultado de cada acción del primer nivel del Scope: su nombre, su estado (`Succeeded`, `Failed`…) y sus salidas, donde está el mensaje de error ([Learn: función result](https://learn.microsoft.com/azure/logic-apps/expression-functions-reference#result)).
    - Action **Send an email (V2)** a **tu propio correo**: **Subject** `Falló Notificar Nueva Solicitud TI`; **Body**: escribe `Ejecución: ` e inserta con **fx** `workflow()['run']['name']` (el identificador de la ejecución, para buscarla en el Run history); en otra línea escribe `Detalle: ` e inserta con el rayo azul **Outputs** de *Compose*.
4. *(Opcional, para ir más lejos)* Para quedarte solo con las acciones que fallaron, en lugar de Compose usa **Filter array** con **From** = `result('Main_Process')` y la condición "el campo `status` es igual a `Failed`". Learn la escribe así: `@equals(item()['status'], 'Failed')`.
5. En un proyecto real, además del correo, guardarías el error en una tabla de registro (log) con **Add a new row** (Dataverse). Aquí no la creas: tu modelo no tiene esa tabla.

**Paso 4: Probarlo**

1. **Publish**. Crea una Solicitud TI **sin Solicitante**: *Get a row by ID* fallará porque no tiene Row ID, el Scope `Main Process` quedará en **Failed** y se ejecutará `Error Handler`.
2. En el Run history comprueba qué Scope tiene X roja y cuál marca verde, y revisa el correo que te llegó.
3. Crea otra solicitud **con** Solicitante: esta vez `Main Process` termina bien y `Error Handler` aparece como omitido (**Skipped**).
4. *(Opcional)* Si quieres un aviso de éxito, añade un último **Send an email (V2)** al final, **dentro** de `Main Process`.

##### Práctica 5.5: Power Automate Desktop (RPA)

*Automatizar tarea repetitiva en aplicación legacy*

**Escenario**: Extraer datos de Excel y cargar a Dataverse

**Paso 1: Instalar Power Automate Desktop**

1. Instálalo y conéctalo con tu cuenta de trabajo siguiendo el **[Módulo 68](/nivel/rpa/modulo/entorno-instalacion-arquitectura-pad)** (instalación paso a paso, requisitos de Windows y licencias). Para lanzarlo desde un cloud flow necesitas además registrar la máquina y crear una conexión de desktop flow ([Learn: lanzar desktop flows desde cloud flows](https://learn.microsoft.com/power-automate/desktop-flows/trigger-desktop-flows)).

**Paso 2: Crear flujo desktop**

1. New Desktop flow
2. Nombre: `Importar Solicitudes desde Excel`

**Paso 3: Acciones (la parte "robot": leer el Excel)**

1. Action: **Launch Excel**
    - Abre el documento `C:\Datos\Solicitudes.xlsx`. La acción guarda la instancia en la variable `ExcelInstance`.

2. Action: **Read from Excel worksheet**
    - Retrieve: todos los valores disponibles de la hoja
    - Marca la opción para que la primera fila se lea como nombres de columna (Título, Descripción)
    - El resultado queda en una variable de tipo **datatable** (por ejemplo, `ExcelData`). Un *datatable* es una tabla guardada en memoria, con filas y columnas, como una hoja de Excel.

3. Action: **Close Excel**

4. Crea una **variable de salida** (output variable) de tipo **datatable** y asígnale `%ExcelData%`. Las variables de salida pasan datos del desktop flow al cloud flow ([Learn: variables de entrada y salida](https://learn.microsoft.com/en-us/power-automate/desktop-flows/manage-variables)).

> **Por qué no se llama a la Web API desde el desktop flow:** una petición HTTP a Dataverse necesita un token OAuth (una "llave" temporal que demuestra quién eres ante el servicio), y conseguirlo exige registrar una aplicación en Microsoft Entra ID, algo que no se ve en este nivel. Es más simple y seguro que el desktop flow solo lea y que el cloud flow escriba con el conector de Dataverse.

**Paso 4: Integrar con Cloud Flow (la parte "nube": crear las filas)**

1. Crea un **Scheduled cloud flow** dentro de tu solución (**New** → **Automation** → **Cloud flow** → **Scheduled**).
2. Action: **Run a flow built with Power Automate for desktop** (grupo Power Automate for desktop)
    - Desktop flow: `Importar Solicitudes desde Excel`
    - Run mode: **attended** (atendido: el flujo corre mientras tú tienes la sesión de Windows abierta y desbloqueada en ese equipo) o **unattended** (desatendido: Power Automate inicia sesión solo en el equipo, sin nadie delante; exige una licencia adicional, Power Automate Process) ([Learn: conector Desktop flows, parámetro Run Mode](https://learn.microsoft.com/connectors/uiflow/), [Learn: ejecutar desktop flows unattended](https://learn.microsoft.com/power-automate/desktop-flows/run-unattended-desktop-flows))
3. Action: **Apply to each** sobre la variable de salida del paso anterior.
4. Dentro, Action: **Add a new row** (Dataverse), Table: **Solicitudes TI**: `Título de Solicitud` y `Descripción` con los valores de cada fila. La **Categoría** es Choice: elígela en la lista o usa un **Switch** como en la Práctica 5.3; no pegues el texto del Excel.
5. Prueba el flujo y revisa en el **Run history** cómo llega la variable de salida: Learn no documenta el formato exacto de un datatable al llegar al cloud flow, así que ajusta las expresiones a lo que veas allí.

### 💼 Caso Real de Negocio

**Escenario Completo**: Automatización de Onboarding de Empleados

**Flujos implementados**:

1. **Flujo: Nuevo Empleado Registrado**
    - Trigger: Crear registro en tabla "Empleado" (Dataverse)
    - Acciones:
     - Crear la cuenta del usuario en Microsoft Entra ID (HTTP a Microsoft Graph API, `POST /users`)
     - Asignar licencias Microsoft 365
     - Crear buzón Exchange
     - Agregar a grupos de seguridad según departamento
     - Crear ticket en ServiceNow para equipo IT (laptop, accesos)
     - Enviar email bienvenida con credenciales temporales

2. **Flujo: Proceso de Aprobación de Equipamiento**
    - Trigger: Instant (llamado desde Model-Driven App)
    - Aprobar solicitud de laptop según presupuesto
    - Si aprobado: Crear orden de compra en ERP (SAP)
    - Notificar a compras y manager

3. **Flujo: Checklist de Onboarding**
    - Trigger: Scheduled (diario)
    - Consultar empleados con onboarding incompleto
    - Enviar recordatorios a RRHH y managers
    - Escalar si > 7 días sin completar

**Beneficios medibles**:

- Reducción 80% tiempo onboarding (de 5 días a 1 día)
- Eliminación errores manuales en creación cuentas
- Visibilidad completa del proceso para RRHH


### ✅ Buenas Prácticas
- Un flujo, una responsabilidad; acciones con nombres que digan qué hacen ("Obtener Solicitante", no "Get a row") y notas en las complejas (menú **⋮** > **Add a note**).
- Todo dentro de tu solución; **Version history** permite volver a una versión anterior.
- Filtrar en el origen con **Filter rows** en vez de traer todo y descartar; evitar un Apply to each dentro de otro.
- Cuentas de servicio para las conexiones de flujos críticos, aviso cuando un flujo falla y flujos sin uso apagados.

### ⚠️ Errores Comunes
- **Lo que ves:** el correo muestra literalmente `empty(...)` o `length(...)`.
  - **Causa probable:** pegaste la expresión como texto.
  - **Qué hacer:** bórrala e insértala con **fx**.
- **Lo que ves:** la Prioridad sale como un número (`723500002`).
  - **Causa probable:** usaste el valor de la Choice, no su etiqueta.
  - **Qué hacer:** usa la expresión con `FormattedValue`.
- **Lo que ves:** el Append falla con un error de `ticks`.
  - **Causa probable:** una fila no tiene Fecha Solicitud.
  - **Qué hacer:** rellena la fecha o usa `createdon`.
- **Lo que ves:** no te deja añadir **Initialize variable**, o dice que `htmlTable` no existe.
  - **Causa probable:** la pusiste dentro de la condición o del bucle.
  - **Qué hacer:** muévela al nivel principal, bajo List rows.
- **Lo que ves:** el correo llega con las etiquetas `<td>` a la vista.
  - **Causa probable:** escribiste el HTML en el editor de texto enriquecido.
  - **Qué hacer:** pégalo en la vista de código (**</>**).
- **Lo que ves:** **Test** corre la versión anterior o no deja probar.
  - **Causa probable:** solo guardaste un borrador.
  - **Qué hacer:** **Publish** antes de **Test**.
- **Lo que ves:** el flujo se ejecuta una y otra vez.
  - **Causa probable:** un trigger "when modified" que actualiza el mismo registro.
  - **Qué hacer:** filtra el trigger o añade una condición que corte el bucle.

### 🧪 Criterios de Validación
- [ ] Flujo automatizado con trigger de Dataverse que envía la confirmación al solicitante
- [ ] Condición por prioridad probada con una solicitud Crítica y otra Media
- [ ] Expresiones con FormattedValue para mostrar el texto de las Choice
- [ ] Flujo programado a las 8:00 con List rows filtrado por Estado
- [ ] Apply to each que arma la tabla del correo
- [ ] El flujo programado termina sin correo cuando no hay filas
- [ ] Run history revisado: qué rama corrió y, si falló, qué acción y por qué
- [ ] Flujo del reto: solicitudes sin asignar con más de 3 días
- [ ] Explicar qué trigger usar para un evento, un horario o un botón

> **Después:** el [Lab 05](/labs/lab-05-automate-aprobacion) construye estos flujos y uno de aprobación sobre la solución del Lab 02.
