# 🗺️ Clase desde cero — Clase 06: Principios SOLID, patrón State y patrón Template Method · Roadmap

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+. Son las del repo de esta clase; no están adaptadas a las de tu TPA.

**Unidad:** `clase06` — Modelado de Dominio en Objetos (29/04/2026).
**Qué es esto:** la clase 06 dada desde cero, en 12 módulos ordenados por dependencia de ideas. Al terminarla tenés que poder hacer dos cosas: **justificar una decisión de diseño nombrando el principio que cumple o que rompe**, y **reconocer cuándo un problema pide el patrón State**, resolverlo y defenderlo.
**Código de referencia:** el Servicio de Tendencias de SmartLife (`trends-service`), completo, en `fuente-repo-clase06-trends-service-final.md`. Todo el código de los módulos sale de ahí o es un paso intermedio que termina ahí.

---

## 1. De dónde venís (se asume, sin volver a explicar)

| Ya sabés | De dónde |
|---|---|
| Entidades y value objects: igualdad, inmutabilidad, `record` | Preclase 06 |
| Capas, controller, service, repositorio, DTO, excepciones propias, manejo global de errores, Postman | Clase 04 |
| Inyección de dependencias por constructor; mocking | Preclase 04 |
| El Servicio de Ventas de SmartLife (`Comercio`, `Producto`, categorías, `Venta`) y el patrón Observer | Clase 03 |
| Cualidades de diseño: acoplamiento, cohesión, simplicidad, extensibilidad, mantenibilidad. Qué es un patrón | Preclase 03 |
| Herencia, clases abstractas, interfaces, polimorfismo | Paradigmas · preclase 01 |
| HTTP, verbos, API REST | Clase 02 |

Si algo de la tabla no lo tenés fresco, no hace falta volver a leerlo: cada módulo trae una línea de recordatorio donde lo usa.

---

## 2. Cuánto hay de nuevo

Menos de lo que parece por la duración. Lo nuevo son cuatro cosas:

1. **Los cinco principios SOLID.** Cuatro son directos. Uno, el de Liskov, pide ir despacio.
2. **Componentes con estado y sin estado.** Corto.
3. **El patrón State.** Es el corazón de la unidad y lo más evaluable.
4. **El patrón Template Method.** Chico.

El resto (controller, service, repositorio, DTO) es la clase 04 aplicada a un servicio nuevo, y acá ocupa un solo módulo.

---

## 3. Por qué este orden

```
 FASE A · PRINCIPIOS                       FASE B · EL EJERCICIO
 ───────────────────                       ─────────────────────
 M0 El mapa y el caso
 M1 Con estado y sin estado ──────────────────────────────────────────────────┐
 M2 SRP y OCP ───────────┐                                                    │
 M3 LSP e ISP ───────────┼─► M4 DIP + los cinco juntos                        │
                         │        │                                                    │
                         │        ▼                                                    │
                         │   M5 Las capas ─► M6 El detalle con if ─► M7 State I        │
                         │                        ▲                      ▲  │          │
                         └── (OCP) ───────────────┘                      │  ▼          ▼
                             (LSP: "es un estado, no un tipo") ──────────┘  M8 State II ─► M9 State III
                                                                                              │
                                                                                              ▼
                                                                   M10 Template Method ─► M11 De punta a punta
```

- **Los principios van antes que el ejercicio**, porque el ejercicio se justifica con ellos.
- **M1 va temprano** porque es corto, no depende de nada y deja listo un concepto que M9 necesita.
- **M6 va antes que M7:** un patrón se entiende cuando primero se sufrió el problema que resuelve.
- **State va en tres módulos** porque junta tres ideas: una clase por estado (M7), quién decide el cambio de estado (M8) y el patrón visto en general, con sus variantes (M9).
- **Template Method va después de State:** arregla una repetición que recién existe cuando están escritos los tres estados.

---

## 4. Los módulos

| Módulo | Archivo | Densidad | Qué deja |
|---|---|---|---|
| **M0** — El mapa y el caso | `…-modulo0-el-mapa-y-el-caso.md` | 🟡 | Para qué sirven los principios. El enunciado del Trend Service. Dos servicios, un producto partido |
| **M1** — Componentes con estado y sin estado | `…-modulo1-stateless-y-stateful.md` | 🟡 | Qué es el estado. Stateless y stateful. La pregunta "¿se puede compartir?" |
| **M2** — SRP y OCP | `…-modulo2-srp-y-ocp.md` | 🔴 | Responsabilidad única y abierto/cerrado, con su ejemplo y su molde para justificar |
| **M3** — LSP e ISP | `…-modulo3-lsp-e-isp.md` | 🔴 | Sustitución de Liskov (el contrato es lo que se espera, no solo la firma) y segregación de interfaces |
| **M4** — DIP y los cinco juntos | `…-modulo4-dip-y-los-cinco-juntos.md` | 🔴 | Inversión de dependencias. El mapa cohesión/acoplamiento. Los cinco aplicados a un mismo caso |
| **M5** — Las capas del Trend Service | `…-modulo5-las-capas.md` | 🟡 | Controller, DTO, service y repositorio del servicio nuevo. Queda pendiente el dominio |
| **M6** — El detalle con `if` | `…-modulo6-el-detalle-con-if.md` | 🔴 | La solución que anda y está mal diseñada. Sus problemas, con nombre |
| **M7** — State I: una clase por estado | `…-modulo7-state-una-clase-por-estado.md` | 🔴 | `EstadoTendencia`, `Normal`, `EnAuge`, `EnTendencia`. `Producto` delega |
| **M8** — State II: las transiciones | `…-modulo8-state-las-transiciones.md` | 🔴 | El estado decide cuándo cambiar. Contadores por estado. Umbrales. La regla de 24 horas |
| **M9** — State III: el patrón en general | `…-modulo9-state-el-patron.md` | 🔴 | Acoplamiento válido. Estados propios o compartidos. Las tres estructuras. Qué problemas evita |
| **M10** — Template Method | `…-modulo10-template-method.md` | 🔴 | El formato en la clase abstracta; los pasos en las hijas. El código queda igual al de referencia |
| **M11** — De punta a punta | `…-modulo11-de-punta-a-punta.md` | 🟡 | El recorrido de un pedido, Postman, tests, casos obligatorios, método para el parcial |

**Densidad:** 🔴 central y evaluable · 🟡 secundario · 🟢 mencionado al pasar. Vale para los módulos y para las secciones de cada módulo.

**Ruta corta, si el tiempo no alcanza:** M2, M3, M4 (principios) y M6, M7, M8, M10 (patrones). Es lo que más pesa.

---

## 5. Hilos que se abren y se cierran

Varios módulos dejan preguntas abiertas a propósito. Cuando llegue la respuesta, ya vas a haber sentido el problema.

| Se abre en | Pregunta | Se cierra en |
|---|---|---|
| M0 | ¿Cómo hace un mismo método para devolver tres cosas distintas según el nivel? | M6 (mal) → M7 (bien) |
| M0 | ¿Cómo se importan los productos desde el otro servicio? | No se cierra en la unidad |
| M1 | Un objeto que guarda datos de otro, ¿se puede compartir? | M9 |
| M2 | ¿Qué pasa con un método lleno de `if`? | M6 lo retoma → M7 lo cierra |
| M2 | Si un método nuevo lo necesitan solo algunas clases, ¿dónde va? | M3 (segregación de interfaces) |
| M3 | La cuenta bloqueada es un estado, no un tipo: ¿cómo se modela un estado? | M7 |
| M3 | Implementar un método para dejarlo vacío, ¿está siempre mal? | M8 |
| M3 | Herencia rechazada | M10 |
| M4 | ¿Dónde se ve la inversión de dependencias en un proyecto Spring? | M5 |
| M5 | `detalle()`, `recibirLike()`, `registrarVenta()` están llamados y no existen | M6 → M7 → M8 |
| M6 | Ni con `if` ni con herencia de `Producto`: ¿entonces cómo? | M7 |
| M7 | ¿Quién cambia el estado? | M8 |
| M7 | ¿Por qué `EstadoTendencia` es abstracta y no una interfaz? | M8 → M10 |
| M7 | Los tres `detalle` repiten el formato | M10 |
| M8 | El producto y sus estados se conocen mutuamente: ¿no es mucho acoplamiento? | M9 |
| M8 | ¿Se puede compartir un mismo objeto estado entre varios productos? | M9 |
| M8 | ¿Y si pasan 24 horas y no llega ningún evento? | No se cierra en la unidad: clase 07 |

---

## 6. Leyenda de bloques

| Bloque | Qué es |
|---|---|
| 🔴 🟡 🟢 | Importancia de la sección |
| **Para el parcial, si te preguntan** | Pregunta probable y respuesta modelo: la primera oración ya responde, en 1 a 3 oraciones |
| **Molde** | La frase tipo para justificar: "hago X porque priorizo Y; pago con Z" |
| ⚠️ | Una confusión típica o una trampa |
| 🕳️ **Madriguera** | Una tangente que existe pero no entra acá. Se lee en 30 segundos y se vuelve al camino |
| 💡 | Una variante equivalente que podés cruzarte, o una conexión con algo que ya viste |
| `// ¿CÓMO FUNCIONA?` | Debajo de un bloque de código: el paso a paso y el resultado |
| **Paso intermedio** | Código que todavía no es el final: un módulo posterior lo completa |
| ✅ **Checkpoint** | Preguntas al cierre de cada módulo, **sin respuestas** |

El código va comentado **por bloque**, no línea por línea. Si querés el detalle de una línea, se pide y se agrega.

---

## 7. Cómo usarlo

- **Fase A (M0–M4):** se lee de corrido. Los ejemplos son chicos y están en Java. Para ejecutarlos: poné las sentencias sueltas dentro de un `public static void main`, agregá `import java.util.List;` donde se usa `List`, y guardá el "antes" y el "después" en carpetas distintas, porque repiten nombres de clase.
- **Fase B (M5–M11):** con el proyecto abierto en el IDE. El código completo y final está en el snapshot de referencia; los módulos muestran las piezas en el orden en que conviene entenderlas.
- **El código de los módulos es el del snapshot, sin sus marcas `// corregido`.** Esas marcas existen en el snapshot para señalar qué se arregló del repo original; en los módulos el código va limpio.
- **Los checkpoints se responden de memoria.** Si una pregunta te traba, ese es el tema a releer.
- **Los hilos abiertos no se persiguen:** cuando un módulo dice "esto se cierra en M8", se sigue leyendo.

**Sobre los ejemplos de los principios.** Usan nombres en inglés (`Report`, `Shape`, `BankAccount`, `Machine`, `Database`): son los nombres con los que circulan estos ejemplos, y conviene reconocerlos.

---

## 8. Qué se verificó del código y qué no

- Los ejemplos de los principios (M2 a M4), la versión con `if` (M6) y los pasos intermedios de State (M7 y M8) se compilaron y se ejecutaron con Java 21. Los resultados que figuran son los que salieron.
- Las clases de dominio del servicio (`Producto` y los estados) se ejecutaron de verdad, en una copia sin Lombok: pasan los tests de dominio del repo y los cinco casos obligatorios del enunciado, con sus bordes.
- **La aplicación no se levantó:** en el entorno donde se armó este material, Maven no pudo bajar las dependencias. Por eso las respuestas de Postman de M11 figuran como "lo que debería responder": salen de ejecutar el dominio con los mismos pasos, no de llamar a la API.

---

## 9. Información operativa

- **Los principios no se preguntan como teoría.** En el parcial y en el TPA se mira si tu diseño los cumple o los rompe, y que sepas decirlo.
- **Que la solución funcione no alcanza.** Se busca la mejor solución que puedas justificar: la más extensible, mantenible y testeable.
- **El foco de esta clase es el dominio y el patrón State.** La parte de capas es repaso. Si ahí te sentís perdido, repasá la clase 04 antes de seguir: lo que viene se apoya en eso.
- **Entrega 2 del TPA:** ya pide lógica como la de esta unidad y servidores simulados (M5 cuenta qué son).
- **Para las entregas:** conviene trabajar con tiempo, barajar varias propuestas y contarle al ayudante por qué eligieron una. Eso es "tomar decisiones de diseño".
- **Material que reparte la cátedra:** las diapositivas de los principios (en el campus), una lectura por cada patrón, material complementario de inyección de dependencias, el código del ejercicio y una colección de Postman.
- **El ejercicio queda incompleto a propósito:** la regla de las 24 horas se retoma en la clase siguiente, con una tarea programada sobre este mismo servicio.
- **Más adelante en la materia:** el broker de mensajería, la validación con anotaciones, la teoría de microservicios, la escalabilidad y más sobre componentes con y sin estado.
- **Los servicios de SmartLife** se van a ir juntando en un único repositorio.
- **Consultas:** en el Discord de la cátedra se abre un *issue* (un pedido de ayuda con título y descripción) y responden los ayudantes.
- La clase siguiente probablemente sea presencial; la cátedra avisa.

---

## 10. Qué queda afuera

- Cómo se importan los productos y los comercios desde el Servicio de Ventas.
- El broker y el consumo real del evento `VentaRegistrada`.
- La tarea programada para la regla de las 24 horas (clase 07).
- La notación de los diagramas de secuencia. M11 usa uno como apoyo, sin enseñar la notación.
- El código del Servicio de Ventas y de `common-lib`, y Docker.

---

## 11. Qué viene después de la clase desde cero

1. **Complemento** de la unidad: las respuestas de los checkpoints y las dudas que hayan salido.
2. **Apunte resumen** (opcional), para la repetición espaciada.
3. **Bitácora** de la unidad.

---

**FIN DEL ROADMAP — Clase desde cero · Clase 06**
