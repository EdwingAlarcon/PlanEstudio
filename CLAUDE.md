# CLAUDE.md

## Piloto Learning by Doing — Módulos 11, 10 y 13 (2026-09-21 → 2026-10-06)

Antes de una eventual migración masiva del curso hacia una arquitectura "aprender haciendo", se
validó el enfoque en tres módulos piloto. **Fase 0 (correcciones estructurales, cerrada):** se
eliminaron 11 dependencias cruzadas objetivamente rotas del campo `prerequisites` de labs — 9 labs
de Arquitecto (N4) y 1 de N6 que gateaban sobre el Módulo 60/53 (transversales D365/IA, que por
diseño no deben gatear ni ser gateados por los 4 niveles de certificación), y 1 lab de Intermedio
(lab-62) que gateaba sobre un módulo de Avanzado (Módulo 20) sin que su propio cuerpo lo
mencionara. También se completó el Módulo 68 (RPA) con pasos reales de instalación de Power
Automate for desktop, cerrando un cruce de referencias roto con `GUIA_HERRAMIENTAS_WORKSTATION.md`.
**Piloto 1 (Módulo 11, Power Automate Avanzado):** reescrito en microlecciones con práctica
continua, evidencia de tenant estructurada, pistas escalonadas con gating real
(`getHintUnlockState` — pista N exige un intento nuevo tras revelar pista N-1; "Ver solución"
bloqueado hasta agotar las 3), troubleshooting síntoma-primero y un reto de transferencia. **Piloto
2 (Módulo 10, Canvas Apps — Componentes y Reutilización):** mismo patrón aplicado por primera vez a
una interfaz visual (Power Apps Studio) en vez de un editor de lógica — valida la hipótesis con una
observación menor: el reto "sin pasos" depende más de que el alumno ya sepa usar controles como
Timer, mitigado con pista cruzada a la micropráctica anterior. **Piloto 3 (Módulo 13, JavaScript y
PCF Básico):** mismo patrón aplicado a código de cliente (JS de formulario + control PCF en
TypeScript/React) en vez de una interfaz visual o un editor de lógica. Resolvió primero la
inconsistencia curricular que lo bloqueaba — el prerrequisito de JavaScript enlazaba directo al
Módulo 56 (Nivel IA, transversal, no alcanzable en la ruta de certificación pura) — creando el
recurso puente `/recursos/fundamentos-js-ts-react-para-pcf` (cubre TypeScript/React mínimo sin
duplicar contenido; remite a Módulo 56 solo como profundización opcional de JS puro), con el mismo
patrón que ya usan los puentes de C#/.NET y TypeScript/React para PCF Avanzado. El "Caso Real de
Negocio" del Módulo 13 se mantuvo textualmente idéntico porque las preguntas de diagnóstico de caso
(`appliesTo: "caso"`) referencian sus hechos exactos. Los tres pilotos reutilizan el motor de
prácticas interactivas existente (`interactive-practices.ts`) y `pilot-mastery.ts`, generalizado a
`calculatePilotMastery(records, config)` para no duplicar lógica entre módulos — sin tipos de
práctica (engine) ni stores nuevos; Módulo 13 sí agregó un **dominio** nuevo (`javascript`) al
catálogo porque ninguno de los 6 dominios existentes describe código de cliente JS/TS/PCF. Se
agregaron 9 prácticas nuevas en total (IP-PA-005/006, IP-APP-004/005/006, IP-JS-001/002/003/004),
subiendo el tope del piloto de 15 a 24 en `validate-interactive-practices.ts` y
`interactive-practices.test.ts`. No se tocó ningún otro módulo ni las Fases 1-6 del rediseño más
amplio, que siguen pendientes de aprobación explícita. Su definición **no se conservó** del plan
original; la propuesta vigente (2026-10-08) está en `PROPUESTA_FASES_APRENDER_HACIENDO.md`. **Fase 1 hecha**
(línea base: 3/76 módulos con reto de transferencia; `npm run audit:lbd`; tope de prácticas en
`MIN/MAX_INTERACTIVE_PRACTICES`, hoy 12-149, que solo sube al aprobar cada fase). **Fase 2 (contenido completo, falta
la prueba de cierre):** Módulos 1 a 8 migrados (11/76 = 14,5%; +3 prácticas IP-DV-005, IP-TRB-003, IP-DV-006 en el
M1, +1 IP-DV-007 en el M2, +2 IP-APP-007, IP-APP-008 en el M3, +3 IP-APP-009, IP-TRB-004, IP-APP-010 en el M4, +1
IP-PA-007 en el M5, +4 IP-DV-008, IP-DV-009, IP-TRB-005, IP-DV-010 en el M6, +3 IP-APP-011, IP-APP-012, IP-APP-013
en el M7 y +3 IP-DV-011, IP-TRB-006, IP-DV-012 en el M8). Errores de contenido corregidos (verificados en Microsoft Learn): M6, con dirección Single el filtro
viaja del lado "uno" al "muchos"; M7, `StartsWith` sí es delegable en Dataverse y `Len` no. El `Text(...ID, "000000")` del
M7 (el ID de Dataverse es un GUID) se resolvió el 2026-11-01 con una columna Autonumber; ese día se corrigió todo el
Nivel Básico contra Learn (enumeraciones de Choice en Power Fx, límite de filas 10.000, medidas DAX; ver `SPRINT_HANDOFF.md`). **Prueba como principiante hecha** (2026-10-08, 4 agentes sin
contexto; simulación, no una persona real): el obstáculo principal son pasos de interfaz demasiado escuetos y tiempos
subestimados, anteriores a esta migración. Se corrigieron los fallos verificables (retos, `SLA Horas`, Publisher, vista
del M2, tiempos) y el resto está en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §7. **Fase 2 CERRADA el 2026-11-01 por decisión del usuario**, con una segunda
prueba simulada (4 agentes, protocolo paso a paso; no es una persona real) y sus hallazgos corregidos contra Learn
(`PROPUESTA_FASES_APRENDER_HACIENDO.md` §8). El ambiente del curso se crea ahora en English (United States). **Fase 3 HECHA el 2026-11-01** (aprobada por el usuario): Módulos 9, 12, 14, 15, 16 y 17 migrados, así que el Nivel
Intermedio queda entero con el patrón (17/76 módulos con reto de transferencia, 22,4%). +18 prácticas (IP-DV-013 a 018,
IP-TRB-007 a 012, IP-PA-008/009, IP-APP-014/015 e IP-CS-001/002) y dominio nuevo `copilot-studio` (prefijo `CS`), porque
ningún dominio describía Copilot Studio. Caso Real de los 6 módulos sin cambios; errores de contenido corregidos contra
Learn (OpenAPI solo 2.0, RLS solo restringe a Viewers, Lock/Unlock no corre en servidor, triggers de Child Flow y de agent
flow, Competitor/Opportunity no existen sin apps de D365, entre otros) y las preguntas del banco que chocaban, actualizadas.
La prueba simulada de la Fase 3 (persona "Andrés", 3 agentes) se hizo después, el mismo día, y sus hallazgos se corrigieron (`PROPUESTA_FASES_APRENDER_HACIENDO.md` §9). Ese mismo día se cerraron los pendientes de la Fase 2:
Labs 04 y 05 clic a clic, columna principal (se lee en **Advanced options** > **Schema name** y los labs remiten al nombre
anotado), etiquetas confirmadas o neutras, Caso Real del Suplemento 1B, M5 y M6 al día junto con sus preguntas, y
**LAB-06 de Power BI**, primer lab con `optional: true` en el frontmatter (se lista, pero `getLabsForLevel` lo excluye del
certificado y de `/progreso`). **Fases 4, 5 y recorte de la Fase 6 HECHAS el 2026-11-01** (aprobadas por el usuario):
Avanzado (18-30, código verificado contra Learn; el C# no se compiló, no hay SDK de .NET), Arquitecto (31-41, "decidir y
defender" con rúbrica) e IA 43, 44, 46, 54 y 55 (fallo y corrección), así que **46/76 módulos** tienen reto de
transferencia (60,5%). +87 prácticas (39 + 33 + 15; total 149) y dominios nuevos `alm`, `plugins`, `power-pages`,
`integracion`, `arquitectura`, `dynamics-365` e `ia`. Caso Real de todos sin cambios; banco en 891 (preguntas que chocaban
con Learn, reescritas). Labs alineados: 19, 22, 23, 32, 51, 53, 63, 65, 75. Etiquetas que siguen sin poder confirmarse en
Learn: inventario en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §9. **Fase 7 (resto de IA, D365 y RPA) HECHA el 2026-11-05**
(aprobada por el usuario el 2026-11-01): con ella **76/76 módulos** tienen microlecciones y reto de transferencia (100%), el
banco llega a **239 prácticas interactivas** (`MAX_INTERACTIVE_PRACTICES` fijado a ese total exacto) y hay dominios nuevos
`ia`, `dynamics-365` y `rpa`. El cierre de RPA (Módulos 75 y 76, +IP-RPA-025 a 030) tiene variante en papel donde Learn
exige licencia (disparar un desktop flow desde un cloud flow); LAB-110 y LAB-111 se corrigieron contra Learn. Lo no
verificado y los 404 de Learn están en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §10, junto con la prueba simulada de los
Módulos 75 y 76 (2 evaluadores sin contexto; simulación, no una persona real) y sus hallazgos corregidos; los demás módulos
de la Fase 7 no tienen prueba simulada registrada. El banco de prácticas tiene una **prueba de contrato** (`interactive-practices-contract.test.ts`: la respuesta de referencia puntúa `correct`, la pista 3 de cada diagnóstico también y repetir el síntoma no puntúa; `evaluateDebug` no cuenta los términos que ya están en el síntoma) y el sandbox `SIT Registro Legacy` tiene un panel cerrado **Registro de actividad (para tu evidencia)** (`rpa-sandbox-activity.ts`) que cuenta los intentos de **Registrar** por solicitud, y los módulos 74 y 75 lo usan como evidencia. Su contenido solo se monta con el panel abierto, para no añadir texto a la página que PAD automatiza.

## Rediseño de la experiencia guiada e interfaz ES/EN — 2026-11-11 (tarde)

Auditoría UX/pedagógica y cambios aplicados (sin quitar contenido): (1) **Barra lateral** de 50 enlaces a ~15: botón
**Siguiente paso**, Inicio/Mi ruta/Mi progreso, **Temario** (4 niveles numerados + especializaciones) y grupos plegables
**Practicar** y **Explorar**; recursos y guías de empleo pasan a la página nueva `/recursos` (`resource-catalog.ts`,
un test exige que cada recurso esté en un grupo). (2) **Inicio** con una sola acción (`GuidedHomeClient`), repaso del día
y "Tu recorrido"; se retiraron Acceso rápido, dominios y la tarjeta Continuar duplicada. (3) **Siguiente paso más allá
de Fundamentos**: antes se quedaba en "Descubre tu ruta"; ahora `getNextBestAction` recibe el temario
(`learning-path.ts`, `CurriculumProvider` en el layout, hook `useNextBestAction`) y sigue la ruta elegida o la cadena
de certificación. Bug corregido: con ruta elegida, el quiz de Fundamentos nunca contaba como hecho. (4) **Módulo** en
tres pasos (Aprende y haz → Practica → Comprueba) con índice; suplementos y repasos "(opcional" plegados
(`module-sections.ts`); el diagnóstico de caso, plegado. (5) **Interfaz ES/EN**: selector "Interfaz de tu ambiente"
(Ambos/Español/Inglés, store `planestudio.ui-language.v1`, fuera del backup); cada negrita del contenido que está en
`src/data/ui-terms.ts` (240 términos, 219 verificados en Learn es-es; solo se muestran los verificados) añade o
antepone la etiqueta oficial en español. Guía `/recursos/interfaz-espanol-ingles` (separadores `;`/`;;` de Power Fx,
nombres lógicos que no cambian, Entornos/Espacio aislado…); aviso de separadores en M3 y M7. Recursos: **41**.
Pendientes: D365 sin términos verificados (Learn es-es deja esa UI en inglés); ver `PROPUESTA_FASES_APRENDER_HACIENDO.md` §12-§13.

## Rutas Pro por producto — 2026-11-18

El usuario quiere que el curso forme "pro" por producto (Power Apps, Power Automate, Power BI, Copilot Studio, Copilot;
D365 Sales, Customer Service y Customer Insights - Journeys), con labs al estilo "in a Day" y de Microsoft Learning.
Diseño en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §15. **Certificaciones verificadas en Learn el 2026-11-18:** PL-200
retirado (2026-08-31), PL-400 → AB-400, PL-600 retirado; PL-900 y PL-300 vigentes (realinear niveles: pendiente 6 de
`SPRINT_HANDOFF.md`). **Ruta Pro Power BI** (`power-bi-pro`, "Especialización en construcción"): datos ficticios propios
**SIT Ventas** en `public/practice-assets/powerbi/sit-ventas/` (`npm run generate:powerbi-assets`, determinista; cifras
en `expected/metricas-esperadas.json`; test `powerbi-assets.test.ts`) y **LAB-116** "Power BI en un día" (`optional:
true`, no cuenta para ningún nivel; los labs de Power BI sin Dataverse se muestran como Power BI Desktop, no como
ambiente). Las consultas y cifras del LAB-116 se comprobaron con el motor de Power Query de Excel (COM) en este equipo;
Power BI Desktop no está instalado. Learn no documenta las etiquetas **Trim**/**Capitalize Each Word**: el lab limpia
con **Custom column** + `Text.Trim`/`Text.Proper`. Capstone provisional = LAB-116 hasta el LAB-127. **P2 (2026-11-18):** LAB-117
(obtener y perfilar), 118 (transformar y cargar) y 119 (modelo en estrella), un solo `ruta-pro-sit-ventas.pbix`; cifras
en `metricas-esperadas.json` y comprobadas en el motor (p. ej. `TOTAL MARZO` no da error y vale 2416339 en inglés o
24163387 en español; 2024 en en-US: 719 errores y 438 fechas mal leídas sin error). **P3 (2026-11-19):** LAB-120 (DAX esencial,
cartera pendiente semiaditiva), 121 (ALL/ALLSELECTED, transición de contexto, inteligencia de tiempo, año incompleto: −9,14 %
ingenuo frente a +14,29 % comparable, y grupo de cálculo; los grupos de cálculo pasaron del 120 al 121) y 122 (Performance
Analyzer, DAX query view, reducción del modelo). Cifras en `metricas-esperadas.json` (`lab120`, `lab121`) comprobadas con el
motor DAX del modelo de datos de Excel por COM (Excel no tiene `REMOVEFILTERS`: se probó con `ALL`). **Certificaciones
realineadas el 2026-11-19:** Nivel 3 = **AB-400 (sucesor de PL-400)** en frontmatter, `i18n.ts`, labs y recursos; Nivel 2
sigue como competencia funcional (Learn no nombra a AB-410 sucesor de PL-200: solo referencia opcional). **P4
(2026-11-19):** LAB-123 (diseño: tema, formato condicional, visual calculations, accesibilidad, móvil), 124 (drillthrough,
tooltip de página, marcadores, page navigator, sync slicers, personalize visuals) y 125 (Analyze, grupos y tramos, ranking
con `RANKX`, decomposition tree, key influencers en la copia sin grupo de cálculo, pronóstico y anomalías). Cifras en
`metricas-esperadas.json` (`lab123a125`). Learn no documenta las etiquetas del filtro Top N: el LAB-125 usa `RANKX`. **P5 (2026-11-19):** LAB-126 (My workspace,
dashboard, alerta, actualización programada con la decisión de puerta de enlace, RLS estática y dinámica con la tabla puente
`VendedorRegion` desconectada y `USERPRINCIPALNAME`) y LAB-127 (reto Pro sin pasos de la Gerencia de Servicios, rúbrica por
los cuatro dominios del PL-300). **La ruta `power-bi-pro` queda "Disponible" con capstone LAB-127.** Cifras en `lab126a127`.

**Ruta Pro Power Automate (2026-11-19):** diseño en PROPUESTA §15.9 (caso SIT Compras, labs 128-139). **P1 hecha:** datos
`public/practice-assets/powerautomate/sit-compras/` (`npm run generate:powerautomate-assets`; `buildXlsx` admite ahora
`table` para crear tablas de Excel, que el conector de Excel exige; comprobado por COM), ruta `power-automate-pro`
("Especialización en construcción", capstone provisional LAB-128) y **LAB-128** "Power Automate en un día". No hay
credencial vigente de Power Automate (Applied Skills y PL-7002 dan 404): la ruta es competencia profesional. La prueba de
Power Automate (90 días) no trae créditos de AI Builder.

**P2 de Power Automate (2026-11-21):** LAB-129 (desencadenadores: Select columns, Filter rows y condiciones de desencadenador
medidos por ejecuciones, 3 → 1 → 0/1; resumen diario sin fines de semana, festivos ni correo vacío; validación de entradas con
Terminate), LAB-130 (Excel sucio: Select, Filter array, variables; 146 válidas, 4 rechazadas, total 458.365; carga de las 5
pendientes a Dataverse) y LAB-131 (cadena de aprobaciones por nivel, Everyone must approve, respuestas propias, escalado con
Scope y run after). Cifras en `cifras-esperadas.json` (`lab129`, `lab130`, `lab131`) y en `powerautomate-assets.test.ts`.
Learn confirmado el 2026-11-21: `Select columns` solo aplica a Update, una condición de desencadenador falsa no registra
ejecución, Everyone must approve termina con un rechazo, Action Timeout en ISO 8601, aprobaciones 28 días (problemas conocidos)
frente a 30 (límites). Sin verificar: opciones exactas de Change type, modo de texto de Select, Choice por número en Add a new row.

**LAB-140 (2026-11-21, opcional, nivel IA/N5, fuera de las rutas Pro):** Dataverse Web API con un cliente propio en PowerShell (registro de aplicación, secreto, usuario de aplicación con rol mínimo, token `client_credentials`, lecturas con paginación, CRUD y upsert por clave, errores y reintentos, pruebas y decisión de ejecución sin supervisión). Cierra el hueco del Lab 54, que solo diseña. Comportamiento de la API **medido en el tenant** (404/400/412/204, upsert crea y actualiza con 204, `If-None-Match: *` da 412, paginación con `odata.maxpagesize`); el script con token real **no se ejecutó** (no hay registro de aplicación del autor). Learn confirmado: límites de protección del servicio (6.000 solicitudes, 20 min y 52 concurrentes por 5 minutos), secretos no recomendados en producción, sin permiso delegado en S2S.

**P5 de Power Automate (2026-11-21):** LAB-138 (rendimiento: cronómetro propio con `utcNow` y `dateDifference`, bucle frente a Filter array, carga de 2.000 filas en serie y en paralelo, paginación y umbral, filtro en el servidor y tabla antes/después; datos `volumen/solicitudes-volumen.csv/.xlsx`, cifras 1.802 aprobadas, 8.915.581,71, 893 y, con las primeras 500 filas, 451 / 2.221.870,33 / 222) y LAB-139 (reto Pro sin pasos: alta de proveedores con validación y documentos; datos `altas/solicitudes-alta.json` y `reglas-alta.json`; 14 solicitudes = 4 aprobadas automáticas, 3 a revisión y 7 rechazadas; rúbrica de 100 puntos en cinco dominios). **La ruta `power-automate-pro` queda "Disponible" con capstone LAB-139.** Learn confirmado el 2026-11-21: todas las pruebas son perfil Low (~10.000 solicitudes/24 h, 5.000 elementos por bucle), List rows sin paginación devuelve hasta 5.000 filas y el umbral se redondea por páginas, la concurrencia de Apply to each va de 1 a 50 y solo en el bucle de nivel superior, Learn exceptúa Increment/Decrement variable del riesgo en paralelo, existe Perform a changeset request (atómico, sin bucle dentro) y no un "batch". Sin medir en el tenant: los tiempos (el alumno anota los suyos).

**P4 de Power Automate (2026-11-21):** LAB-135 (facturas JSON por correo o entrada de texto, conciliación con reglas en orden y tolerancia del 2 %, lote de 14 facturas con cifras 6/2/1/1/1/1/1 + 1 duplicada, importe conciliado 28.086,60 y 23.594 sin revisión; AI Builder solo en papel), LAB-136 (soluciones y ALM: referencias de conexión, variable de entorno, exportar/abrir el paquete y ciclo exportar-borrar-importar-desinstalar sobre una solución desechable `SIT ALM Prueba`, comprobado en el tenant) y LAB-137 (operación y gobierno: historial, Analytics, monitor propio sobre la tabla `flowrun`, propietarios, límites, DLP en papel, Copilot). Datos nuevos: `facturas/`, `reglas-conciliacion.json` y `expected.lab135`. Learn confirmado el 2026-11-21: `abs` y `round` no existen en el lenguaje de expresiones; las variables de entorno se leen con `parameters('<nombre de esquema>')`; el CoE Starter Kit ya no se mantiene activamente; la retención es 28 días en la interfaz y 30 en la tabla de límites. Verificado en el tenant: `flowrun` guarda `ttlinseconds` = 2.419.200 (28 días) y no admite `$expand=workflow`; una solución administrada exportada contiene `Workflows/*.json`, `environmentvariabledefinitions/` y las referencias de conexión en `customizations.xml`; borrar la no administrada deja los componentes; la administrada importada queda apagada sin conexión; desinstalarla los quita. Sin verificar: `json(base64ToString(contentBytes))`, `formatNumber` como redondeo, el Lab 136 por la interfaz (se probó por la API) y los flujos secundarios.

**P3 de Power Automate (2026-11-21):** LAB-132 (Dataverse a fondo: tabla `Proveedor`, lookup y dos claves alternativas, upsert
sin duplicados, 146 históricas enlazadas a su proveedor, consultas OData, `Expand Query`, FetchXML y paginación medidas),
LAB-133 (Try/Catch/Finally con `result()` y Terminate, reintentos y plazos medidos, concurrencia, idempotencia con marca y
relectura de la fila) y LAB-134 (HTTP, paginación del catálogo en bucle y automática, esquema tolerante a la v1 y la v2 de
la API, 404 capturado, desencadenador HTTP con Response). Datos nuevos en `sit-compras`: `proveedores-actualizacion.csv/.xlsx`,
`catalogo-v2/` y `webhook/ejemplo-factura.json`; cifras en `cifras-esperadas.json` (`lab132`, `lab134`) y en
`powerautomate-assets.test.ts`. Learn confirmado el 2026-11-21: FetchXML no admite paginación automática ni agregados en
List rows; el control de concurrencia de un desencadenador no se puede deshacer sin borrarlo; Action Timeout no limita una
solicitud HTTP individual; dos correos de fallo (por ejecución y resumen semanal) solo a propietarios. Sin verificar: clave
alternativa en Update a row, Parse JSON y el desencadenador HTTP. **Verificado en un tenant real el 2026-11-21 (PROPUESTA §15.13):** Upsert a row con la clave en el Row ID da 404 (el lab usa buscar y decidir), el lookup por clave alternativa funciona en Add a new row, y HTTP y el desencadenador HTTP son premium.

**Ruta Pro Copilot Studio (2026-11-27):** diseño en PROPUESTA §15.19 (caso "Asistente de compras SIT", labs 144-155, harness estándar porque su panel de prueba no consume créditos). **P1 hecha:** datos `public/practice-assets/copilotstudio/asistente-compras/` (`npm run generate:copilotstudio-assets`; manual y FAQ en `.md` y `.docx` con el nuevo `scripts/lib/docx.mjs`; 14 preguntas de prueba; cifras de `sit-compras/politica-aprobacion.json`), ruta `copilot-studio-pro` ("Especialización en construcción", capstone provisional LAB-144) y **LAB-144** "Copilot Studio en un día" con prueba simulada. Todo el lab está sin verificar en el tenant por la interfaz; detalle en §15.19.2 (el Módulo 15, el LAB-22 y el LAB-144 ya crean el agente con **Más opciones de creación** > **Agente Estándar**, comprobado en el tenant). **P2 hecha (2026-11-27):** LAB-145 (topics a fondo: entidades, entradas y salidas, Redirect, variable global, editor de código), LAB-146 (conocimiento: versiones del manual, fuente web de Learn, Dataverse, moderación, medición) y LAB-147 (orquestación y elección de harness), con datos en `lab145/`, `lab146/` y `lab147/` y pruebas simuladas corregidas; detalle en §15.19.3. **P3 hecha (2026-11-27):** LAB-148 (herramientas: agent flow que valida y devuelve `Resultado`/`Mensaje`, conector con confirmación, REST API desde OpenAPI 2.0 del catálogo de SIT, prompt tool en papel), LAB-149 (Adaptive Card 1.5, resumen y confirmación antes de registrar, herramienta solo desde el topic, topics de sistema) y LAB-150 (autenticación, `System.User.Email` como **Custom value**, consulta de mis solicitudes probada en versión vulnerable y corregida, decisiones de autenticación y DLP), con datos en `lab148/`, `lab149/` y `lab150/` y pruebas simuladas corregidas; detalle en §15.19.4. **P4 hecha (2026-11-27):** LAB-151 (multiagente: agentes hijos con entradas y salidas, agente conectado en papel), LAB-152 (evaluación: CSV de importación con **Question**/**Expected response** confirmado en Learn, métodos, regresión medida y plan B manual) y LAB-153 (ALM: solución, variable de entorno con `Environment.`, referencias de conexión, ciclo exportar-borrar-importar-desinstalar), con datos en `lab151/`-`lab153/`; sin verificar si los agentes hijos y la página Evaluation consumen créditos; detalle en §15.19.5. Sigue la P5 (154-155).

**Bloque MCP y agentes (2026-11-25, opcional, nivel IA/N5):** Microlección 4 opcional y plegada del Módulo 53 (qué es MCP, el servidor MCP de Dataverse, `hasUserApproved` como bandera del cliente, coste) y LAB-141 (cliente MCP sobre el servidor de Dataverse, auditado con MCP Inspector; medido en el tenant), LAB-142 (Copilot Studio con MCP; sin verificar desde la primera pregunta: el Trial no tiene créditos) y LAB-143 (servidor MCP propio con el SDK de TypeScript v2 y fallo y corrección de una versión de IA; medido en local). Detalle en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §15.18.

## Rediseño "El camino jugable" — 2026-11-27

Propuesta inspirada en Brilliant, Boot.dev, GameCode, Duolingo y Microsoft Learn (detalle y fases F1-F5 en
`PROPUESTA_FASES_APRENDER_HACIENDO.md` §16). **F1 hecha:** XP y rango **calculados** en `src/lib/xp.ts` a partir de los
stores existentes (no hay store de XP: no añadir uno), camino por mundos en el inicio (`LearningPathMap`), rango en la
barra lateral y desglose en `/progreso#xp`. Leer no da XP. Los rangos los vigila el test "rank calibration" (`xp.test.ts`): terminar cada nivel **con la evidencia de sus labs entregada** debe llevar a su rol; si cambian las reglas o el contenido, recalibrar `RANKS`. **F2 hecha:** lección por pasos (`lesson-steps.ts`, `LessonStepsClient`, ruta `/pasos`, noindex), avance en `completedSteps` del store académico (no hay store nuevo). **F4 hecha:** meta semanal (2-4 días) con racha por semanas y semanas de descanso, columna "Tu semana" en el inicio y "Tu constancia" (12 semanas, trofeos y **dominio por área**) en `/progreso`; store nuevo e independiente `planestudio.habit.v1`, ya incluido en el backup (ahora son 7 stores). **F3 hecha:** lab como misión (`lab-mission.ts`, `LabMissionPanel` al final de cada lab): comprobaciones sacadas del cierre del lab, evidencia anotada y "Entregar la misión"; la evidencia va en `labEvidence` del store académico (no hay store nuevo); lab con evidencia 100 XP, solo marcado 25. **F5 hecha:** modo por pasos en los 76 módulos (`hasStepMode(markdown)`, sin allowlist; los pasos largos se parten y la primera pantalla conserva el id) y "jefe" de cada mundo (reto de transferencia del último módulo del nivel, en el camino; el trofeo lo exige). Detalle en PROPUESTA §16.
Validación: `npm run verify` (611 tests) y e2e 114 en el puerto 3100.

## Ruta principal y recorte de contenido — 2026-11-27

El curso forma **consultores funcionales de Power Platform**; desarrollo y Dynamics 365 son opcionales (el usuario pidió
aligerar y delegó la decisión). `src/lib/main-path.ts` lista los módulos opcionales (13, 19, 20, 23-25, 27, 28, 30, 34):
no cuentan para progreso, certificado, siguiente paso, simulador del nivel, camino ni trofeos; los labs equivalentes
llevan `optional: true`. Quedan 31 módulos y 12 labs exigidos en los niveles 1 a 4. No borrar ni renumerar. Los módulos
de la ruta principal deben quedar en unas 2.000-2.500 palabras de flujo (hechos: Módulos 1, 2 y 3; el 2 algo más largo porque los Módulos 3 a 7 construyen sobre su tabla; patrón de recorte en PROPUESTA §17.1, Módulos 2 y 3 en §17.2 y §17.3); no añadir contenido
nuevo sin que el usuario lo pida (P5 de Copilot Studio en pausa). Detalle en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §17.

## Mantenimiento vigente — 2026-11-11

Revisión con seis sub-agentes, sin ampliar contenido ni cambiar conteos: (1) **pruebas simuladas** (modelos, no personas) y
verificación contra Learn de lo que faltaba de la Fase 7 — IA (42, 45, 47-53, 56), D365 (57-66) y RPA (67-74) con sus labs —
y cierre parcial del inventario de "no confirmado" de los niveles 1 a 4; correcciones, banco y prácticas actualizados y lo no
confirmado en `PROPUESTA_FASES_APRENDER_HACIENDO.md` §11. (2) **SEO**: `src/lib/seo.ts` (`buildPageMetadata`; un `openGraph`
de página reemplaza entero al del layout, por eso toda página pasa por el helper), `robots.ts`, `sitemap.ts` y `/og.png`;
una página nueva debe entrar en el sitemap o marcarse `noindex` (hay un test que lo exige). (3) **Tildes** en el texto
visible de `src/`. **Ambiente del curso (cambio de fondo)**: el Developer Plan deja de crear
ambientes el 2026-11-15 y los Developer no gestionados se suspenden el 2026-12-15 y se borran el 2027-01-15, así que el
curso recomienda ahora un **Trial (standard) con Dataverse** (30 días + una extensión; uno por usuario; sin reset, copia ni
respaldo) y una rutina de exportar la solución al terminar cada módulo. Referencia única:
`docs/Recursos/ENTORNOS_Y_TRIALS.md`; en el resto del contenido se dice "tu ambiente del curso", no "ambiente Developer".
Sin verificar en Learn: si al vencer el Trial se puede crear otro con la misma cuenta. (4) **Sandbox RPA**: modo **Modal
inesperado** en SIT Registro Legacy (`rpa-legacy-modes.ts`); el lote de entrada es `lote-entrada.json`. (5) Labs F&O
93-100 y LAB-110/111 revisados con variante en papel; 685 enlaces de Learn comprobados. Validación: `npm run verify`
(520 tests) y `npm run e2e` 103/103, en serie.

## Mantenimiento vigente — 2026-11-06

Revisión de la página (sin ampliar contenido): (1) **Peso por página**: el índice de búsqueda ya no viaja serializado en
el HTML de cada página; se sirve como archivo estático `/search-index.json` (`app/search-index.json/route.ts`,
`force-static`) y `SearchBar` lo descarga al abrirse o al apuntar el botón (estados cargando / error / reintentar);
`InteractivePracticeSummary` recibe solo `{ id }` y no las 239 prácticas completas. Medido con `npm run build`: home
1978 KB → 175 KB, página de módulo 1115 KB → 219 KB; el índice (848 KB) se descarga una vez y el service worker lo cachea
(`CACHE_VERSION` subió a `v2`). **Regla**: un componente cliente recibe solo los campos que usa, nunca un catálogo
completo. (2) **SEO**: `metadataBase`, `openGraph`, `twitter` y la imagen de vista previa `app/og.png/route.tsx` (Route Handler `force-static` que se exporta como
`out/og.png`; el 2026-11-11 sustituyó a `opengraph-image.tsx`, que se exportaba sin extensión y Vercel servía como
`application/octet-stream` porque la regla `headers` de `public/vercel.json` no se aplicaba). Falta pasarla por un
depurador de vista previa real; los metadatos por página, `robots.txt` y `sitemap.xml` llegaron el 2026-11-11 (sección
de arriba). (3) **Home**: sin los resúmenes de práctica (viven en `/progreso` y
`/mi-ruta`); formato del simulador en `lib/simulator-config.ts`; "7 actividades", "N rutas" y "40 preguntas" salen de su
fuente. (4) **Higiene**: `handoff-fase7/` retirado (sigue en `bd01f96`), `SPRINT_HANDOFF.md` actualizado y `agent-browser`
quitado. Las tildes de `i18n.ts`, `mi-ruta` y `workstation.ts` se corrigieron en `1e94d21` (con sus e2e);
**pendiente**: revisar las de otros archivos (lista en `SPRINT_HANDOFF.md`). `graphify` se instaló el 2026-11-18 con `uv tool install graphifyy` (0.9.112, en el PATH, skill `/graphify`
registrado para Claude Code): usar `graphify update .`; esta versión genera `graph.html` agregado por comunidades. Validación: `npm run verify` (499 tests) y `npm run e2e` 102/102, en serie.

## Mantenimiento vigente — 2026-10-01

Se cerraron los tres ítems que seguían abiertos, con el alcance que eligió el usuario: (1) **MkDocs**: se retiró del CI
el job `mkdocs` (validación `mkdocs build --strict`) y `deploy` ya no depende de él; MkDocs queda **congelado**:
`mkdocs.yml`, `requirements.txt` y `docs/` se conservan porque `docs/` sigue siendo fuente de recursos y del banco de
preguntas, pero ya nada lo valida ni lo despliega. (2) **E2E "§63"**: sin el prompt original, se auditaron rutas y
funciones contra los specs existentes y se cubrieron los huecos reales en `e2e/coverage-routes-labs.spec.ts`
(9 tests: `/rutas`, `/rutas/[slug]` y su 404, `/mapa`, panel "Antes de empezar", gate de prerrequisitos de LAB-111 en
modo guiado y libre, soluciones de referencia de capstones, insignia "Verificado", manifest PWA y `sw.js`).
El "§63" original queda **cerrado por sustitución**, no por cumplimiento literal de una lista que no se tiene.
(3) **Plantillas de repositorio**: recurso `docs/Recursos/PLANTILLAS_REPOSITORIO_POR_PROYECTO.md`
(`/recursos/plantillas-repositorio-por-proyecto`): estructura recomendada para PCF, plugin C#, solución ALM, Power
Pages, Code App y RPA; es documentación, **no** repositorios descargables. Recursos: 38 páginas.
Dato útil: el modo de navegación por defecto es **guiado**; para probar el modo libre hay que activarlo desde `/mi-ruta#roles`.

## Mantenimiento vigente — 2026-09-30

Mejoras de producto (sin ampliar contenido): (1) **backup completo** en `/progreso`
(`src/lib/progress-backup.ts` + `FullBackupPanel`): un JSON versionado con los 6 stores persistidos
(`plan-estudio-progress`, `plan-estudio-onboarding` y las 4 claves `planestudio.*`); los stores siguen
independientes, solo se leen/escriben sus payloads crudos y la página recarga para rehidratar. Merge
une solo el progreso académico; el resto solo se rellena si está vacío (sus paneles propios hacen merge fino).
(2) **`lastVerified: "AAAA-MM"`** opcional en frontmatter de módulos y labs (sembrado `2026-09` en los 149
archivos por la auditoría de vigencia); badge en el módulo y advertencia (no error) en `validate:content`
para elementos sin verificar o con más de 6 meses (`content-freshness.ts`). (3) **Notas por módulo**
(`moduleNotes` en el store académico) y tarjeta **Continuar** en el home (`lastVisited` ya existía pero
nunca se escribía). (4) **PWA**: `manifest.ts`, `public/sw.js` (páginas network-first, `/_next/static`
cache-first; solo se registra en producción) e iconos; subir `CACHE_VERSION` en `sw.js` invalida todo.
(5) CI: E2E en 3 shards. (6) Historial de sprints movido a `HISTORIAL_CLAUDE.md` (CLAUDE.md conserva solo invariantes). No se movió el banco de preguntas (MkDocs lo carga en su simulador) MkDocs quedó congelado el 2026-10-01.
Validación: `npm run verify` (464 tests) y E2E nuevo `e2e/progress-backup.spec.ts` (3/3); flujo probado en
Chromium sobre `out/` (offline, backup ida y vuelta). Sync entre dispositivos y analítica NO se implementaron
(requieren cuentas/consentimiento).

## Mantenimiento vigente — 2026-09-07

Corrección de navegación guiada: los prerrequisitos explícitos de labs admiten módulo individual,
listas, rangos y prefijos IA/D365/RPA; se conserva una advertencia no bloqueante por requisito
original si falta cualquier módulo. Referencias a labs y números ajenos no se interpretan como módulos.
El buscador clasifica IA/D365/RPA como especializaciones transversales antes de evaluar dificultad.

Conteos actuales verificados: **76 módulos, 73 labs, 516 preguntas quiz + 375 de diagnóstico
(891 en total), 636 criterios, 32 prácticas profesionales y 15 prácticas interactivas**.
Las cifras anteriores de las secciones históricas describen sus respectivos sprints.
Validación local ejecutada: `npm run verify` completo (lint, typecheck, contenido/recursos,
454 tests con cobertura y build:pages), seguido de `npm run e2e`: **89/89** en 5.8 minutos.
Cobertura global: 91.89% líneas, 80.99% ramas; build exportó 286 páginas.
Se añadieron 10 casos de prueba. Cambio publicado en `master`: **`e01be5b8`**.
Vercel confirmó Production success (deployment GitHub `6315926020`,
[Vercel](https://vercel.com/edwingalarcons-projects/planestudio/EqBDBQeJ9rKNhXrt3SrQmrpquhNB)).
Comprobación real en `https://planestudio.vercel.app/` con Chromium aislado: LAB-111 muestra
la advertencia sin progreso y la retira al completar ambos módulos; el buscador etiqueta
los módulos IA/D365/RPA como Otra especializacion; sin errores JavaScript de página.
CI de producto: [run 34160447773](https://github.com/EdwingAlarcon/PlanEstudio/actions/runs/34160447773);
lint/typecheck, unit tests y MkDocs aprobados al registrar esta evidencia; resto aún en curso.
Los cambios locales previos de graphify-out y .baton no se incluyeron en los commits.
Los siete sprints del roadmap anterior siguen cerrados; no se amplía el contenido.


This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current Handoff for Claude

Antes de empezar trabajo nuevo lee `SPRINT_HANDOFF.md` (sección "Resumen de sesión (retomar desde aquí)").
El historial detallado de sprints (2026-06 → 2026-09) está archivado en `HISTORIAL_CLAUDE.md`; consúltalo
antes de tocar rutas, capstones, gating guiado, duración de módulos, práctica interactiva, repaso espaciado
o estación de trabajo. Estado: roadmap de auditoría tenant-real (7 sprints) y auditoría de vigencia de los
149 archivos **cerrados**; sin trabajo a medias.

**Invariantes que no debes romper:**
- Conteos vigentes: **76 módulos, 114 labs (setenta opcionales desde la ruta principal del 2026-11-27, entre ellos: LAB-06, los doce de la Ruta Pro Power BI 116-127, los doce de la Ruta Pro Power Automate 128-139, el LAB-140, los tres de MCP 141-143 y los labs 144-153 de la Ruta Pro Copilot Studio), 516 preguntas quiz + 375 de diagnóstico (891), 636 criterios,
  33 prácticas profesionales (18 incidentes, 6 challenges, 3 simulaciones, 6 guiadas), 239 prácticas interactivas
  y 42 páginas de recursos** (41 desde la guía de interfaz español/inglés del 2026-11-11; prácticas interactivas subió de 15 a 17 a 20 a 24 con los pilotos Learning by
  Doing de Módulos 11, 10 y 13, a 44 con los Módulos 1 a 8 de la Fase 2 a 62 con los Módulos 9, 12, 14-17 de la Fase 3, a 149 con las Fases 4, 5 y 6 recortada y a 239 con la Fase 7 — ver sección de arriba; recursos subió de 38 a 39 con el puente nuevo de
  Módulo 13 y a 40 con "Casos reales por industria" (`Anexos/CASOS_REALES_NEGOCIO.md` portado a la app) para
  cerrar el gap de la ruta Consultor Funcional (status pasó de "Parcial" a "Disponible" el 2026-10-06,
  agregando los Módulos 20/61/62 a `professional-routes.ts` y un reto de Fit-Gap por industria en LAB-62);
  labs subió de 73 a 75 y simulaciones de 2 a 3 con la auditoría integral 2026-10-06 — Lab 114
  monitoreo con Application Insights, Lab 115 disaster recovery RTO/RPO, SIM-002 ceremonia ágil simulada,
  y extensión de incidente post-launch/presentación en LAB-63 — ver `AUDITORIA_INTEGRAL_PLANESTUDIO_2026.md`;
  y a 76 con el LAB-06 opcional de Power BI el 2026-11-01).
  No mezclar estos conteos entre sí.
- Los stores persistidos son independientes y **nunca se fusionan**: `plan-estudio-progress` (académico),
  `plan-estudio-onboarding`, `planestudio.practice-progress.v1`, `planestudio.interactive-practice.v1`,
  `planestudio.spaced-repetition.v1`, `planestudio.workstation.v1`, `planestudio.habit.v1` (desde 2026-11-27). El backup completo solo lee/escribe sus payloads crudos.
- `LEVEL_MODULE_RANGE` (`i18n.ts`) es disjunto y contiguo (ia `[42,56]`, d365 `[57,66]`, rpa `[67,76]`); `progress.ts`,
  `quiz-engine.ts` y `questions-parser.ts` asumen que no hay solapes. Añadir un módulo a un nivel que no es el último
  obliga a renumerar (ver `HISTORIAL_CLAUDE.md`).
- Los labs no tienen rango contiguo; las preguntas `appliesTo: "caso"` se excluyen de `getQuestionsForModule()` y del simulador.
- Tenant real: la app no valida automáticamente contra el tenant del alumno y eso no es un defecto; los labs aportan
  criterios y evidencia manual.
- Sin ítems abiertos del roadmap de auditoría: MkDocs congelado, "§63" cerrado por sustitución y plantillas de
  repositorio documentadas (ver 2026-10-01). Piloto 3 (Módulo 13) cerrado — ver sección de pilotos arriba.
- Producción oficial: `https://planestudio.vercel.app/` (proyecto Vercel `app-elearning`); el espejo de GitHub Pages se retiró el 2026-10-08 (el CI ya no despliega).
  Los deploys estáticos de Vercel requieren `app-elearning/public/vercel.json` (`cleanUrls: true`).
  El deploy por Git lee solo `app-elearning/vercel.json` (ahí van las cabeceras de seguridad; el de `public/` se
  publica como archivo estático y sus `headers` no se aplican). La CSP es obligatoria desde el 2026-11-25: un recurso
  externo, un iframe o `eval` nuevos quedan bloqueados en producción (no en local) hasta ajustarla;
  `npm run check:csp` (tras `npm run build`; también en el job de build del CI) la comprueba en todas las páginas.
- Preferencia del usuario: sincronizar (fetch/pull) antes de empezar; tras un cambio, commit y push a la rama indicada,
  comprobar CI con una sola consulta (no `gh run watch`). Validar con `npm run build:pages` o `npm run build` y luego
  `npm run e2e` **en serie**, no en paralelo (ambos usan `.next`).

## Modelo y esfuerzo por tipo de trabajo (preferencia del usuario, 2026-11-11)

| Actividad | Modelo | Esfuerzo |
|---|---|---|
| Auditoría integral | Fable 5.2 | High |
| Arquitectura de información | Fable 5.2 | High |
| Rediseño UX/UI | Fable 5.2 | High |
| Reorganización pedagógica | Fable 5.2 | High |
| Desarrollo habitual | Opus 5.5 | Medium |
| Correcciones pequeñas | Opus 5.5 | Low |
| Problemas técnicos complejos | Fable 5.2 | XHigh |

Al delegar en sub-agentes, pasa `model` y `effort` según esta tabla (Fable 5.2 = `fable`, Opus 5.5 = `opus`). Si la
sesión principal corre con otro modelo o esfuerzo que el que pide la tarea, avisa al usuario para que lo cambie con
`/model` antes de empezar.

## What This Repository Is

A structured, progressive learning plan for Microsoft Power Platform and Dynamics 365 — from beginner to Solution Architect. The repo has two parallel surfaces:

1. **MkDocs site** — Markdown documentation served via MkDocs Material (legacy/reference site, reads from `docs/`)
2. **Next.js app** (`app-elearning/`) — interactive e-learning app deployed officially to Vercel at `https://planestudio.vercel.app/` (reads modules and labs from `app-elearning/content/`, NOT from `docs/`)

**Important — module content is NOT shared between the two surfaces anymore.** Since commit `8b0433c8` (2026-06-25, "migración completa — 41 módulos a archivos individuales con frontmatter"), app modules and labs live as individual files with frontmatter in `app-elearning/content/modules/<levelId>/` and `app-elearning/content/labs/`. The current app surface contains **76 modules and 73 labs across 7 levels** (4 certification levels + transversal `ia`, `d365` and `rpa`). `docs/Niveles/*.md` still exists and still feeds MkDocs, but for the Next.js app it is now dead legacy fallback code (`extractModulesFromContent` in `content.ts`) that never fires because every module already has an individual file. **When editing module content for the app, edit `app-elearning/content/modules/`, not `docs/Niveles/`.** The question bank (`docs/javascripts/evaluaciones-simulador.js`) was NOT part of this migration and remains the single source for both surfaces (see Content: Question Bank below).

## Repository Structure

```
app-elearning/           # Next.js 15 interactive app (THE primary surface)
  content/               # Authoritative module/lab content for the app (migrated 2026-06-25) — edit HERE, not docs/
    modules/
      basico/01-*.md … 08-*.md          # frontmatter: moduleId, title, level, certification, estimatedMinutes, slug
      intermedio/09-*.md … 17-*.md
      avanzado/18-*.md … 30-*.md
      arquitecto/31-*.md … 41-*.md
      ia/42-*.md … 56-*.md              # transversal level (15 modules) — no prerequisites, doesn't gate/get gated by the 4 levels above; module 56 ("Fundamentos de JavaScript para Power Platform") was appended 2026-08-23, which shifted d365 to 57-66 and rpa to 67-76 — see moduleId ordering note below
      d365/56-*.md … 65-*.md            # transversal level (10 modules) — Dynamics 365 CE/F&O vocabulary, architecture, Customer Insights, Field Service and integration; same non-gating pattern as ia
    labs/
      lab-02-*.md, lab-03-*.md, …       # one file per lab, same frontmatter pattern (72 total; includes labs 45/51/52/53/54/55/56/57 for ia, 61-67 for capstones/D365 depth, 71-80 for job-ready simulations, 91-92 for CRM Developer job-ready extensibility/troubleshooting, 93-100 for F&O hands-on practitioner labs requiring a trial/demo Finance & Operations tenant, 101 for the integrated CRM Functional Analyst job-ready case (JR-013), 102-103 for Sales/post-go-live simulations, and 104-112 for the RPA track — see ROADMAP_ESPECIALIZACION_AVANZADA.md #3 for which topics are covered and the pending live-tenant verification)
  next.config.ts         # output: 'export', basePath: '/PlanEstudio'
  src/
    app/                 # App Router pages
      layout.tsx         # Root layout — Server Component; passes searchDocuments to AppShell
      page.tsx           # Home / dashboard
      nivel/[level]/
        page.tsx         # Level page with module list + LevelProgressBannerClient
        modulo/[slug]/
          page.tsx       # Module page: markdown + quiz
      simulador/page.tsx # Timed simulator (40 questions, 50 min)
      recursos/[slug]/   # Static resource pages
    components/
      layout/
        app-shell.tsx    # Client shell: mobile nav state
        topbar.tsx       # Header with SearchBar
        sidebar.tsx      # Collapsible nav with mobile overlay
        search-bar.tsx   # FlexSearch dialog (Ctrl+K)
      modules/
        level-progress-banner.tsx  # Progress bar → completion banner (trophy) at 100%
        markdown-renderer.tsx
        module-completion-client.tsx
      quiz/
        quiz-panel.tsx        # Quiz UI: question → feedback → result with error breakdown
        simulator-client.tsx  # Timed simulator wrapper
      ui/                     # shadcn/ui components (button, badge, card, dialog, progress…)
    lib/
      content.ts          # Reads app-elearning/content/modules|labs/ (authoritative); falls back to docs/Niveles/*.md only for a moduleId with no individual file (currently none — dead path in practice)
      quiz-engine.ts      # Pure TS engine: createSession, recordAttempt, calculateResult
      questions-parser.ts # Parses MODULE_QUESTIONS from evaluaciones-simulador.js at build time
      progress.ts         # Zustand store (persist → localStorage): completedModules, quizScores
      i18n.ts             # UI strings, LevelId, LEVEL_ORDER, LEVEL_MODULE_RANGE
      utils.ts            # cn() helper
site/                    # MkDocs generated output (git-ignored)
```

## Running Locally

### Next.js app (primary)
```powershell
cd app-elearning
npm install
npm run dev          # http://localhost:3000
npm test             # Vitest unit tests (487 tests)
npm run test:coverage
npm run lint
npm run typecheck
npm run validate:content  # Content + assets + interactive-practices + spaced-repetition validation
npm run validate:interactive-practices
npm run validate:spaced-repetition
npm run build        # Static export for official Vercel/root hosting → app-elearning/out/
npm run build:pages  # Static export for legacy GitHub Pages → app-elearning/out/
npm run e2e          # Playwright smoke tests (101 tests)
```

### MkDocs (reference/legacy)
```powershell
pip install -r requirements.txt
mkdocs serve --dev-addr=127.0.0.1:8001
```

## CI/CD

Push to `master` → GitHub Actions (`ci.yml`):
1. **Lint & Type Check** — ESLint + `tsc --noEmit`
2. **Unit Tests** — Vitest with coverage (thresholds: 80% lines/functions/statements, 70% branches)
3. **Playwright Smoke** — end-to-end checks for main routes, labs, search, progress, certificates and onboarding guardrails
4. **Build** — `npm run build` (same build as Vercel) → static export in `app-elearning/out/`

CI no longer deploys: official production is deployed by Vercel from `master`. The GitHub Pages mirror was retired on 2026-10-08.

**If CI fails:** check ESLint errors first (most common cause). Run `npm run lint` locally before pushing.

## Content: Module Format

Each module follows this fixed 7-section structure:

1. **🎯 Objetivo** — what the learner can do upon completion
2. **📖 Conceptos Clave** — theoretical knowledge list
3. **👨‍💻 Actividades Prácticas Paso a Paso** — numbered, sequential exercises with code snippets
4. **💼 Casos Reales de Negocio** — business scenarios
5. **✅ Buenas Prácticas** — design, performance, security, governance notes
6. **⚠️ Errores Comunes** — common pitfalls with diagnosis and fix
7. **🧪 Criterios de Validación** — checkbox list for completion

Maintain this structure strictly when adding or editing modules. Edit the individual file in `app-elearning/content/modules/<levelId>/NN-slug.md` — this is what the app renders. `docs/Niveles/*.md` still needs the same content kept in sync manually if you want MkDocs (the legacy site) to show it too, but it has no effect on the Next.js app.

## Content: Module Frontmatter (Next.js app)

Each file in `app-elearning/content/modules/<levelId>/` starts with YAML frontmatter parsed by `gray-matter`:

```yaml
---
moduleId: 9
title: "Dataverse Avanzado"
level: "intermedio"
certification: "PL-200"
estimatedMinutes: 9
slug: "dataverse-avanzado"
---
```

The body below the frontmatter starts directly with `### 🎯 Objetivo` (H3, no "Módulo N: Title" heading — the title comes from frontmatter, not from parsing the heading text). `moduleId` must be unique and fall inside that level's range from `LEVEL_MODULE_RANGE` (`i18n.ts`); `slug` must match the filename's routing slug used in `/nivel/[level]/modulo/[slug]`.

## Content: Heading Formats (legacy MkDocs / docs/ only)

`docs/Niveles/*.md` (MkDocs-only now) still uses the old monolithic-file heading convention, extracted by a regex in `content.ts` (`extractModulesFromContent`) that is dead code for the Next.js app in practice (every module already has an individual file, so the fallback never fires) but is still what MkDocs relies on structurally:
```
/^#{2,3}\s+\*?\*?módulo\s+(\d+)[:\s]+(.+?)\*?\*?$/gim
```
- **Nivel 1** uses: `### **Módulo N: Title**` (H3, bold)
- **Niveles 2-4** use: `## MÓDULO N: Title` (H2, uppercase)

Don't change these if editing `docs/Niveles/*.md` for MkDocs.

## Content: Question Bank

`docs/javascripts/evaluaciones-simulador.js` contains `MODULE_QUESTIONS` — a JS object with keys 1-75, each an array of question objects:

```js
{
  type: "single" | "multi",
  prompt: "Question text",
  options: ["A", "B", "C", "D"],
  answer: [0],           // 0-based indices of correct options
  explanation: "Why the answer is correct...",
  appliesTo: "caso" // optional; reserve "caso" for Diagnóstico de caso aplicado
}
```

- 891 total questions across 76 modules: 516 normal quiz questions + 375 `appliesTo: "caso"` questions
- Module 1 has 15 questions (includes AI Builder and Power Pages topics for PL-900)
- After editing, validate with Node.js that the object parses correctly
- `scripts/extract-questions.mjs` parses `evaluaciones-simulador.js` via `vm.runInContext` at `prebuild` time and generates `app-elearning/src/data/questions.ts`, which `questions-parser.ts` imports statically (no runtime `eval`/`new Function`)

## Naming and Prefix Conventions

- Markdown files: `SCREAMING_SNAKE_CASE.md`
- Dataverse column prefixes: publisher convention (e.g., `cr123_`, `sit_`, `sse_`) — never `new_`
- Power Fx controls: `btnGuardar`, `galSolicitudes`, `txtBusqueda` (type prefix + PascalCase)

## Progression Dependencies

**Do not skip levels.** Each of the 4 certification levels builds on the previous:

```
NIVEL 1 (PL-900) → NIVEL 2 (PL-200) → NIVEL 3 (PL-400) → NIVEL 4 (Arquitectura Power Platform)
```

**Nivel IA (Desarrollo Asistido por IA) and Nivel D365 (Dynamics 365 Enterprise Apps) are transversal,
not part of this chain.** Neither has prerequisites, neither gates or is gated by the 4 levels
above or by each other, and both can be studied at any point. Completing Nivel 4 (Arquitecto)
does not auto-suggest starting Nivel IA or Nivel D365 — see `LevelCompleteBanner` in
`level-progress-banner.tsx`. Nivel D365 (Módulos 56-65) covers Dynamics 365 CE, Contact Center, Customer Insights, Field Service, CE+F&O integration and
architecture; its hands-on practice lives in the professional-route capstones it feeds (Lab 66
Sales, Lab 67 Customer Insights - Data, Lab 60 Microsoft Business Applications capstone, Lab 64
F&O Awareness), not in a dedicated level-closing project of its own.

## Language

All content is written in **Spanish**. Technical terms (Power Fx, DAX, Canvas, Model-Driven, Dataverse, etc.) stay in English as proper product names. Microsoft Entra ID is the current name for Azure Active Directory (renamed July 2023).

## Diagrams (Mermaid)

Both surfaces render ` ```mermaid ` fenced blocks as diagrams:
- **MkDocs**: via `pymdownx.superfences` custom fence config in `mkdocs.yml`.
- **Next.js app**: via the `mermaid` npm package, dynamically imported client-side in `src/components/modules/mermaid-diagram.tsx` and wired into `MarkdownRenderer`'s `pre` override (`markdown-renderer.tsx`) — a fenced block with `language-mermaid` renders `<MermaidDiagram>` instead of a code block. Adapts to light/dark via `next-themes`.

Use Mermaid diagrams for architecture/flow content in Nivel 3-4 modules where a visual adds real clarity (layered architecture, integration topology, sequence flows) — don't add them just to add them.

## Code Snippets Style

- Power Fx → ` ```js ` syntax highlighting
- DAX → ` ```dax `
- Power Query M → ` ```m `
- C# → ` ```csharp `
- Annotate non-obvious lines with `//` comments inline.

## Content Quality Standards

- Prioritize real-world business scenarios over toy examples.
- Prefer enterprise-grade practices.
- Avoid duplicate content across modules.
- Maintain consistency with adjacent levels.
- Align with current Microsoft documentation and product names.
- All code snippets must compile/run correctly — no pseudocode presented as real API.

## Before Making Changes

Always:

1. Read the relevant module file before editing.
2. Run `npm run lint` and `npx tsc --noEmit` locally before pushing.
3. Verify navigation consistency (module slugs, level IDs).
4. Preserve module 7-section structure.
5. Avoid introducing advanced topics prematurely (respect level progression).
6. Validate `evaluaciones-simulador.js` with Node.js after adding questions.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
