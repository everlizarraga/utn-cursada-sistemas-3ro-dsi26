# DonaTrack — TP Anual 2026 — Entrega 5: Arquitectura Web MVC

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega5": cubre la página 22**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` … `entrega5` (este) · `entrega6` · `anexo-links`.

**Notas de conversión:**

1. El original enlaza "esta sección" (Requerimientos detallados) a la sección interna "Requerimientos mínimos de UI/UX"; al fragmentar, la referencia pasa a apuntar a `fuente-tpa-ddsi-2026-general.md` (§ Requerimientos mínimos de UI/UX).
2. Esta entrega no tiene secciones "Dominio", "Requerimientos detallados" numerados ni "Pregunta de discusión" extensa: su estructura original es más breve que la de las demás y se transcribe tal cual. Subtítulos sin estilo de heading promovidos a headings Markdown.

---

## ENTREGA 5: Arquitectura Web MVC

### Objetivos de la entrega

- Incorporar patrones de arquitectura MVC a través de la implementación de un Cliente Liviano.
- Aplicar principios de diseño centrado en el usuario (UI/UX) para la construcción de interfaces.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño
- Unidad 4: Diseño de Interfaz de Usuario
- Unidad 6: Diseño de Arquitectura
- Unidad 7: Integración de Sistemas
- Unidad 8: Validación del Diseño
- Unidad 9: Diseño y Seguridad

### Alcance

- Implementación de un Cliente Liviano desacoplado.
- Servicio de Autenticación.

#### Implementación de un Cliente Liviano desacoplado

Se deberá crear un nuevo proyecto independiente para la implementación de la interfaz gráfica de usuario. El cliente será desacoplado de la lógica de negocio, consumiendo las APIs REST desarrolladas en entregas anteriores. Para la generación de las interfaces de usuario se deberá utilizar un motor de plantillas *(template engine).* Las vistas deberán renderizar dinámicamente los datos obtenidos de las APIs.

#### Servicio de Autenticación

Se deberá incorporar un servicio de Autenticación, encargado de la gestión de ***tokens de autorización*** desde el servidor frontend hacia los servicios de aplicación (donde reside la lógica de negocio).

### Requerimientos detallados

Se deberán implementar todos los requerimientos detallados en esta sección (*ver `fuente-tpa-ddsi-2026-general.md`, § Requerimientos mínimos de UI/UX*).

### Entregables

1. **Implementación** de un cliente liviano desacoplado, renderizando las vistas generadas.
2. **Bonus** - **Implementación** de un **SSO** con soporte de Social-Login.

### Pregunta de discusión

1. ¿Adoptar SSR responde a una necesidad real del sistema o limita la experiencia de usuario frente a la flexibilidad de una SPA moderna?

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 5**
