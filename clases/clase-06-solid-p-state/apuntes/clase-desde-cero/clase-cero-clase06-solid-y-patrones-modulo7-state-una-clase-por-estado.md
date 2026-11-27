# Clase desde cero — Clase 06 · Módulo 7: State I — una clase por estado

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** la idea central del patrón **State** y su estructura en el ejercicio: una clase abstracta `EstadoTendencia`, una clase concreta por nivel, y `Producto` delegando en su estado.

**Qué no cubre:** quién cambia el estado y cuándo (M8), ni las variantes del patrón (M9).

**Paso intermedio.** El código de este módulo es el del proyecto final salvo en un punto: acá cada estado arma el detalle completo. En M10 eso se mejora. Lo que cambie después está avisado.

## De dónde venís

De M6: un método, `detalle()`, cuyo comportamiento depende del nivel del producto; un nivel que cambia mientras el sistema corre; y dos salidas que no sirvieron.

---

## 1. La idea: convertir el estado en un objeto 🔴

En M6 el nivel del producto era un par de `boolean`. Eran **datos** que el producto miraba para decidir qué hacer.

El patrón State propone otra cosa: que cada nivel sea **un objeto**, con su propia clase y su propio comportamiento. A eso se le dice **cosificar** el comportamiento: lo que era una rama de un `if` pasa a ser una cosa, una clase.

Y el producto, en lugar de **ser** de un nivel, **tiene** un nivel:

```
   Con herencia (M6, no sirve):              Con State:

   el producto ES normal                     el producto TIENE un estado
   ┌─────────────────┐                       ┌──────────┐  estado   ┌──────────┐
   │ ProductoNormal  │                       │ Producto │ ────────► │  Normal  │
   └─────────────────┘                       └──────────┘           └──────────┘
   para cambiar de nivel habría                         cambiar de nivel es
   que cambiarlo de clase                               apuntar a otro objeto
                                             ┌──────────┐  estado   ┌──────────┐
                                             │ Producto │ ────────► │  EnAuge  │
                                             └──────────┘           └──────────┘
                                              (el mismo producto)
```

Eso junta las dos cosas que pedía el final de M6: hay una clase por nivel, y el producto puede cambiar de nivel sin dejar de ser el mismo objeto. Cambiar de nivel es **reemplazar el objeto al que apunta el atributo `estado`**.

### 1.1 El patrón

**State** es un **patrón de comportamiento**.

**Qué hace:**

- Genera una abstracción (una clase) por cada posible estado que pueda tener un objeto.
- Define transiciones entre los posibles estados.

**Cuándo se sugiere usarlo:**

- Cuando el comportamiento de un objeto depende de su estado, y ese estado puede variar en tiempo de ejecución.
- Cuando un método está lleno de sentencias condicionales que dependen del estado del objeto. Esos estados suelen estar representados por varios atributos de distintos tipos: primitivos (`boolean`, `int`…) o enumerados (`enum`).

La segunda viñeta describe, casi palabra por palabra, el `Producto` de M6.

El patrón tiene dos papeles, con nombre:

| Papel | Qué es | En el ejercicio |
|---|---|---|
| **Contexto** | El objeto cuyo comportamiento depende del estado | `Producto` |
| **Estado** | La abstracción común y sus clases concretas | `EstadoTendencia`; `Normal`, `EnAuge`, `EnTendencia` |

**La receta:** mirá qué método está condicionado por el estado, y creá una clase por cada estado posible, cada una con su versión de ese método.

¿Qué método está condicionado acá? `detalle()`.

---

## 2. La estructura 🔴

```
 ┌───────────────────────────┐   estado   ┌─────────────────────────────┐
 │         Producto          │ ─────────► │ «abstract» EstadoTendencia  │
 ├───────────────────────────┤            ├─────────────────────────────┤
 │ - nombre, categoria, ...  │            │ + detalle(producto): String │
 │ - estado: EstadoTendencia │            └──────────────△──────────────┘
 ├───────────────────────────┤               ┌───────────┼────────────┐
 │ + detalle(): String       │          ┌────┴───┐  ┌────┴───┐  ┌─────┴───────┐
 └───────────────────────────┘          │ Normal │  │ EnAuge │  │ EnTendencia │
                                        └────────┘  └────────┘  └─────────────┘
```

### 2.1 La clase abstracta

```java
// Paso intermedio: en M10, detalle deja de ser abstracto.
public abstract class EstadoTendencia {

	public abstract String detalle(Producto producto);   // (el Smart TV 50)

	protected static String formatoPrecio(double precioBase) {   // (250000.0)
		if (precioBase == (long) precioBase) {
			return String.format(Locale.US, "%d", (long) precioBase);
		}
		return String.format(Locale.US, "%s", precioBase);
	}
}
```

- `detalle` recibe el producto por parámetro: el estado necesita sus datos (nombre, comercio, categoría, precio) para armar el texto.
- `formatoPrecio` es un auxiliar: el precio es un `double`, y sin él `250000` se imprimiría como `250000.0`. Va en la clase abstracta porque lo usan dos de los tres estados. Es `protected`: lo ven las clases hijas y nadie más.

### 2.2 Una clase por estado

Cada clase se queda con la rama del `if` que le correspondía:

```java
public final class Normal extends EstadoTendencia {

	@Override
	public String detalle(Producto producto) {
		return Icono.CHART.texto() + " - " + producto.getComercio().getNombre() + " - " + producto.getNombre()
			+ " - " + producto.getCategoria();
	}
}
```

```java
public final class EnAuge extends EstadoTendencia {

	@Override
	public String detalle(Producto producto) {
		String precio = formatoPrecio(producto.getPrecioBase());
		return Icono.ROCKET.texto() + " - " + producto.getComercio().getNombre() + " - " + producto.getNombre()
			+ " (" + producto.getCategoria() + " - " + precio + ")";
	}
}
```

```java
public final class EnTendencia extends EstadoTendencia {

	@Override
	public String detalle(Producto producto) {
		String precio = formatoPrecio(producto.getPrecioBase());
		return Icono.FIRE.texto() + " - " + producto.getNombre() + " - " + producto.getComercio().getNombre()
			+ " (" + producto.getCategoria() + " - " + precio + ")";
	}
}
```

`final`, en una clase, quiere decir que nadie puede heredar de ella. Los estados concretos son el final de la jerarquía.

### 2.3 Los íconos

La clase que traía el enunciado, tal como queda en el proyecto:

```java
public final class Icono {

	public static final Icono CHART = new Icono(new int[]{0x1F4CA});
	public static final Icono ROCKET = new Icono(new int[]{0x1F680});
	public static final Icono FIRE = new Icono(new int[]{0x1F525});

	private final int[] internalEncoding;

	private Icono(int[] internalEncoding) {
		this.internalEncoding = internalEncoding;
	}

	public String texto() {
		return new String(internalEncoding, 0, internalEncoding.length);
	}
}
```

Hay exactamente tres íconos, creados una sola vez; el constructor es privado para que nadie cree otros. Cada uno guarda el número con el que Unicode identifica a su emoji.

💡 En el enunciado, cada ícono está escrito con **dos** números (`0xD83D, 0xDCCA`) en lugar de uno (`0x1F4CA`). Son dos formas de escribir el mismo emoji y dan el mismo resultado. No hay nada de diseño ahí.

### 2.4 El producto delega

```java
// Paso intermedio: los tres métodos de eventos se completan en M8.
@Getter
@Setter
@AllArgsConstructor
@Builder
public class Producto {

	private Long id;
	private Comercio comercio;
	private String nombre;
	private String categoria;
	private double precioBase;
	private int ventasAcumuladas;
	private int likes;
	private int dislikes;
	private EstadoTendencia estado;

	// Todo producto nace en Normal
	public Producto() {
		this.estado = new Normal();
	}

	public void registrarVenta(int cantidad) {   // (3)
		this.ventasAcumuladas += cantidad;
	}

	public void recibirLike() {
		this.likes++;
	}

	public void recibirDislike() {
		this.dislikes++;
	}

	// El producto ya no sabe cómo es su detalle: se lo pide a su estado
	public String detalle() {
		return estado.detalle(this);
	}
}
```

Compará este `Producto` con el de M6. Se fueron los `boolean`, los contadores por nivel y la cadena de `if`. `detalle()` quedó en **una línea**.

```java
Producto tv = new Producto();          // nace con estado = new Normal()
// (se le cargan comercio ElectroMart, nombre Smart TV 50, categoría Electrónicos, precio 250000)

tv.detalle();
// Resultado esperado: 📊 - ElectroMart - Smart TV 50 - Electrónicos

tv.setEstado(new EnAuge());            // por ahora, a mano
tv.detalle();
// Resultado esperado: 🚀 - ElectroMart - Smart TV 50 (Electrónicos - 250000)

tv.setEstado(new EnTendencia());
tv.detalle();
// Resultado esperado: 🔥 - Smart TV 50 - ElectroMart (Electrónicos - 250000)
```

```
// ¿CÓMO FUNCIONA?
// 1. tv.detalle() no decide nada: llama a estado.detalle(this), pasándose a sí mismo.
// 2. "estado" apunta a UN objeto: un Normal, un EnAuge o un EnTendencia. Producto no sabe cuál.
// 3. Ese objeto arma el texto a su manera, con los datos del producto que recibió.
// 4. Es el MISMO producto las tres veces. Lo único que cambió es a qué objeto apunta "estado".
```

Fijate que `Producto` solo conoce a `EstadoTendencia`, la abstracción. No pregunta "¿sos Normal?" en ningún lado. El `if` desapareció: lo reemplazó el polimorfismo.

### 2.5 ⚠️ El builder y el constructor

`Producto` tiene `@Builder`. Cuando se crea un producto con el builder (`Producto.builder()…build()`), Lombok **no pasa por el constructor sin argumentos**. O sea: la línea `this.estado = new Normal()` no se ejecuta, y si no le indicás el estado, queda en `null`. El primer `detalle()` rompe.

Por eso en `DataInitializer` el producto se crea indicando el estado:

```java
Producto smartTv50 =  Producto.builder()
        .nombre("Smart TV 50")
        .categoria("Electrónicos")
        .precioBase(250000)
        .comercio(comercio)
        .estado(new Normal())
        .build();
```

Era la línea que faltaba en el fragmento de M5.

---

## 3. Qué se ganó 🔴

Volvé a la tabla de problemas de M6 y recorrela.

**Extensibilidad.** ¿Un nivel nuevo, "Destacado"? Se escribe la clase `Destacado`, que hereda de `EstadoTendencia` y define su `detalle`. **`Producto` no se toca.** Ni siquiera se entera de que existe un nivel nuevo. Las otras clases de estado, tampoco. Es el principio abierto/cerrado, cumplido.

**Mantenibilidad.** ¿Hay que cambiar la leyenda de En auge? Se abre `EnAuge` y nada más. El comportamiento de cada estado está en un solo lugar, fácil de encontrar, y es imposible romper `Normal` tocando `EnAuge`.

**Testeabilidad.** Cada estado se prueba por separado: creás un `EnTendencia`, le pasás un producto y mirás qué devuelve. No hace falta recorrer ningún camino previo.

**Cohesión.** `Producto` volvió a ocuparse de ser un producto. Cada clase de estado hace una sola cosa.

### 3.1 "¿Tener una clase por estado no lo hace menos extensible?"

Es al revés. Más clases no es menos extensibilidad. La pregunta que mide la extensibilidad es: **¿qué tengo que tocar para agregar algo?**

| | Con `if` (M6) | Con State |
|---|---|---|
| Para sumar un nivel | Modificar `detalle()` y los tres métodos de eventos | Agregar **una** clase |
| ¿Se toca `Producto`? | Sí | No |
| ¿Se pueden romper los otros niveles? | Sí | No |

> **Molde:** "Modelo cada nivel de tendencia como una clase (patrón State) porque el comportamiento del producto depende de un estado que cambia en ejecución. Priorizo la extensibilidad y la mantenibilidad; pago con más clases."

> 📝 **Para el parcial, si te preguntan:** *"Un pedido puede estar Pendiente, En preparación o Enviado, y lo que se puede hacer con él (cancelarlo, modificarlo) depende de eso. ¿Cómo lo modelás?"*
> Con el patrón State: el pedido tiene un atributo `estado`, hay una clase por cada estado posible, y el pedido delega en su estado las operaciones que dependen de él. Lo elijo porque el comportamiento depende de un estado que cambia en ejecución; evito métodos llenos de condicionales y gano extensibilidad, porque un estado nuevo es una clase nueva. Pago con más clases.

---

## 4. La cuenta bloqueada, resuelta 🟡

En M3 quedó pendiente `LockedAccount`: "bloqueada" no era un tipo de cuenta sino un estado.

Ahora tenés la herramienta. La cuenta **tiene** un estado; cuando se bloquea, pasa a apuntar a otro objeto estado, que es el que cambia cómo responde al retiro; cuando se desbloquea, vuelve. Es la misma cuenta todo el tiempo, y nadie tuvo que meter en la jerarquía de cuentas una clase que nunca retira.

---

## Lo que queda abierto

Tres cosas.

**¿Quién cambia el estado?** En el ejemplo se cambió a mano, con `setEstado`. En el sistema real nadie hace eso: el producto tiene que pasar a En auge **solo**, cuando supera las 1000 ventas. ¿Quién se da cuenta, y quién hace el cambio? → M8.

**¿Por qué `EstadoTendencia` es una clase abstracta y no una interfaz?** Hasta acá tiene un método abstracto y un auxiliar. Va a tener más comportamiento propio. → M8 y M10.

**Mirá los tres `detalle`.** Los tres empiezan igual: ícono, espacio, guion, espacio. Esa forma se repite en cada clase. → M10.

---

## ✅ Checkpoint

1. ¿Qué significa "cosificar" el comportamiento?
2. ¿Cuál es la diferencia entre que el producto *sea* de un nivel y que *tenga* un nivel? ¿Por qué eso resuelve el problema de la herencia de M6?
3. ¿En qué dos situaciones se sugiere usar el patrón State?
4. En el ejercicio, ¿quién es el contexto y quiénes son los estados?
5. ¿Por qué `detalle` del estado recibe el producto por parámetro?
6. ¿Qué hace `Producto.detalle()` ahora? ¿Qué sabe `Producto` sobre los niveles?
7. Creás un producto con `Producto.builder().nombre("X").build()` y le pedís el detalle. ¿Qué pasa y por qué?
8. Piden un nivel "Destacado". ¿Qué archivos se crean y cuáles se modifican?
9. ¿Qué principios SOLID se ven cumplidos en esta estructura?
10. Explicá en dos líneas cómo este patrón resuelve la cuenta bloqueada de M3.

---

## Qué viene después

**M8 — State II: las transiciones.** Quién decide que un producto cambia de estado, cómo se cuenta "en este nivel", y la regla de las 24 horas.

---

**FIN DEL MÓDULO 7**
