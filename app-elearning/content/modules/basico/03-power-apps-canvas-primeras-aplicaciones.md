---
moduleId: 3
title: "Power Apps Canvas - Primeras Aplicaciones"
level: "basico"
certification: "PL-900"
estimatedMinutes: 15
practiceMinutes: 100
slug: "power-apps-canvas-primeras-aplicaciones"
lastVerified: "2026-11"
---
*Lectura: unos 15 min · Práctica: unos 100 min con el ambiente listo; la primera vez puede ser el doble o el triple*

### 🎯 Objetivo
Crear una Canvas App conectada a Dataverse, con lista, búsqueda, creación y edición de registros.

Al terminar tendrás:
- Una app de 3 pantallas sobre tu tabla **Solicitud TI** del Módulo 2, guardada y publicada.
- Las fórmulas que el Módulo 7 va a mejorar: la búsqueda, el guardado y el detalle.

Las variables y las colecciones se ven a fondo en el Módulo 7.

### 📖 Conceptos Clave
- **Canvas App:** la diseñas pantalla por pantalla sobre un lienzo en blanco (en una Model-Driven, Power Apps arma la interfaz a partir de las tablas; la verás en el Módulo 4).
- **Screen y control:** cada pantalla de la app (**Screen**) contiene controles: **Text input** (donde se escribe), **Label** (texto que se muestra), **Button**, **Gallery** (lista que repite el mismo diseño por registro) y **Form** (*Edit form* para crear o editar, en modo lectura para solo ver).
- **Propiedad y fórmula:** cada control tiene propiedades (su texto, sus datos, qué pasa al pulsarlo). Se eligen en la lista de propiedades, a la izquierda de la barra de fórmulas, y se escriben en **Power Fx**, un lenguaje de fórmulas parecido al de Excel. `Items` dice qué datos muestra una Gallery; `OnSelect`, qué pasa al pulsar.
- **Data source y conector:** el origen de datos es de donde la app lee y donde guarda (tu tabla de Dataverse); el conector es lo que la deja hablar con un servicio (Dataverse, SharePoint, Outlook…).
- **Variables y colecciones:** `Set` crea una variable global (sirve en todas las pantallas), `UpdateContext` una de contexto (solo en su pantalla) y una *Collection* es una tabla temporal en memoria. Este módulo apenas las usa.
- **Delegación:** que el servidor haga el filtro. Si una función no es delegable, la app solo revisa los primeros 500 registros (ampliable a 10.000 en **Settings**) y el editor lo avisa con una línea azul bajo la fórmula.

**Fórmulas que vas a escribir hoy:**

| Fórmula | Qué hace |
|---|---|
| `Search(tabla, texto, columnas)` | Filas cuyo texto contiene lo escrito; con el cuadro vacío, todas |
| `Filter(tabla, condición)` | Filas que cumplen una condición |
| `LookUp(tabla, condición)` | Un solo registro, el primero que cumple |
| `ThisItem` | En una Gallery, el registro de esa fila |
| `galSolicitudes.Selected` | El registro que se tocó en la Gallery |
| `Navigate(pantalla, ScreenTransition.Cover)` / `Back()` | Ir a una pantalla / volver a la anterior |
| `SubmitForm`, `NewForm`, `EditForm`, `ViewForm`, `ResetForm` | Guardar el formulario, ponerlo en modo nuevo, edición o lectura, descartar cambios |
| `FormMode.New` / `.Edit` / `.View` | Los tres modos de un formulario |
| `Notify(texto, NotificationType.Error)` | Muestra un aviso arriba de la pantalla |
| `User().Email` | El correo con el que entró quien usa la app |

**Comillas:** las simples encierran nombres con espacios o tildes (`'Título de Solicitud'`); las dobles, texto (`"Nueva"`). Una columna **Choice** no se compara con el texto de su etiqueta sino con su opción: `Estado = 'Estado (Solicitudes TI)'.Nueva` (escribe `'Estado (` y elige lo que te propone el editor; si no aparece nada, quizá creaste una *global choice*: escribe su nombre y un punto).

> **Si tu Power Apps Studio usa coma decimal** (por ejemplo, navegador en español de España o Colombia), los argumentos se separan con `;` y las fórmulas se encadenan con `;;`. Si el editor marca error al pegar, cambia los separadores ([Interfaz en español e inglés](/recursos/interfaz-espanol-ingles)).

### 👨‍💻 Actividades Prácticas

Construyes tu app en tres bloques: lista, creación y detalle. Usas la tabla **Solicitud TI** del Módulo 2, donde Categoría es una Choice (en el Lab 02 es una tabla aparte). En las fórmulas, la tabla va en plural, `'Solicitudes TI'`. Los controles llevan prefijo de tipo: `scr` pantallas, `gal` galerías, `txt` cuadros de texto, `frm` formularios y `btn` botones. Para renombrar uno: panel **Tree view** (izquierda), **⋯** junto al control > **Rename**.

Los menús se nombran en inglés (si tu Studio está en español, **Insert** = **Insertar**); las funciones y propiedades se escriben siempre igual. Usa los controles **clásicos**: si en **Insert** ves una categoría **Classic**, inserta desde ahí. **F5** abre la vista previa y **Esc** vuelve al editor. Las microprácticas no necesitan tenant.

## 🧩 Microlección 1 — La pantalla de lista: Gallery y búsqueda

**¿Por qué existe esto?** Una lista sin búsqueda deja de servir en cuanto hay unas decenas de registros. La fórmula de `Items` es lo que conecta la pantalla con los datos.

**Ahora haz algo — micropráctica (6 min):** **[Elegir la fórmula de filtro correcta](/practica/ip-app-001-formula-filtro-productos)**.

**Práctica real en tu entorno (30 min):**

##### Práctica 3.1: Primera Canvas App - Lista de Solicitudes TI

**Paso 1: Configuración inicial**

1. En [make.powerapps.com](https://make.powerapps.com), comprueba que estás en tu ambiente del curso (se cambia en la página de inicio, antes de abrir la app).
2. **Create** > **Create from blank** > **Tablet size**. Si pide nombre, `Mi App Solicitudes` > **Create**. Se abre Power Apps Studio con **Screen1**.
3. Renombra **Screen1** a `scrInicio`.
4. Conecta la tabla: menú **Data** > **Add data**, busca `Solicitud` y elige **Solicitud TI** (si no aparece, busca el conector **Microsoft Dataverse** y elígela ahí). Si no la encuentras, casi siempre estás en otro ambiente.

**Paso 2: Pantalla de Listado**

1. **Cuadro de búsqueda:** **Insert** > `Text input`, arriba de la pantalla. Renómbralo `txtBusqueda`. Si su propiedad `Default` trae un texto (como `"Text input"`), déjala en `""`: si no, la búsqueda filtra por ese texto y la lista sale vacía. En `HintText` puedes poner `"Buscar…"`.
2. **Gallery:** **Insert** > `Vertical gallery`, debajo, ocupando el resto de la pantalla. Renómbrala `galSolicitudes`. En el panel de la derecha, en **Items** (o **Data source**), elige **Solicitudes TI** ([Learn: agregar una galería](https://learn.microsoft.com/power-apps/maker/canvas-apps/add-gallery)). En **Layout**, elige uno con tres textos por fila.
3. **Qué muestra cada fila.** La primera fila es la *plantilla*: lo que cambies en ella se repite en todas. En **Tree view**, despliega `galSolicitudes` y selecciona cada etiqueta (`Title1`, `Subtitle1`, `Body1`; el número puede cambiar). En su propiedad `Text` escribe:
    - Título: `ThisItem.'Título de Solicitud'`
    - Subtítulo: `ThisItem.Categoría`
    - Cuerpo: `Text(ThisItem.'Fecha Solicitud', "dd/mm/yyyy")`

    Si falta una etiqueta, haz clic en el lápiz de la primera fila e inserta un `Label`: queda dentro de la plantilla.
4. **Búsqueda.** Selecciona la Gallery completa (`galSolicitudes` en **Tree view**, no una etiqueta) y reemplaza su `Items` por:
   ```javascript
   // Busca lo escrito en txtBusqueda en el título y la descripción; vacío = todas
   Search(
       'Solicitudes TI',
       txtBusqueda.Text,
       'Título de Solicitud', Descripción
   )
   ```
   Si en otros materiales ves las columnas de `Search` entre comillas dobles, es la forma antigua; hoy se escriben por su nombre.
5. **Botón:** **Insert** > `Button`, junto al buscador. Renómbralo `btnNueva` y pon su texto en `Nueva Solicitud`. Su `OnSelect` lo pones en el Paso 3.
6. **Prueba:** **F5**, escribe una palabra que esté en un título y mira cómo cambia la lista.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| La fórmula de `Items` de tu Gallery | ___ |
| Filas con el buscador vacío y con una palabra que existe (di cuál) | ___ |
| ¿Viste la línea azul de delegación? ¿En qué fórmula? | ___ |

---

## 🧩 Microlección 2 — Crear un registro: formulario y navegación

**¿Por qué existe esto?** Crear datos es la mitad de una app. Lo delicado es *cuándo* cambiar de pantalla: si la app navega antes de saber que el guardado funcionó, el usuario cree que guardó algo que no se guardó. Por eso el `Navigate` va en el `OnSuccess` del formulario, no en el botón.

**Ahora haz algo — micropráctica (6 min):** **[Navegación y formulario](/practica/ip-app-002-navegacion-formulario)**.

**Práctica real en tu entorno (20 min):**

**Paso 3: Pantalla de Creación**

1. **New screen** > **Blank**; renómbrala `scrNueva`.
2. **Insert** > `Edit form`, ocupando casi toda la pantalla (deja sitio abajo para dos botones). Renómbralo `frmNueva`.
    - **Data source**: **Solicitudes TI**.
    - **Edit fields** > **Add field**: marca **Título de Solicitud**, **Descripción**, **Categoría** y **Prioridad** > **Add**. Si ya aparecían otros campos, puedes dejarlos.
    - En la lista de propiedades, `DefaultMode` = `FormMode.New` (arranca vacío, listo para un registro nuevo).
3. Inserta dos botones debajo, `btnGuardar` (texto `Guardar`) y `btnCancelar` (texto `Cancelar`), y escribe:
   ```javascript
   // OnSelect de btnGuardar: envía el registro. Aquí NO se navega: aún no sabemos si se guardó
   SubmitForm(frmNueva)

   // OnSuccess de frmNueva: solo se ejecuta si Dataverse confirmó el guardado
   Navigate(scrInicio, ScreenTransition.UnCover)

   // OnFailure de frmNueva: se ejecuta si Dataverse rechaza el guardado; muestra el motivo
   // (si falta un campo requerido no llega a enviarse: el aviso sale en rojo bajo ese campo)
   Notify("No se pudo guardar: " & frmNueva.Error, NotificationType.Error)

   // OnSelect de btnCancelar: descarta lo escrito y vuelve a la lista
   ResetForm(frmNueva);
   Navigate(scrInicio, ScreenTransition.UnCover)
   ```
   `OnSuccess` y `OnFailure` son propiedades del formulario: selecciona `frmNueva` y elígelas en la lista de propiedades.
4. Vuelve a `scrInicio` y pon en el `OnSelect` de `btnNueva`:
   ```javascript
   // Tras guardar, el formulario pasa solo a modo Edit: NewForm lo deja vacío otra vez
   NewForm(frmNueva);
   Navigate(scrNueva, ScreenTransition.Cover)
   ```
5. **Prueba:** **F5**, crea una solicitud y comprueba que aparece en la lista. Luego intenta guardar otra sin **Categoría** (es requerida desde el Módulo 2): el formulario la marca en rojo, no guarda y no cambia de pantalla.

**Ahora diagnostica — micropráctica (6 min):** **[Diagnosticar: el formulario "guardó" pero el registro no aparece](/practica/ip-app-007-formulario-no-guarda)**.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| El `OnSelect` de tu botón Guardar | ___ |
| Qué pasó al guardar sin Categoría (¿cambió de pantalla? ¿qué aviso viste y dónde?) | ___ |
| Título del registro nuevo que aparece en la lista | ___ |

---

## 🧩 Microlección 3 — Detalle y edición de un registro

**¿Por qué existe esto?** Casi toda app de datos es el mismo trío: lista, crear y ver/editar. La pantalla de detalle sabe qué mostrar porque su formulario usa como `Item` el registro que se tocó en la lista: `galSolicitudes.Selected`.

**Práctica real en tu entorno (20 min):**

**Paso 4: Pantalla de Detalles**

1. **New screen** > **Blank**; renómbrala `scrDetalle`.
2. **Insert** > `Edit form`, renómbralo `frmDetalle`, **Data source** **Solicitudes TI** y los mismos campos del Paso 3 más **Estado**.
    - `Item` = `galSolicitudes.Selected`
    - `DefaultMode` = `FormMode.View` (se ve, pero no se puede escribir)
3. Tres botones debajo, con su `OnSelect`:
    - `btnEditar` (`Editar`): `EditForm(frmDetalle)`
    - `btnGuardarDetalle` (`Guardar`): `SubmitForm(frmDetalle)`
    - `btnVolver` (`Volver`): `ResetForm(frmDetalle); ViewForm(frmDetalle); Back()` (descarta lo que no se guardó y deja el detalle en modo lectura para la próxima vez; `DefaultMode` solo se aplica al reiniciar el formulario)

    Y en el `OnSuccess` de `frmDetalle`: `ViewForm(frmDetalle)`, para volver a modo lectura tras guardar.
4. En `scrInicio`, selecciona la Gallery completa y pon en su `OnSelect`: `Navigate(scrDetalle, ScreenTransition.Cover)`. La Gallery recuerda la fila tocada en `Selected`.
5. **Prueba:** **F5**, toca una solicitud, **Editar**, cambia la descripción, **Guardar** y **Volver**. Abre otra y comprueba que el detalle cambia.

**Paso 5: Guardar y publicar.** Arriba a la derecha, **Save**; después **Publish** (al lado) > **Publish this version**. Hasta que publicas, quien abra la app no ve tus cambios.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| El `Item` de tu formulario de detalle | ___ |
| Las tres pantallas de tu app y cómo pasas de una a otra | ___ |
| ¿Publicaste? Fecha y hora de la versión | ___ |

---

## 🔁 Reto de transferencia — La app del técnico, sin pasos

> **Requerimiento:** los técnicos de soporte usarán tu app y cada uno debe ver **solo las solicitudes asignadas a él**, con un contador arriba que diga "Mis pendientes: N".
> **Criterios de aceptación:** (1) la Gallery muestra solo las solicitudes asignadas a quien abre la app; (2) el contador cuenta lo que muestra la Gallery, no toda la tabla; (3) el buscador sigue funcionando sobre la lista filtrada.
> **Restricciones:** ni una app por técnico ni ocultar filas con `Visible = false` (los datos de los demás seguirían cargados). Filtrar en la app mejora la experiencia, pero no es seguridad: quién puede leer qué datos lo deciden los roles de seguridad de Dataverse.
> **Pistas si te atoras:**
> 1. Primero pon tu propio usuario en **Asignado a** en 2 o 3 solicitudes (añade ese campo a `frmDetalle` con **Edit fields** > **Add field**, o edítalo en make.powerapps.com > **Tables** > Solicitud TI > **Edit**); si no, la lista saldrá vacía y no sabrás si la fórmula funciona.
> 2. `'Asignado a'` es un Lookup a **User**: guarda un usuario, no un texto. Compara su correo: `'Asignado a'.'Primary Email' = User().Email`. Si la lista sale vacía, muestra `User().Email` en una etiqueta y compáralo con tu **Primary Email**: a veces no coinciden.
> 3. Pon el filtro dentro del `Search`: `Search(Filter('Solicitudes TI', condición), txtBusqueda.Text, 'Título de Solicitud', Descripción)`.
> 4. El contador: `"Mis pendientes: " & CountRows(galSolicitudes.AllItems)` (`AllItems` son las filas que la Gallery tiene cargadas).

**Ahora haz algo — transferencia guiada (8 min):** **[Transferir: cada técnico ve solo lo suyo](/practica/ip-app-008-transferir-solo-lo-asignado)**.

**Si aún no tienes tenant:** escribe las dos fórmulas (la de `Items` y la del contador) y explica por qué ocultar filas no es lo mismo que filtrarlas.

**Evidencia a reportar:**

| Campo | Tu valor |
|---|---|
| La fórmula de `Items` de la Gallery filtrada | ___ |
| La fórmula del contador y el número que mostró | ___ |

#### 🔧 Profundización opcional

> No es requisito para avanzar. Filtro por estado, modo oscuro, colecciones y diseño adaptable; las variables y colecciones se explican en el Módulo 7.

##### Práctica 3.2: Interactividad y Variables

*Agregar filtros dinámicos*

1. **Insertar Dropdown para filtrar por Estado** (nómbralo `drpEstado`)
   ```javascript
   // Items del Dropdown: Distinct devuelve una tabla de una columna llamada Value
   // con cada opción de Estado una sola vez (pon AllowEmptySelection en true para poder dejarlo vacío)
   Distinct('Solicitudes TI', Estado)
   
   // Items del Gallery: el filtro por estado va DENTRO del Search, para no perder el buscador
   // drpEstado.Selected.Value ya es la opción de Estado (no su texto), así que se compara directo con la columna
   Search(
       Filter(
           'Solicitudes TI',
           IsBlank(drpEstado.Selected) || Estado = drpEstado.Selected.Value
       ),
       txtBusqueda.Text,
       'Título de Solicitud', Descripción
   )
   ```

2. **Contador de solicitudes**
    - Insertar Label
    - Text: `"Total: " & CountRows(galSolicitudes.AllItems)`

3. **Variable para modo oscuro**
   ```javascript
   // Button Toggle Dark Mode
   OnSelect: UpdateContext({IsDarkMode: !IsDarkMode})
   
   // Fill de Screen
   If(IsDarkMode, Color.Black, Color.White)
   
   // Color de Labels
   If(IsDarkMode, Color.White, Color.Black)
   ```

##### Práctica 3.3: Collections y Datos Locales

*Crear app de calculadora de presupuestos*

1. **Inicializar Collection en App.OnStart**
   ```javascript
   // ClearCollect(nombreColeccion, registro1, registro2, ...) vacía y llena una tabla en memoria (Collection)
   // Cada { } es un registro con sus columnas; a diferencia de Dataverse, vive solo en el dispositivo
   ClearCollect(
       ColPresupuestoItems,
       {Item: "Laptops", Cantidad: 0, PrecioUnit: 1200, Total: 0},
       {Item: "Monitores", Cantidad: 0, PrecioUnit: 300, Total: 0},
       {Item: "Mouses", Cantidad: 0, PrecioUnit: 25, Total: 0}
   )
   ```

2. **Gallery editable con input boxes**
    - Text Input para Cantidad (nómbralo `txtCantidad`)
    - OnChange de Input:
   ```javascript
   // UpdateIf(coleccion, condición, cambios) actualiza solo las filas que cumplen la condición
   // Value() convierte el texto del input a número para poder multiplicar
   UpdateIf(
       ColPresupuestoItems,
       Item = ThisItem.Item,
       {
           Cantidad: Value(txtCantidad.Text),
           Total: Value(txtCantidad.Text) * ThisItem.PrecioUnit
       }
   )
   ```

3. **Label Total General**
   ```javascript
   // Sum(coleccion, columna) suma una columna numérica de todas las filas; Text() la formatea como moneda
   "Total: $" & Text(Sum(ColPresupuestoItems, Total), "$#,##0.00")
   ```

##### Práctica 3.4: Responsive Design

1. Usar contenedores (Insert > Container)
2. Configurar propiedades de layout:
    - LayoutDirection: Vertical / Horizontal
    - LayoutAlignItems: Start, Center, End
    - LayoutGap: 10

3. Usar formulas con Screen.Width:
   ```javascript
   // Gallery Width responsive
   If(Screen.Width < 768, Screen.Width - 20, Screen.Width * 0.6)
   ```

### 💼 Caso Real de Negocio

**Empresa:** Hotel Boutique Terramar — 5 sedes en Colombia, 90 empleados operativos  
**Problema:** El control de visitas a oficinas administrativas era un cuaderno manual. Sin trazabilidad de quién ingresó, a qué hora salió, ni a quién visitó. En una auditoría de seguridad, detectaron que personas no autorizadas habían accedido a zonas restringidas sin registro.  
**Consecuencia:** Brecha de seguridad física, riesgo para datos confidenciales de huéspedes, no cumplían política de seguridad corporativa.

**Solución con Canvas App:**
- App en tablet en recepción: el visitante ingresa nombre, empresa, persona a visitar y foto (cámara integrada)
- Al registrar entrada: notificación automática al empleado visitado (Teams/email) para confirmar autorización
- Registro en Dataverse con timestamp de entrada y salida
- Galería de visitas activas visible para el recepcionista
- Botón de "marcar salida" que calcula duración de visita
- Restricción: si el empleado no confirma en 5 minutos, el flujo escala al jefe de seguridad

**Resultados:**
- Control de acceso en tiempo real desde el primer día de implementación
- Registro digital de 100% de las visitas con foto y hora exacta
- Tiempo de implementación: 2 semanas (1 desarrollador junior Power Platform)
- Costo: $0 adicional — incluido en licencias Microsoft 365 ya existentes


### ✅ Buenas Prácticas
- Nombres con prefijo de tipo (`btnGuardar`, `galSolicitudes`, `txtBusqueda`) y comentarios `//` en las fórmulas que no se entienden solas.
- Navegar en el `OnSuccess` del formulario, nunca justo después de `SubmitForm`, y avisar de los errores con `Notify`.
- Filtrar en el servidor con funciones delegables (`Filter`, `Search`, `Sort`) y vigilar la línea azul.
- Filtrar en la app no protege los datos: la seguridad va en los roles de Dataverse.

### ⚠️ Errores Comunes
- **Lo que ves:** la app vuelve a la lista como si hubiera guardado, pero el registro no existe y no hay error.
  - **Causa probable:** `Navigate` va justo después de `SubmitForm` en el botón.
  - **Qué hacer:** deja solo `SubmitForm` en el botón y pasa el `Navigate` al `OnSuccess` del formulario (Paso 3).
- **Lo que ves:** la Gallery no muestra todos los registros o se corta en 500.
  - **Causa probable:** una función no delegable (lo avisa la línea azul).
  - **Qué hacer:** usa `Filter` o `Search` con operadores delegables (`=`, `<>`, `>`, `<`, `And`, `Or`).
- **Lo que ves:** error de tipos al comparar una Choice con `"Nueva"`.
  - **Causa probable:** comparas la columna con el texto de la etiqueta.
  - **Qué hacer:** compárala con su opción: `'Estado (Solicitudes TI)'.Nueva`.
- **Lo que ves:** "Name conflict" o la fórmula no reconoce una columna con espacios.
  - **Causa probable:** falta encerrar el nombre en comillas simples.
  - **Qué hacer:** escribe `ThisItem.'Título de Solicitud'`.

### 🧪 Criterios de Validación
- [ ] App con 3 pantallas (lista, nueva y detalle) y navegación entre ellas
- [ ] Gallery con datos de Dataverse y búsqueda funcionando
- [ ] Formulario que crea registros y otro que los muestra y edita
- [ ] Al guardar con un campo requerido vacío, el formulario marca el campo y la app no cambia de pantalla
- [ ] Gallery filtrada por el usuario que abre la app, con su contador (reto)
- [ ] App guardada y publicada
- [ ] Explicar la diferencia entre Canvas y Model-Driven
- [ ] Explicar qué es la delegación y qué indica la línea azul

> **Después:** en el [Lab 03](/labs/lab-03-canvas-primera-app) construyes otra app, sobre las tablas del Lab 02, con las mismas ideas. Esta se queda como está: el Módulo 7 la mejora.
