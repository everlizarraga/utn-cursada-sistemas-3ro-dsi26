# DonaTrack — TP Anual 2026 — Entrega 4: Persistencia y Diseño y Maquetado de Interfaz de Usuario

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega4": cubre las páginas 20 a 21**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` … `entrega4` (este) … `entrega6` · `anexo-links`.

**Notas de conversión:**

1. El título de esta entrega difiere entre la tabla de entregas del documento ("Persistencia y Maquetado de Interfaz de Usuario") y el encabezado de la sección ("Persistencia y **Diseño y** Maquetado de Interfaz de Usuario"). Se transcribe cada uno tal cual aparece.
2. Esta entrega no tiene sección "Dominio" en el original (pasa de Alcance a Requerimientos detallados). Los enlaces externos (Material Design, Human Interface Guidelines) se conservan inline. Subtítulos sin estilo de heading promovidos a headings Markdown.

---

## ENTREGA 4: Persistencia y Diseño y Maquetado de Interfaz de Usuario

### Objetivos de la entrega

- Incorporar nociones de persistencia de datos en un medio relacional.
- Incorporar nociones de la técnica de mapeo objeto – relacional.
- Incorporar nociones de desnormalizaciones del modelo relacional.
- Incorporar nociones de Diseño UI/UX.
- Incorporar nociones de maquetado Web a través de un lenguaje de marcado como HTML5.
- Incorporar nociones de aplicación de estilos sobre maquetas Web a través de CSS.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño.
- Unidad 4: Diseño de Interfaz de Usuario.
- Unidad 5: Diseño de Datos y Estrategias de Persistencia.
- Unidad 6: Diseño de Arquitectura.
- Unidad 8: Validación del Diseño.

### Alcance

- Persistencia del modelo de objetos previamente generado por Servicio.
- Estrategia de persistencia políglota.
- Diseño y maquetado de interfaces de usuario.

### Requerimientos detallados

1. Se deberán persistir las entidades del modelo planteado para cada servicio.
2. El Servicio de Logística deberá utilizar una **base de datos documental**, mientras que los servicios restantes deberán ser persistidos en una **base de datos relacional**.
3. Se deberán contemplar estrategias de desnormalización cuando resulte necesario para optimizar consultas de lectura.
4. Se deberán implementar los bocetos de interfaz de usuario planteados en la Entrega 1.

### Entregables

1. **Modelo del Dominio**: actualización del modelo de Diagrama de Clases con las funcionalidades previstas en esta entrega.
2. **Justificaciones de Diseño**: Documento y Diagramas Complementarios.
3. **Modelo de datos**: Diagrama de entidad-relación físico por Servicio.
4. **Justificaciones y Consideraciones de Diseño Relacional.**
5. **Implementación** en código de los requerimientos de la presente entrega.
6. **Maquetado** e implementación en HTML de las interfaces de usuario requeridas, considerando la navegabilidad entre interfaces y aplicando estilos.

### Consideraciones para Persistencia

Cada servicio debe tener persistencia en un esquema relacional propio, exceptuando el Servicio de Logística que debe tener un esquema no relacional. Para el caso de la persistencia relacional, se puede compartir un mismo motor a fines de simplicidad.

Además, para la persistencia relacional se deberá utilizar un ORM, mientras que para la persistencia documental se deberá utilizar un ODM.

### Consideraciones para el Maquetado

- **UI orientada a la usabilidad:** La interfaz de usuario debe ser diseñada bajo principios de usabilidad heurística, priorizando una curva de aprendizaje mínima para usuarios sin experiencia previa.
- **Arquitectura de navegación optimizada:** Se debe implementar un sistema de rutas y jerarquías que permita acceder a funcionalidades clave con una profundidad de navegación máxima de tres niveles.
- **Familiaridad del diseño:** El diseño debe adherirse a *design patterns* establecidos en sistemas similares (por ejemplo: [Material Design](https://m2.material.io/components) y [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)) para aprovechar modelos mentales existentes.
- **Soporte de *microcopy* y ayudas visuales**: Los flujos críticos deben incluir etiquetas, *tooltips*, *placeholders* y *onboarding hints* que faciliten el entendimiento funcional del sistema.
- **Gestión de estados e interacciones:** Toda acción del usuario debe estar acompañada por notificaciones no intrusivas (*toasts, modals, banners*) que informen resultados o errores.
- **Indicadores asincrónicos:** Se deben renderizar *loaders*, *skeleton screens* o *spinners* durante procesos que impliquen latencias perceptibles por parte del usuario (mayores a 300ms).
- **Layout adaptable (*responsive*):** La UI debe implementarse utilizando *media queries*, *flexbox* o sistemas de grillas que garanticen adaptabilidad fluida entre breakpoints móviles, tablet y desktop.
- **Integridad funcional cross-device:** Todos los componentes interactivos deben permanecer accesibles y operables sin distorsión o superposición, independientemente del tamaño o resolución de pantalla.
- **Cumplimiento de normas WCAG:** Se deben seguir las Web Content Accessibility Guidelines (mínimo nivel AA), incluyendo soporte ARIA, foco visible y estructuras semánticas HTML correctas.
- **Interacción móvil optimizada:** Todos los elementos clickeables deben respetar una *hit* área mínima de 48x48px, según recomendaciones de accesibilidad en entornos táctiles.
- **Estilo visual unificado:** El diseño debe regirse por un sistema que asegure coherencia visual en *tokens* de diseño (colores, tipografías, espaciados y bordes).

### Pregunta de discusión

1. ¿El uso de una base de datos NoSQL en el Servicio de Logística es una decisión técnica acertada por la naturaleza de los datos, o una elección innecesaria frente a la robustez de un modelo relacional?

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 4**
