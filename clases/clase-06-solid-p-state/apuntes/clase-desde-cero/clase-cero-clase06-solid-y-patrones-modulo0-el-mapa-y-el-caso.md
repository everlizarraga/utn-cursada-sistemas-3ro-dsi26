# Clase desde cero — Clase 06 · Módulo 0: El mapa y el caso

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** para qué sirve esta unidad, qué significa "romper un principio a conciencia", el enunciado del Servicio de Tendencias y cómo se relaciona con el Servicio de Ventas que ya conocés.

**Qué no cubre:** ningún principio ni ningún patrón todavía. Es el módulo que te ubica.

## De dónde venís

Conocés el Servicio de Ventas de SmartLife (clase 03 y clase 04): comercios que dan de alta productos y registran ventas. Sabés qué es una API REST y qué son el acoplamiento y la cohesión.

---

## 1. Para qué sirve esta unidad 🔴

Hasta acá venís tomando decisiones de diseño y justificándolas con las cualidades de diseño: "esto baja el acoplamiento", "esto es más extensible". Esta unidad te da dos herramientas más para lo mismo.

**Principios de diseño.** Son cinco reglas con nombre, conocidas como **SOLID**. Sirven para dos cosas: para revisar un diseño ("¿esta clase no está haciendo demasiado?") y, sobre todo, para **justificarlo** con un vocabulario que cualquiera del rubro entiende ("acá separé esta clase porque estaba rompiendo el principio de responsabilidad única").

**Patrones de diseño.** Dos soluciones con nombre para dos problemas que se repiten: el patrón **State** y el patrón **Template Method**. Ya conocés uno, el Observer.

Lo importante es cómo se usan:

- **No se evalúan de memoria.** Nadie te va a pedir que recites las cinco definiciones. Lo que se mira es tu diseño: si los cumple, si los rompe, y si sabés decir cuál y por qué.
- **Se aplican a clases y también a componentes.** "Este servicio hace demasiadas cosas" es la misma idea que "esta clase hace demasiadas cosas", un nivel más arriba.

### 1.1 Romper un principio a conciencia

Un principio no es una ley. Se puede no cumplir.

Lo que no se puede es no cumplirlo **sin saberlo**. Hay una diferencia grande entre estas dos situaciones:

| Situación | Qué pasó |
|---|---|
| "Guardé esto en la misma clase porque son tres líneas y separarlo complicaba todo" | Tomaste una **decisión**: priorizaste la simplicidad y pagaste con algo de cohesión. Es defendible |
| "No sabía que eso iba en otra clase" | No hubo decisión. No hay nada que defender |

> **Molde:** "Acá no cumplo [principio] porque priorizo [otra cosa]; pago con [lo que pierdo]."

> 📝 **Para el parcial, si te preguntan:** *"En tu diseño, esta clase genera el reporte y también lo guarda. ¿No rompe el principio de responsabilidad única?"*
> Sí, lo rompe, y es una decisión: el guardado son pocas líneas y priorizo la simplicidad; pago con una clase menos cohesiva. Si el guardado creciera (más formatos, más destinos), lo separaría en una clase propia.

---

## 2. El caso: el Servicio de Tendencias de consumo 🔴

SmartLife es la plataforma de la ciudad inteligente que venís modelando. Ya tiene un Servicio de Ventas. Ahora suma otro: el **Servicio de Tendencias de consumo** (en inglés, *Trends Service*; en esta unidad se le dice también *Trend Service*).

### 2.1 Qué tiene que hacer

La plataforma quiere mostrar **qué tan popular es cada producto**. Esa información se va a ver en dos lugares: el marketplace de SmartLife (la tienda) y unos tableros para el gobierno.

Cada vez que se muestra un producto, va acompañado de un **detalle**: un ícono y una leyenda. Los dos dependen de su **nivel de tendencia**.

El detalle tiene **siempre** este formato, sea cual sea el nivel:

```
ícono - leyenda
```

### 2.2 Los tres niveles

| Nivel | Ícono | Leyenda | Cómo se sale de este nivel |
|---|---|---|---|
| **Normal** | 📊 | Nombre del comercio – Nombre del producto – Categoría | Si supera las **1000 ventas** acumuladas **en este nivel** → pasa a **En auge** |
| **En auge** | 🚀 | Nombre del comercio – Nombre del producto (Categoría – Precio base) | Si supera las **50.000 ventas** acumuladas **en este nivel** y tiene **más de 20.000 likes** → pasa a **En tendencia**. Si recibe **5.000 dislikes** mientras está en auge → vuelve a **Normal** |
| **En tendencia** | 🔥 | Nombre del producto – Nombre del comercio (Categoría – Precio base) | Si **no registra ventas durante las últimas 24 horas** → vuelve a **Normal** |

Todo producto arranca en Normal.

Mirá dos detalles de la tabla, porque después pesan:

- Las leyendas de En auge y En tendencia son casi iguales, pero **cambia el orden**: en una va primero el comercio, en la otra, el producto.
- Los umbrales dicen "**en este nivel**". No son las ventas de toda la vida del producto: son las que hizo desde que entró a ese nivel.

Con el producto de prueba del enunciado, los tres detalles se ven así:

```
📊 - ElectroMart - Smart TV 50 - Electrónicos
🚀 - ElectroMart - Smart TV 50 (Electrónicos - 250000)
🔥 - Smart TV 50 - ElectroMart (Electrónicos - 250000)
```

Como diagrama:

```
                   más de 1000 ventas                más de 50.000 ventas en este nivel
                   en este nivel                     y más de 20.000 likes
   ┌──────────┐ ─────────────────────► ┌──────────┐ ─────────────────────► ┌───────────────┐
   │  Normal  │                        │ En auge  │                        │ En tendencia  │
   │    📊    │ ◄───────────────────── │    🚀    │                        │      🔥       │
   └──────────┘   5.000 dislikes       └──────────┘                        └───────────────┘
        ▲         mientras está en auge                                            │
        └──────────────────────────────────────────────────────────────────────────┘
                              24 horas sin registrar ventas
```

### 2.3 Los íconos vienen dados

El enunciado trae una clase lista, `Icono`, que devuelve cada ícono como texto. No hay nada que diseñar ahí: se copia y se usa. El enunciado indica además de qué tabla sacar los códigos Unicode, por si hiciera falta otro ícono.

Vale como criterio general: **cómo se muestra un emoji no es una decisión de diseño.** Es un detalle técnico que se busca, se copia o se le pide a una IA. El tiempo de diseño se pone en otro lado.

### 2.4 Casos de uso y API sugerida

Dos casos de uso:

- **Listar** los productos, cada uno con su detalle.
- **Actualizar el estado del producto** según las ventas, los likes, los dislikes y la actividad reciente.

| Verbo y ruta | Qué hace |
|---|---|
| `GET /trends/productos` | Devuelve todos los productos con su detalle |
| `GET /trends/productos/{id}` | Devuelve un producto |
| `POST /trends/productos/{id}/likes` | Le suma un like al producto |
| `POST /trends/productos/{id}/dislikes` | Le suma un dislike |
| `POST /trends/productos/ventas/test` | Registra ventas de un producto. **Solo para probar** (sección 4) |

**Datos de prueba obligatorios:** producto "Smart TV 50", comercio "ElectroMart", categoría "Electrónicos", precio base 250000.

**Casos de prueba obligatorios:**

1. "Smart TV 50" recién lanzado está en Normal.
2. Pasa a En auge al superar las ventas mínimas.
3. Baja a Normal por exceso de dislikes.
4. Pasa a En tendencia por récord de ventas y likes.
5. Vuelve a Normal por no registrar ventas en las últimas 24 horas.

---

## 3. Dos servicios, un producto partido 🔴

Fijate que en la API **no hay un `POST /trends/productos`**. En este servicio no se dan de alta productos.

El motivo: **el dueño de los productos y de los comercios es el Servicio de Ventas.** Ahí se crean, se modifican y se borran. El Servicio de Tendencias los **importa**: se queda con una copia.

Y no se queda con todo. De cada producto importa solo lo que necesita:

| | Servicio de Ventas (el dueño) | Servicio de Tendencias (la copia) |
|---|---|---|
| Producto | Todo: id, nombre, tipo de producto con sus impuestos, precio base, comercio… | id, nombre, **nombre** de la categoría, precio base, comercio |
| Comercio | Todo: productos, ventas, observadores… | id y nombre |
| Datos propios | Ventas, impuestos | **Likes, dislikes, ventas acumuladas, nivel de tendencia** |

```
        SERVICIO DE VENTAS                         SERVICIO DE TENDENCIAS
   ┌───────────────────────────┐              ┌───────────────────────────────┐
   │ Producto  id = 800        │   importa    │ Producto  id = 800            │
   │  nombre, precio base      │ ───────────► │  nombre, precio base          │
   │  tipo (con impuestos)     │  (una copia  │  categoría (solo el nombre)   │
   │  comercio completo        │   reducida)  │  comercio (id y nombre)       │
   │                           │              │  + likes, dislikes, ventas    │
   │                           │              │  + nivel de tendencia         │
   └───────────────────────────┘              └───────────────────────────────┘
                    mismo id en los dos servicios
```

Tres consecuencias:

- **El id es el mismo en los dos servicios.** El producto 800 es el mismo acá y allá. Por eso el id viaja como un dato más.
- **"Producto" ya no es una sola cosa.** Cada servicio guarda de esa entidad lo que le interesa y lo modela como le conviene. Acá la categoría es apenas un texto, porque solo se usa para mostrarla; el comercio sí es una clase, porque trae dos datos (id y nombre).
- **Si alguien quiere el producto completo**, tiene que pedírselo a los dos servicios.

Dos criterios que salen de esto y conviene tener presentes para el TPA:

- **Cada servicio tiene su propia base de datos.** No comparten una.
- **A una biblioteca común (en el repo, `common-lib`) va solo lo que es exactamente igual en todos los servicios.** `Producto` no va: el que ve Ventas y el que ve Tendencias son distintos. Si lo pusieras en común, volverías a tener todo el código junto, y la gracia de separar en servicios se pierde.

**Cómo se importan** los productos (cada cuánto, por qué medio) no se resuelve en esta unidad. Las opciones existen: pedirlos por HTTP cada cierto tiempo y guardarlos, leerlos de la base del otro servicio, o que el otro servicio los envíe. Acá alcanza con saber que el Servicio de Tendencias **ya los tiene guardados** en su propio repositorio.

> 📝 **Para el parcial, si te preguntan:** *"El Servicio de Tendencias necesita el nombre y el precio de cada producto. ¿Se los pide al Servicio de Ventas cada vez que arma un detalle?"*
> No: guarda una copia reducida de cada producto, con el mismo id, y la actualiza cada cierto tiempo. Priorizo que el servicio pueda responder solo, sin depender de que el otro esté disponible; pago con datos duplicados que pueden quedar desactualizados por un rato.

---

## 4. Las ventas llegan como un evento 🟡

El Servicio de Tendencias necesita enterarse de cada venta, y las ventas se registran en el otro servicio. ¿Cómo se entera?

El enunciado dice que se va a suscribir a un **broker de eventos** y va a consumir el evento **`VentaRegistrada`**, que publica el Servicio de Ventas.

**Evento:** un aviso de que algo pasó ("se registró una venta de tal producto").

**Broker:** un componente intermediario que recibe los avisos de un servicio y se los reparte a los servicios interesados, sin que se conozcan entre sí.

> 🕳️ **Madriguera — el broker de mensajería**
> Es la versión entre servicios de lo que el Observer hacía entre objetos: uno avisa, varios se enteran, y el que avisa no sabe quiénes son.
> *Volvé al camino — esto se profundiza aparte, otro día.*

Como el broker todavía no existe, el aviso se **simula**: el endpoint `POST /trends/productos/ventas/test` recibe, en el cuerpo del pedido, el id del producto y la cantidad vendida, y hace de cuenta que llegó el evento.

Por eso esa ruta no tiene la forma `/{id}/ventas`, como las de likes: no es alguien que le "registra una venta" a un producto, es un evento que llega con sus datos adentro. Y por eso dice `test`: el día que haya broker, ese endpoint desaparece.

---

## 5. El proyecto 🟢

El repo es un proyecto Maven con varios módulos:

```
smartlife-trends-service/
├── pom.xml              ← POM padre: fija las versiones
├── common-lib/          ← biblioteca compartida (vacía por ahora)
├── sales-service/       ← el Servicio de Ventas (no se toca en esta unidad)
└── trends-service/      ← el servicio de esta unidad. Puerto 8083
```

Para levantarlo, desde la raíz: `mvn spring-boot:run -pl trends-service`. El árbol completo y todos los archivos están en el snapshot de referencia.

---

## Lo que queda abierto

Mirá de nuevo la tabla de niveles. Hay **un** método, "dame el detalle del producto", que tiene que devolver **tres cosas distintas** según el nivel. Y el nivel **cambia** mientras el sistema está andando.

¿Cómo se diseña eso? La primera respuesta que se te ocurre es un `if`. Guardala: es el tema de M6. Primero, los principios.

---

## ✅ Checkpoint

1. ¿En qué se diferencia "romper un principio a conciencia" de romperlo sin saber? Armá un ejemplo con el molde.
2. Un producto tiene 1.200 ventas en total y está en Normal. ¿Es posible? ¿Qué frase del enunciado lo explica?
3. ¿Qué cambia entre la leyenda de En auge y la de En tendencia?
4. ¿Por qué el Servicio de Tendencias no tiene un `POST` para crear productos?
5. Un compañero propone poner la clase `Producto` en `common-lib` "para no repetirla en los dos servicios". ¿Qué le contestás?
6. ¿Por qué el endpoint de ventas recibe el id del producto en el cuerpo y no en la ruta?
7. ¿Qué datos del producto son propios del Servicio de Tendencias y no existen en el de Ventas?

---

## Qué viene después

**M1 — Componentes con estado y sin estado.** Un concepto corto que vas a necesitar más adelante para decidir si un objeto se puede compartir.

---

**FIN DEL MÓDULO 0**
