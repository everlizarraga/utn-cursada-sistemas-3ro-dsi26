# Requerimientos del TPA — Transversal (arquitectura, integración, persistencia, despliegue y entregables)

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Alcance | Lo que el enunciado pide **para todo el sistema** o para **varios servicios a la vez**: contexto, organización de las entregas, arquitectura, implementación general, integración entre servicios, persistencia, despliegue, observabilidad, seguridad y control, APIs alternativas, microservicios, entregables, preguntas de discusión y enlaces |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral, E1 a E6 y Anexo |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto, Fig. 1 y tabla de entregas); `E1`…`E6` = entrega; `Anexo` = Anexo - Links de interés. Después del `·`, la sección del enunciado.

**Numeración:** los IDs TRA-01 a TRA-40 no cambian porque los citan otros archivos; las filas agregadas en la revisión van desde TRA-41, en la sección que les corresponde.

Los archivos de cada módulo: `requerimientos-tpa-donaciones.md`, `-logistica.md`, `-incentivos.md`, `-notificaciones.md`, `-autenticacion.md` y `-front.md`.

---

## 0. Contexto y marco de cada entrega (no son requerimientos)

| ID | Qué dice el enunciado | Origen |
|---|---|---|
| TRA-42 | **Contexto:** UTN Solidaria (Subsecretaría de Asuntos Estudiantiles), "espacio de articulación entre estudiantes, docentes y graduados", se usa como caso de estudio; entre sus líneas de acción están el reparto de viandas en los alrededores de la sede Medrano, las donaciones de alimentos no perecederos, ropa, abrigo, colchones y frazadas, el acompañamiento al Hospital Gandulfo y a un hogar de niños, y el voluntariado. Problema: una organización sin fines de lucro con "desorden, duplicación de registros y poca claridad sobre el destino de las donaciones, perjudicando la transparencia y eficiencia". Solución: DonaTrack, para "organizar, registrar y monitorear las donaciones desde su recepción en el depósito de la organización hasta su entrega a entidades beneficiarias". "El objetivo del sistema será **mejorar la distribución de recursos** y, al mismo tiempo, **fortalecer la confianza** de personas donantes y entidades beneficiarias de las donaciones." | Gral · Marco Institucional; Contexto; Nuestro sistema |
| TRA-41 | **Organización en entregas:** "El trabajo se organiza en seis entregas. Las primeras incorporan funcionalidades de manera incremental" (cómo evolucionan las siguientes: ver TRA-05). "Las entregas previstas… **pueden sufrir algunas modificaciones en su alcance o fechas**." Tabla: **1** Arquitectura y Modelado en Objetos - Parte I y Diseño de la Interfaz de Usuario — semana del 20 de abril · **2** Arquitectura y Modelado en Objetos - Parte II — semana del 25 de mayo · **3** Arquitectura y Modelado en Objetos - Parte III — semana del 29 de junio · **4** Persistencia y Maquetado de Interfaz de Usuario — semana del 7 de septiembre · **5** Arquitectura Web MVC — semana del 12 de Octubre · **6** Despliegue, Observabilidad y Seguridad — semana del 16 de Noviembre. "(\*) - Estas fechas son a modo de referencia, consultar con el cronograma del curso asignado." | Gral · Entregas |
| TRA-43 | **E1 — marco.** Objetivos: "Entrar en contacto con el dominio y sus principales abstracciones." "Incorporar de forma paulatina conceptos y principios de Diseño." "Familiarizarse con el entorno de desarrollo y las principales tecnologías a ser aplicadas a lo largo del Trabajo Práctico." "Familiarizarse con la arquitectura del sistema." "Incorporar nociones de Diseño UI/UX." Unidades: 2, 3, 4, 6, 8. Alcance: Servicio de Donaciones (gestión de donantes y donaciones; importación masiva por CSV; gestión de entidades beneficiarias y necesidades); Servicio de Notificaciones - Primera iteración; bocetos de interfaz de usuario. | E1 · Objetivos; Unidades; Alcance |
| TRA-44 | **E2 — marco.** Objetivos: "Diseñar e implementar, de manera incremental, las nuevas funcionalidades." "Incorporar nociones de ejecuciones de tareas asincrónicas y/o calendarizadas." "Familiarizarse con el concepto de APIs como mecanismo de integración y su consumo, y exponer servicios a través de un protocolo de red." Unidades: 2, 3, 6, 7, 8. Alcance: Donaciones - Trazabilidad de las donaciones; Notificaciones - Integración concreta con distintos medios de notificación; Donaciones - Asignación de Necesidades Materiales; Incentivos – Primera iteración del Servicio de Analítica de Donantes y Sistema de Recompensas; Exposición REST de los servicios. | E2 · Objetivos; Unidades; Alcance |
| TRA-45 | **E3 — marco.** Objetivos: "Diseñar e implementar, de manera incremental, las nuevas funcionalidades." "Exponer un servicio a través de un protocolo de red." "Incorporar flujos de trabajo asincrónicos." Alcance: Logística - Entrega y planificación de rutas; Logística - Monitoreo de camiones en tiempo real; Exposición REST de los servicios. Unidades: 2, 3, 6, 7, 8. | E3 · Objetivos; Alcance; Unidades |
| TRA-46 | **E4 — marco.** Objetivos: "Incorporar nociones de persistencia de datos en un medio relacional." "Incorporar nociones de la técnica de mapeo objeto – relacional." "Incorporar nociones de desnormalizaciones del modelo relacional." "Incorporar nociones de Diseño UI/UX." "Incorporar nociones de maquetado Web a través de un lenguaje de marcado como HTML5." "Incorporar nociones de aplicación de estilos sobre maquetas Web a través de CSS." Unidades: 2, 4, 5, 6, 8. Alcance: persistencia del modelo de objetos previamente generado por Servicio; estrategia de persistencia políglota; diseño y maquetado de interfaces de usuario. | E4 · Objetivos; Unidades; Alcance |
| TRA-47 | **E5 — marco.** Objetivos: "Incorporar patrones de arquitectura MVC a través de la implementación de un Cliente Liviano." "Aplicar principios de diseño centrado en el usuario (UI/UX) para la construcción de interfaces." Unidades: 2, 4, 6, 7, 8, 9. Alcance: implementación de un Cliente Liviano desacoplado; Servicio de Autenticación. | E5 · Objetivos; Unidades; Alcance |
| TRA-48 | **E6 — marco.** Objetivos: "Familiarizarse con técnicas y proveedores de despliegue." "Incorporar herramientas de monitoreo, observabilidad y seguridad." "Familiarizarse con diferentes estrategias de integración." "Familiarizarse con la Arquitectura de microservicios y sus componentes asociados." Unidades: 2, 6, 8, 9. Alcance: ver TRA-27. | E6 · Objetivos; Unidades |
| TRA-49 | **Unidades del programa** que nombra el enunciado: 2 Herramientas de Concepción y Comunicación del Diseño · 3 Diseño con Objetos · 4 Diseño de Interfaz de Usuario · 5 Diseño de Datos y Estrategias de Persistencia · 6 Diseño de Arquitectura · 7 Integración de Sistemas · 8 Validación del Diseño · 9 Diseño y Seguridad. | E1 a E6 · Unidades del Programa Vinculadas |

## 1. Arquitectura del sistema

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-01 | "Diseñaremos e implementaremos una **arquitectura distribuida en servicios**": Servicio de Donaciones, Servicio de Logística, Servicio de Incentivos, Servicio de Notificaciones, Servicio de Autenticación y "un **componente de front para server-side rendering** (se explicará en la entrega V)". | Gral · Nuestro sistema |
| TRA-02 | **Diagrama de despliegue inicial (Fig. 1), orientativo** ("no es definitivo y sufrirá modificaciones conforme avance el desarrollo del sistema"; el título de la figura enlaza a un archivo de Drive). Nodos y componentes: "Computadora Personal" con "Navegador Web" → (**HTTPS**) → "Servidor Frontend" con "App Frontend" (agrupamiento "FrontEnd y Orquestación"); el App Frontend depende (línea punteada) del "Servicio Autenticación" en el "Servidor de Autenticación" (agrupamiento "Autenticación"); el App Frontend llama por **"HTTP - API REST"** a cada uno de los cuatro servicios del agrupamiento **"Dominio"**: "Servicio de Gestión de Donantes, Donaciones y Entidades Beneficiarias", "Servicio de Logística y Gestión de Camiones y Entregas", "Servicio de Incentivos a Donantes y Misiones" y "Servicio de Notificaciones", cada uno en su servidor; los cuatro se conectan por **TCP/IP** al "Motor de Base de Datos (MySQL8)" en el "Servidor de Base de Datos" (agrupamiento "Persistencia"). | Gral · Fig. 1 |
| TRA-03 | Nota de la Fig. 1: "Para simplicidad en el desarrollo y despliegue de la solución, **se tendrá una única base de datos relacional, con un esquema por servicio**." | Gral · Fig. 1 |
| TRA-04 | "En el actual diagrama de despliegue **se omite la integración entre servicios**. A medida que los equipos desarrollen las correspondientes entregas, se otorgarán detalles adicionales respecto a la misma." | Gral · Nuestro sistema |
| TRA-05 | Las entregas, "a medida que avanza el desarrollo… se orientan a refinar el diseño e integrar herramientas y aspectos tecnológicos necesarios para su implementación real (**por ejemplo**, persistencia, exposición de una API REST, observabilidad, integración con una interfaz de usuario y seguridad)". Ver TRA-41. | Gral · Entregas |

## 2. Implementación general

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-06 | "El sistema **deberá implementarse como una aplicación multimódulo**." | E1 · Req. de implementación 6 |
| TRA-07 | **Tareas asincrónicas y/o calendarizadas.** Objetivos: "Incorporar nociones de ejecuciones de tareas asincrónicas y/o calendarizadas" (E2) e "Incorporar flujos de trabajo asincrónicos" (E3). Casos del enunciado: el algoritmo de asignación se ejecuta "al día siguiente" de registrada la donación y "en horarios de baja carga", y el sistema "debe garantizar la ejecución asincrónica" de esos algoritmos (Donaciones); "al cierre de cada mes, un flujo programado" calcula el ranking (Incentivos); los planes de rutas se generan "en horarios de baja carga" (Logística). *(Inferencia del relevamiento: el aviso por inactividad de más de 20 días, en Donaciones, también necesita un chequeo periódico, aunque el enunciado no lo dice.)* Ver DON-41, DON-62, DON-63, INC-23, LOG-09 y DON-74. | E2 · Objetivos; Estados; Asignación; Req. 3; Difusión de Insignias y ranking mensual; E3 · Objetivos; Req. de dominio 2 |
| TRA-08 | Objetivos de red: "Familiarizarse con el concepto de APIs como mecanismo de integración y su consumo, y exponer servicios a través de un protocolo de red" (E2); "Exponer un servicio a través de un protocolo de red" (E3). Ver TRA-44 y TRA-45. | E2 · Objetivos; E3 · Objetivos |
| TRA-09 | "El sistema debe permitir la realización de operaciones a través de los endpoints solicitados, **mediante el desarrollo de una API REST**." Alcance de E2 y E3: "Exposición REST de los servicios". Operaciones por servicio: ver DON-66 a DON-72, INC-31 a INC-33, LOG-27 y LOG-28; primer endpoint (E1): DON-65. | E2 · Req. 5; Alcance; E3 · Req. de dominio 1; Alcance |

## 3. Integración entre servicios

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-10 | "Se deberá **garantizar la integración entre todos los servicios** para obtener información relevante y **orquestar los casos de uso** del sistema." | E3 · Integración entre Servicios |
| TRA-11 | "La interacción **entre servicios de dominio podrá resolverse mediante comunicación sincrónica (API)**." | E3 · Integración entre Servicios |
| TRA-12 | "La definición de la **direccionalidad de las interacciones** (por ejemplo, entre el servicio de Donaciones y Logística) **quedará sujeta a discusión de cada equipo**, priorizando **bajo acoplamiento y trazabilidad** de las operaciones." | E3 · Integración entre Servicios |
| TRA-13 | "La integración entre los **servicios de dominio y el Servicio de Notificaciones deberá realizarse de forma asincrónica, a través de una cola de mensajes**, a fin de no afectar la disponibilidad del sistema ante picos de carga o fallas transitorias." | E3 · Integración entre Servicios |
| TRA-14 | *(Inferencia del relevamiento: síntesis.)* Integraciones que aparecen en el enunciado: **Donaciones → Incentivos** (las donaciones impactan en el progreso, E2); **cada servicio que produzca eventos → Notificaciones** (E2), por cola de mensajes (E3); **Notificaciones → medios reales** (correo electrónico, SMS y/o WhatsApp, E2); **Incentivos → herramienta low-code** (por ejemplo, n8n) que publica "en una red social" (E2); **Logística ↔ planificador externo**, con URL de callback (E3); **Logística ← GPS o app del conductor**, con un contrato de integración (E3); **front → servicios** por API REST (Fig. 1, E5) y **front → Autenticación** (E5). **Donaciones ↔ Logística:** el enunciado la nombra "por ejemplo" al hablar de la direccionalidad, y el planificador recibe donaciones "en estado Asignación Realizada" *(inferencia del relevamiento: los dos servicios se integran)*. **Incentivos ↔ Logística:** anunciada en la E2 ("en próximas entregas") sin detalle posterior. Ver DON-73/INC-15, DON-78/LOG-36, NOT-08, NOT-21, LOG-10, LOG-24, INC-20, FRO-03 y AUT-03. | Gral · Fig. 1; E2 · Recompensas; Eventos (Parte I); nota al pie 4; E3 · Entrega y planificación; Monitoreo; Integración entre Servicios; Req. de implementación 1; E5 · Cliente liviano; Servicio de Autenticación |

## 4. Persistencia

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-15 | "**Se deberán persistir las entidades del modelo planteado para cada servicio**." Alcance: "Persistencia del modelo de objetos previamente generado por Servicio". | E4 · Req. 1; Alcance |
| TRA-16 | **Estrategia de persistencia políglota:** "El Servicio de Logística deberá utilizar una **base de datos documental**, mientras que los servicios restantes deberán ser persistidos en una **base de datos relacional**." | E4 · Req. 2; Alcance |
| TRA-17 | "**Cada servicio debe tener persistencia en un esquema relacional propio**, exceptuando el Servicio de Logística que **debe tener un esquema no relacional**. Para el caso de la persistencia relacional, **se puede compartir un mismo motor** a fines de simplicidad." | E4 · Consideraciones para Persistencia |
| TRA-18 | "Para la persistencia relacional **se deberá utilizar un ORM**, mientras que para la persistencia documental **se deberá utilizar un ODM**." | E4 · Consideraciones para Persistencia |
| TRA-19 | "**Se deberán contemplar estrategias de desnormalización** cuando resulte necesario para optimizar consultas de lectura." | E4 · Req. 3 |

## 5. Despliegue, observabilidad, seguridad y control (E6)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-20 | "Se deberá **desplegar el sistema en la nube** para que pueda ser **accedido por el público general**." | E6 · Req. 1 |
| TRA-21 | "Se deberán implementar **soluciones de observabilidad** que permitan **recolectar, visualizar y analizar métricas, trazas y logs** del sistema, con el objetivo de obtener una visión integral y en tiempo real del estado y comportamiento de los servicios." | E6 · Req. 2 |
| TRA-22 | "Se deberá incorporar **herramientas de monitoreo proactivo** que supervisen **la salud de los servicios** y permitan configurar **políticas de autorestart ante fallos**." | E6 · Req. 3 |
| TRA-23 | "Se deberá implementar un **sistema de limitación de solicitudes (Rate Limiting)** que regule el tráfico entrante, protegiendo los recursos del sistema frente a abusos o sobrecarga." | E6 · Req. 4 |
| TRA-24 | "Se deberá implementar" **una de dos**: (a) **Opción 1:** "el protocolo **gRPC** como reemplazo de HTTP para las comunicaciones entre servicios que requieren actualizaciones en tiempo real"; (b) **Opción 2:** "una interfaz **GraphQL** en el Servicio de Donaciones o en el Servicio de Logística, con el objetivo de dar soporte a filtros dinámicos y selección de campos específicos, proporcionando flexibilidad y eficiencia en las consultas". ("gRPC" y "GraphQL" enlazan a grpc.io y graphql.org.) Ver DON-83 y LOG-43. | E6 · Req. 5 |
| TRA-25 | **Bonus:** "teniendo en cuenta la arquitectura actual, **ajustar los servicios actuales para que se puedan incorporar a una Arquitectura de Microservicios**, puedan **registrarse a un Service Registry** y sean **consumidos a través de un API Gateway**." | E6 · Req. 6 |
| TRA-26 | **Bonus:** "implementar el patrón **Transactional Outbox** para asegurar la persistencia confiable de los **eventos de notificación** que se generen inmediatamente luego de una operación de escritura transaccional en el sistema." (Enlaza a microservices.io.) Ver NOT-22. | E6 · Req. 7 |
| TRA-27 | Alcance de la E6: "Sistema desplegado en la nube." "Herramientas de observabilidad, monitoreo, seguridad y control." "**Nuevas estrategias de diseño de APIs Web.**" "**Nociones de Microservicios.**" | E6 · Alcance |

## 6. Entregables por entrega (textuales)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| TRA-28 | **E1:** (1) "**Modelo del Dominio:** diagrama de clases inicial que contemple las funcionalidades requeridas. Se solicita realizar un diagrama de clases por servicio." (2) "**Diagramas de Arquitectura:** diagrama de despliegue, componentes y/o cualquier otro tipo de diagrama que refleje la arquitectura física y lógica de la entrega actual." (3) "**Justificaciones de Diseño Iniciales.**" (4) "**Diagrama General de Casos de Uso.**" (5) "**Bocetos de interfaz de usuario** que cumplan con los requerimientos detallados (se sugiere la utilización de IA)." (6) "**Implementación** de los requerimientos." | E1 · Entregables |
| TRA-29 | **E2:** (1) "**Modelo del Dominio:** diagrama de clases que contemple las funcionalidades requeridas." (2) "**Diagrama de despliegue y componentes.**" (3) "**Justificaciones de Diseño:** Documento y Diagramas Complementarios que considere el equipo." (4) "**Implementación** de requerimientos de la entrega actual." (5) "**Implementación** del flujo automatizado de publicación y difusión de insignias." | E2 · Entregables |
| TRA-30 | **E3:** (1) "**Modelo del Dominio:** diagrama de clases por servicio que contemple las funcionalidades requeridas." (2) "**Justificaciones de Diseño:** Documento y Diagramas Complementarios." (3) "**Implementación** de los requerimientos de esta entrega." (4) "**Diagrama de despliegue** actualizado (incluir integraciones concretas entre los servicios)." | E3 · Entregables |
| TRA-31 | **E4:** (1) "**Modelo del Dominio:** actualización del modelo de Diagrama de Clases con las funcionalidades previstas en esta entrega." (2) "**Justificaciones de Diseño:** Documento y Diagramas Complementarios." (3) "**Modelo de datos:** Diagrama de entidad-relación físico por Servicio." (4) "**Justificaciones y Consideraciones de Diseño Relacional.**" (5) "**Implementación** en código de los requerimientos de la presente entrega." (6) "**Maquetado** e implementación en HTML de las interfaces de usuario requeridas, considerando la navegabilidad entre interfaces y aplicando estilos." | E4 · Entregables |
| TRA-32 | **E5:** (1) "**Implementación** de un cliente liviano desacoplado, renderizando las vistas generadas." (2) "**Bonus** - **Implementación** de un **SSO** con soporte de Social-Login." | E5 · Entregables |
| TRA-33 | **E6:** (1) "**Diagrama de Despliegue** de la solución actual." (2) "**Implementación** de Herramientas de Observabilidad, Monitoreo, Seguridad y Control." (3) "**Implementación de un Web Service utilizando gRPC o GraphQL.**" (4) "**Propuesta en diagrama de despliegue** e implementación de la Arquitectura de Microservicios." | E6 · Entregables |

## 7. Preguntas de discusión

Cada entrega incluye una "Pregunta de discusión".

| ID | Pregunta | Origen |
|---|---|---|
| TRA-34 | ¿Un modelo de dominio rico es una inversión necesaria para capturar la complejidad del negocio o una sobreingeniería innecesaria frente a un modelo anémico más simple? | E1 · Pregunta de discusión |
| TRA-35 | ¿Procesar las asignaciones de donaciones en tiempo real mejora realmente el sistema o introduce complejidad y problemas de escalabilidad que justifican un enfoque batch asincrónico? | E2 · Pregunta de discusión |
| TRA-36 | ¿La precisión y confiabilidad de dispositivos GPS dedicados justifican su costo frente a la flexibilidad y menor inversión de una app móvil para el seguimiento de camiones? | E3 · Pregunta de discusión |
| TRA-37 | ¿El uso de una base de datos NoSQL en el Servicio de Logística es una decisión técnica acertada por la naturaleza de los datos, o una elección innecesaria frente a la robustez de un modelo relacional? | E4 · Pregunta de discusión |
| TRA-38 | ¿Adoptar SSR responde a una necesidad real del sistema o limita la experiencia de usuario frente a la flexibilidad de una SPA moderna? | E5 · Pregunta de discusión |
| TRA-39 | ¿Priorizar eficiencia y tipado fuerte con gRPC es más adecuado que la flexibilidad en consultas que ofrece GraphQL, o depende estrictamente del contexto del sistema? | E6 · Pregunta de discusión |

## 8. Enlaces del enunciado

| ID | Qué trae el enunciado | Origen |
|---|---|---|
| TRA-40 | **Anexo - Links de interés:** Modelado UML (Diagrama de Casos de Uso, Diagrama de Clases, Diagrama de Componentes, Diagrama de Despliegue, StarUML); Metodología de Trabajo (**Git Flow**); Diseño y Maquetado Web (Diseño y Maquetado Web - Parte I y Parte II, Seminario UX/UI, Heurísticas de Nielsen, Laws of UX, Web Content Accessibility Guidelines, que enlaza a WCAG 2.1); Leyes (**Ley de Accesibilidad en las Páginas Web** y **Ley de Protección de los Datos Personales**). *(Inferencia del relevamiento, según las URLs: leyes 26.653 y 25.326.)*. | Anexo |
| TRA-50 | **Enlaces dentro del texto:** Fig. 1, diagrama de despliegue inicial (Drive); archivo de prueba CSV de 20.000 filas (Drive); Fig. 2, diagrama de estados de una donación (Drive); Distancia de Levenshtein (Wikipedia); CRUD (MDN); servicio externo de planificación de rutas (carpeta de Drive); Material Design y Human Interface Guidelines; gRPC (grpc.io), GraphQL (graphql.org) y Transactional Outbox (microservices.io). | Gral · Fig. 1; E1 · Importación por CSV; E2 · Fig. 2; Asignación; notas al pie 2 y 5; E3 · Req. de implementación 1; E4 · Consideraciones para el Maquetado; E6 · Req. 5 y 7 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **Los títulos de las entregas no coinciden.** E1: la tabla dice "Arquitectura y Modelado en Objetos - Parte I y Diseño de la Interfaz de Usuario"; el encabezado, "…- Parte I". E4: la tabla dice "Persistencia y Maquetado de Interfaz de Usuario"; el encabezado, "Persistencia y Diseño y Maquetado de Interfaz de Usuario". Ver la Observación 6 de Front.
2. **Una base o varias.** La Fig. 1 dice "**se tendrá** una única base de datos relacional, con un esquema por servicio", con los cuatro servicios del dominio contra MySQL 8; la E4 dice que "**se puede** compartir un mismo motor" y que Logística es documental. ¿Es obligatorio un único motor relacional o se admite uno por servicio? ¿MySQL 8 es una exigencia o un ejemplo? Además, los entregables de la E4 ("Diagrama de entidad-relación físico por Servicio", "Justificaciones y Consideraciones de Diseño Relacional") no contemplan a Logística. Ver la Observación 7 de Logística.
3. **"Aplicación multimódulo."** La E1 pide "una aplicación multimódulo"; la arquitectura habla de servicios en servidores distintos; la E5 pide "un nuevo proyecto independiente" para el front; la E6 pide "ajustar los servicios actuales para que se puedan incorporar a una Arquitectura de Microservicios". ¿"Multimódulo" es un repositorio con un módulo por servicio, cada uno desplegable por separado, o un único desplegable? ¿El front de la E5 queda fuera del multimódulo?
4. **gRPC "entre servicios" en tiempo real.** El único flujo en tiempo real del enunciado (el monitoreo) va del dispositivo externo (GPS o app del conductor) a Logística y de Logística al front; entre servicios de dominio el enunciado no nombra ninguno. ¿El front cuenta como "servicio" a estos efectos? ¿A qué comunicación aplicaría la opción 1?
5. **Seguridad y control.** La E6 se llama "Despliegue, Observabilidad y Seguridad", su alcance incluye "seguridad y control" y su entregable 2, "Seguridad y Control"; pero el único requerimiento de seguridad explícito es el rate limiting, que "regule el tráfico entrante" sin decir dónde. En la Fig. 1, solo el tramo navegador → front es HTTPS; el front llama a los servicios por "HTTP - API REST". ¿Qué se espera además del rate limiting (cifrado o autorización entre servicios)? ¿El rate limiting va en el front, en cada servicio o en el API Gateway del bonus? La autenticación está en la E5.
6. **El Servicio de Autenticación en la Fig. 1** no se conecta a la base de datos; el enunciado no dice cómo persiste.
7. **¿Notificaciones es un "servicio de dominio"?** La Fig. 1 lo ubica en el agrupamiento "Dominio" (TRA-02); la E3 lo distingue: "entre servicios de dominio podrá resolverse mediante comunicación sincrónica" y "la integración entre los servicios de dominio y el Servicio de Notificaciones deberá realizarse de forma asincrónica"; la E5 habla de "servicios de aplicación (donde reside la lógica de negocio)". Si Notificaciones fuera de dominio, TRA-11 y TRA-13 se contradirían.
8. **¿Quién orquesta?** La Fig. 1 llama al agrupamiento del front "FrontEnd y Orquestación"; la E3 pide "la integración entre todos los servicios para… orquestar los casos de uso"; la E5 dice que el cliente "será desacoplado de la lógica de negocio". ¿Orquesta el front o los servicios entre sí?
9. **Microservicios: ¿bonus o entregable?** El req. 6 dice "Bonus - … Arquitectura de Microservicios… Service Registry… API Gateway"; el entregable 4 de la E6 dice "Propuesta en diagrama de despliegue e implementación de la Arquitectura de Microservicios", sin "Bonus". ¿La propuesta y el diagrama son obligatorios y solo la implementación es bonus?
10. **Entregables de la E5.** La E5 dice "Se deberá incorporar un servicio de Autenticación" y lo incluye en su alcance, pero sus entregables son solo el cliente liviano y el bonus de SSO: no figuran el servicio de Autenticación, ni diagramas, ni justificaciones. ¿Se entregan en la E5?
11. **Alcance del anexo.** "Metodología de Trabajo: Git Flow" y la sección "Leyes" aparecen como "Links de interés". ¿Git Flow es la metodología exigida para el repositorio? ¿El cumplimiento de las leyes de accesibilidad y de protección de datos es exigible, más allá del WCAG AA de la E4?

---

**FIN — Requerimientos del TPA — Transversal**
