# Clase desde cero — Clase 06 · Módulo 10: Template Method

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** la repetición que quedó en los tres estados, el patrón **Template Method** que la resuelve, y el código de dominio en su forma final.

**Qué no cubre:** las pruebas del servicio completo (M11).

**Al terminar este módulo, el dominio queda igual al código de referencia.** Ya no hay pasos intermedios.

## De dónde venís

De M7: cada estado redefine `detalle(producto)` completo. De M8: `EstadoTendencia` es una clase abstracta con comportamiento común.

---

## 1. El problema que quedó 🔴

Poné los tres `detalle` uno debajo del otro:

```java
// Normal
return Icono.CHART.texto() + " - " + producto.getComercio().getNombre() + " - " + producto.getNombre() + ...

// EnAuge
return Icono.ROCKET.texto() + " - " + producto.getComercio().getNombre() + " - " + producto.getNombre() + ...

// EnTendencia
return Icono.FIRE.texto() + " - " + producto.getNombre() + " - " + producto.getComercio().getNombre() + ...
```

Cambia el ícono y cambia la leyenda. Pero hay algo que **no** cambia: los tres arrancan con `ícono + " - " + …`.

Volvé al enunciado (M0): *"Independientemente del nivel de tendencia, siempre se debe mostrar un detalle con el siguiente formato: ícono - leyenda"*. Esa regla es **una sola**, vale para todos los niveles… y está escrita tres veces.

La pregunta que lo desnuda:

> Si mañana piden que vaya **primero la leyenda y después el ícono**, ¿cuántas clases hay que modificar?

**Todas.** Tres hoy; tantas como estados haya el día de mañana. Se repitió, de forma muy sutil, la **lógica del formato**.

⚠️ Otra vez: el problema no es que el texto se arme concatenando. Es que **una misma regla está en varios lugares**.

---

## 2. La solución 🔴

La idea: que el **formato** viva en un solo lugar, la clase abstracta, y que cada estado aporte solo **lo que le es propio**: su ícono y su leyenda.

`detalle` deja de ser abstracto. Pasa a tener cuerpo en `EstadoTendencia`, y ese cuerpo llama a dos métodos nuevos, que son los abstractos:

```java
public abstract class EstadoTendencia {
	private long ventasIniciales;
	private long likesIniciales;
	private long dislikesIniciales;

	// Los dos pasos que cada estado tiene que definir
	public abstract String leyenda(Producto producto);   // (el Smart TV 50)

    public abstract Icono icono();

	// El formato, escrito una sola vez
	public final String detalle(Producto producto) {   // (el Smart TV 50)
		return icono().texto() + " - " + leyenda(producto);
	}

	public abstract void likePara(Producto producto);

	public abstract void dislikePara(Producto producto);

	public abstract void nuevaVentaDe(Producto producto);

	protected final void iniciarDesde(Producto producto) {
		this.ventasIniciales = producto.getVentasAcumuladas();
		this.likesIniciales = producto.getLikes();
		this.dislikesIniciales = producto.getDislikes();
	}

	protected final long ventasEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getVentasAcumuladas() - this.ventasIniciales);
	}

	protected final long likesEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getLikes() - this.likesIniciales);
	}

	protected final long dislikesEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getDislikes() - this.dislikesIniciales);
	}

	protected final void cambiarEstado(Producto producto, EstadoTendencia nuevoEstado) {
		nuevoEstado.iniciarDesde(producto);
		producto.setEstado(nuevoEstado);
	}

	protected static String formatoPrecio(double precioBase) {
		if (precioBase == (long) precioBase) {
			return String.format(Locale.US, "%d", (long) precioBase);
		}
		return String.format(Locale.US, "%s", precioBase);
	}
}
```

Dos cosas del método `detalle`:

- **Llama a métodos que la propia clase no sabe resolver.** `icono()` y `leyenda(producto)` son abstractos. `EstadoTendencia` no tiene idea de qué ícono va: se lo pide a la clase hija que esté ejecutando en ese momento, sin saber cuál es.
- **Es `final`.** Ninguna hija puede redefinirlo. El formato queda protegido: un estado nuevo no puede "olvidarse" del guion ni cambiar el orden.

En una clase, un método abstracto solo se puede declarar si la clase es abstracta, y **obliga** a las clases hijas a definirlo. Si mañana alguien crea un estado nuevo y se olvida de `icono()`, no compila.

Y cada estado queda así:

```java
public final class Normal extends EstadoTendencia {
    @Setter
    private static int ventasMinimasParaAscender = 1000;

	@Override
	public Icono icono() {
		return Icono.CHART;
	}

	@Override
	public String leyenda(Producto producto) {
		return producto.getComercio().getNombre() + " - " + producto.getNombre() + " - " + producto.getCategoria();
	}

	@Override
	public void likePara(Producto producto) {
        //
	}

	@Override
	public void dislikePara(Producto producto) {
        //
	}

	@Override
	public void nuevaVentaDe(Producto producto) {
		if (ventasEnEsteEstado(producto) > ventasMinimasParaAscender) {
			cambiarEstado(producto, new EnAuge());
		}
	}
}
```

```java
public final class EnAuge extends EstadoTendencia {
    @Setter
    private static int ventasMinimasParaAscender = 50000;

    @Setter
    private static int likesMinimasParaAscender = 20000;

    @Setter
    private static int dislikesMinimosParaDescender = 5000;

	@Override
	public Icono icono() {
		return Icono.ROCKET;
	}

	@Override
	public String leyenda(Producto producto) {
		String precio = formatoPrecio(producto.getPrecioBase());
		return producto.getComercio().getNombre() + " - " + producto.getNombre()
			+ " (" + producto.getCategoria() + " - " + precio + ")";
	}

	// cumpleParaEnTendencia, promoverSiCorresponde, likePara, dislikePara y nuevaVentaDe: como en M8
}
```

```java
public final class EnTendencia extends EstadoTendencia {

	@Override
	public Icono icono() {
		return Icono.FIRE;
	}

	@Override
	public String leyenda(Producto producto) {
		String precio = formatoPrecio(producto.getPrecioBase());
		return producto.getNombre() + " - " + producto.getComercio().getNombre()
			+ " (" + producto.getCategoria() + " - " + precio + ")";
	}

	// likePara, dislikePara, nuevaVentaDe y volverANormalSiNoTieneVentasRecientes: como en M8
}
```

Mirá lo que cambió en `Normal`. Antes **sabía del formato**: sabía que el ícono iba adelante y que había un guion. Ahora devuelve un ícono, devuelve una leyenda, y **no sabe** en qué orden se van a juntar ni con qué en el medio. El cambio es chico; el efecto no.

`Producto` no se tocó: sigue haciendo `estado.detalle(this)`.

```java
Producto tv = new Producto();   // con los datos de prueba
tv.detalle();
// Resultado esperado: 📊 - ElectroMart - Smart TV 50 - Electrónicos
```

```
// ¿CÓMO FUNCIONA?
// 1. tv.detalle() llama a estado.detalle(tv). El estado es un Normal.
// 2. Normal NO tiene un método detalle: se ejecuta el heredado de EstadoTendencia.
// 3. Ese método pide icono()            → responde Normal: CHART  → "📊"
// 4. y pide leyenda(tv)                 → responde Normal: "ElectroMart - Smart TV 50 - Electrónicos"
// 5. EstadoTendencia los une con " - "  → "📊 - ElectroMart - Smart TV 50 - Electrónicos"
```

Ahora sí, de nuevo la pregunta: si mañana el ícono va al final, **¿cuántas clases se tocan? Una.** `EstadoTendencia`, una línea. Antes eran tres, o tantas como estados hubiera.

---

## 3. El patrón: Template Method 🔴

Lo que acabás de ver tiene nombre: **Template Method**, en castellano *método plantilla*. Es un **patrón de comportamiento**, igual que State.

**Qué hace:**

- Define el **esqueleto de un algoritmo**, estableciendo los pasos que sí o sí se deben implementar.

**Cuándo se sugiere usarlo:**

- Cuando varias abstracciones tienen **los mismos pasos y el mismo orden** para realizar una acción, pero cada una los implementa de forma diferente.
- Cuando se quiere usar de forma polimórfica dos o más objetos que pueden ejecutar el mismo algoritmo, respetando sus pasos, pero con implementaciones distintas para cada uno.

### 3.1 La estructura genérica

```
                 ┌─────────────────────────┐
                 │ «abstract»              │
                 │ ClaseAbstracta          │
                 ├─────────────────────────┤
                 │ + metodoTemplate()      │   ← tiene cuerpo: llama a los pasos, en orden
                 │ # paso1()   (abstracto) │
                 │ # paso2()   (abstracto) │
                 └────────────△────────────┘
              ┌───────────────┼────────────────┐
      ┌───────┴───────┐ ┌─────┴─────────┐ ┌────┴──────────┐
      │ClaseConcretaA │ │ClaseConcretaB │ │ClaseConcretaN │
      │ # paso1()     │ │ # paso1()     │ │ # paso1()     │
      │ # paso2()     │ │ # paso2()     │ │ # paso2()     │
      └───────────────┘ └───────────────┘ └───────────────┘
```

```java
public abstract class ClaseAbstracta {

      public void metodoTemplate(){
            this.paso1();
            this.paso2();
      }

      protected abstract void paso1();
      protected abstract void paso2();
}
```

```java
public class ClaseConcretaA extends ClaseAbstracta {

      protected void paso1(){
            //hacer algo
      }

      protected void paso2(){
            //hacer algo
      }
}
```

*(Esquema ajustado respecto de la lectura de la cátedra: ahí, a la clase concreta le falta el `extends`.)*

El **método plantilla** orquesta: sabe qué pasos hay y en qué orden. Los **pasos** los resuelven las clases hijas, que son las que saben cómo hacer cada uno.

| En el patrón | En el ejercicio |
|---|---|
| `ClaseAbstracta` | `EstadoTendencia` |
| `metodoTemplate()` | `detalle(producto)` |
| `paso1()` y `paso2()` | `icono()` y `leyenda(producto)` |
| `ClaseConcretaA`, `B`, `N` | `Normal`, `EnAuge`, `EnTendencia` |

### 3.2 Consideraciones

- El método plantilla **puede no ser `void`**, y los pasos tampoco tienen por qué serlo. Acá `detalle` devuelve un `String`, `icono()` un `Icono` y `leyenda` un `String`.
- **Puede haber sentencias intermedias entre los pasos**, con comportamiento común a todas las clases concretas: es decir, se pueden usar métodos concretos definidos en la clase abstracta. Acá, lo que une los dos pasos con el `" - "`.
- **Los pasos no tienen por qué ser dos.** Pueden ser varios.

💡 **La visibilidad de los pasos.** En la estructura genérica los pasos son `protected`: solo los ve la jerarquía, porque nadie de afuera necesita llamarlos; desde afuera se llama al método plantilla. En el proyecto, `icono()` y `leyenda(producto)` son `public`. Las dos formas funcionan; `protected` es más estricta, porque deja a la vista una sola puerta de entrada.

### 3.3 Qué proporciona su uso

- **Mayor mantenibilidad**, porque el comportamiento de los pasos es fácil de localizar.
- **Alta cohesión** en todas las clases involucradas, la abstracta y las concretas.
- **Extensibilidad** para agregar nuevas clases concretas que definan nuevos comportamientos para los pasos.

### 3.4 Los code smells que evita

| Code smell | Cómo lo evita |
|---|---|
| **Código duplicado** | La parte común (el esqueleto) se escribe una sola vez, en la clase abstracta |
| **Clase Dios** | El algoritmo se reparte: el orden en una clase, cada paso en la suya |
| **Herencia rechazada** | Ver abajo |

Acá cierra el hilo de M3. **Herencia rechazada** era heredar algo para no usarlo. Una forma de entenderlo: con este patrón, lo que la clase abstracta les pide a sus hijas son pasos **abstractos**: no hay nada heredado "de relleno" para ignorar, y cada hija está obligada a dar su versión de cada paso, que el método plantilla efectivamente usa.

---

## 4. Dos aclaraciones que evitan errores 🔴

### 4.1 State y Template Method no van siempre juntos

En este ejercicio aparecieron los dos, uno arriba del otro, porque había lugar para los dos. **Son patrones independientes.** Puede haber State sin Template Method (era el código de M8, y funcionaba), y Template Method sin State.

No te lleves la idea de que uno implica al otro.

### 4.2 Cuándo la herencia sí

A lo largo de la unidad la herencia quedó varias veces mal parada: `LockedAccount`, las subclases de `Producto`. Y entre una clase abstracta y una interfaz, suele convenir la interfaz.

Template Method es **el** caso en que la herencia es la herramienta correcta: el patrón se arma con herencia, porque el método plantilla tiene que vivir, con su cuerpo, en la clase padre. (💡 En Java moderno una interfaz con un método `default` también podría alojarlo, pero no puede protegerlo con `final` ni tener atributos; en la materia se modela con clase abstracta.) Como criterio práctico: si vas a usar herencia, que sea porque hay un comportamiento común real que subir a la clase padre, como acá. Si no lo hay, desconfiá.

> **Molde:** "Subo [el formato del detalle] a la clase abstracta como método plantilla, y dejo en cada estado solo [el ícono y la leyenda], porque priorizo no duplicar la regla del formato: si cambia, toco una sola clase. Pago con que los estados quedan atados a una clase padre."

> 📝 **Para el parcial, si te preguntan:** *"Tenés tres tipos de reporte. Los tres hacen lo mismo en el mismo orden: encabezado, cuerpo y pie; pero cada uno arma esas partes a su manera. ¿Cómo lo modelás?"*
> Con el patrón Template Method: una clase abstracta con un método que llama a `encabezado()`, `cuerpo()` y `pie()` en ese orden, y una clase concreta por tipo de reporte que define los tres pasos. Así el orden está escrito una sola vez (evito código duplicado) y un reporte nuevo es una clase nueva; pago con una jerarquía de herencia.

---

## 5. El dominio, terminado 🟡

```
 ┌────────────────────────────┐  estado   ┌────────────────────────────────────────────┐
 │          Producto          │ ────────► │ «abstract» EstadoTendencia                 │
 ├────────────────────────────┤           ├────────────────────────────────────────────┤
 │ - id, nombre, categoria    │           │ - ventasIniciales, likesIniciales, ...     │
 │ - precioBase               │           ├────────────────────────────────────────────┤
 │ - ventasAcumuladas         │           │ + detalle(producto)        ← plantilla     │
 │ - likes, dislikes          │           │ + icono()                  ← paso          │
 │ - fechaUltimaVenta         │           │ + leyenda(producto)        ← paso          │
 │ - estado                   │           │ + nuevaVentaDe / likePara / dislikePara    │
 ├────────────────────────────┤           │ # iniciarDesde, cambiarEstado, ...EnEste   │
 │ + registrarVenta(cantidad) │           └─────────────────────△──────────────────────┘
 │ + recibirLike()            │                    ┌────────────┼─────────────┐
 │ + recibirDislike()         │               ┌────┴───┐   ┌────┴───┐   ┌─────┴───────┐
 │ + detalle()                │               │ Normal │   │ EnAuge │   │ EnTendencia │
 └─────────────┬──────────────┘               └────────┘   └────────┘   └─────────────┘
               │ comercio                         State: una clase por estado, con sus transiciones
               ▼                                  Template Method: detalle arma, las hijas aportan
        ┌────────────┐
        │  Comercio  │
        └────────────┘
```

Dos patrones, cada uno resolviendo una cosa:

| | State | Template Method |
|---|---|---|
| Problema que resolvió | Un comportamiento que depende de un estado que cambia | Una regla común repetida en varias clases |
| Qué hizo | Una clase por estado; el producto delega | El esqueleto en la clase abstracta; los pasos en las hijas |
| Dónde se ve | `Producto.estado`, `cambiarEstado` | `EstadoTendencia.detalle` |

---

## ✅ Checkpoint

1. ¿Qué regla del enunciado estaba escrita tres veces en el código de M7?
2. Con el código de M7, piden que la leyenda vaya antes que el ícono. ¿Cuántas clases se tocan? ¿Y con el de este módulo?
3. ¿Qué sabe `Normal` del formato del detalle después de este cambio?
4. ¿Por qué `detalle` es `final` en `EstadoTendencia`?
5. `detalle` llama a `icono()`, que es abstracto. ¿Cómo puede funcionar eso?
6. En el patrón, ¿qué es el método plantilla y qué son los pasos? Ubicá cada uno en el ejercicio.
7. Nombrá las tres consideraciones del patrón y decí cuáles se ven en el ejercicio.
8. ¿Qué tres code smells evita Template Method?
9. ¿State y Template Method se usan siempre juntos? Justificá con el código de M8.
10. ¿Por qué acá conviene una clase abstracta y no una interfaz para alojar el método plantilla?
11. Tres importadores de archivos (CSV, JSON, XML) hacen lo mismo: abrir, leer cada registro, validar y guardar. Solo cambia cómo leen. ¿Qué patrón aplicás y qué va en cada clase?

---

## Qué viene después

**M11 — De punta a punta.** El recorrido completo de un pedido por todas las capas, cómo probar el servicio y cómo encarar un problema así en el parcial.

---

**FIN DEL MÓDULO 10**
