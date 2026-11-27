# Requerimientos del TPA — Servicio de Logística

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | Servicio de logística y gestión de camiones y entregas (**Servicio de Logística**) |
| Qué hace (según el enunciado) | "Garantizará la generación de rutas de los camiones de la organización para la entrega de las donaciones y la trazabilidad de las mismas durante este proceso". Las rutas las calcula un componente externo (E3) |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Fig. 1; UI/UX 8, 9, 12–14, 18), E2 (estados de la donación; integración anunciada con Incentivos), E3 (el grueso), E4 (persistencia documental), E5 (el front consume su API; tokens de Autenticación), E6 (gRPC o GraphQL y lo transversal) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

**Numeración:** LOG-44 se agregó en la revisión, en la sección que le corresponde; los demás IDs no cambiaron porque los citan otros archivos.

Lo que este servicio tiene que mostrar en pantalla está en `requerimientos-tpa-front.md`. Lo que tiene que notificar, en `requerimientos-tpa-notificaciones.md`. Lo común a todos los servicios, en `requerimientos-tpa-transversal.md`.

---

## 1. Flota de camiones

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-01 | La organización cuenta con una **flota de camiones** para realizar las entregas. | E3 · Entrega y planificación de rutas |
| LOG-02 | De cada camión se conoce **patente, capacidad en volumen (m³), altura (m) y capacidad de carga (kg)**. | E3 · Entrega y planificación de rutas |
| LOG-03 | **Todos los camiones pueden transportar cualquier tipo de bien** y **parten siempre desde el depósito** para realizar las entregas del día. | E3 · Entrega y planificación de rutas |
| LOG-04 | La persona administradora debe poder **administrar los camiones disponibles**. | Gral · UI/UX 18 |

## 2. Planificación de rutas (componente externo)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-44 | Descripción general del servicio: "garantizará la **generación de rutas de los camiones** de la organización para la entrega de las donaciones y la **trazabilidad de las mismas durante este proceso**". | Gral · Nuestro sistema |
| LOG-05 | La plataforma contará con la integración de un **componente externo encargado de generar las rutas de reparto del día siguiente** para la flota. | E3 · Entrega y planificación de rutas |
| LOG-06 | El componente recibe, **por ejecución, un conjunto de donaciones en estado "Asignación Realizada"** junto con **la información de los camiones disponibles**. | E3 · Entrega y planificación de rutas |
| LOG-07 | Devuelve, **por cada camión, una lista ordenada de destinos** (direcciones de las entidades beneficiarias) **con las entregas que debe realizar en cada una**. | E3 · Entrega y planificación de rutas |
| LOG-08 | Al completar la planificación, **las rutas asignadas quedan disponibles para los choferes en su aplicación**. | E3 · Entrega y planificación de rutas |
| LOG-09 | El sistema debe, **en horarios de baja carga**, generar los planes de rutas para la **siguiente jornada operativa**, integrándose con el componente externo provisto. | E3 · Req. de dominio 2 |
| LOG-10 | Para que funcione la integración con el servicio externo de planificación de rutas (link a una carpeta de Drive en el enunciado), el sistema **deberá exponer una URL de callback** donde el componente externo **podrá notificar el resultado de la planificación**. | E3 · Req. de implementación 1 |
| LOG-11 | La llamada de retorno permitirá que la plataforma **registre las rutas generadas y actualice el estado de las entregas que hayan sido efectivamente asignadas**. | E3 · Req. de implementación 1 |
| LOG-12 | El sistema **deberá realizar las solicitudes al proveedor en lotes**: por restricción del proveedor, **cada ejecución procesa como máximo 100 donaciones** a entregar. | E3 · Req. de implementación 2 |
| LOG-13 | Es posible que el planificador **no pueda asignar todas las donaciones en una única ruta**. En ese caso **devuelve las no asignadas en un campo aparte**, y **es responsabilidad de nuestro sistema volver a planificarlas**. | E3 · Req. de implementación 3 |

## 3. Trazabilidad de las entregas

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-14 | **Antes de iniciar el recorrido, el chofer deberá indicar en el sistema que dará por inicio su ruta.** El sistema debe permitir a los choferes **informar el comienzo de su ruta**. | E3 · Trazabilidad de las entregas; E3 · Req. de dominio 3 |
| LOG-15 | Al iniciar la ruta, **las entregas asignadas pasan automáticamente al estado "En traslado"**. | E3 · Trazabilidad de las entregas |
| LOG-16 | Cuando el camión entrega la donación en la sede de la entidad, **la entidad deberá confirmar la recepción en el sistema**. La entrega pasa a **"Entregada"** y **queda registrado qué camión la realizó**. | E3 · Trazabilidad de las entregas; Gral · UI/UX 12 |
| LOG-17 | Luego, **la entidad deberá cargar fotos de la donación recibida** en la plataforma. | E3 · Trazabilidad de las entregas; Gral · UI/UX 12 |
| LOG-18 | Si la entidad informa que **no recibió la entrega en el día correspondiente**, la entrega se marca **"No recibida"** y **el caso lo revisan las personas administradoras**. | E3 · Trazabilidad de las entregas |
| LOG-19 | Si la donación **regresa al depósito**, la entrega vuelve al estado **"Pendiente"**. | E3 · Trazabilidad de las entregas |
| LOG-20 | El sistema debe **gestionar la recepción de la entrega por parte de las entidades beneficiarias en todos los casos**. | E3 · Req. de dominio 5 |
| LOG-21 | **Trazabilidad de las donaciones durante el proceso de entrega** (responsabilidad que la parte general le asigna al servicio). *(Inferencia del relevamiento:)* los estados de la donación que dependen de Logística son **"Lista para entregar"** (se planificó una ruta que la incluye), **"En traslado"** (el camión inició el recorrido), **"Entregada"** (la entidad confirmó) y **"Entrega fallida"** (no se pudo entregar el día estipulado; vuelve al depósito con justificación). Ver la Fig. 2 en `requerimientos-tpa-donaciones.md` (DON-47). | Gral · Nuestro sistema; E2 · Estados de las donaciones; E2 · Fig. 2 |

## 4. Monitoreo de camiones en tiempo real

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-22 | Para permitir el seguimiento en tiempo real de las entregas **por todos los interesados**, el sistema **deberá mostrar en un dashboard administrativo la posición actual de los camiones y su avance sobre la ruta asignada, en tiempo real**. | E3 · Monitoreo en tiempo real |
| LOG-23 | "El equipo encargado de los dispositivos y herramientas de campo ha propuesto **dos alternativas**" para obtener la posición: (1) un **dispositivo GPS configurable** instalado en el camión, que envía periódicamente **ubicación y velocidad**; (2) una **aplicación móvil del conductor**, que reporta la geolocalización **mientras la ruta esté activa**. "Ambas opciones permiten cumplir con el objetivo funcional de monitoreo en tiempo real." | E3 · Monitoreo en tiempo real |
| LOG-24 | Se deberá **elegir una de las dos alternativas**, continuar el desarrollo según esa decisión y **definir el contrato de integración** correspondiente. | E3 · Monitoreo en tiempo real |
| LOG-25 | La configuración de los dispositivos o de la app es responsabilidad del **equipo externo**. La plataforma deberá **recibir, validar y procesar la información enviada** para reflejar correctamente el estado del recorrido en el dashboard. | E3 · Monitoreo en tiempo real |
| LOG-26 | El sistema debe mostrar **en tiempo real, tanto a la persona donante como a la entidad beneficiaria** de la donación, **la localización de los camiones** para estar al tanto de su llegada. Las UI/UX 9 y 14 lo piden **en un mapa**, con **las entregas activas** y **el/los camiones asociados con ubicación y última actualización**. | E3 · Req. de dominio 4; Gral · UI/UX 9, 14 |

## 5. API REST del servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-27 | **Gestión de flota de camiones.** | E3 · Exposición REST - Parte II |
| LOG-28 | **CRUD sobre las rutas y entregas.** | E3 · Exposición REST - Parte II |
| LOG-29 | El sistema debe permitir la realización de operaciones a través de los endpoints solicitados, mediante una **API REST**. | E3 · Req. de dominio 1 |
| LOG-30 | *(Inferencia del relevamiento: asignación hecha por el relevamiento, no por el enunciado.)* **Consultas que el front necesita de este servicio** (detalle en `requerimientos-tpa-front.md`): posiblemente las fotos y el mapa de donaciones entregadas (UI/UX 1.i y 2; ver la Observación 10); entregas activas por donante y por entidad, con los camiones asociados, su ubicación y la hora de la última actualización (UI/UX 9 y 14); administración de camiones (UI/UX 18); confirmación de recepción con fotos (UI/UX 12); dashboard administrativo de monitoreo (E3). En la Fig. 1 el front llama a este servicio por **HTTP - API REST**. | Gral · UI/UX 9, 12, 14, 18; Fig. 1; E3 · Monitoreo |

## 6. Eventos — Parte II (E3)

*(Inferencia del relevamiento: estos eventos los produce Logística. A diferencia de la E2, la E3 no indica qué servicio los emite.)*

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-31 | **Inicio de ruta:** notificar a **todas las entidades beneficiarias y a los donantes cuyas entregas forman parte de la ruta** iniciada por el chofer. La notificación **deberá incluir un enlace al mapa interactivo** para seguir la entrega en tiempo real. | E3 · Eventos - Parte II |
| LOG-32 | **Entrega realizada con éxito:** cuando la entidad confirma la recepción satisfactoria, notificar **a la entidad y al donante**. La notificación **deberá incluir un comprobante de entrega, indicando fecha, hora y camión responsable**. | E3 · Eventos - Parte II; Gral · UI/UX 8, 13 |
| LOG-33 | **Entrega no satisfactoria:** si la entrega no puede concretarse por cualquier motivo (vencimiento de los bienes antes de la entrega, imposibilidad de recepción, incidentes logísticos, etc.), se notificará **a la entidad beneficiaria, a la persona donante y a personas administradoras del sistema**. | E3 · Eventos - Parte II |
| LOG-34 | En una entrega no satisfactoria, **si la entrega puede replanificarse**, "se dejará constancia del estado correspondiente en el sistema" y **podrá generarse una nueva asignación de ruta** para esa donación. | E3 · Eventos - Parte II |
| LOG-35 | La integración con el Servicio de Notificaciones **deberá realizarse de forma asincrónica, a través de una cola de mensajes**. | E3 · Integración entre Servicios |

## 7. Integraciones con otros servicios

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-36 | "Se deberá **garantizar la integración entre todos los servicios** para obtener información relevante y orquestar los casos de uso del sistema." La interacción entre servicios de dominio **"podrá resolverse mediante comunicación sincrónica (API)"**, y la direccionalidad de las interacciones (el enunciado da como ejemplo **Donaciones y Logística**) **"quedará sujeta a discusión de cada equipo"**, priorizando bajo acoplamiento y trazabilidad. | E3 · Integración entre Servicios |
| LOG-37 | **Integración con el Servicio de Incentivos:** "En próximas entregas, se solicitará la integración con el Servicio de Logística." *(Inferencia del relevamiento: la misión "Donaciones Exitosas" depende de la recepción por la entidad, que la E2 registra como estado "Entregada" de la donación y la E3 como confirmación de la entrega en Logística. Ver la Observación 5.)* | E2 · Incentivos - Recompensas |

## 8. Persistencia y API alternativa

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| LOG-38 | **Estrategia de persistencia políglota:** el Servicio de Logística **deberá utilizar una base de datos documental** (esquema **no relacional**), a diferencia de los demás servicios. | E4 · Alcance; Req. 2; Consideraciones para Persistencia |
| LOG-39 | Para la persistencia documental **se deberá utilizar un ODM**. | E4 · Consideraciones para Persistencia |
| LOG-40 | Persistir las entidades del modelo planteado para el servicio. | E4 · Req. 1 |
| LOG-41 | Contemplar **estrategias de desnormalización** cuando haga falta para optimizar consultas de lectura. | E4 · Req. 3 |
| LOG-42 | En la Fig. 1 (**orientativa**: "no es definitivo"), el **Servidor Logística y Gestión de Camiones y Entregas** se conecta por TCP/IP al Motor de Base de Datos MySQL 8, con la nota "una única base de datos relacional, con un esquema por servicio". La E4, posterior, pide base documental (LOG-38). | Gral · Fig. 1 |
| LOG-43 | **Obligatorio elegir una de dos (E6, req. 5):** opción 1, **gRPC** como reemplazo de HTTP en las comunicaciones entre servicios que requieren **actualizaciones en tiempo real**; opción 2, **GraphQL en el Servicio de Logística** (o en Donaciones), para **filtros dinámicos y selección de campos específicos**. Entregable: "Implementación de un Web Service utilizando gRPC o GraphQL". *(Inferencia del relevamiento: el único flujo en tiempo real del enunciado, el monitoreo, va del dispositivo externo a Logística y de Logística al front, no entre servicios de dominio; ver la Observación 4 de Transversal.)* Ver TRA-24. | E6 · Req. 5; Entregable 3 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **Dos máquinas de estados.** Logística habla de estados de la **entrega** ("En traslado", "Entregada", "No recibida", "Pendiente"); Donaciones, de estados de la **donación** (Fig. 2). Quedan sin resolver:
   - (a) No se nombra el estado inicial de la entrega antes de "En traslado"; "volverá al estado Pendiente" sugiere que es "Pendiente".
   - (b) "No recibida" y "Pendiente" no existen en la Fig. 2, y no se dice cómo se reflejan en la donación.
   - (c) No se dice quién registra la "Entrega fallida" y su justificación (el ejemplo, "Tocamos timbre pero nadie respondió", suena a chofer), mientras que "No recibida" la informa la entidad.
   - (d) Hay un tercer concepto, "Entrega no satisfactoria" (E3), y "el estado correspondiente" al replanificar no tiene nombre.
   - (e) La Fig. 2 devuelve "Entrega fallida" a "En depósito" (que vuelve a pasar por el matchmaking); la E3 habla de "una nueva asignación de ruta".
   - (f) El vencimiento de los bienes durante el traslado no tiene transición en la Fig. 2.

   Ver también las Observaciones 3 y 4 de `requerimientos-tpa-donaciones.md`.
2. **¿Quién ve el monitoreo?** La sección dice "seguimiento… por todos los interesados" pero lo ubica en un "dashboard administrativo"; el Req. de dominio 4 pide mostrar la localización a donante y entidad; las UI/UX 9 y 14 lo piden en un mapa, y el evento de inicio de ruta enlaza a un "mapa interactivo". ¿Es una sola vista con permisos distintos o son vistas separadas?
3. **El chofer y su aplicación.** LOG-08 y LOG-14 suponen un chofer que usa "su aplicación", pero la parte general describe una interfaz web para donantes, entidades y administradoras, y solo esos tres tipos inician sesión. Además, la alternativa 2 de monitoreo es una app del conductor que configura el equipo externo. Si se elige el GPS, ¿la app del chofer existe igual? ¿Quién la construye y cómo se identifica el chofer?
4. **Callback y estado de la donación.** La E3 dice que con el callback la plataforma "actualice el estado de las entregas que hayan sido efectivamente asignadas"; la E2 dice que la donación pasa a "Lista para entregar" cuando se planificó una ruta que la incluye. El enunciado no dice cómo se entera el Servicio de Donaciones (depende de la direccionalidad que elija el equipo, LOG-36).
5. **Integración con Incentivos (LOG-37).** La E2 la anuncia sin detalle, y la E3 solo exige en general "la integración entre todos los servicios". ¿Incentivos toma la recepción exitosa del estado "Entregada" de la donación (Donaciones) o de la confirmación de la entrega (Logística)? Ver la Observación 4 de `requerimientos-tpa-incentivos.md`.
6. **Fig. 1 vs. E4.** La Fig. 1 conecta Logística a MySQL 8 con "una única base de datos relacional"; la E4 exige base documental y ODM para Logística. La figura es orientativa y la E4 es posterior.
7. **Entregables de la E4 pensados en relacional.** La E4 pide un "Diagrama de entidad-relación físico por Servicio" y "Justificaciones y Consideraciones de Diseño Relacional", y su objetivo habla de persistencia "en un medio relacional". ¿Qué se entrega para Logística: un DER, el esquema de los documentos o nada?
8. **Lotes y donaciones no asignadas.** No se dice si con más de 100 donaciones se hacen varias ejecuciones en la misma ventana, cuándo se replanifican las no asignadas (¿otra ejecución esa noche o al día siguiente?) ni qué significa "en una única ruta", si se devuelve una ruta por camión.
9. **Datos para el planificador.** Del camión se conocen m³, altura y kg, pero la donación solo tiene cantidad "en kilogramos, unidades o según corresponda", sin volumen ni dimensiones. El enunciado no da el formato de entrada y salida del planificador (remite a la carpeta de Drive) ni define qué hace "disponible" a un camión.
10. **Fotos y confirmación de recepción.** Las fotos se cargan en la trazabilidad de Logística (LOG-17), pero la galería pública y el mapa de donaciones entregadas los usa el front junto con datos de Donaciones (DON-80). Además, la UI/UX 12 dice que se confirma "cargando fotos" (en el mismo acto) y la E3, "Luego, la entidad deberá cargar fotos" (después).
11. **Entrega y donación.** No se dice si una entrega es 1:1 con una donación o si agrupa varias donaciones para la misma entidad. Afecta a "qué camión realizó la entrega", al comprobante y a los estados.

---

**FIN — Requerimientos del TPA — Servicio de Logística**
