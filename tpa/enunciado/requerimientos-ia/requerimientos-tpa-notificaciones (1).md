# Requerimientos del TPA — Servicio de Notificaciones

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | **Servicio de Notificaciones** |
| Qué hace (según el enunciado) | Permite el envío de notificaciones por distintos medios ante cambios de estado de las donaciones, asignaciones, entregas de donaciones realizadas y recompensas desbloqueadas |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Nuestro sistema; Fig. 1; UI/UX 8, 13), E1 (primera iteración, simulada), E2 (integración concreta con los medios y eventos Parte I), E3 (eventos Parte II y cola de mensajes), E4 (persistencia), E5 (el front consume las APIs; tokens de Autenticación), E6 (bonus Transactional Outbox y lo transversal: despliegue, observabilidad, rate limiting) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

Cada evento figura acá (el envío) y en el módulo que lo produce (Donaciones, Logística o Incentivos). Lo común a todos los servicios está en `requerimientos-tpa-transversal.md`. Las "notificaciones no intrusivas" (toasts, modals, banners) de la E4 son del front (`requerimientos-tpa-front.md`), no de este servicio.

---

## 1. El componente notificador

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-01 | Exponer un **componente notificador** que, dado **un destinatario, un mensaje y un medio de notificación** (correo electrónico, SMS y WhatsApp), pueda realizar el envío. | E1 · Alcance; Servicio de Notificaciones |
| NOT-02 | En la E1, **simular la llamada a los servicios externos** y **marcar las notificaciones como completadas**. En próximas iteraciones se hace la integración real. | E1 · Alcance; Servicio de Notificaciones |
| NOT-03 | El sistema deberá permitir el **envío de notificaciones en forma simulada a través de distintos medios**. | E1 · Req. de dominio 5 |
| NOT-04 | Desde la E2, se solicita que se **envíen notificaciones reales** a las personas usuarias involucradas, **a través de correo electrónico, SMS y/o WhatsApp**, basándose en la simulación de la entrega anterior. | E2 · Alcance; Eventos (Parte I) |
| NOT-05 | La persona humana donante puede elegir **cuál de sus medios de contacto es el predeterminado** para recibir notificaciones (correo obligatorio; teléfono y/o WhatsApp opcionales). Ver DON-04. *(Inferencia del relevamiento: el envío tiene que respetar ese medio.)* | E1 · Donantes |
| NOT-06 | En la Fig. 1 (orientativa), el **Servicio de Notificaciones** es uno de los cuatro servicios del "Dominio", en su propio servidor, y el **App Frontend lo llama por HTTP - API REST**. La misma página aclara que "en el actual diagrama de despliegue se omite la integración entre servicios" (por eso la cola de NOT-21 no figura). | Gral · Fig. 1; Nuestro sistema |

## 2. Eventos — Parte I (E2)

Entre paréntesis, el servicio que el enunciado indica para cada caso.

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-07 | "El sistema **deberá enviar notificaciones a personas donantes y entidades beneficiarias cuando ocurra un evento considerado relevante**." | E2 · Eventos (Parte I) |
| NOT-08 | "**Cada servicio que produzca dichos eventos deberá integrarse con el Servicio de Notificaciones** para emitir el mensaje correspondiente." | E2 · Eventos (Parte I) |
| NOT-09 | A una **persona donante, cuando no registra interacción con la plataforma durante más de 20 días**, para incentivarla a realizar una nueva donación. (Servicio de Donaciones) | E2 · Eventos (Parte I); E2 · Req. 2 |
| NOT-10 | A una **entidad beneficiaria, cuando se le asigna una donación** en base a sus necesidades recurrentes o extraordinarias. (Servicio de Donaciones) | E2 · Eventos (Parte I); E2 · Req. 2 |
| NOT-11 | A una **persona donante, cuando una donación que realizó acaba de ser asignada** a una entidad beneficiaria. (El enunciado dice "Servicio de Donantes") | E2 · Eventos (Parte I) |
| NOT-12 | A una **persona donante, cuando cumplió una misión**. (Servicio de Incentivos) | E2 · Eventos (Parte I); E2 · Req. 2 |
| NOT-13 | A una **persona donante, cuando cambió de categoría**. (Servicio de Incentivos) | E2 · Eventos (Parte I) |
| NOT-14 | El sistema debe garantizar el **envío de notificaciones por distintos medios** "ante registro de inactividad por parte de una persona donante, asignación de donaciones a la entidad beneficiaria y a la persona donante al cumplir una misión". | E2 · Req. 2 |

## 3. Eventos — Parte II (E3)

*(Inferencia del relevamiento: los produce Logística; a diferencia de la E2, la E3 no indica qué servicio los emite. Ver LOG-31 a LOG-33.)*

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-15 | **Inicio de ruta:** se notificará a **todas las entidades beneficiarias y a los donantes cuyas entregas forman parte de la ruta** iniciada por el chofer. La notificación **deberá incluir un enlace al mapa interactivo** para seguir la entrega en tiempo real. | E3 · Eventos - Parte II |
| NOT-16 | **Entrega realizada con éxito:** cuando la entidad confirma la recepción satisfactoria, se notificará **a la entidad y al donante**. La notificación **deberá incluir un comprobante de entrega, indicando fecha, hora y camión responsable**. | E3 · Eventos - Parte II; Gral · UI/UX 8, 13 |
| NOT-17 | **Entrega no satisfactoria** (por cualquier motivo: vencimiento de los bienes antes de la entrega, imposibilidad de recepción por parte de la entidad, incidentes logísticos, etc.): se notificará **a la entidad beneficiaria, a la persona donante y a personas administradoras del sistema**. | E3 · Eventos - Parte II |

## 4. Lo que los usuarios tienen que recibir (UI/UX)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-18 | La **persona donante** debe recibir notificaciones **cuando una donación suya es asignada, cuando cumplió una misión, cuando sube de categoría o cuando la entidad beneficiaria asignada recibe la donación**. | Gral · UI/UX 8 |
| NOT-19 | La **entidad beneficiaria** debe recibir notificaciones en base a **la asignación de donaciones y la confirmación de recepción de entrega**. | Gral · UI/UX 13 |
| NOT-20 | Descripción general: envío por distintos medios ante **cambios de estado de las donaciones, asignaciones, entregas de donaciones realizadas y recompensas desbloqueadas**. | Gral · Nuestro sistema |

## 5. Integración y confiabilidad

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-21 | La integración entre los **servicios de dominio y el Servicio de Notificaciones** deberá realizarse **de forma asincrónica, a través de una cola de mensajes**, para no afectar la disponibilidad del sistema ante picos de carga o fallas transitorias. | E3 · Integración entre Servicios |
| NOT-22 | **Bonus E6:** implementar el patrón **Transactional Outbox** para asegurar la **persistencia confiable de los eventos de notificación** que se generan inmediatamente después de una operación de escritura transaccional. *(Inferencia del relevamiento: el outbox vive en el servicio que hace la escritura y produce el evento; el enunciado no dice en cuál ni en qué flujo.)* | E6 · Req. 7 |

## 6. Persistencia

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| NOT-23 | Persistir las entidades del modelo del servicio en una **base de datos relacional**, en un **esquema propio**, usando un **ORM** (se puede compartir el motor). La Fig. 1 (orientativa) muestra **MySQL 8**, con una única base relacional y un esquema por servicio. | E4 · Req. 1 y 2; Consideraciones para Persistencia; Gral · Fig. 1 |
| NOT-24 | Contemplar **estrategias de desnormalización** cuando haga falta para optimizar lecturas. | E4 · Req. 3 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **"Servicio de Donantes" (NOT-11).** No hay un servicio con ese nombre. ¿Es el Servicio de Donaciones, cuyo nombre completo en la Fig. 1 ("Servicio de Gestión de Donantes, Donaciones y Entidades Beneficiarias") incluye "Donantes", como sugieren los dos eventos anteriores de la lista?
2. **Correos que no figuran como eventos.** El correo de bienvenida (E1, Registro de personas donantes) y el envío de credenciales a los importados por CSV (E1, Importación; el enunciado no dice por qué medio) no aparecen en la lista de eventos, y no se dice si pasan por el componente notificador de la misma E1. Ver DON-08, DON-15 y la Observación 5 de Donaciones.
3. **"Sube de categoría" vs. "cambió de categoría".** La UI/UX 8 dice "sube"; la E2, "haya cambiado". El enunciado no dice si se puede bajar de categoría. Ver la Observación 10 de Incentivos.
4. **Lectura del Req. 2 de la E2 (NOT-14).** ¿"a la entidad beneficiaria y a la persona donante" son los dos destinatarios de la asignación (eso cubriría NOT-11), o "a la persona donante" va con "al cumplir una misión"? Con cualquiera de las dos lecturas, el Req. 2 nombra menos casos que la lista de cinco: falta el cambio de categoría.
5. **¿Qué dispara "Entrega no satisfactoria"?** ¿El estado "Entrega fallida" (E2), "No recibida" (E3, la informa la entidad), el vencimiento antes de la entrega, o todos? ¿Quién lo registra? Ver la Observación 1 (c) y (d) de Logística.
6. **Medio y destinatario.**
   - El medio predeterminado solo se define para la persona donante.
   - Las personas administradoras reciben la notificación de entrega no satisfactoria, pero el enunciado no da ningún dato de contacto de ellas. Tampoco dice si son todas o algunas ("a personas administradoras").
   - De la entidad se conocen "teléfono y correos de las personas representantes designadas": son varios correos y no hay WhatsApp. ¿A qué representante se le envía?
   - El donante declara "teléfono y/o WhatsApp", pero los medios del notificador son correo, SMS y WhatsApp. Que "teléfono" sea SMS es una inferencia.
   - La E2 dice "correo electrónico, SMS y/o WhatsApp": ¿se envía solo por el medio predeterminado o por varios a la vez?
7. **¿Lista cerrada de eventos?** La descripción general habla de "cambios de estado de las donaciones" y "recompensas desbloqueadas"; los eventos de la E2 y la E3 no cubren todos los cambios de estado (por ejemplo, "Lista para entregar" o "Vencida"). ¿Los casos de la E2 y la E3 son la lista cerrada, o se notifica todo cambio de estado? ¿"Recompensas desbloqueadas" incluye obtener una insignia o desbloquear la siguiente misión? Ver la Observación 5 de Incentivos.
8. **API REST de Notificaciones.** La Fig. 1 muestra que el App Frontend llama a Notificaciones por HTTP - API REST, pero ni la E2 ni la E3 listan operaciones de este servicio, y ningún requerimiento de UI/UX pide ver las notificaciones en la web. ¿Qué consume el front de Notificaciones?
9. **Inactividad de más de 20 días (NOT-09).** ¿La notificación es única o se repite mientras dure la inactividad? ¿Qué es "interacción con la plataforma"? Ver la Observación 13 de Donaciones.
10. **¿Cuándo se notifica la asignación (NOT-10, NOT-11)?** ¿Al correr el algoritmo ("si la donación es asignada… quedará en estado 'Asignación realizada'") o cuando la persona administradora confirma el destino final (E2; UI/UX 17)? Ver la Observación 8 de Donaciones.
11. **Contenido de los mensajes.** El "comprobante de entrega" no dice si es un adjunto o texto, ni cómo se identifica el "camión responsable" (¿por patente?). El "enlace al mapa interactivo" lleva a una vista que las UI/UX 9 y 14 ubican para usuarios registrados: no se dice si requiere sesión. Ver la Observación 2 de Logística.

---

**FIN — Requerimientos del TPA — Servicio de Notificaciones**
