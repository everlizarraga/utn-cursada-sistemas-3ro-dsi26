# Clase desde cero — Clase 06 · Módulo 8: State II — las transiciones

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** la segunda mitad del patrón State: las **transiciones**. Quién decide que el producto cambia de estado, cómo se cuenta "en este nivel", los bordes de cada regla, los umbrales configurables y la regla de las 24 horas, con su límite.

**Qué no cubre:** las variantes del patrón y la discusión sobre compartir estados (M9). El formato del detalle (M10).

**Paso intermedio.** Al terminar este módulo, las clases quedan iguales a las del proyecto final salvo por `detalle`, que se termina en M10.

## De dónde venís

De M7: `Producto` tiene un `estado` y le delega `detalle()`. El estado se cambiaba a mano.

**Transición:** el paso de un estado a otro.

---

## 1. Quién decide el cambio 🔴

Hay tres hechos que pueden hacer cambiar de nivel a un producto: una **venta**, un **like** y un **dislike**. Los tres le llegan al producto (M5: el service llama a `registrarVenta`, `recibirLike`, `recibirDislike`).

¿Quién decide si, con ese hecho, corresponde cambiar de estado? Hay dos candidatos.

**El producto.** Tendría que saber las reglas de todos los niveles: "si estoy en Normal y pasé las 1000…, si estoy en auge y…". Es volver a M6: los `if` por nivel, de nuevo en `Producto`.

**El estado.** Cada estado conoce **sus** reglas de salida, y solo esas. `Normal` sabe que se sale con más de 1000 ventas; no sabe nada de dislikes ni de likes.

Gana el segundo. El reparto queda así:

> **El producto avisa. El estado decide.**

`Producto` le avisa a su estado de cada hecho, sin opinar. El estado mira si se cumplió su condición y, si se cumplió, **le cambia el estado al producto**.

```java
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
	private LocalDateTime fechaUltimaVenta;
	private EstadoTendencia estado;

	public Producto() {
		this.estado = new Normal();
	}

	// Cada hecho: se registra en el producto y se le avisa al estado
	public void registrarVenta(int cantidad) {   // (3)
		this.ventasAcumuladas += cantidad;
		this.estado.nuevaVentaDe(this);
		this.fechaUltimaVenta = LocalDateTime.now();
	}

	public void recibirLike() {
		this.likes++;
		this.estado.likePara(this);
	}

	public void recibirDislike() {
		this.dislikes++;
		this.estado.dislikePara(this);
	}

	public String detalle() {
		return estado.detalle(this);
	}
}
```

Esta es la versión final de `Producto`. Los totales (`ventasAcumuladas`, `likes`, `dislikes`) siguen siendo del producto: son datos suyos, valen en cualquier nivel. `fechaUltimaVenta` es para la regla de las 24 horas (sección 7).

---

## 2. Contar "en este estado" 🔴

Las reglas dicen "1000 ventas **en este nivel**". Cada estado necesita saber cuánto pasó desde que el producto entró en él.

### 2.1 Primera forma: un contador en el estado

La más directa: el estado tiene su propio contador, que arranca en cero cuando el estado se crea.

```java
// Paso intermedio: esta forma se reemplaza en 2.2
public final class Normal extends EstadoTendencia {

	private int ventasEnEsteEstado = 0;

	@Override
	public void nuevaVentaDe(Producto producto) {
		ventasEnEsteEstado++;
		if (ventasEnEsteEstado > 1000) {
			producto.setEstado(new EnAuge());
		}
	}
}
```

La última línea es el corazón del patrón: **el estado `Normal` crea el estado siguiente y se lo asigna al producto.** A partir de ahí, el producto apunta a un `EnAuge`, que nace con sus contadores en cero.

Tiene un problema: suma **de a uno**. Pero una venta trae una cantidad: `registrarVenta(3)` son tres unidades vendidas, y este contador sumaría una.

### 2.2 La forma del proyecto: una foto al entrar

El producto ya lleva los totales. Entonces el estado no necesita contar por su cuenta: le alcanza con **recordar cuánto había cuando entró** y restar.

```
   ventas totales del producto:   0 ─────────── 1001 ─────────────── 1400
                                  │              │                     │
                                  └── Normal ────┘                     │
                                                 │                     │
                                     entra a En auge                 ahora
                                     foto: ventasIniciales = 1001
                                                 └──── 1400 − 1001 = 399 ventas EN ESTE ESTADO
```

```java
// Paso intermedio: detalle se termina en M10. Todo lo demás ya es final.
public abstract class EstadoTendencia {
	private long ventasIniciales;
	private long likesIniciales;
	private long dislikesIniciales;

	public abstract String detalle(Producto producto);

	// Los tres avisos que recibe un estado
	public abstract void likePara(Producto producto);

	public abstract void dislikePara(Producto producto);

	public abstract void nuevaVentaDe(Producto producto);

	// La foto: cuánto llevaba el producto al entrar a este estado
	protected final void iniciarDesde(Producto producto) {
		this.ventasIniciales = producto.getVentasAcumuladas();
		this.likesIniciales = producto.getLikes();
		this.dislikesIniciales = producto.getDislikes();
	}

	// Lo ocurrido desde la foto
	protected final long ventasEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getVentasAcumuladas() - this.ventasIniciales);
	}

	protected final long likesEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getLikes() - this.likesIniciales);
	}

	protected final long dislikesEnEsteEstado(Producto producto) {
		return Math.max(0, producto.getDislikes() - this.dislikesIniciales);
	}

	// La transición: toma la foto del estado nuevo y se lo asigna al producto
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

Notas cortas:

- `final` en un método quiere decir que las clases hijas no lo pueden redefinir. Estos métodos son la maquinaria común, igual para todos los estados.
- `Math.max(0, …)` evita que la resta dé negativa si alguien modifica los totales a mano.

El efecto es el mismo que con el contador: al cambiar de estado, la cuenta arranca de cero. Lo que cambia:

- **Cuenta bien las ventas de a varias**, porque mira el total del producto, que ya sumó la cantidad.
- **La transición está en un solo lugar**, `cambiarEstado`. Ningún estado hace `producto.setEstado(...)` por su cuenta, así que ninguno puede olvidarse de tomar la foto.

**Y acá se responde lo que quedó abierto en M7:** `EstadoTendencia` es una clase abstracta y no una interfaz porque **tiene comportamiento y datos propios**, comunes a todos los estados: la foto, las tres restas y `cambiarEstado`.

### 2.3 Por qué el contador tiene que arrancar de cero

Supongamos que no arrancara. Seguí este recorrido:

1. El producto está en Normal con 0 ventas. Vende 1001. Pasa a En auge.
2. En auge no vende nada, pero recibe 5.000 dislikes. Vuelve a Normal.
3. En Normal vende **una** unidad. Total: 1002.

Si se contaran las ventas totales, 1002 supera 1000 y el producto saltaría a En auge **con una sola venta**. Mal: la regla pide más de 1000 ventas en este nivel, y en esta vuelta por Normal hizo una.

Con la foto, al volver a Normal se anota `ventasIniciales = 1001`. La venta siguiente da 1002 − 1001 = 1. Sigue en Normal.

---

## 3. Las tres transiciones 🔴

En los tres estados, `detalle` queda como en M7; acá va lo nuevo.

### 3.1 Normal

```java
public final class Normal extends EstadoTendencia {
    @Setter
    private static int ventasMinimasParaAscender = 1000;

	// detalle(producto): como en M7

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

De Normal se sale por una sola cosa: las ventas. Los likes y los dislikes no le cambian nada.

### 3.2 En auge

```java
public final class EnAuge extends EstadoTendencia {
    @Setter
    private static int ventasMinimasParaAscender = 50000;

    @Setter
    private static int likesMinimasParaAscender = 20000;

    @Setter
    private static int dislikesMinimosParaDescender = 5000;

	// detalle(producto): como en M7

	private boolean cumpleParaEnTendencia(Producto producto) {
		return ventasEnEsteEstado(producto) > ventasMinimasParaAscender
                && likesEnEsteEstado(producto) > likesMinimasParaAscender;
	}

	private void promoverSiCorresponde(Producto producto) {
		if (cumpleParaEnTendencia(producto)) {
			cambiarEstado(producto, new EnTendencia());
		}
	}

	@Override
	public void likePara(Producto producto) {
		promoverSiCorresponde(producto);
	}

	@Override
	public void dislikePara(Producto producto) {
		if (dislikesEnEsteEstado(producto) >= dislikesMinimosParaDescender) {
			cambiarEstado(producto, new Normal());
		}
	}

	@Override
	public void nuevaVentaDe(Producto producto) {
		promoverSiCorresponde(producto);
	}
}
```

Es el estado con más salidas: sube a En tendencia o baja a Normal.

Para subir hacen falta **dos** condiciones a la vez. La que falte la puede completar cualquiera de los dos hechos: a veces la última es una venta, a veces un like. Por eso los dos avisos llaman al mismo método, `promoverSiCorresponde`.

### 3.3 Los bordes

El enunciado elige las palabras con cuidado, y el código las respeta:

| El enunciado dice | Se lee como | En el código | Ejemplo |
|---|---|---|---|
| "**supera** las 1000 ventas" | Más de 1000 | `>` | Con 1000 sigue en Normal; con 1001 pasa a En auge |
| "**supera** las 50.000 ventas" y "**más de** 20.000 likes" | Más de, en las dos | `>` y `>` | 50.000 ventas y 20.001 likes: sigue en auge. 50.001 y 20.001: En tendencia |
| "**recibe** 5.000 dislikes" | Al llegar a 5.000 | `>=` | Con 4.999 sigue en auge; el dislike número 5.000 lo baja |

⚠️ Es un error fácil: escribir `>` donde iba `>=`, o al revés. En un parcial, mirá el verbo del enunciado.

### 3.4 "Más de 20.000 likes": ¿cuáles likes?

El enunciado dice "supera las 50.000 ventas acumuladas **en ese nivel de tendencia** y tiene más de 20.000 likes". Lo de "en ese nivel" está pegado a las ventas. Para los likes se puede leer de dos formas:

- **Los likes totales** del producto, desde que existe.
- **Los likes desde que entró en auge.**

El proyecto usa la segunda: compara `likesEnEsteEstado(producto)`. Es coherente con el resto (todo se cuenta desde que se entró al estado), y tiene una consecuencia práctica: **los likes que el producto recibió estando en Normal no cuentan** para subir a En tendencia.

Es un buen ejemplo de enunciado ambiguo. Lo que se espera de vos en un caso así es que **elijas una lectura y la digas**.

💡 Podés cruzarte la otra lectura (likes totales). No está "mal": es otra interpretación del mismo enunciado.

---

## 4. Avisos que un estado no usa 🟡

Mirá de nuevo `Normal`: `likePara` y `dislikePara` están vacíos.

En M3 quedó instalada una alarma: *"si implementás un método solo para dejarlo vacío, frená"*. ¿Esto rompe el principio de sustitución de Liskov?

La respuesta honesta es: **depende de cómo se implemente y de qué se espere del método.**

Pensá qué promete `likePara`. No promete "cambiar el estado". Promete algo más modesto: **"te aviso que llegó un like; hacé lo que corresponda"**. Y para `Normal`, lo que corresponde es nada. No lanza una excepción, no sorprende a nadie: quien le avisa a un estado no espera ningún resultado en particular. Cualquier estado se puede poner en lugar de otro y el programa sigue funcionando bien.

Compará con `LockedAccount.withdraw()`: ahí quien llama **sí** espera que la plata salga, y recibe una excepción. Esa es la diferencia.

Es una lectura defendible, no un veredicto: el criterio es "depende de cómo se implemente", y esta herencia admite mejoras (por ejemplo, la variante de abajo). Si en el parcial te lo marcan, la respuesta va por ahí: qué promete el método, y por qué no hacer nada no sorprende a quien lo llama.

💡 Hay otra forma de escribirlo que vas a ver seguido: en lugar de declarar los tres avisos como `abstract`, se los deja en la clase abstracta **con el cuerpo vacío**, y cada estado redefine solo los que le interesan. `Normal` ni los mencionaría. Con `abstract`, en cambio, cada estado nuevo está obligado a pensar qué hace con cada aviso. Son dos decisiones válidas.

---

## 5. ¿Y el estado viejo? 🟢

Cuando `Normal` ejecuta `cambiarEstado(producto, new EnAuge())`, el producto deja de apuntar a ese objeto `Normal`. Nadie más lo apuntaba.

En Java, un objeto al que no apunta nadie queda a disposición del **recolector de basura** (*garbage collector*), el mecanismo que libera sola la memoria de los objetos que ya no se usan. No hay que hacer nada.

Dicho de otro modo: el estado se "desreferencia a sí mismo". Es lo último que hace.

Y si el producto vuelve a Normal más adelante, no revive el objeto de antes: se crea un `Normal` **nuevo**, con su foto nueva.

---

## 6. Los umbrales no van sueltos en el código 🔴

En M6 los números `1000`, `50000`, `20000` y `5000` estaban escritos en medio de las condiciones. Acá son atributos con nombre:

```java
@Setter
private static int ventasMinimasParaAscender = 1000;
```

Dos ventajas.

**Se entiende qué son.** `ventasEnEsteEstado(producto) > ventasMinimasParaAscender` se lee solo. `> 1000`, no.

**Se pueden cambiar.** Acá `@Setter` va arriba del atributo y genera solo ese setter (arriba de la clase, como en `Producto`, genera uno por cada atributo). El resultado es `Normal.setVentasMinimasParaAscender(…)`. Eso sirve sobre todo para **probar**: nadie quiere hacer 50.001 ventas para ver un cambio de estado. En una prueba se baja el umbral a un número chico y listo.

**`static`** quiere decir que el atributo es **de la clase**, no de cada objeto. Hay un solo `ventasMinimasParaAscender` para todos los `Normal` que existan. Si lo cambiás, cambia para todos a la vez, incluidos los que ya estaban creados. Tiene sentido: la regla es la misma para todos los productos.

Es lo que hace `DataInitializer`, que ahora sí va completo. `@Configuration` con un `@Bean` de tipo `CommandLineRunner` le dice a Spring "ejecutá este bloque una vez, apenas arranca la aplicación": es el cargador de datos iniciales de la clase 04.

```java
@Configuration
public class DataInitializer {

	private final ComercioRepository comercioRepository;
    private final ProductoRepository productoRepository;

	public DataInitializer(ComercioRepository comercioRepository, ProductoRepository productoRepository) {
		this.comercioRepository = comercioRepository;
        this.productoRepository = productoRepository;
	}

    @Bean
    CommandLineRunner cargarDatosIniciales() {
        return args -> {
            Comercio comercio = new Comercio();
            comercio.setNombre("ElectroMart");
            comercioRepository.save(comercio);

            Producto smartTv50 =  Producto.builder()
                    .nombre("Smart TV 50")
                    .categoria("Electrónicos")
                    .precioBase(250000)
                    .comercio(comercio)
                    .estado(new Normal())
                    .build();
            productoRepository.save(smartTv50);

            // Umbrales chicos, para poder ver los cambios de estado a mano
            Normal.setVentasMinimasParaAscender(3);
            EnAuge.setLikesMinimasParaAscender(2);
            EnAuge.setVentasMinimasParaAscender(5);
            EnAuge.setDislikesMinimosParaDescender(4);
        };
	}
}
```

⚠️ Ojo con esto al probar: **el proyecto arranca con los umbrales bajos**, no con los del enunciado. Los del enunciado (1000, 50.000, 20.000, 5.000) son los valores por defecto del código, y `DataInitializer` los pisa al arrancar.

> 📝 **Para el parcial, si te preguntan:** *"¿Dónde ponés los valores 1000, 50.000 y 5.000 del enunciado?"*
> Como atributos con nombre en el estado que los usa, no como números sueltos en las condiciones; y de clase (`static`), porque la regla es la misma para todos los productos. Priorizo la mantenibilidad y la testeabilidad: se entiende qué es cada número y puedo bajarlo en un test. Pago con que un cambio afecta a todas las instancias a la vez.

---

## 7. La regla de las 24 horas 🟡

Falta la salida de En tendencia: *"si el producto no registra ventas durante las últimas 24 horas, volverá a considerarse Normal"*.

Es distinta de las demás. Las otras transiciones las dispara **algo que pasa** (llega una venta, llega un like). Esta la dispara que **no pase nada**: es el paso del tiempo.

```java
public final class EnTendencia extends EstadoTendencia {

	// detalle(producto): como en M7

	@Override
	public void likePara(Producto producto) {
		volverANormalSiNoTieneVentasRecientes(producto);
	}

	@Override
	public void dislikePara(Producto producto) {
		volverANormalSiNoTieneVentasRecientes(producto);
	}

	@Override
	public void nuevaVentaDe(Producto producto) {
		volverANormalSiNoTieneVentasRecientes(producto);
	}

	private void volverANormalSiNoTieneVentasRecientes(Producto producto) {
		LocalDateTime fechaUltimaVenta = producto.getFechaUltimaVenta();
		LocalDateTime hace24Horas = LocalDateTime.now().minusHours(24);
		if (fechaUltimaVenta == null || !fechaUltimaVenta.isAfter(hace24Horas)) {
			cambiarEstado(producto, new Normal());
		}
	}
}
```

Cada vez que le llega un aviso, cualquiera, `EnTendencia` aprovecha para mirar el reloj: si la última venta fue hace más de 24 horas (o nunca hubo una), vuelve a Normal.

### 7.1 El orden importa

Volvé a `registrarVenta`, en `Producto`:

```java
this.ventasAcumuladas += cantidad;
this.estado.nuevaVentaDe(this);                 // 1º: el estado revisa
this.fechaUltimaVenta = LocalDateTime.now();    // 2º: se anota la fecha de ESTA venta
```

⚠️ Si las dos últimas líneas estuvieran al revés, la regla **nunca** se cumpliría al llegar una venta: el estado miraría la fecha y siempre vería una venta "de hace cero segundos", la que acaba de entrar. Un producto con tres días sin vender recibiría una venta y seguiría En tendencia.

Es un error que no rompe nada a la vista: compila, los demás casos andan. Solo aparece si probás ese caso.

### 7.2 El límite de esta solución

Esta versión revisa el reloj **solo cuando llega un aviso**. Si un producto en tendencia deja de venderse y además nadie le da like ni dislike, nadie revisa nada, y **se queda En tendencia** para siempre.

No es un descuido: es hasta donde se llega con lo visto. Para resolverlo bien hace falta algo que revise los productos **cada cierto tiempo**, sin esperar a que pase algo: una tarea programada.

Hay además un detalle fino. La venta que hace volver al producto a Normal ya estaba sumada al total cuando se tomó la foto, así que **no cuenta** para las 1000 ventas del nuevo paso por Normal. Con una tarea programada no pasaría: el producto ya estaría en Normal cuando llegue esa venta.

> 🕳️ **Madriguera — tareas programadas**
> Spring permite marcar un método para que se ejecute solo cada cierto tiempo. Es el tema de la clase siguiente, sobre este mismo servicio.
> *Volvé al camino — esto se profundiza aparte, otro día.*

---

## 8. Las transiciones, completas 🔴

```
                 venta: más de 1000 en este estado             venta o like: más de 50.000 ventas
                                                               y más de 20.000 likes en este estado
   ┌──────────┐ ──────────────────────────────► ┌──────────┐ ──────────────────────────► ┌───────────────┐
   │  Normal  │                                 │  EnAuge  │                             │  EnTendencia  │
   └──────────┘ ◄────────────────────────────── └──────────┘                             └───────────────┘
        ▲         dislike: al llegar a 5.000                                                     │
        │         en este estado                                                                 │
        └────────────────────────────────────────────────────────────────────────────────────────┘
                    cualquier aviso, si la última venta fue hace más de 24 horas
```

| Estado | Venta | Like | Dislike |
|---|---|---|---|
| `Normal` | ¿Sube a En auge? | Nada | Nada |
| `EnAuge` | ¿Sube a En tendencia? | ¿Sube a En tendencia? | ¿Baja a Normal? |
| `EnTendencia` | ¿Pasaron 24 h? | ¿Pasaron 24 h? | ¿Pasaron 24 h? |

Las transiciones pueden ir para adelante o para atrás, y desde un estado se puede ir a varios. El patrón no pone límites: cada estado define a dónde se puede ir desde él.

> 📝 **Para el parcial, si te preguntan:** *"En tu State, ¿quién decide cuándo el producto cambia de estado: el producto o el estado?"*
> El estado: el producto solo le avisa de cada hecho, y cada estado conoce sus propias condiciones de salida y hace el cambio. Si lo decidiera el producto, tendría que conocer las reglas de todos los estados y volvería a llenarse de condicionales. Priorizo la cohesión y la extensibilidad; pago con que los estados conocen al producto y entre sí.

---

## Lo que queda abierto

- **¿Y si pasan 24 horas y no llega ningún aviso?** No se cierra en esta unidad: es la clase siguiente.
- Los estados conocen al producto, y el producto conoce a los estados. **¿No es mucho acoplamiento?** → M9.
- Cada producto tiene **su propio** objeto estado. **¿No se podría compartir uno entre todos?** → M9.

---

## ✅ Checkpoint

1. ¿Quién decide que un producto cambia de estado? ¿Qué papel le queda al producto?
2. ¿Por qué es mala idea que lo decida el producto?
3. El estado guarda una "foto" al entrar. ¿Qué guarda y para qué?
4. ¿Qué hace `cambiarEstado`? ¿Qué pasaría si un estado llamara directo a `producto.setEstado(new EnAuge())` sin pasar por él?
5. Un producto en Normal tiene 1001 ventas totales y su estado guardó `ventasIniciales = 1001`. Vende 500. ¿Cambia de estado?
6. Con 1000 ventas en Normal, ¿pasa a En auge? ¿Y con 5.000 dislikes en auge, vuelve a Normal? Justificá con las palabras del enunciado.
7. Un producto recibió 30.000 likes estando en Normal y después pasó a En auge. ¿Le sirven para subir a En tendencia en este proyecto? ¿Por qué?
8. `Normal` tiene `likePara` vacío. ¿Rompe el principio de sustitución? Comparalo con `LockedAccount`.
9. ¿Por qué `EstadoTendencia` es una clase abstracta y no una interfaz?
10. ¿Qué significa que un umbral sea `static`? ¿Para qué sirve su setter?
11. ¿Por qué en `registrarVenta` se le avisa al estado **antes** de anotar la fecha de la venta?
12. ¿Cuál es el límite de la regla de las 24 horas tal como está resuelta?

---

## Qué viene después

**M9 — State III: el patrón en general.** El acoplamiento entre el producto y sus estados, si los estados se pueden compartir, las tres formas de armar el patrón y qué problemas evita.

---

**FIN DEL MÓDULO 8**
