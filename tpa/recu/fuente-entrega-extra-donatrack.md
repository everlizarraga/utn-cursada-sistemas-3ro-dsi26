# Entrega Extra – DonaTrack

> Conversión fiel a Markdown de Reentrega_Diseño.pdf (3 páginas).

> **Notas de conversión**
> - El archivo se recibió con el nombre `Reentrega_Dise_o.pdf` (la "ñ" llegó reemplazada por "_"); en el encabezado se restituyó como `Reentrega_Diseño.pdf`. El título interno del PDF es "Entrega Extra – DonaTrack", autor "Cátedra DDSI".
> - El encabezado de página ("UTN.BA – Diseño de Sistemas de Información" / "TP Anual 2026 – Entrega Extra") y el pie ("Página N de 3") se repiten en las 3 páginas; se transcriben una sola vez, al inicio. El párrafo cortado entre las páginas 1 y 2 se unió.
> - El documento no contiene imágenes, diagramas ni hipervínculos (verificado en las anotaciones del PDF).

---

*UTN.BA – Diseño de Sistemas de Información · TP Anual 2026 – Entrega Extra*

Cátedra de Diseño de Sistemas de Información

*Consistencia, Resiliencia y Arquitectura de Despliegue*

## Objetivo

Extender el diseño y la implementación de **DonaTrack** para garantizar la confiabilidad en la emisión de eventos, la tolerancia a fallos ante degradación de dependencias sincrónicas y la correcta documentación física de la arquitectura actual del sistema.

## Requerimientos

### 1. Consistencia en la emisión de eventos (Patrón Transactional Outbox)

En el flujo actual, cuando se registra una operación crítica en el **Servicio de Donaciones** (por ejemplo, el cambio de estado de una donación a "Asignación realizada" o "Entregada"), el servicio persiste el cambio en su base de datos relacional y publica los eventos correspondientes en el broker de mensajes (notificaciones, actualización de usuario, donación registrada/entregada) para que sean consumidos por los **Servicios de Notificaciones** e **Incentivos**.

Actualmente existe un riesgo de inconsistencia: si la escritura en base de datos tiene éxito pero falla la publicación en el broker de mensajes (o viceversa), el sistema queda en un estado inconsistente y las notificaciones se pierden.

#### Se solicita:

- Implementar el patrón **Transactional Outbox** en el **Servicio de Donaciones** para garantizar que la persistencia del cambio de estado y el registro del evento a publicar ocurran dentro de la misma transacción atómica.
- Implementar el mecanismo encargado de leer los eventos pendientes y publicarlos de forma confiable en el broker de mensajes, contemplando el manejo de reintentos y marcando los eventos como procesados una vez confirmada su publicación.
- Justificar cómo se comporta la solución frente a una caída temporal del broker de mensajes y qué consideraciones de idempotencia deberían tener los consumidores.

### 2. Tolerancia a fallos y prevención de fallos en cascada

El sistema cuenta con integraciones sincrónicas (por ejemplo, el **Servicio de Logística** reportando al **Servicio de Donaciones** los cambios en las entregas para que este actualice el estado y dispare las notificaciones, la invocación desde el **Servicio de Logística** hacia el componente externo de planificación de rutas, o el consumo desde el **App Frontend** hacia los servicios de dominio).

Se detectó un problema crítico en producción: cuando uno de estos servicios dependientes sufre una caída o comienza a responder con latencias muy elevadas (timeouts), el servicio invocador queda bloqueado esperando respuestas. Esto agota rápidamente su pool de hilos/conexiones y termina degradando o haciendo caer también al servicio principal, afectando operaciones críticas del negocio.

#### Se solicita:

- Seleccionar, diseñar e implementar una estrategia/componente arquitectónico en el servicio invocador que resuelva esta problemática cumpliendo con las siguientes condiciones:
  1. **Detección automática:** monitorear las llamadas hacia el servicio dependiente e identificar cuándo la tasa de errores o timeouts supera un umbral configurable en una ventana de tiempo.
  2. **Fallo rápido (Fail-Fast):** una vez detectada la falla sostenida, cortar temporalmente el envío de nuevas peticiones hacia el servicio degradado para evitar saturar recursos y propagar el fallo en cascada.
  3. **Degradación elegante:** mientras las llamadas estén interrumpidas, responder de forma controlada (por ejemplo, con un resultado alternativo o informando que la funcionalidad accesoria no está disponible temporalmente) sin devolver errores 500 ni bloquear el flujo principal.
  4. **Recuperación automática:** luego de un tiempo de enfriamiento configurable, permitir de forma controlada algunas peticiones de prueba para verificar si el servicio dependiente se recuperó y, en caso afirmativo, restablecer el tráfico normal sin intervención manual.
- Justificar en un documento técnico el patrón/componente elegido, sus estados internos, las transiciones entre ellos y los parámetros configurados (umbrales, tiempos de espera, ventana de evaluación).

### 3. Diagrama de Despliegue actualizado

Realizar el **Diagrama de Despliegue** completo y actualizado de la solución **DonaTrack**, reflejando fielmente la arquitectura final implementada.

#### El diagrama debe incluir:

- Todos los nodos de ejecución (clientes, servidor frontend, servicio de autenticación, servicios de dominio, broker de mensajes, bases de datos relacionales y documental, herramientas de automatización como n8n si aplican, y servicios externos).
- Los componentes desplegados dentro de cada nodo, haciendo visibles los artefactos incorporados en los puntos 1 y 2 (por ejemplo, el mecanismo de publicación de Outbox y el componente de resiliencia).
- Los protocolos de comunicación exactos entre nodos (HTTPS, HTTP/REST, AMQP/mensajería, TCP/IP, etc.) y la dirección de las dependencias.

## Entregables

1. **Código fuente** en una rama dedicada del repositorio con la implementación de los puntos 1 y 2.
2. **Documento de Justificaciones de Diseño** (PDF o Markdown) detallando:
   - El diseño del Transactional Outbox (modelo de tabla, estrategia de polling/relay, manejo de fallos).
   - La identificación y justificación del patrón elegido para el punto 2 (estados, umbrales y comportamiento ante degradación).
3. **Diagrama de Despliegue** en formato de imagen legible (PNG/SVG) o PDF.
4. **Prueba en vivo (Defensa):** simulación de caída del broker de mensajes (para validar el punto 1) y simulación de caída/latencia del servicio dependiente (para validar el punto 2 y su recuperación automática). En general la idea acá es que se pruebe lo construido en la entrega, no importa cómo.

---

**FIN DEL ARCHIVO FUENTE — Entrega Extra – DonaTrack**
