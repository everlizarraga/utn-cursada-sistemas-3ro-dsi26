# DonaTrack — TP Anual 2026 — Entrega 3: Arquitectura y Modelado en Objetos - Parte III

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega3": cubre las páginas 17 a 19**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` … `entrega3` (este) … `entrega6` · `anexo-links`.

**Notas de conversión:**

1. En esta entrega el original invierte el orden habitual de las secciones: "Alcance" aparece antes de "Unidades del Programa Vinculadas" (y tanto "Alcance" como "Entregables" figuran en cursiva). Se transcribe tal cual.
2. El enlace externo al servicio externo de planificación de rutas (carpeta de Drive) se conserva inline. Subtítulos sin estilo de heading promovidos a headings Markdown.

---

## ENTREGA 3: Arquitectura y Modelado en Objetos - Parte III

### Objetivos de la entrega

- Diseñar e implementar, de manera incremental, las nuevas funcionalidades.
- Exponer un servicio a través de un protocolo de red.
- Incorporar flujos de trabajo asincrónicos.

### *Alcance*

- Servicio de Logística - Entrega y planificación de rutas.
- Servicio de Logística - Monitoreo de camiones en tiempo real.
- Exposición REST de los servicios.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño.
- Unidad 3: Diseño con Objetos.
- Unidad 6: Diseño de Arquitectura.
- Unidad 7: Integración de Sistemas.
- Unidad 8: Validación del Diseño.

### Dominio

#### Servicio de Logística - Entrega y planificación de rutas

Para realizar las entregas, la organización cuenta con una flota de camiones. De cada uno se conoce la patente, la capacidad en volumen (m³), la altura (m) y la capacidad de carga (kg). Todos los camiones pueden transportar cualquier tipo de bien y parten siempre desde el depósito para realizar las entregas del día.

La plataforma contará con la integración de un componente externo encargado de generar las rutas de reparto del día siguiente para la flota. Este componente recibirá, por ejecución, un conjunto de donaciones en estado *Asignación Realizada* junto con la información de los camiones disponibles. Devolverá, por cada camión, una lista ordenada de destinos (direcciones de las entidades beneficiarias) con las entregas que debe realizar en cada una. Al completar la planificación, las rutas asignadas quedan disponibles para los choferes en su aplicación.

#### Servicio de Logística - Trazabilidad de las entregas de las donaciones

Antes de iniciar el recorrido, el chofer deberá indicar en el sistema que dará por inicio su ruta. Automáticamente, las entregas asignadas pasarán al estado **"En traslado"**. Cuando el camión entregue la donación en la sede de la entidad beneficiaria, esta deberá confirmar la recepción en el sistema. La entrega pasará al estado **"Entregada"** y quedará registrado qué camión realizó la entrega. Luego, la entidad deberá cargar fotos de la donación recibida en la plataforma.

Si la entidad informa que no recibió la entrega en el día correspondiente, la misma se marcará como **"No recibida"**. El caso será revisado por las personas administradoras. Si la donación regresa al depósito, la entrega volverá al estado **"Pendiente"**.

#### Servicio de Logística - Monitoreo de camiones en tiempo real

Para permitir el seguimiento en tiempo real de las entregas por todos los interesados, el sistema deberá mostrar en un *dashboard* administrativo la posición actual de los camiones y su avance sobre la ruta asignada en tiempo real. El equipo encargado de los dispositivos y herramientas de campo ha propuesto **dos alternativas** para obtener la posición del camión en tiempo real:

1. **Dispositivo GPS configurable instalado en el camión**, que enviará periódicamente la ubicación y velocidad.
2. **Aplicación móvil utilizada por el conductor**, que reportará la geolocalización mientras la ruta esté activa.

Ambas opciones permiten cumplir con el objetivo funcional de monitoreo en tiempo real. Se deberá **elegir una de las dos alternativas** y continuar el desarrollo en función de la decisión adoptada, definiendo el contrato de integración correspondiente.

La configuración de los dispositivos físicos o de la aplicación móvil será responsabilidad del equipo externo. La plataforma deberá recibir, validar y procesar la información enviada para reflejar correctamente el estado del recorrido en el dashboard.

#### Eventos - Parte II

Para esta entrega, se requiere notificar en los siguientes casos:

- **Inicio de ruta:** se notificará a todas las entidades beneficiarias y a los donantes cuyas entregas formen parte de la ruta iniciada por el chofer. La notificación deberá incluir un enlace al mapa interactivo, permitiendo el seguimiento de la entrega en tiempo real.
- **Entrega realizada con éxito:** cuando la entidad beneficiaria confirme la recepción satisfactoria de la donación, se notificará tanto a la entidad como al donante correspondiente. La notificación deberá incluir un comprobante de entrega, indicando fecha, hora y camión responsable.
- **Entrega no satisfactoria:** en caso de que la entrega no pueda concretarse por cualquier motivo (por ejemplo: vencimiento de los bienes previo a la entrega, imposibilidad de recepción por parte de la entidad, incidentes logísticos, etc.), se notificará a la entidad beneficiaria, a la persona donante y a personas administradoras del sistema. Si la entrega pudiera ser replanificada, se dejará constancia del estado correspondiente en el sistema y podrá generarse una nueva asignación de ruta para la donación en cuestión.

#### Exposición REST de los servicios - Parte II

Se deberán exponer las siguientes operaciones en una *API REST*:

**Servicio de Logística:**

- Gestión de flota de camiones.
- Operaciones CRUD sobre las rutas y entregas.

#### Integración entre Servicios

Se deberá garantizar la integración entre todos los servicios para obtener información relevante y orquestar los casos de uso del sistema. La interacción entre servicios de dominio podrá resolverse mediante comunicación sincrónica (API), y la definición de la direccionalidad de las interacciones (por ejemplo, entre el servicio de Donaciones y Logística) quedará sujeta a discusión de cada equipo, priorizando bajo acoplamiento y trazabilidad de las operaciones.

En particular, la integración entre los servicios de dominio y el Servicio de Notificaciones deberá realizarse de forma asincrónica, a través de una cola de mensajes, a fin de no afectar la disponibilidad del sistema ante picos de carga o fallas transitorias.

### Requerimientos detallados

*Requerimientos de dominio:*

1. El sistema debe permitir la realización de operaciones a través de los *endpoints* solicitados, mediante el desarrollo de una API REST.
2. El sistema debe, en horarios de baja carga, generar los planes de rutas para los camiones durante la siguiente jornada operativa, integrándose con el componente externo provisto.
3. El sistema debe permitir a los choferes de los camiones informar del comienzo de su ruta.
4. El sistema debe mostrar en tiempo real tanto a la persona donante como a la entidad beneficiaria de la donación la localización de los camiones para poder estar al tanto de su llegada.
5. El sistema debe gestionar la recepción de la entrega por parte de las entidades beneficiarias en todos los casos.

*Requerimientos de implementación:*

1. Para que la integración con el [servicio externo de planificación de rutas](https://drive.google.com/drive/folders/1IRIshvQOl2eIC5clu--9jbPl4lZ2FYcJ) funcione, el sistema deberá exponer una **URL de callback** donde el componente externo podrá notificar el resultado de la planificación. La llamada de retorno permitirá que la plataforma registre las rutas generadas y actualice el estado de las entregas que hayan sido efectivamente asignadas.
2. El sistema deberá realizar las solicitudes al proveedor en lotes puesto que, por restricciones del proveedor, cada ejecución procesa como máximo 100 donaciones a entregar.
3. Es posible que el planificador no pueda asignar todas las donaciones en una única ruta. En ese caso, devolverá las donaciones sin asignar en un campo aparte, y será responsabilidad de nuestro sistema volver a planificarlas.

### *Entregables*

1. **Modelo del Dominio**: diagrama de clases por servicio que contemple las funcionalidades requeridas.
2. **Justificaciones de Diseño**: Documento y Diagramas Complementarios.
3. **Implementación** de los requerimientos de esta entrega.
4. **Diagrama de despliegue** actualizado (incluir integraciones concretas entre los servicios).

### Pregunta de discusión

1. ¿La precisión y confiabilidad de dispositivos GPS dedicados justifican su costo frente a la flexibilidad y menor inversión de una app móvil para el seguimiento de camiones?

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 3**
