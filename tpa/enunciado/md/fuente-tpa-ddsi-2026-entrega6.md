# DonaTrack — TP Anual 2026 — Entrega 6: Despliegue, Observabilidad y Seguridad

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega6": cubre las páginas 23 a 24**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` … `entrega6` (este) · `anexo-links`.

**Notas de conversión:**

1. Los enlaces externos (gRPC, GraphQL, Transactional Outbox) se conservan inline. Los subrayados de énfasis del original ("Opción 1:", "Opción 2:") se representan en negrita (Markdown no tiene subrayado). Subtítulos sin estilo de heading promovidos a headings Markdown.

---

## ENTREGA 6: Despliegue, Observabilidad y Seguridad

### Objetivos de la entrega

- Familiarizarse con técnicas y proveedores de despliegue.
- Incorporar herramientas de monitoreo, observabilidad y seguridad.
- Familiarizarse con diferentes estrategias de integración.
- Familiarizarse con la Arquitectura de microservicios y sus componentes asociados.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño.
- Unidad 6: Diseño de Arquitectura.
- Unidad 8: Validación del Diseño.
- Unidad 9: Diseño y Seguridad.

### Alcance

- Sistema desplegado en la nube.
- Herramientas de observabilidad, monitoreo, seguridad y control.
- Nuevas estrategias de diseño de APIs Web.
- Nociones de Microservicios.

### Requerimientos detallados

1. Se deberá desplegar el sistema en la nube para que pueda ser accedido por el público general.
2. Se deberán implementar soluciones de observabilidad que permitan recolectar, visualizar y analizar métricas, trazas y logs del sistema, con el objetivo de obtener una visión integral y en tiempo real del estado y comportamiento de los servicios.
3. Se deberá incorporar herramientas de monitoreo proactivo que supervisen la salud de los servicios y permitan configurar políticas de autorestart ante fallos.
4. Se deberá implementar un sistema de limitación de solicitudes (Rate Limiting) que regule el tráfico entrante, protegiendo los recursos del sistema frente a abusos o sobrecarga.
5. Se deberá implementar:
   - **Opción 1:** el protocolo [gRPC](https://grpc.io/) como reemplazo de HTTP para las comunicaciones entre servicios que requieren actualizaciones en tiempo real.
   - **Opción 2:** una interfaz [GraphQL](https://graphql.org/) en el Servicio de Donaciones o en el Servicio de Logística, con el objetivo de dar soporte a filtros dinámicos y selección de campos específicos, proporcionando flexibilidad y eficiencia en las consultas.
6. **Bonus -** teniendo en cuenta la arquitectura actual, ajustar los servicios actuales para que se puedan incorporar a una Arquitectura de Microservicios, puedan registrarse a un Service Registry y sean consumidos a través de un API Gateway.
7. **Bonus -** implementar el patrón [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) para asegurar la persistencia confiable de los eventos de notificación que se generen inmediatamente luego de una operación de escritura transaccional en el sistema.

### Entregables

1. **Diagrama de Despliegue** de la solución actual.
2. **Implementación** de **Herramientas de Observabilidad, Monitoreo, Seguridad y Control.**
3. **Implementación de un Web Service utilizando gRPC o GraphQL.**
4. **Propuesta en diagrama de despliegue** e implementación de la Arquitectura de Microservicios.

### Pregunta de discusión

1. ¿Priorizar eficiencia y tipado fuerte con gRPC es más adecuado que la flexibilidad en consultas que ofrece GraphQL, o depende estrictamente del contexto del sistema?

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 6**
