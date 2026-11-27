# Requerimientos del TPA — Servicio de Donaciones

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | Servicio de gestión de personas donantes, entidades beneficiarias y donaciones (**Servicio de Donaciones**) |
| Qué hace (según el enunciado) | Alta, baja y modificación de personas donantes (humanas o jurídicas), registro de donaciones con trazabilidad y auditoría de estados, y gestión de entidades beneficiarias |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Nuestro sistema; Fig. 1; UI/UX 1–3, 5, 6, 10–12, 15–17, 20), E1, E2, E3 (integración), E4 (persistencia), E5 (sus APIs las consume el front; los tokens los gestiona Autenticación), E6 (GraphQL como una de las dos opciones del req. 5, y lo transversal: despliegue, observabilidad, rate limiting, Outbox) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

**Numeración:** DON-84 se agregó en la revisión, en la sección que le corresponde; los demás IDs no cambiaron porque los citan otros archivos.

Lo que este servicio tiene que mostrar en pantalla está en `requerimientos-tpa-front.md`. Lo que tiene que notificar, en `requerimientos-tpa-notificaciones.md`. Lo común a todos los servicios (persistencia, integración, despliegue, entregables), en `requerimientos-tpa-transversal.md`.

---

## 1. Personas donantes

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-01 | Las personas donantes son **personas humanas o jurídicas** que desean aportar a las entidades beneficiarias. | E1 · Donantes |
| DON-02 | Las personas donantes **podrán registrarse en la plataforma** previo a llevar una donación al depósito. | E1 · Donantes |
| DON-03 | **Persona humana:** se le solicita nombre, apellido, edad, número de documento, género y dirección, y al menos un medio de contacto: **correo electrónico obligatorio**; teléfono y/o WhatsApp opcionales. | E1 · Donantes |
| DON-04 | La persona humana puede determinar **cuál de sus medios de contacto es el predeterminado** para recibir notificaciones del sistema. | E1 · Donantes |
| DON-05 | **Persona jurídica:** debe indicar razón social, su tipo (**Gubernamental, ONG, Empresa, Institución**), rubro y al menos un medio de contacto. | E1 · Donantes |
| DON-06 | Cada organización (persona jurídica) tendrá **personas representantes habilitadas a operar en su nombre**. | E1 · Donantes |
| DON-07 | **Registro en el depósito:** si la persona donante (o el representante de una jurídica) llega al depósito sin usuario en la plataforma, una **persona administradora le pide los datos de registro** (los de DON-03/DON-05). | E1 · Registro de personas donantes |
| DON-08 | Al registrarla en el depósito, se le **envía un correo electrónico de bienvenida** para que acceda por primera vez. | E1 · Registro de personas donantes |
| DON-09 | Descripción general del servicio: "permitirá el **alta, baja y modificación de personas donantes (humanas o jurídicas), registro de donaciones con trazabilidad y auditoría de estados y de entidades beneficiarias**". | Gral · Nuestro sistema |
| DON-10 | El sistema deberá permitir la **gestión de personas donantes**. | E1 · Req. de dominio 1 |

## 2. Importación masiva de donantes por CSV

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-11 | **Se debe permitir la migración masiva** del histórico de personas donantes de la ONG **importando un archivo .csv**. | E1 · Importación por CSV |
| DON-12 | Cada línea del archivo representa **una persona donante (humana o jurídica)**, con los campos mínimos para identificarla y contactarla. | E1 · Importación por CSV |
| DON-13 | Formato del archivo: columnas **TipoPersona, TipoDoc, Documento, Nombre/Razón Social, Email, Teléfono**. Ejemplos: `HUMANA, DNI, 12345678, Ana Pérez, ana@mail.com, +54 11 5555-5555` y `JURIDICA, CUIT, 30-12345678-9, Arcos Plateados S.A., contacto@empresa.com, +54 11 4444-4444`. | E1 · Importación por CSV |
| DON-14 | **Si el registro ya existe** (el correo electrónico ya está registrado en el servicio), **se deberá actualizar su información**. | E1 · Importación por CSV |
| DON-15 | **Si no existe**, "se lo **deberá crear el usuario y enviarle sus credenciales de acceso**". Con los datos del archivo **debe ser posible ubicar** a la persona donante en el sistema; en caso contrario, **se le debe crear un usuario**. | E1 · Importación por CSV |
| DON-16 | La cátedra provee un **archivo de prueba de 20.000 filas** que "se puede utilizar" (link en el enunciado). *(Inferencia del relevamiento: la exigencia de volumen es la de DON-17.)* | E1 · Importación por CSV |
| DON-17 | La persona administradora debe poder importar personas donantes ya registradas, para otorgarles un usuario, **desde archivos CSV con más de 10.000 filas**. | Gral · UI/UX 20 |
| DON-18 | El sistema deberá permitir la **importación masiva de donantes en CSV**. | E1 · Req. de dominio 4 |

## 3. Donaciones: carga, bienes y segmentación

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-19 | Una vez registrada la persona donante (o confirmado que ya tiene usuario), **la persona administradora que está en el depósito completa el formulario de la donación en su nombre**. | E1 · Donaciones y segmentación |
| DON-20 | **Se debe incluir una descripción general y los bienes que contiene**. | E1 · Donaciones y segmentación |
| DON-21 | De cada **bien** se conoce una descripción y, opcionalmente, **una foto**. Cada bien pertenece a una **categoría** (mobiliario, alimentos, vestimenta, etc.). | E1 · Donaciones y segmentación |
| DON-22 | Cada categoría tiene **múltiples subcategorías**. La **subcategoría es la unidad mínima de asignación**, "permitiendo identificar con precisión qué bien se necesita o se dona" (ej.: en "Alimentos", fideos secos, arroz, legumbres secas, aceite vegetal; en "Vestimenta", camperas de abrigo, remeras, pantalones, ropa infantil). | E1 · Donaciones y segmentación |
| DON-23 | En algunas categorías (por ejemplo, mobiliario o vestimenta) hay que registrar si el bien es **usado o nuevo**. El enunciado lo repite más abajo: para bienes **no perecederos cuyo estado es relevante** "**deberá consignarse** si se trata de artículos **nuevos o usados**", "a fin de asegurar una correcta evaluación y asignación posterior". | E1 · Donaciones y segmentación |
| DON-24 | Si los bienes son **perecederos**, **se debe ingresar la fecha de vencimiento**. | E1 · Donaciones y segmentación |
| DON-25 | En todos los casos **se deberá contabilizar la cantidad de un mismo producto en una unidad determinada** (kilogramos, unidades o según corresponda). | E1 · Donaciones y segmentación |
| DON-26 | La totalidad de los bienes se registra **en una única carga**, y a partir de ella el sistema hace **automáticamente una segmentación interna**: genera múltiples **posibles donaciones independientes, agrupadas obligatoriamente por subcategoría**. Cada donación resultante queda asociada a **una única subcategoría**, "constituyendo la unidad mínima de asignación y garantizando coherencia en el proceso automático de vinculación con las necesidades correspondientes". | E1 · Donaciones y segmentación |
| DON-27 | Para bienes **perecederos**, el sistema **podrá generar donaciones separadas cuando haya fechas de vencimiento distintas**. | E1 · Donaciones y segmentación |
| DON-28 | Ejemplos concretos del enunciado: (a) la oficina corporativa de Arcos Plateados, **en proceso de mudanza**, dona muebles usados: **seis sillas y una mesa rectangular**; (b) una planta industrial de pastas secas dona **100 paquetes de fideos y 50 tetra-packs de tomate que vencen el 01/01/2027**. | E1 · Donaciones y segmentación |
| DON-29 | El sistema deberá permitir la **gestión de las donaciones resultantes** (las que salen de la segmentación). | E1 · Req. de dominio 2 |
| DON-30 | La persona administradora debe **registrar personas donantes y donaciones recibidas en el depósito, asociándolas a la persona donante correspondiente**. | Gral · UI/UX 15 |

## 4. Entidades beneficiarias y necesidades materiales

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-31 | Las **entidades beneficiarias** son organizaciones sin fines de lucro que **se registran para recibir donaciones** (escuelas rurales, comedores, espacios de tutoría de niños, entre otros). | E1 · Entidades beneficiarias y necesidades |
| DON-32 | De cada entidad se conoce **razón social, dirección completa, teléfono y correos de las personas representantes designadas**. | E1 · Entidades beneficiarias y necesidades |
| DON-33 | Las entidades **podrán registrar sus necesidades materiales** indicando **subcategoría** (sillas, ropa de abrigo, arroz, frutas…) y **una breve descripción**. | E1 · Entidades beneficiarias y necesidades |
| DON-34 | La plataforma distingue entre necesidades **recurrentes** (consumos habituales) y **extraordinarias** (situaciones puntuales o emergencias). | E1 · Entidades beneficiarias y necesidades |
| DON-35 | **Necesidad extraordinaria:** surge ante situaciones excepcionales (mudanzas, inundaciones, incendios, vencimientos próximos de insumos). Ej.: la escuela rural N°10 necesita **30 bancos y 30 sillas** tras una inundación. | E1 · Entidades beneficiarias y necesidades |
| DON-36 | Una necesidad extraordinaria **puede cubrirse con donaciones parciales** (una persona dona 2 sillas, otra 20…). Se considera **satisfecha cuando se recibe una cantidad igual o mayor a la requerida**. | E1 · Entidades beneficiarias y necesidades |
| DON-37 | **Necesidad recurrente:** vinculada al funcionamiento habitual; bienes de consumo periódico. Se satisface **dentro del período correspondiente** (por ejemplo, mensual), **según la cantidad objetivo definida para ese período**. Ej.: el comedor "Escobar Sonrisas" requiere **100 paquetes de fideos por semana**. | E1 · Entidades beneficiarias y necesidades |
| DON-38 | El sistema deberá permitir la **gestión de entidades beneficiarias y sus necesidades**. | E1 · Req. de dominio 3 |

## 5. Estados de la donación (trazabilidad y auditoría)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-39 | El sistema deberá **garantizar la trazabilidad y auditoría de los estados de cada donación**. | E2 · Estados de las donaciones |
| DON-40 | Al registrarse, la donación queda en estado **"En depósito"** (disponible para ser asignada). | E2 · Estados de las donaciones |
| DON-41 | Al día siguiente, cuando se ejecute el algoritmo de asignación ("situación que se describe en una posterior entrega"): si la donación se asigna a una entidad, pasa a **"Asignación realizada"**; si no, **permanece en el depósito**. | E2 · Estados de las donaciones |
| DON-42 | Pasa a **"Lista para entregar"** cuando se planificó una ruta que la incluye. | E2 · Estados de las donaciones |
| DON-43 | Pasa a **"En traslado"** cuando el camión asignado inició el recorrido. | E2 · Estados de las donaciones |
| DON-44 | Pasa a **"Entregada"** cuando la entidad beneficiaria confirmó la entrega. | E2 · Estados de las donaciones |
| DON-45 | Si no se pudo entregar el día estipulado, pasa a **"Entrega fallida"** y **vuelve al depósito**. En ese caso **se solicita registrar una justificación** (ej.: "Tocamos timbre pero nadie respondió"). | E2 · Estados de las donaciones |
| DON-46 | Las personas administradoras encargadas del depósito **podrán cambiar** el estado de una donación a **"Vencida"** cuando sea necesario. | E2 · Estados de las donaciones |
| DON-47 | Transiciones del diagrama de estados (Fig. 2): (inicio) —"Donación registrada"→ En depósito —"Algoritmo asigna entidad beneficiaria"→ Asignación realizada —"Hay una ruta planificada que incluye la donación"→ Lista para entregar —"Camión inicia el recorrido"→ En traslado → **Entregada** ("Entidad beneficiaria confirma entrega") **o** **Entrega fallida** ("No se pudo entregar"). Entrega fallida —"Retorna al depósito"→ En depósito. En depósito —"Se vence la donación"→ Vencida. **Estados finales: solo Entregada y Vencida**; Entrega fallida no es final. | E2 · Fig. 2 |
| DON-48 | La persona administradora debe poder **actualizar el estado de las donaciones disponibles en el depósito, en caso de que estén vencidas**. | Gral · UI/UX 16 |
| DON-49 | El sistema debe garantizar la **trazabilidad de los estados de las donaciones, desde su recepción hasta su entrega**. | E2 · Req. 1 |

## 6. Asignación de donaciones (matchmaking)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-50 | Por **cada donación en estado "En Depósito"**, el sistema **debe ejecutar** un proceso de **matchmaking** (evaluación y asignación entre donaciones y necesidades materiales compatibles) para determinar el destino más adecuado. | E2 · Asignación de las donaciones |
| DON-51 | **Se deben implementar dos algoritmos de matchmaking**, con criterios distintos. Cada uno asigna un **puntaje (score) normalizado entre 0 y 1** a cada posible cruce donación-necesidad. | E2 · Asignación de las donaciones |
| DON-52 | Una donación **solo se evalúa contra necesidades que pidan exactamente la misma subcategoría** de bien. | E2 · Asignación de las donaciones |
| DON-53 | Una vez calculados los puntajes, el sistema **deberá ordenar los resultados y generar un ranking**, proponiendo **como máximo las 10 necesidades** con mayor puntaje **por cada donación**. | E2 · Asignación de las donaciones |
| DON-54 | El diseño de la solución **debe contemplar la posibilidad de incorporar nuevos algoritmos de matchmaking en el futuro**, "permitiendo extender el sistema ante la aparición de nuevos requerimientos o criterios de asignación". | E2 · Asignación de las donaciones |
| DON-55 | **Algoritmo de Compatibilidad Semántica:** "analiza la correspondencia entre las características del bien o bienes donado(s) y las necesidades declaradas. Favorece a aquellas cuya demanda coincida de forma más precisa con la donación recibida". S_sem = a1·χ1² + a2·χ2 + a3·χ3. Las χ se calculan para cada par (Donación, Necesidad) y valen en [0 ; 1]. | E2 · Asignación de las donaciones |
| DON-56 | **χ1 (similitud textual):** χ1 = 1 − DistLevenshtein(Nombre, Desc) / max(Longitud(Nombre), Longitud(Desc)), entre **el nombre del bien y la descripción de la necesidad**. Idénticos → χ1 = 1; totalmente distintos → tiende a 0. | E2 · Asignación de las donaciones |
| DON-57 | **χ2 (cobertura de volumen):** R = CantDonada / CantRequerida. Si R ≤ 1 → χ2 = R; si R > 1 → χ2 = 1/R (penaliza el desperdicio). | E2 · Asignación de las donaciones |
| DON-58 | **χ3 (tipo de necesidad):** extraordinaria → 1; recurrente → 0,5. Valores **ajustables a futuro**. | E2 · Asignación de las donaciones |
| DON-59 | Los pesos **a1, a2, a3 son configurables por el administrador del sistema** y **deben sumar 1** ("la regla de oro"); "determinan qué le importa más a la ONG". Ejemplos: a1 = 0,40 (peso textual: importancia a que la descripción haga "match" con el nombre), a2 = 0,40 (peso del volumen: a que las cantidades coincidan), a3 = 0,20 (peso del tipo: "importancia a la urgencia"). | E2 · Asignación de las donaciones |
| DON-60 | **Algoritmo de Prioridad a sub-atendidos:** S_sub = 1 / (1 + α · CantDonacionesTrimestre). Prioriza a las organizaciones que recibieron menos donaciones en el último trimestre. CantDonacionesTrimestre = donaciones recibidas en el trimestre por la entidad que publicó la necesidad; α = factor de suavizado (ej.: 0,1), "para que si alguna entidad recibió únicamente 1 donación, su puntaje no caiga al 50% inmediatamente, sino que baje gradualmente". | E2 · Asignación de las donaciones |
| DON-61 | A partir de los rankings, se pueden **filtrar automáticamente las necesidades que aparecen en el Top 10 de ambos algoritmos** para que una persona administradora **confirme el destino final**. **Si no hay coincidencias, la interfaz muestra los dos rankings por separado.** | E2 · Asignación de las donaciones |
| DON-62 | Para que la ejecución de los algoritmos no degrade el desempeño del sistema, **se solicita que se realice en horarios de baja carga**. | E2 · Asignación de las donaciones |
| DON-63 | El sistema debe garantizar la **ejecución asincrónica de los algoritmos de asignación** de las donaciones presentes en el depósito. | E2 · Req. 3 |
| DON-64 | La persona administradora debe poder **seleccionar la entidad beneficiaria final** de una donación pendiente de asignación, a partir del resultado de los algoritmos. | Gral · UI/UX 17 |

## 7. API REST del servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-65 | El servicio **deberá exponer un endpoint web simple** que, invocado con un **GET**, responda: "Hola desde el servicio de Donaciones." | E1 · Req. de implementación 7 |
| DON-84 | "Se deberán exponer las siguientes operaciones en una API REST"; el sistema debe permitir la realización de operaciones a través de los endpoints solicitados, **mediante el desarrollo de una API REST**. | E2 · Req. 5; Exposición REST - Parte I |
| DON-66 | **CRUD sobre las donaciones.** | E2 · Exposición REST - Parte I |
| DON-67 | **CRUD sobre las personas donantes** (jurídicas y humanas). | E2 · Exposición REST - Parte I |
| DON-68 | **Cambios de estado de una donación**, garantizando trazabilidad y auditoría. | E2 · Exposición REST - Parte I |
| DON-69 | **CRUD sobre las entidades beneficiarias.** | E2 · Exposición REST - Parte I |
| DON-70 | **CRUD sobre las necesidades materiales** (recurrentes y extraordinarias). | E2 · Exposición REST - Parte I |
| DON-71 | **Obtención del ranking** generado por los algoritmos de asignación **y selección de la entidad beneficiaria final**. | E2 · Exposición REST - Parte I |
| DON-72 | **Ejecución a demanda** de los algoritmos de asignación de necesidades. | E2 · Exposición REST - Parte I |

## 8. Integraciones y eventos que salen de este servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-73 | **Integración con el Servicio de Incentivos:** las donaciones tienen que impactar en el cálculo de progreso y permitir marcar como completadas las misiones cuya condición depende de la actividad de donación. *(Inferencia del relevamiento:)* datos de este servicio que usan las misiones y el perfil de ejemplo de la E2: categorías donadas, cantidad de bienes por donación, donaciones recibidas exitosamente (estado Entregada) y entidades ayudadas. Ver INC-15 en `requerimientos-tpa-incentivos.md`. | E2 · Incentivos - Recompensas y Analítica |
| DON-74 | **Notificar a una persona donante que no registre interacción con la plataforma durante más de 20 días**, para incentivarla a donar. El enunciado lo asigna al Servicio de Donaciones. | E2 · Eventos (Parte I); E2 · Req. 2 |
| DON-75 | **Notificar a una entidad beneficiaria cuando se le asigna una donación** en base a sus necesidades recurrentes o extraordinarias (Servicio de Donaciones). | E2 · Eventos (Parte I); E2 · Req. 2 |
| DON-76 | **Notificar a la persona donante cuando su donación acaba de ser asignada** a una entidad beneficiaria. El enunciado dice "(Servicio de Donantes)". | E2 · Eventos (Parte I) |
| DON-77 | La integración de los servicios de dominio con el Servicio de Notificaciones **deberá realizarse de forma asincrónica, a través de una cola de mensajes**. | E3 · Integración entre Servicios |
| DON-78 | La **integración con el Servicio de Logística** "podrá resolverse mediante comunicación sincrónica (API)"; **la direccionalidad la decide cada equipo**, priorizando bajo acoplamiento y trazabilidad. Logística recibe "un conjunto de donaciones en estado Asignación Realizada". *(Inferencia del relevamiento: los estados "Lista para entregar", "En traslado", "Entregada" y "Entrega fallida" dependen de lo que pasa en Logística; ver `requerimientos-tpa-logistica.md`.)* | E3 · Integración entre Servicios; E3 · Entrega y planificación de rutas |
| DON-79 | **Entrega no satisfactoria** (E3): un motivo posible es el **vencimiento de los bienes antes de la entrega**; si la entrega puede replanificarse, "se dejará constancia del estado correspondiente en el sistema y podrá generarse una nueva asignación de ruta para la donación". Impacta en los estados de la donación; el detalle está en Logística y Notificaciones. | E3 · Eventos - Parte II |
| DON-80 | *(Inferencia del relevamiento: asignación hecha por el relevamiento, no por el enunciado.)* **Consultas que el front necesita de este servicio** (detalle en `requerimientos-tpa-front.md`): donaciones destacadas del último mes, fotos y mapa de donaciones entregadas (UI/UX 1 y 2; ver la Observación 10 de Logística); registro de donantes y entidades (3); filtrar donaciones del donante por estado y categoría/subcategoría (5); navegar entidades (6); la entidad registra necesidades (10), ve el estado de las donaciones asignadas (11) y confirma la recepción (12, que deja la donación "Entregada", DON-44). Las UI/UX 15, 16, 17 y 20 ya están en este archivo (DON-30, DON-48, DON-64, DON-17). | Gral · UI/UX 1–3, 5, 6, 10–12 |

## 9. Persistencia y API alternativa

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| DON-81 | Persistir las entidades del modelo del servicio en una **base de datos relacional**, en un **esquema propio**, usando un **ORM** (se puede compartir el motor con otros servicios). La Fig. 1 (orientativa) muestra **MySQL 8**, con una única base relacional y un esquema por servicio. | E4 · Req. 1 y 2; Consideraciones para Persistencia; Gral · Fig. 1 |
| DON-82 | **Se deberán contemplar estrategias de desnormalización** cuando haga falta para optimizar consultas de lectura. | E4 · Req. 3 |
| DON-83 | **Obligatorio elegir una de dos (E6, req. 5):** gRPC entre servicios con actualizaciones en tiempo real, **o** una **interfaz GraphQL en el Servicio de Donaciones** (o en Logística) para filtros dinámicos y selección de campos específicos. Si el equipo elige GraphQL en este servicio, aplica acá. Ver TRA-24. | E6 · Req. 5; Entregable 3 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **"Servicio de Donantes" (DON-76).** El tercer evento de la E2 nombra un "Servicio de Donantes" que no tiene ese nombre en la arquitectura. ¿Es el Servicio de Donaciones, cuyo nombre completo en la Fig. 1 ("Servicio de Gestión de Donantes, Donaciones y Entidades Beneficiarias") incluye "Donantes", como sugieren los dos eventos anteriores de la lista? Ver la Observación 1 de Notificaciones.
2. **Nombres de estados con mayúsculas distintas.** "En depósito" / "En Depósito" y "Asignación realizada" / "Asignación Realizada" (E3). *(Inferencia del relevamiento: son los mismos estados.)*
3. **Estados de la donación vs. estados de la entrega.** La E2 define los estados de la **donación** (Lista para entregar, En traslado, Entregada, Entrega fallida). La E3 define estados de la **entrega** en Logística ("En traslado", "Entregada", "No recibida", "Pendiente"). El enunciado no dice cómo se corresponden "No recibida" y "Pendiente" con los estados de la donación. Tampoco dice si, después de una Entrega fallida, la donación **conserva la entidad asignada** o **vuelve a competir en el matchmaking**: la Fig. 2 la devuelve a "En depósito", que vuelve a pasar por el algoritmo, mientras que la E3 habla de "una nueva asignación de ruta". Ver la Observación 1 de Logística.
4. **Vencida.** La Fig. 2 la hace salir de "En depósito" y la UI/UX 16 habla de "donaciones disponibles en el depósito"; el texto de la E2 dice "en caso de que sea necesario", sin restringir, y la E3 menciona el "vencimiento de los bienes previo a la entrega", que puede pasar fuera del depósito. Tampoco queda claro si el paso a Vencida es **manual** (lo hace la administradora, según el texto) o **automático por fecha de vencimiento** (la Fig. 2 lo rotula "Se vence la donación").
5. **Registro de donantes.** DON-02 (se registran solos en la plataforma) y DON-07 (los registra la administradora en el depósito) conviven. La E1 no dice quién envía el correo de bienvenida ni las credenciales del CSV (DON-08, DON-15). Ver la Observación 2 de Notificaciones y la 9 de Autenticación.
6. **CSV: volumen y "ya registradas".** La UI/UX 20 habla de "archivos CSV con más de 10.000 filas" y el archivo de 20.000 filas "se puede utilizar". ¿"Personas donantes ya registradas" (UI/UX 20) se refiere al histórico de la ONG ("Dado que la ONG ya cuenta con un histórico de personas donantes", E1) o a usuarios de la plataforma?
7. **Variable del algoritmo de sub-atendidos.** En el enunciado figura escrita "CantDonacionesTrimetre" (sin la "s"); acá se escribe "Trimestre". Otras erratas del original corregidas sin aviso en este archivo: "Dist Levenshtein(Nombre. Desc)" (con punto en lugar de coma, DON-56) y "Entidad benefiaria confirma entrega" (rótulo de la Fig. 2, DON-47).
8. **¿Asigna el algoritmo o confirma la administradora?** Según el texto de la E2 y la Fig. 2, el algoritmo asigna ("Algoritmo asigna entidad beneficiaria"). La misma sección y la UI/UX 17 dicen que una persona administradora confirma o selecciona el destino final. ¿"Asignación realizada" se alcanza al correr el algoritmo o recién cuando la administradora confirma? ¿Hay un paso intermedio de "pendiente de confirmación"? Ver la Observación 10 de Front y la 10 de Notificaciones.
9. **"Nombre del bien" en χ1.** El bien solo tiene "descripción" (E1), y el algoritmo habla de "el bien o bienes donado(s)"; pero χ1 compara "el nombre del bien" con la descripción de la necesidad. ¿Qué texto es el "Nombre": la descripción del bien, la descripción general de la donación o la subcategoría? ¿Cómo se calcula si la donación segmentada tiene varios bienes?
10. **Cantidad de la necesidad.** La E1 lista como datos de la necesidad la subcategoría y una breve descripción, pero χ2 usa "CantRequerida" y las reglas de satisfacción hablan de "cantidad requerida" y "cantidad objetivo definida para ese período". La necesidad tiene que tener cantidad (y, si es recurrente, período y cantidad objetivo). ¿CantRequerida es el total o lo que falta tras las donaciones parciales? En las recurrentes, ¿es el objetivo del período en curso?
11. **Una subcategoría por necesidad vs. "30 bancos y 30 sillas".** La necesidad se registra indicando "subcategoría"; el ejemplo pide dos bienes. ¿Son dos necesidades o una con varias líneas? El matchmaking exige la misma subcategoría.
12. **El CSV no trae todos los datos del registro.** Faltan apellido separado, edad, género y dirección (humanas), y tipo y rubro (jurídicas); a la vez, trae TipoDoc/Documento (CUIT), que no figura entre los datos de la persona jurídica. ¿Los importados quedan con datos incompletos? ¿Nombre/Razón Social se separa en nombre y apellido? ¿La existencia se determina solo por el email (como dice la E1) o también por el documento?
13. **Inactividad de más de 20 días.** No se define qué es "interacción con la plataforma" (¿donar? ¿cualquier acceso?). Si incluye logins, el Servicio de Donaciones necesita esa información de otro componente. Ver la Observación 9 de Notificaciones y AUT-15.
14. **Sub-atendidos.** ¿"Último trimestre" es el trimestre calendario o los últimos 90 días? ¿"Donaciones recibidas" son las Entregadas o también las asignadas?

---

**FIN — Requerimientos del TPA — Servicio de Donaciones**
