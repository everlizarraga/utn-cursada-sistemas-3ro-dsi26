# Requerimientos del TPA — Servicio de Incentivos

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | Servicio de incentivos a donantes y misiones (**Servicio de Incentivos**) |
| Qué hace (según el enunciado) | Integra funcionalidades de analítica para procesar la actividad de donación, calcular el progreso de los donantes y otorgar incentivos simbólicos como insignias y ascensos de categoría |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Fig. 1; UI/UX 7, 8, 19), E2 (el grueso; el alcance lo llama "Primera iteración del Servicio de Analítica de Donantes y Sistema de Recompensas"), E3 (integración entre servicios y cola hacia Notificaciones), E4 (persistencia), E5 (el front consume su API; tokens de Autenticación), E6 (lo transversal: despliegue, observabilidad, rate limiting, Outbox) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

**Numeración:** INC-37 se agregó en la revisión, en la sección que le corresponde; los demás IDs no cambiaron porque los citan otros archivos.

Lo que este servicio tiene que mostrar en pantalla está en `requerimientos-tpa-front.md`. Lo que tiene que notificar, en `requerimientos-tpa-notificaciones.md`. Lo común a todos los servicios, en `requerimientos-tpa-transversal.md`.

---

## 1. Analítica de donantes

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-37 | Descripción general del servicio: "integrará funcionalidades de **analítica para procesar la actividad de donación**, **calcular el progreso de los donantes** y **otorgar incentivos simbólicos como insignias y ascensos de categoría**". | Gral · Nuestro sistema |
| INC-01 | Consolidar y analizar los datos de las donaciones del sistema para **generar métricas de impacto y comportamiento**, y a partir de ellas implementar un sistema de incentivos basado en **misiones y categorías**. | E2 · Analítica de donantes |
| INC-02 | Brindar a las personas donantes **información clara y detallada sobre su participación** e **incentivar el uso sostenido mediante elementos de ludificación** (aplicar dinámicas y elementos de los juegos en contextos no lúdicos, para fomentar mayor participación y motivación de los usuarios y hacer las experiencias más entretenidas). | E2 · Analítica de donantes; nota al pie 3 |
| INC-03 | Deberá poner a disposición de las **personas administradoras información agregada** que permita **evaluar la evolución general del sistema**. | E2 · Analítica de donantes |
| INC-04 | La persona donante, **humana o representante de una persona jurídica**, además de sus datos personales, **podrá observar** en su perfil **sus totales históricos de donaciones, gráficos de evolución por período, comparaciones mensuales y el número total de organizaciones que ayudó** con sus aportes. | E2 · Analítica de donantes |
| INC-05 | También **podrá visualizar su posición en el ranking de donantes activos** e **indicadores de su impacto acumulado** en la plataforma. | E2 · Analítica de donantes |

## 2. Categorías, misiones e insignias

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-06 | Sistema de incentivos asociado al **cumplimiento de misiones**. | E2 · Recompensas |
| INC-07 | Tres **categorías de donante: Colaborador, Sostenedor y Transformador**. La categoría es **visible públicamente junto al nombre de usuario**. | E2 · Recompensas |
| INC-08 | Para **subir de categoría**, las personas donantes **deberán completar una serie de misiones específicas**. | E2 · Recompensas |
| INC-09 | Las misiones se completan **en orden secuencial dentro de cada categoría**: al completar una, **se desbloquea la siguiente**. | E2 · Recompensas |
| INC-10 | **Cada misión completada otorga una insignia**, que **podrá verse en su perfil** si la persona donante **las configura como visibles**. | E2 · Recompensas |
| INC-11 | "Algunos ejemplos de misiones": **Racha** (donar durante X meses consecutivos); **Completitud** (donaciones de X categorías distintas); **Hábil Donador** (donación que supere X cantidad de bienes); **Donaciones Exitosas** (lograr X donaciones recibidas exitosamente por una entidad beneficiaria). | E2 · Recompensas |
| INC-12 | El donante **deberá poder visualizar en todo momento el progreso de su misión actual y la distancia restante** respecto del objetivo. | E2 · Recompensas |
| INC-13 | **Se deberá contemplar** que ciertas misiones, como **Racha**, pueden **perder el progreso acumulado** ante determinadas condiciones (por ejemplo, **si no se realiza ninguna donación durante un mes completo**). | E2 · Recompensas |
| INC-14 | El sistema debe permitir la **gestión de incentivos a donantes**. | E2 · Req. 4 |

## 3. Integración con otros servicios

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-15 | **Integración entre el Servicio de Donaciones y el de Incentivos:** las donaciones impactan en el **cálculo de progreso** y permiten **marcar como completadas las misiones cuya condición depende de la actividad de donación**. Ver DON-73 en `requerimientos-tpa-donaciones.md` (datos que aporta Donaciones). | E2 · Recompensas |
| INC-16 | "En próximas entregas, se solicitará la **integración con el Servicio de Logística**." *(Inferencia del relevamiento: la misión "Donaciones Exitosas" depende de la recepción por la entidad, que la E2 registra como estado "Entregada" de la donación y la E3 como confirmación de la entrega en Logística.)* Ver LOG-37 y la Observación 4. | E2 · Recompensas |
| INC-17 | "Se deberá **garantizar la integración entre todos los servicios** para obtener información relevante y orquestar los casos de uso del sistema." La interacción entre servicios de dominio **"podrá resolverse mediante comunicación sincrónica (API)"**, y la direccionalidad **"quedará sujeta a discusión de cada equipo"**, priorizando bajo acoplamiento y trazabilidad. | E3 · Integración entre Servicios |

## 4. Difusión de insignias (automatización low-code)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-18 | "Para incentivar el crecimiento orgánico de DonaTrack, se incorporará un **mecanismo de automatización que permita publicar y difundir hitos relevantes de los donantes**." **Cada vez que una persona donante obtiene una insignia**, el sistema **activa automáticamente un flujo de procesamiento**. | E2 · Difusión de Insignias y ranking mensual |
| INC-19 | El flujo **recibe un texto descriptivo, genera una imagen asociada a la insignia** y **publica el contenido en una red social, mencionando al usuario** para dar visibilidad al logro. | E2 · Difusión de Insignias y ranking mensual |
| INC-20 | Para esta implementación, se pide la integración con una **herramienta de automatización de flujos "low-code"** (por ejemplo, **n8n**). | E2 · nota al pie 4 |
| INC-21 | El sistema debe incorporar un **mecanismo de automatización para la publicación en redes sociales cuando una persona donante recibe una insignia**. | E2 · Req. 6 |
| INC-22 | **Entregable:** implementación del **flujo automatizado de publicación y difusión de insignias**. | E2 · Entregable 5 |

## 5. Ranking mensual

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-23 | **Al cierre de cada mes, un flujo programado** ejecuta un proceso de **ranking mensual de donantes más activos**. | E2 · Difusión de Insignias y ranking mensual |
| INC-24 | El ranking se calcula **por la cantidad de misiones cumplidas en ese período, sin importar la categoría**. | E2 · Difusión de Insignias y ranking mensual |
| INC-25 | El sistema **persiste el ranking del mes** y **destaca a los tres primeros en una sección visible** de la aplicación. | E2 · Difusión de Insignias y ranking mensual |
| INC-26 | La persona administradora debe poder ver el **ranking mensual de donantes más activos y el historial de rankings anteriores**. | Gral · UI/UX 19 |

## 6. Eventos que salen de este servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-27 | Notificar a una persona donante **cuando cumplió una misión** (Servicio de Incentivos). | E2 · Eventos (Parte I); E2 · Req. 2; Gral · UI/UX 8 |
| INC-28 | Notificar a una persona donante **cuando cambió de categoría** (Servicio de Incentivos). La UI/UX 8 dice "cuando sube de categoría". | E2 · Eventos (Parte I); Gral · UI/UX 8 |
| INC-29 | La integración con el Servicio de Notificaciones **deberá realizarse de forma asincrónica, a través de una cola de mensajes**. | E3 · Integración entre Servicios |

## 7. API REST del servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-30 | El sistema debe permitir la realización de operaciones a través de los endpoints solicitados, mediante una **API REST**. | E2 · Req. 5; Exposición REST - Parte I |
| INC-31 | Obtención de **métricas de actividad de una persona donante (período actual y acumulado)**. | E2 · Exposición REST - Parte I |
| INC-32 | Obtención de **las misiones completadas** por una persona donante. | E2 · Exposición REST - Parte I |
| INC-33 | Obtención de **las insignias** de una persona donante. | E2 · Exposición REST - Parte I |
| INC-34 | *(Inferencia del relevamiento: asignación hecha por el relevamiento, no por el enunciado.)* **Consultas que el front necesita de este servicio** (detalle en `requerimientos-tpa-front.md`): la **persona humana** donante accede a una **sección de Incentivos** para consultar **misiones a realizar e insignias obtenidas** (UI/UX 7). En la Fig. 1 el front llama a este servicio por **HTTP - API REST**. Las demás consultas ya están en INC-03 a INC-05, INC-07, INC-10, INC-12, INC-25 e INC-26. | Gral · UI/UX 7; Fig. 1 |

## 8. Persistencia

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| INC-35 | Persistir las entidades del modelo del servicio en una **base de datos relacional**, en un **esquema propio**, usando un **ORM** (se puede compartir el motor). La Fig. 1 (orientativa) muestra **MySQL 8**, con una única base relacional y un esquema por servicio. | E4 · Req. 1 y 2; Consideraciones para Persistencia; Gral · Fig. 1 |
| INC-36 | Contemplar **estrategias de desnormalización** cuando haga falta para optimizar lecturas. | E4 · Req. 3 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **¿Quién tiene incentivos?** La E2 dice que el perfil con métricas es de la persona donante "ya sea humana o representante de una persona jurídica"; la UI/UX 7 pide la sección de Incentivos (misiones e insignias) solo para **la persona humana donante**. ¿Las métricas y la posición en el ranking son de cada representante o de la persona jurídica? ¿Las jurídicas tienen categoría, misiones y lugar en el ranking mensual?
2. **Dos rankings distintos.** El de INC-05 ("ranking de donantes activos", en el perfil) y el ranking mensual de INC-23 (por misiones cumplidas en el mes). El enunciado no dice con qué criterio se arma el primero.
3. **Misiones.** Los valores de las misiones (los "X") no los fija el enunciado, ni cuántas misiones tiene cada categoría. ¿Hay que implementar exactamente los cuatro ejemplos o son ilustrativos ("Algunos ejemplos")? ¿Las misiones y los X los gestiona la persona administradora (el Req. 4 habla de "gestión de incentivos") o se fijan en el diseño?
4. **Integración con Logística.** La E2 la anuncia sin detalle, y la E3 solo exige en general "la integración entre todos los servicios". ¿Incentivos toma la recepción exitosa del estado "Entregada" de la donación (Donaciones, E2) o de la confirmación de la entrega (Logística, E3)? ¿La recepción cuenta como "actividad de donación", que es lo que cubre la integración con Donaciones?
5. **"Recompensas desbloqueadas".** La parte general dice que Notificaciones avisa ante "recompensas desbloqueadas"; los eventos de la E2 son "cumplió una misión" y "cambió de categoría". ¿Es lo mismo, o incluye también obtener una insignia o desbloquear la siguiente misión?
6. **¿Qué es "una donación" para las misiones?** Una sola carga se segmenta en varias donaciones (una por subcategoría), y la cantidad se mide en unidades distintas (kg, unidades…). Para Racha, Hábil Donador y Donaciones Exitosas, ¿cuenta la carga completa o cada donación segmentada? ¿Cómo se suma "cantidad de bienes" con unidades distintas?
7. **Publicación en redes.** No se dice en qué red social se publica ni cómo se "menciona al usuario" si el sistema no guarda su cuenta (no está entre los datos del donante). Tampoco si se publica una insignia que la persona configuró como no visible. El anexo enlaza la Ley de Protección de los Datos Personales.
8. **¿El ranking mensual también va en la herramienta low-code?** La nota 4 (n8n) está en el párrafo de las insignias; el ranking es "un flujo programado" en la misma sección. ¿Se hace en n8n o como tarea programada del servicio?
9. **La API de la E2 no cubre todo lo que el front muestra.** Las tres operaciones de la E2 son métricas, misiones completadas e insignias; el front pide además "misiones a realizar" (UI/UX 7), el ranking mensual y su historial (UI/UX 19), el progreso, la categoría, el top 3 y la información agregada (E2). ¿Las operaciones de la E2 son un mínimo? ¿"Misiones a realizar" incluye las todavía bloqueadas?
10. **Orden de las categorías.** El enunciado lista Colaborador, Sostenedor y Transformador y habla de "ascensos de categoría", pero no dice en cuál arranca una persona donante ni qué pasa al completar Transformador. Tampoco si se puede bajar (por ejemplo, al perder la Racha); la E2 dice "cambiado de categoría" y la UI/UX 8, "sube". Ver la Observación 3 de `requerimientos-tpa-notificaciones.md`.
11. **Progreso de misiones secuenciales.** ¿La actividad anterior al desbloqueo de una misión cuenta para su progreso, o solo desde que se desbloquea? ¿"Un mes completo" es un mes calendario o 30 días corridos?

---

**FIN — Requerimientos del TPA — Servicio de Incentivos**
