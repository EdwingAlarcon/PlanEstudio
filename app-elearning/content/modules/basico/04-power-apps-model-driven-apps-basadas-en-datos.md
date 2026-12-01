---
moduleId: 4
title: "Power Apps Model-Driven - Apps Basadas en Datos"
level: "basico"
certification: "PL-900"
estimatedMinutes: 15
practiceMinutes: 120
slug: "power-apps-model-driven-apps-basadas-en-datos"
lastVerified: "2026-11"
---
*Lectura: unos 15 min · Práctica: unos 120 min con el ambiente listo; la primera vez puede ser el doble o el triple*

### 🎯 Objetivo
Construir una Model-Driven App sobre tus tablas de Dataverse y publicarla.

Al terminar tendrás:
- La app `Gestión Solicitudes TI` con navegación propia, formularios, dos vistas y un dashboard, publicada.
- Claro qué necesita otra persona para usarla.

El Business Process Flow y los roles de seguridad quedan en la profundización opcional del final.

### 📖 Conceptos Clave
- **Model-Driven App:** se arma a partir de la definición de tus tablas (*metadata-driven*): no dibujas pantallas, eliges tablas, formularios y vistas. Conviene a quien trabaja todo el día sobre muchos registros relacionados; la Canvas, a una tarea concreta con diseño libre.
- **Navegación (site map):** el menú de la app, en **áreas** que contienen **grupos**, que contienen **páginas**.
- **Formularios:** *Main* (el completo), *Quick Create* (uno corto para crear rápido) y *Quick View* (muestra datos de un registro relacionado dentro de otro formulario).
- **Subgrid (subcuadrícula):** lista de registros relacionados dentro de un formulario, como las solicitudes en la ficha de un contacto.
- **Vistas:** las de sistema (públicas) se crean en la solución y las ven todos; las personales las crea cada usuario para sí.
- **Charts y Dashboards:** gráficos sobre una vista y tableros que juntan gráficos y listas.
- **Business Process Flow (BPF):** barra de etapas sobre el formulario que guía a la persona por un proceso.
- **Security Role:** conjunto de permisos que dice qué puede hacer cada persona con cada tabla.
- **Publicar y Play:** los cambios no se ven en la app hasta publicarlos; **Play** la abre como la verán los usuarios.

### 👨‍💻 Actividades Prácticas

Construyes la app en tres bloques: la app y su navegación, formularios y vistas, y dashboard. Trabajas en tu solución del Módulo 2 (prefijo `sit`), con la tabla Solicitud TI y sus datos de prueba. Los botones se nombran en inglés; si uno no aparece igual, búscalo en la misma zona. El diseñador que se abre por defecto es el moderno; algunos pasos llevan al clásico, con las mismas funciones. Las microprácticas no necesitan tenant.

## 🧩 Microlección 1 — Qué es una Model-Driven y cuándo elegirla

**¿Por qué existe esto?** En una Canvas App dibujas cada pantalla. En una Model-Driven defines el modelo de datos y la app genera lista, formulario, relaciones y navegación. Para quien gestiona muchos registros relacionados es más rápida de construir y más consistente.

**Ahora haz algo — micropráctica (6 min):** **[Elegir Model-Driven o Canvas según el caso](/practica/ip-app-009-model-driven-o-canvas)**.

**Práctica real en tu entorno (30 min):**

##### Práctica 4.1: Crear Primera Model-Driven App

**Paso 1: Crear la app dentro de tu solución del Módulo 2.** No crees otra solución ni otro Publisher.

1. En [make.powerapps.com](https://make.powerapps.com), con tu ambiente elegido: **Solutions** > tu solución.
2. **+ New** > **App** > **Model-driven app**. **Name** `Gestión Solicitudes TI` > **Create**. Se abre el diseñador de apps.
3. **+ Add page** > **Dataverse table**, marca **Solicitud TI** y **Contact** > **Add**. **Save**.

**Paso 2: Organizar la navegación** ([Learn: navegación de la app](https://learn.microsoft.com/power-apps/maker/model-driven-apps/app-navigation))

1. **Activa las áreas**, que vienen apagadas: **Settings** (barra de comandos) > **Navigation** > **Enable Areas**, y cierra **Settings**.
2. Panel izquierdo **Pages**. Debajo aparece el **selector de área** (un desplegable con el área actual). Elige el área que existe y, a la derecha, cambia su **Title** a `Solicitudes`.
3. Con `Solicitudes` elegida, crea dos grupos: **...** junto al título **Navigation** del panel > **New group** > **Title** `Operación`; repite con `Configuración`.
4. Arrastra la página **Solicitud TI** a `Operación` y **Contact** a `Configuración`.
5. En el selector de área, **New area** > **Title** `Reportes`. Con `Reportes` elegida en el selector (cada grupo se crea en el área elegida), **...** junto a **Navigation** > **New group** > **Title** `Análisis`. Queda vacío hasta el Paso 5.
6. **Save** y **Publish**.

```
Área: Solicitudes
   Grupo: Operación      → Página: Solicitud TI
   Grupo: Configuración  → Página: Contact
Área: Reportes
   Grupo: Análisis       → Página: Dashboard Solicitudes TI (Paso 5)
```

Categoría no lleva página: es una columna Choice, no una tabla.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Áreas, grupos y páginas de tu navegación | ___ |
| ¿La app figura como publicada en tu solución? | ___ |

---

## 🧩 Microlección 2 — Formularios y vistas: lo que ve quien captura y quien revisa

**¿Por qué existe esto?** El formulario organiza lo que ve quien captura; la vista, lo que ve quien revisa muchos registros. Con demasiadas pestañas o vistas sin filtro, la gente no los usa aunque funcionen.

**Práctica real en tu entorno (50 min):**

**Paso 3: Personalizar los formularios**

**3.1 Crear la columna que falta.** En tu solución > **Tables** > **Solicitud TI** > **Columns** > **New column**: **Display name** `Notas de Resolución`, **Data type** **Multiline Text** > **Save**.

**3.2 Formulario Main.** En **Solicitud TI** > **Forms**, abre **Information** (tipo *Main*). No borres **Título de Solicitud**, la columna principal. En el diseñador ([Learn: secciones](https://learn.microsoft.com/power-apps/maker/model-driven-apps/add-move-or-delete-sections-on-form)):
- **Renombrar** una pestaña o sección: selecciónala y cambia su **Label** a la derecha.
- **Añadir una sección:** selecciona una existente (la nueva va después) > **Components** > **Layout** > una sección de 1 columna.
- **Añadir una pestaña:** **Components** > **Layout** > **1-column tab** (trae una sección vacía).
- **Añadir o mover una columna:** arrástrala desde **Table columns**.

```
Pestaña General
   Sección Información Básica (la que ya existía): Título de Solicitud, Categoría, Prioridad, Estado
   Sección Detalles (nueva): Descripción, Solicitante, Asignado a
Pestaña Resolución (nueva)
   Sección Solución: Fecha Resolución, Notas de Resolución
Pestaña Timeline (nueva)
   Control Timeline (Components > Timeline): muestra notas y adjuntos, posibles porque
   marcaste Enable Attachments en el Módulo 2
```

**Save and publish** ([Learn: Timeline](https://learn.microsoft.com/power-apps/maker/model-driven-apps/set-up-timeline-control)).

**3.3 Business Rule: mostrar la resolución solo cuando corresponde.** Una Business Rule oculta columnas, no pestañas ni secciones (eso exige JavaScript).

1. **Solicitud TI** > **Business rules** > **Add business rule**. **Scope**: **All Forms** (mostrar u ocultar es una acción de formulario).
2. Condición: **Estado** igual a **Resuelta**; con **+ New** añade otra unida por **OR**: **Estado** igual a **Cerrada**. **Apply**.
3. Desde la pestaña **Components**, arrastra **Set Visibility** al **+** del **✓**: **Field** **Fecha Resolución** y la opción que la **muestra** > **Apply**. Repite con **Notas de Resolución**.
4. En el **+** del **✕**, otras dos **Set Visibility** con la opción que las **oculta**, cada una con **Apply**. La regla no se invierte sola.
5. Nombre `Mostrar resolución según estado` > **Save**. Ciérrala, selecciónala en la lista y **Activate**.
6. **Prueba:** en la tabla, **Forms** > **Information** > **Play** (o abre la app con **Play**). En una solicitud Nueva, Fecha Resolución y Notas de Resolución no se ven; cambia Estado a Resuelta y aparecen.

**3.4 Formulario Quick Create** ([Learn](https://learn.microsoft.com/power-apps/maker/model-driven-apps/create-edit-quick-create-forms)).

1. En la tabla, **Properties** > **Advanced options** > marca **Enable quick create forms** > **Save**.
2. **Forms** > **New form** > **Quick create form**, ponle nombre > **Create**.
3. Arrastra solo Título de Solicitud, Categoría, Prioridad y Descripción > **Save and publish**.
4. Pruébalo con **Play** > botón **Create** (o **+ New**) de la barra superior > Solicitud TI: se abre un panel corto. Si no ves ese botón, anota que el formulario existe; lo verás en el Lab 04 desde un Lookup o una subcuadrícula.

**Paso 4: Crear las vistas y los gráficos**

**Solicitud TI** > **Views** > **New view** > nombre > **Create**. Columnas con **+ View column**; filtro en el panel derecho > **Edit filters** > **Add** > **Add row** > columna, operador y valor (**Equals current user** no lleva valor) > **OK** (varias filas se unen con **And**); orden desde el encabezado de la columna, y un segundo criterio con **Then sort by** en el panel derecho (o Shift + clic en el encabezado, como en el Módulo 2). Termina con **Save and publish**.

Las vistas guardan su consulta en **FetchXML**, el formato interno de Dataverse, que ordena las Choice por el texto de la opción, no por su orden ([Learn](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/order-rows#choice-columns)); por eso se ordena por **SLA Horas** (Crítica = 4).

1. **"Solicitudes Activas":** Estado **Does not equal** Cerrada. Columnas: Título de Solicitud, Solicitante, Prioridad, SLA Horas, Estado, Fecha Solicitud. Orden: SLA Horas ascendente y luego Fecha Solicitud descendente.
2. **"Mis Asignaciones":** Asignado a **Equals current user** (quien tiene la app abierta; si no aparece escrito igual, elige el que diga *current user*) **y** Estado **Does not equal** Cerrada. Columnas: Título de Solicitud, Categoría, Prioridad, Fecha Solicitud. Orden: Fecha Solicitud ascendente.
3. **Dos gráficos:** **Solicitud TI** > **Charts** > **New chart** ([Learn](https://learn.microsoft.com/power-apps/maker/model-driven-apps/create-edit-system-chart)). Tiene dos pantallas. En la primera: **Column** Título de Solicitud (una columna que siempre tiene valor), **Aggregate** **Count: All** y el **Chart type** > **Next**. En la segunda, la categoría (eje horizontal, la columna por la que agrupas) > **Apply** > **Save** > **Publish**.
    - "Solicitudes por Estado": **Pie**, categoría **Estado**.
    - "Solicitudes por Prioridad": **Column**, categoría **Prioridad**.
    - El diseñador puede nombrar el gráfico solo, según las columnas elegidas: anota el nombre para el Paso 5.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Pestañas de tu formulario Main | ___ |
| Qué pasa con Fecha Resolución al cambiar Estado a Resuelta | ___ |
| El filtro exacto de "Mis Asignaciones" | ___ |

---

## 🧩 Microlección 3 — Dashboard y publicación: que otros lo vean

**¿Por qué existe esto?** Un dashboard le ahorra al gestor abrir vista por vista. Pero nada se ve hasta que lo publicas (**Publish all customizations** en tu solución), y otra persona solo usa la app si tiene un **rol de seguridad** con permisos sobre las tablas (Power Platform Admin Center > tu ambiente > **Settings** > **Users + permissions** > **Users** > **Manage security roles**) y la app está **compartida** con ella (**Apps** > **...** > **Share**). El detalle está en la Práctica 4.3.

**Práctica real en tu entorno (20 min):**

**Paso 5: Crear el dashboard y añadirlo a la app** ([Learn: dashboards](https://learn.microsoft.com/power-apps/maker/model-driven-apps/create-edit-dashboards))

1. En tu solución, **+ New** > **Dashboard** > **2-column overview**. **Name** `Dashboard Solicitudes TI`.
2. En un recuadro, icono de gráfico > **Record Type** Solicitud TI, **View** Solicitudes Activas, **Chart** Solicitudes por Estado (o el nombre que anotaste en el Paso 4) > **Add**.
3. En otro, igual con **Solicitudes por Prioridad** (o su nombre anotado).
4. En un tercero, icono de lista > Solicitud TI, **View** Solicitudes Activas > **Add**.
5. **Save** > **Close** > **Publish**.
6. En el diseñador de la app, **Pages**, área **Reportes**, selecciona el grupo **Análisis** > **Add page** > **Dashboard** > `Dashboard Solicitudes TI` > **Add**. Si queda en otro grupo, arrástrala a **Análisis**.
7. **Save** > **Publish** > **Play**, y comprueba que muestra datos.

**Ahora diagnostica — micropráctica (5 min):** **[Diagnosticar: la app está publicada pero mi compañero no la ve](/practica/ip-trb-004-app-no-visible-para-companero)**.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| Componentes de tu dashboard | ___ |
| Las dos cosas que necesita otra persona para usar tu app y dónde se configuran | ___ |

---

## 🔁 Reto de transferencia — Una vista y un gráfico para el jefe de TI, sin pasos

> **Requerimiento:** el jefe de TI quiere ver cada mañana las solicitudes de prioridad Crítica que todavía no tienen técnico asignado, y un gráfico que diga cuántas son.
> **Criterios de aceptación:** (1) una vista nueva con el filtro correcto y un nombre que diga para qué sirve; (2) un gráfico en tu dashboard que cuente esas solicitudes; (3) comprobar en la app publicada que aparecen.
> **Restricciones:** no modifiques las vistas existentes y no pases de 6 componentes en el dashboard.
> **Pistas si te atoras:** "sin técnico asignado" es Asignado a con el operador **Does not contain data**; un gráfico que cuenta usa **Count: All**.

**Ahora haz algo — transferencia guiada (8 min):** **[Transferir: una vista de críticas sin asignar](/practica/ip-app-010-transferir-vista-criticas)**.

**Si aún no tienes tenant:** escribe el filtro, el nombre de la vista y los pasos para publicarla.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| El filtro y el nombre de tu vista nueva | ___ |
| El número que mostró el gráfico | ___ |

#### 🔧 Profundización opcional

> No es requisito para avanzar. Hazla cuando ya puedas abrir tu app publicada y navegar por registros reales.

##### Práctica 4.2: Business Process Flow

*Crear la barra de etapas para el ciclo de vida de una solicitud*

Un **Business Process Flow (BPF)** muestra arriba del formulario una barra con **etapas** (*stages*); cada etapa tiene **pasos** (*steps*), y cada paso es una columna que la persona rellena. La persona avanza con el botón **Next Stage**. Un BPF **no cambia de etapa solo** cuando cambia el valor de una columna (por ejemplo, Estado): Learn indica que no añade lógica condicional ni automatización más allá de guiar la captura de datos y controlar la entrada a cada etapa ([Learn: introducción a los BPF](https://learn.microsoft.com/power-automate/business-process-flows-overview)).

> **Licencia:** para crear un BPF, Learn pide una licencia *per user* de Power Apps o Power Automate, o una de Dynamics 365 que lo incluya. Si tu ambiente no te deja crearlo, lee esta práctica sin hacerla.

0. **Antes:** crea en la tabla Solicitud TI la columna `Feedback` (**Data type:** Choice, opciones Satisfecho, Neutral, Insatisfecho), igual que creaste las Choice en el Módulo 2.
1. En tu solución: **New** → **Automation** → **Process** → **Business process flow**.
2. **Display name:** `Proceso Solicitud TI` (el **Name** se rellena solo). **Table:** Solicitud TI → **Create**. Se abre el diseñador con una primera etapa ya creada ([Learn: crear un BPF](https://learn.microsoft.com/power-automate/create-business-process-flow)).
3. **Etapas y pasos.** Para agregar una etapa, arrastra **Stage** desde la pestaña **Components** hasta un signo **+** del diseñador; escribe su nombre en **Properties** → **Apply**. Para ver los pasos de una etapa, haz clic en **Details** (abajo a la derecha de la etapa); para agregar uno, arrastra el componente de paso (**Data Step**; Learn lo llama *Step*) a la etapa, elige la columna en **Properties** y marca **Required** si debe rellenarse antes de pasar a la siguiente etapa → **Apply**.
   ```
   Etapa 1: Registro
      - Título de Solicitud
      - Categoría
      - Descripción

   Etapa 2: Asignación
      - Asignado a   (Required)
      - Prioridad

   Etapa 3: Resolución
      - Notas de Resolución
      - Fecha Resolución   (Required)

   Etapa 4: Cierre
      - Feedback
   ```
4. **Validate** → **Save** (mientras sea un borrador nadie puede usarlo) → **Activate**.
5. **Edit Security Roles** (barra de comandos del diseñador): por defecto solo **System Administrator** y **System Customizer** ven un BPF nuevo; da acceso a los roles de la Práctica 4.3.
6. Prueba: abre una solicitud en la app, rellena los pasos de la etapa y pulsa **Next Stage**.

> **Solo lectura (conceptos avanzados):** el diseñador también permite (a) una **Condition** entre dos etapas para ramificar el proceso según los pasos de la etapa anterior, (b) un componente **Workflow** que lanza un proceso automático al entrar o salir de una etapa, y (c) un **Action Step**, un botón dentro de la etapa que ejecuta una acción o un workflow cuando la persona lo pulsa. Mover la etapa automáticamente según el Estado exigiría automatizaciones fuera de este nivel.

##### Práctica 4.3: Configurar Seguridad

**Niveles de acceso** (para cada permiso eliges hasta dónde llega) ([Learn: roles y privilegios](https://learn.microsoft.com/power-platform/admin/security-roles-privileges)):
- **None**: ningún acceso.
- **User**: solo los registros que son tuyos (o que te compartieron). En algunos textos aparece como nivel *Basic*.
- **Business Unit**: los registros de tu unidad de negocio (tu "departamento" dentro de Dataverse).
- **Parent: Child Business Unit**: los de tu unidad y los de las unidades que dependen de ella.
- **Organization**: todos los registros del ambiente.

Además de Create, Read, Write y Delete, hay dos permisos que se olvidan a menudo: **Append** (vincular este registro con otro, por ejemplo elegir un Solicitante en la solicitud) y **Append To** (que otros registros se vinculen a este; lo necesita Contact para poder ser elegido como Solicitante).

1. **Crear los roles** (nombres con prefijo `SIT`, los mismos que usa el Lab 04): [Power Platform Admin Center](https://admin.powerplatform.microsoft.com) → **Manage** → **Environments** → tu ambiente → **Settings** → **Users + permissions** → **Security roles** → **+ New role**. Escribe el nombre, deja la unidad de negocio que viene y **deja activada** la opción **Include App Opener privileges for running Model-Driven apps**: sin los permisos mínimos de *App Opener*, un rol que solo tiene permisos sobre Solicitud TI **no puede abrir la app** ([Learn: crear un rol y privilegios mínimos](https://learn.microsoft.com/power-platform/admin/create-edit-security-role)) → **Save**. Después, en la pestaña de tablas, busca cada tabla y asigna sus permisos → **Save**.

   **Rol: SIT Solicitante**
    - Solicitud TI: Create (User), Read (Business Unit), Write (User), Append (User)
    - Contact: Read (Organization), Append To (Organization)
    - Si hiciste la tabla **Categoría Detallada** del Módulo 2 (Práctica 2.2): Read (Organization). La columna **Categoría** es una Choice, no una tabla, así que no lleva permisos propios.

   **Rol: SIT Técnico TI**
    - Solicitud TI: Create, Read, Write, Delete, Append, Append To (Organization)
    - Contact: Read, Append To (Organization)

   **Rol: SIT Administrador TI**
    - Solicitud TI: todos los permisos (Organization)
    - Contact: Read, Write, Append, Append To (Organization)
    - Da solo los permisos de las tablas que usa la app, no "todas las tablas".

2. **Asignar un rol a una persona y compartir la app:**
    - Power Platform Admin Center → **Manage** → **Environments** → tu ambiente → **Settings** → **Users + permissions** → **Users** → elige a la persona → **Manage security roles** → marca el rol → **Save**.
    - En Power Apps → **Apps** → **...** junto a tu app → **Share** → elige el rol o la persona → **Share** ([Learn: compartir una model-driven app](https://learn.microsoft.com/power-apps/maker/model-driven-apps/share-model-driven-app)).

3. **Probar los roles:**
    - Para probar de verdad necesitas **otra persona usuaria** en tu ambiente, con su licencia. Normalmente no puedes crearla tú: pídesela a un administrador de tu tenant. Si no tienes, deja esta prueba como lectura y guarda como evidencia la captura de los permisos de cada rol.
    - **No te quites a ti misma el rol System Administrator** para probar: podrías perder el acceso a tu propio ambiente. Mientras lo tengas, verás todo, aunque además te asignes un rol más limitado (los permisos de varios roles se suman).
    - Con otra persona usuaria: entra con su cuenta, comprueba qué solicitudes ve y qué botones (New, Delete) tiene activos.

### 💼 Caso Real de Negocio

**Escenario**: Sistema CRM de Gestión de Clientes para PyME

**Modelo de datos**:

- Account (Clientes)
- Contact (Personas de contacto)
- Opportunity (Oportunidades de venta)
- Quote (Cotizaciones)
- Lead (Prospectos)

**Business Process Flow**: Lead → Opportunity → Quote → Won/Lost

**Dashboards**:

- Embudo de ventas por etapa
- Top 10 clientes por revenue
- Actividades pendientes por vendedor

**Security**:

- Vendedores: Solo su cartera (Business Unit)
- Gerentes: Toda la región (Organization, read-only others)
- Dirección: Full access

**Automatización** (Power Automate):

- Lead asignado → Email bienvenida
- Opportunity en "Proposal" > 30 días → Alerta gerente
- Quote aceptada → Crear Deal en sistema ERP externo


### ✅ Buenas Prácticas
- Formularios con pocas pestañas (unas 3) y campos agrupados en secciones; Business Rules para mostrar columnas según el contexto.
- Vistas con 8-10 columnas como máximo y nombres que digan para qué sirven ("Revisar hoy", no "Vista 1").
- Navegación organizada por flujo de trabajo, no por tablas, y dashboards de 6 componentes como máximo.
- Todo dentro de tu solución, con una **Description** en cada componente; BPF solo para procesos realmente por etapas.

### ⚠️ Errores Comunes
- **Lo que ves:** otra persona no ve la app o no ve los datos.
  - **Causa probable:** le falta un rol de seguridad o la app no está compartida con ella.
  - **Qué hacer:** asígnale el rol en el Admin Center y comparte la app (Práctica 4.3).
- **Lo que ves:** cambiaste el formulario y la app sigue igual.
  - **Causa probable:** no publicaste.
  - **Qué hacer:** **Publish all customizations** en tu solución y vuelve a abrir la app.
- **Lo que ves:** el gráfico o la vista nuevos no aparecen en la app.
  - **Causa probable:** la app no está configurada para mostrar todos los gráficos o vistas de la tabla.
  - **Qué hacer:** en el diseñador de la app, selecciona Solicitud TI y marca el componente nuevo.
- **Lo que ves:** el BPF no aparece en el formulario.
  - **Causa probable:** no está activado o ningún rol tuyo tiene acceso.
  - **Qué hacer:** **Activate** y **Edit Security Roles** en su diseñador.

### 🧪 Criterios de Validación
- [ ] Model-Driven App publicada con navegación de 2 áreas
- [ ] Formulario Main reorganizado y formulario Quick Create
- [ ] Business Rule que muestra la resolución según el Estado, probada
- [ ] 2 vistas con filtro, columnas y orden
- [ ] Dashboard con 3 componentes dentro de la app
- [ ] Vista y gráfico de críticas sin asignar (reto)
- [ ] Decir qué necesita otra persona para usar la app y dónde se configura
- [ ] Explicar cuándo usar Model-Driven y cuándo Canvas

> **Después:** el [Lab 04](/labs/lab-04-model-driven-app) repite estas técnicas sobre las tablas del Lab 02 y añade la prueba de roles.
