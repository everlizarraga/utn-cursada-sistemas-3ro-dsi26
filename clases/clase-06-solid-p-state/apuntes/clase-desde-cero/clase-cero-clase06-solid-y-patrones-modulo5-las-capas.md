# Clase desde cero — Clase 06 · Módulo 5: Las capas del Trend Service

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** el Servicio de Tendencias de afuera hacia adentro: el controller con sus cinco endpoints, los DTO, el service y el repositorio. Todo menos el dominio.

**Qué no cubre:** qué es un controller, un service o un repositorio, ni cómo funciona la inyección por constructor. Eso es de la clase 04 y de la preclase 04; acá cada pieza trae solo su línea de recordatorio. Tampoco cubre el dominio (`Producto` y sus niveles): empieza en M6.

**Es un módulo de repaso aplicado.** Si las capas las tenés firmes, se lee rápido. Si no, este es el momento de volver a la clase 04: lo que sigue se apoya en esto.

## De dónde venís

De M0, el enunciado. De M4, el principio de inversión de dependencias.

---

## 1. Por dónde se empieza 🟡

Un servicio se puede construir en dos direcciones:

- **Del dominio hacia afuera:** primero las clases de negocio, después quién las usa.
- **De afuera hacia el dominio:** primero los endpoints (qué se le puede pedir al servicio), después lo que hace falta para responderlos.

Las dos valen. Acá va la segunda, por un motivo práctico: los casos de uso ya están claros en el enunciado, y arrancar por los endpoints deja definido **qué expone el servicio** antes de decidir **cómo lo resuelve**.

Recordatorio de las capas, de afuera hacia adentro:

```
   Postman / un frontend
            │  HTTP + JSON
            ▼
   ┌──────────────────┐   recibe el pedido, llama al service, devuelve la respuesta
   │    Controller    │
   └────────┬─────────┘
            ▼
   ┌──────────────────┐   orquesta el caso de uso: busca, le pide al dominio, guarda, arma el DTO
   │     Service      │
   └───┬──────────┬───┘
       ▼          ▼
 ┌──────────┐  ┌──────────────┐
 │ Dominio  │  │ Repositorio  │   guarda y recupera objetos
 │ Producto │  └──────────────┘
 └──────────┘
```

---

## 2. El controller 🟡

```java
@RestController
@RequestMapping("/trends-service/trends/productos")
public class TrendsProductoController {

	private final TrendProductoService trendProductoService;

	// Inyección por constructor: Spring le pasa el service
	public TrendsProductoController(TrendProductoService trendProductoService) {
		this.trendProductoService = trendProductoService;
	}

	@GetMapping("/{id}")
	public ProductoTrendResponse obtenerPorId(@PathVariable Long id) {   // (1L)
		return trendProductoService.buscarPorId(id);
	}

    @GetMapping
    public List<ProductoTrendResponse> obtenerTodosProductos() {
        return trendProductoService.buscarTodos();
    }

	@PostMapping("/{id}/likes")
	public ProductoFeedbackResponse like(@PathVariable Long id) {   // (1L)
		return trendProductoService.registrarLike(id);
	}

	@PostMapping("/{id}/dislikes")
	public ProductoFeedbackResponse dislike(@PathVariable Long id) {   // (1L)
		return trendProductoService.registrarDislike(id);
	}

	// Simula la llegada del evento VentaRegistrada (M0, sección 4)
	@PostMapping("/ventas/test")
	public ProductoTrendResponse registrarVentaTest(@RequestBody VentaRegistradaEvento evento) {   // (producto 1, 3 unidades)
		trendProductoService.procesarVentaRegistrada(evento);
		return trendProductoService.buscarPorId(evento.productoId());
	}
}
```

Lo que conviene mirar:

- **`@RequestMapping` arriba de la clase.** Todas las rutas empiezan igual, así que ese comienzo se escribe una sola vez. Cada método agrega solo su final.
- **El prefijo `/trends-service`.** El enunciado sugiere rutas que empiezan en `/trends/productos`; acá se les antepone el nombre del servicio. Es una decisión de este proyecto.
- **`@PathVariable`** toma el `{id}` de la ruta y lo deja en el parámetro. **`@RequestBody`** toma el JSON del cuerpo del pedido y lo convierte en un objeto.
- **Cada `POST` de like es un like.** No se manda una cantidad: llamar una vez suma uno. Es una decisión; podría haberse hecho distinto.
- **Los `POST` de like devuelven los totales.** Podrían no devolver nada (`void`). También es una decisión.
- **El controller no hace nada de negocio.** Recibe, le pasa la pelota al service y devuelve. Y no conoce al repositorio: solo al service.

### 2.1 "¿No tiene demasiadas responsabilidades?"

Cinco endpoints en una clase puede sonar a que se rompe el principio de responsabilidad única. No: **todos trabajan sobre lo mismo, los productos.** Es el controller de productos, y lo único que hace con cada pedido es exponerlo y delegar.

Distinto sería si aparecieran endpoints de otra entidad (por ejemplo, likes sobre comercios). Ahí sí convendría otro controller.

### 2.2 `@RequestBody` no valida

Spring convierte el JSON en el objeto **por nombre**: el campo `productoId` del JSON va al componente `productoId` del `record`. Si coinciden, funciona.

⚠️ Si no coinciden (mandás `producto_id`, o te olvidás un campo), Spring **no te dice cuál campo está mal**: según la versión, el dato queda con su valor por defecto (`null` en un objeto, `0` en un número) o el pedido falla con un error genérico. En los dos casos el problema aparece lejos de donde se originó. Mientras no haya validación, el chequeo lo hacés vos, como el `if (evento.cantidadVendida() <= 0)` del service. *(Esto no se pudo ejecutar al armar el material: probalo en tu proyecto.)*

> 🕳️ **Madriguera — validar lo que llega**
> Hay anotaciones para declarar que un campo es obligatorio o que tiene que ser un número positivo, y otra (`@JsonProperty`) para aceptar un nombre distinto en el JSON. Son tema de calidad de código y testing.
> *Volvé al camino — esto se profundiza aparte, otro día.*

> 🕳️ **Madriguera — 500 likes del mismo usuario**
> Tal como está, cualquiera puede llamar al endpoint de likes las veces que quiera. En un sistema real habría que saber quién dio cada like y contar uno por usuario.
> *Volvé al camino — esto se profundiza aparte, otro día.*

---

## 3. Los DTO 🟡

**DTO**, en una línea: un objeto que solo lleva datos entre el servicio y el mundo de afuera, para no exponer las entidades del dominio.

Hay tres.

```java
// Lo que se devuelve al consultar un producto
public record ProductoTrendResponse(
	Long productoId,
	String detalle,
    int likes,
    int dislikes,
    int cantVentas
) {
}
```

```java
// Lo que se devuelve después de un like o un dislike: más chico
public record ProductoFeedbackResponse(
	Long productoId,
	long likesTotales,
	long dislikesTotales
) {
}
```

```java
// Lo que llega cuando se registró una venta
public record VentaRegistradaEvento(
	long productoId,
	int cantidadVendida
) {
}
```

- **`detalle`** es el texto `ícono - leyenda` del enunciado. Es lo que un frontend va a mostrar.
- **`productoId`** es el mismo id que el producto tiene en el Servicio de Ventas (M0, sección 3).
- **Hay dos DTO de salida distintos** porque no toda respuesta necesita lo mismo. Un mismo controller puede usar varios.

### 3.1 DTO es el concepto; `record` es una forma de escribirlo

No son lo mismo. **DTO** es la idea: un objeto que transporta datos. **`record`** es una herramienta de Java que sirve para implementarla. Un DTO también podría ser una clase común con atributos, getters, un constructor que recibe todo y ningún setter.

Y acá cierra algo de la preclase 06: **un DTO es un value object.** No tiene identidad, se define por sus valores y es inmutable. Por eso el `record` le queda justo.

¿Puede un `record` tener lógica? Poder, puede: en Java se le puede agregar un método a casi cualquier cosa. Pero en un DTO **la idea es que no**.

---

## 4. El service: una interfaz y su implementación 🔴

```java
public interface TrendProductoService {

    ProductoTrendResponse buscarPorId(Long idProducto);

    List<ProductoTrendResponse> buscarTodos();

	ProductoFeedbackResponse registrarLike(Long productoId);

	ProductoFeedbackResponse registrarDislike(Long productoId);

	void procesarVentaRegistrada(VentaRegistradaEvento evento);
}
```

*(En el proyecto, `procesarVentaRegistrada` lleva además un comentario de documentación.)*

Volvé al controller y mirá de qué tipo es su atributo: `TrendProductoService`. **La interfaz.** No `TrendProductoServiceImpl`.

Acá está lo que quedó abierto en M4:

```
   ┌──────────────────────────┐          ┌───────────────────────────────┐
   │ TrendsProductoController │ ───────► │ «interface»                   │
   │     (capa de arriba)     │  conoce  │ TrendProductoService          │
   └──────────────────────────┘          └───────────────△───────────────┘
                                                         ╎ implementa
                                         ┌───────────────┴───────────────┐
                                         │   TrendProductoServiceImpl    │
                                         │   @Service                    │
                                         └───────────────────────────────┘
```

Es el **principio de inversión de dependencias**: el módulo de alto nivel (el controller) no depende del de bajo nivel (la implementación). Los dos dependen de una abstracción. Y Spring hace la inyección: busca una clase marcada con `@Service` que cumpla esa interfaz, la instancia y se la pasa al controller.

Si esa clase no existiera, el proyecto no arrancaría: Spring avisa que no encontró ningún *bean* de ese tipo.

**Bean:** un objeto que Spring crea y administra por vos, y que puede inyectar donde se lo pidan.

`@Service`, `@Repository` y `@RestController` son variantes de una misma anotación más general, `@Component`: todas le dicen a Spring "esta clase la instanciás vos, y te encargás de pasarle lo que necesita". Las variantes existen para que se lea qué papel cumple cada clase.

⚠️ No las confundas con `@Getter` y `@Setter`. Esas son de **Lombok**, otra herramienta, y hacen otra cosa: generan métodos al compilar. `@Service` no agrega ningún método.

El sufijo `Impl` es la costumbre en Spring para nombrar a la clase que implementa una interfaz.

> 📝 **Para el parcial, si te preguntan:** *"¿Por qué el controller conoce una interfaz del service y no la clase concreta?"*
> Porque aplico el principio de inversión de dependencias: el controller depende de una abstracción, y la implementación se le inyecta. Priorizo el bajo acoplamiento (puedo cambiar o simular la implementación sin tocar el controller); pago con un archivo más por service.

### 4.1 La implementación

```java
@Service
public class TrendProductoServiceImpl implements TrendProductoService {

	private final ProductoRepository productoRepository;
	private final ComercioRepository comercioRepository;

	public TrendProductoServiceImpl(ProductoRepository productoRepository, ComercioRepository comercioRepository) {
		this.productoRepository = productoRepository;
		this.comercioRepository = comercioRepository;
	}

    @Override
    public ProductoTrendResponse buscarPorId(Long idProducto) {   // (1L)
        Producto producto = obtenerProducto(idProducto);
        return mapear(producto);
    }

    @Override
    public List<ProductoTrendResponse> buscarTodos() {
        return productoRepository.findAll().stream()
            .map(this::mapear)
            .collect(Collectors.toList());
    }

	// Busca, le pide al dominio, guarda y arma la respuesta
	@Override
	public ProductoFeedbackResponse registrarLike(Long productoId) {   // (1L)
		Producto producto = obtenerProducto(productoId);
		producto.recibirLike();
		productoRepository.save(producto);
		return mapearFeedback(producto);
	}

	@Override
	public ProductoFeedbackResponse registrarDislike(Long productoId) {   // (1L)
		Producto producto = obtenerProducto(productoId);
		producto.recibirDislike();
		productoRepository.save(producto);
		return mapearFeedback(producto);
	}

	@Override
	public void procesarVentaRegistrada(VentaRegistradaEvento evento) {   // (producto 1, 3 unidades)
		if (evento.cantidadVendida() <= 0) {
			throw new BusinessException("La cantidad vendida debe ser mayor a cero");
		}
		Producto producto = obtenerProducto(evento.productoId());
		producto.registrarVenta(evento.cantidadVendida());
		productoRepository.save(producto);
	}

	// Entidad de dominio → DTO de salida
	private ProductoTrendResponse mapear(Producto producto) {
		return new ProductoTrendResponse(
                producto.getId(),
                producto.detalle(),
                producto.getLikes(),
                producto.getDislikes(),
                producto.getVentasAcumuladas()
		);
	}

	private ProductoFeedbackResponse mapearFeedback(Producto producto) {
		return new ProductoFeedbackResponse(
			producto.getId(),
			producto.getLikes(),
			producto.getDislikes()
		);
	}

	// Si no existe, corta con un 404
	private Producto obtenerProducto(Long productoId) {   // (1L)
		return productoRepository.findById(productoId)
			.orElseThrow(() -> new ResourceNotFoundException("Producto no encontrado"));
	}
}
```

```
// ¿CÓMO FUNCIONA? (un like al producto 1)
// 1. obtenerProducto(1) le pide el producto al repositorio. findById devuelve un Optional:
//    si viene vacío, orElseThrow lanza ResourceNotFoundException → el cliente recibe un 404.
// 2. producto.recibirLike(): el service NO suma el like. Se lo pide al dominio.
// 3. save(producto): se guarda el cambio.
// 4. mapearFeedback arma el DTO. Del service para afuera salen DTO, nunca entidades.
```

Cuatro cosas para mirar:

- **El service orquesta; no decide.** Busca, guarda y traduce. Todo lo que es regla de negocio (qué pasa cuando llega un like, cómo es el detalle) lo hace `Producto`. Eso es lo opuesto a un **modelo anémico**, que es aquel en el que las entidades solo tienen getters y setters y toda la lógica vive en los services.
- **Las excepciones "se patean".** El service lanza `ResourceNotFoundException` o `BusinessException` y no las atrapa. Las atrapa el `GlobalExceptionHandler`, que las convierte en un 404 o en un 400.
- **`save` acá es una actualización.** El producto ya existía; se guarda con sus cambios.
- **`ComercioRepository` se inyecta y no se usa.** Queda así en el proyecto: la importación de comercios está pendiente.

⚠️ **Una consulta no escribe.** `mapear` solo arma el DTO. Si adentro llamara a `save`, cada `GET` estaría modificando el repositorio, y en este repositorio en memoria eso además cambia el orden de la lista. Consultar y modificar son cosas distintas.

⚠️ **Los errores que no son tuyos salen como 500.** El `GlobalExceptionHandler` de este proyecto tiene un manejador genérico que atrapa cualquier excepción no prevista, incluidas las del propio Spring. Un JSON mal formado, un id que no es un número o una ruta que no existe responden **500**, no 400 ni 404.

### 4.2 `procesarVentaRegistrada` no es código de prueba

Lo descartable es el **endpoint** `/ventas/test`. El método del service es el definitivo: el día que exista el broker, quien lo llame ya no va a ser el controller sino el componente que reciba el evento, y el método no cambia.

Por eso está en la interfaz del service con ese nombre, y no "registrarVentaDePrueba".

### 4.3 ¿Dónde se convierte a DTO?

Acá, en el service. No es la única opción válida: puede hacerse en el controller, y la costumbre cambia según el lenguaje y el equipo. Un criterio que sirve en un lenguaje con tipos fuertes como Java:

- entre el **service y el controller**, conviene hablar con DTO;
- entre **services** (uno que llama a otro), conviene hablar con entidades de dominio.

Los métodos auxiliares privados (`mapear`, `obtenerProducto`) van en el mismo service sin problema.

---

## 5. El repositorio y los datos iniciales 🟢

```java
public interface ProductoRepository {

	List<Producto> findAll();

	Optional<Producto> findById(Long id);

	Producto save(Producto producto);

	void delete(Producto producto);
}
```

Su implementación, `InMemoryProductoRepository`, guarda los productos en una lista en memoria, como en la clase 04. No tiene nada nuevo; está en el snapshot. Hay también un `ComercioRepository`, igual.

Como este servicio no da de alta productos, alguien tiene que cargarlos al arrancar. Lo hace `DataInitializer`, con los datos de prueba del enunciado:

```java
// Fragmento de DataInitializer (paso intermedio: el archivo completo está en M8)
Comercio comercio = new Comercio();
comercio.setNombre("ElectroMart");
comercioRepository.save(comercio);

Producto smartTv50 =  Producto.builder()
        .nombre("Smart TV 50")
        .categoria("Electrónicos")
        .precioBase(250000)
        .comercio(comercio)
        // ... (falta una línea: se completa en M7)
        .build();
productoRepository.save(smartTv50);
```

Hace de cuenta que esos datos ya se importaron del Servicio de Ventas.

---

## 6. Lo que ya se puede hacer con esto 🟡

Todavía falta el dominio, y sin embargo ya hay algo valioso: **la interfaz del servicio está definida.** Se sabe qué rutas tiene, qué espera recibir cada una y qué devuelve.

Con eso solo, ya se le puede decir a otro equipo (el del frontend, por ejemplo) "nos vas a llamar así y te vamos a contestar esto". Y se puede levantar un **servidor simulado** (*mock server*): un servidor de prueba que responde a esas rutas con datos fijos, escritos a mano, sin lógica real. Sirve para que el otro equipo avance sin esperar a que el servicio esté terminado.

Es lo mismo que el *mocking* de la preclase 04, pero aplicado a un servidor entero en lugar de a un objeto.

Tenelo presente para el TPA: desde la Entrega 2 se piden servidores simulados.

---

## 7. `Producto`, hasta acá 🟡

El service ya le pide cosas a `Producto`. Esto es lo que tiene que existir:

```java
// Paso intermedio: atributos y firmas (así no compila todavía: faltan los cuerpos, que son el tema de M6 a M8).
@Getter
@Setter
@AllArgsConstructor
@Builder
public class Producto {

	private Long id;
	private Comercio comercio;
	private String nombre;
	private String categoria;        // solo el nombre: es lo único que se importa
	private double precioBase;
	private int ventasAcumuladas;
	private int likes;
	private int dislikes;

	public void registrarVenta(int cantidad) { /* ? */ }   // (3)
	public void recibirLike() { /* ? */ }
	public void recibirDislike() { /* ? */ }
	public String detalle() { /* ? */ }
}
```

Las cuatro anotaciones de arriba son de Lombok: generan los getters, los setters, un constructor con todos los atributos y un **builder** (la forma `Producto.builder().nombre(...).build()` que usa `DataInitializer`).

`Comercio` es mínimo: `id` y `nombre`, con getters y setters.

---

## Lo que queda abierto

Los tres primeros métodos parecen fáciles: sumar uno, sumar uno, sumar la cantidad.

El cuarto es el problema que quedó planteado en M0: `detalle()` tiene que devolver una cosa si el producto está en Normal, otra si está En auge y otra si está En tendencia. Y de paso, alguien tiene que decidir **cuándo** el producto cambia de nivel.

---

## ✅ Checkpoint

1. ¿Qué ventaja tiene empezar un servicio por sus endpoints?
2. ¿Por qué el controller de productos, con cinco endpoints, no rompe el principio de responsabilidad única?
3. Mandás `{"producto_id": 1, "cantidadVendida": 3}` al endpoint de ventas. ¿Qué puede pasar, y por qué nadie te avisa cuál es el campo equivocado?
4. ¿Qué diferencia hay entre "DTO" y "`record`"? ¿Por qué un DTO es un value object?
5. ¿Dónde se ve el principio de inversión de dependencias en este servicio?
6. ¿Qué le indica `@Service` a Spring? ¿En qué se diferencia de `@Getter`?
7. En `registrarLike`, ¿quién suma el like: el service o el producto? ¿Por qué importa?
8. ¿Qué problema habría si `mapear` guardara el producto en el repositorio?
9. El día que exista el broker, ¿qué desaparece y qué queda igual?
10. ¿Qué es un servidor simulado y qué hace falta tener definido para armarlo?

---

## Qué viene después

**M6 — El detalle con `if`.** La primera solución que se le ocurre a cualquiera. Funciona. Y vas a ver por qué no alcanza.

---

**FIN DEL MÓDULO 5**
