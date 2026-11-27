# Clase desde cero — Clase 06 · Módulo 11: De punta a punta

> **Versiones del código:** Java 21 · Spring Boot 4.0.5 · Lombok 1.18.42 · Maven 3.9+.

---

## Sobre este documento

**Qué cubre:** el recorrido de un pedido por todo el servicio, cómo probarlo con Postman, los tests que trae el proyecto, con qué se cubre cada caso de prueba obligatorio y un método para encarar un problema de este tipo en el parcial.

**Qué no cubre:** nada nuevo de diseño. Es el módulo que junta todo.

**Sobre las respuestas de Postman.** La aplicación no se pudo levantar en el entorno donde se armó este material (Maven no pudo bajar las dependencias). Las respuestas que figuran son **lo que debería responder** el servicio: salen de ejecutar las clases de dominio con los mismos pasos y los mismos umbrales. Si al probarlo ves otra cosa, confiá en lo que ves y revisalo.

## De dónde venís

De M5: las capas. De M7, M8 y M10: el dominio terminado.

---

## 1. Un pedido, de punta a punta 🔴

Alguien registra una venta de 3 unidades del producto 1, que está en Normal y ya tenía 3 ventas. (Umbral de Normal en el proyecto al arrancar: 3.)

```
 Postman        Controller          ServiceImpl         Repository        Producto          Normal            EnAuge
    │               │                    │                  │                 │                │                 │
    │ POST /ventas/test {1, 3}           │                  │                 │                │                 │
    │──────────────►│                    │                  │                 │                │                 │
    │               │ procesarVentaRegistrada(evento)       │                 │                │                 │
    │               │───────────────────►│                  │                 │                │                 │
    │               │                    │ findById(1)      │                 │                │                 │
    │               │                    │─────────────────►│                 │                │                 │
    │               │                    │◄──── producto ───│                 │                │                 │
    │               │                    │ registrarVenta(3)                  │                │                 │
    │               │                    │───────────────────────────────────►│                │                 │
    │               │                    │                  │   ventas = 6    │                │                 │
    │               │                    │                  │                 │ nuevaVentaDe(producto)           │
    │               │                    │                  │                 │───────────────►│                 │
    │               │                    │                  │                 │                │ 6 > 3: new EnAuge()
    │               │                    │                  │                 │                │ iniciarDesde(producto)
    │               │                    │                  │                 │                │────────────────►│
    │               │                    │                  │                 │◄─ setEstado(enAuge) ─│           │
    │               │                    │                  │                 │ fechaUltimaVenta = ahora         │
    │               │                    │ save(producto)   │                 │                │                 │
    │               │                    │─────────────────►│                 │                │                 │
    │               │ buscarPorId(1)     │                  │                 │                │                 │
    │               │───────────────────►│  findById(1) → producto.detalle() → estado.detalle(producto)          │
    │               │                    │                  │                 │   icono() + " - " + leyenda()    │
    │               │◄── ProductoTrendResponse ──│          │                 │                │                 │
    │◄── 200 + JSON │                    │                  │                 │                │                 │
```

*(Es un diagrama de secuencia usado como apoyo: se lee de arriba hacia abajo, y cada flecha es un mensaje de un objeto a otro.)*

Mirá quién hace qué:

| Quién | Qué hace | Qué **no** sabe |
|---|---|---|
| Controller | Recibe el pedido y delega | Nada de negocio; no conoce al repositorio |
| Service | Busca, le pide al dominio, guarda, arma el DTO | Qué pasa adentro del producto cuando llega una venta |
| `Producto` | Suma la venta y le avisa a su estado | En qué estado está; cuándo hay que cambiar |
| `Normal` | Revisa su condición y hace la transición | Las reglas de los otros estados |
| `EstadoTendencia` | Arma el formato del detalle | Qué ícono y qué leyenda van |

Cada pieza sabe lo suyo y nada más. Eso es lo que hay que poder contar en una revisión del TPA: dónde está cada cosa y por qué está ahí.

---

## 2. Probarlo con Postman 🟡

Levantá el servicio (`mvn spring-boot:run -pl trends-service`, desde la raíz; puerto 8083). El proyecto trae una colección en `trends-service/postman/` para importar.

Recordá los umbrales con los que arranca (M8, `DataInitializer`):

| Regla | En el enunciado | Al arrancar el proyecto |
|---|---|---|
| Normal → En auge | más de 1000 ventas | más de **3** ventas |
| En auge → En tendencia | más de 50.000 ventas y más de 20.000 likes | más de **5** ventas y más de **2** likes |
| En auge → Normal | 5.000 dislikes | **4** dislikes |

La base de todas las rutas es `http://localhost:8083/trends-service/trends/productos`.

### 2.1 Subir hasta En tendencia

| # | Pedido | `detalle` que debería devolver | Por qué |
|---|---|---|---|
| 1 | `GET /1` | `📊 - ElectroMart - Smart TV 50 - Electrónicos` | Recién cargado: Normal |
| 2 | `POST /ventas/test` con 3 unidades | `📊 - ElectroMart - Smart TV 50 - Electrónicos` | 3 no supera 3 |
| 3 | `POST /ventas/test` con 3 unidades | `🚀 - ElectroMart - Smart TV 50 (Electrónicos - 250000)` | 6 supera 3 → En auge. Los contadores arrancan de cero |
| 4 | `POST /1/likes`, tres veces | (devuelve los totales: 3 likes) | 3 likes en auge: supera 2. Faltan las ventas |
| 5 | `POST /ventas/test` con 3 unidades | `🚀 - ElectroMart - Smart TV 50 (Electrónicos - 250000)` | 3 ventas en auge: no supera 5 |
| 6 | `POST /ventas/test` con 3 unidades | `🔥 - Smart TV 50 - ElectroMart (Electrónicos - 250000)` | 6 ventas en auge y 3 likes → En tendencia |

El cuerpo del pedido de ventas:

```json
{
  "productoId": 1,
  "cantidadVendida": 3
}
```

Y la respuesta completa del paso 6 debería ser:

```json
{
  "productoId": 1,
  "detalle": "🔥 - Smart TV 50 - ElectroMart (Electrónicos - 250000)",
  "likes": 3,
  "dislikes": 0,
  "cantVentas": 12
}
```

⚠️ **Los likes, después de entrar en auge.** Si das los likes mientras el producto está en Normal, **no cuentan** para subir a En tendencia (M8, sección 3.4). Si en el paso 4 hubieras dado los likes antes del paso 3, el paso 6 seguiría mostrando 🚀.

### 2.2 Bajar por dislikes

Reiniciá el servicio (los datos están en memoria: al reiniciar, vuelve todo a cero).

| # | Pedido | `detalle` que debería quedar | Por qué |
|---|---|---|---|
| 1 | `POST /ventas/test` con 4 unidades | `🚀 - …` | 4 supera 3 → En auge |
| 2 | `POST /1/dislikes`, tres veces | `🚀 - …` (verlo con `GET /1`) | 3 dislikes: no llega a 4 |
| 3 | `POST /1/dislikes` | `📊 - ElectroMart - Smart TV 50 - Electrónicos` (con `GET /1`) | El cuarto dislike lo baja a Normal |

### 2.3 Los errores

| Pedido | Debería responder | Por qué |
|---|---|---|
| `GET /999` | 404 | `ResourceNotFoundException`: no existe |
| `POST /ventas/test` con `cantidadVendida: 0` | 400 | `BusinessException`: la cantidad debe ser mayor a cero |
| `GET /abc` | 500 | El manejador genérico atrapa el error de Spring (M5) |

---

## 3. Los tests del proyecto 🟡

Hay dos clases de test. Se corren con `mvn test -pl trends-service -am` desde la raíz.

### 3.1 Test de dominio

Prueba `Producto` y los estados directamente, sin Spring, sin HTTP. Es rápido, y es donde se ve la ventaja de los umbrales configurables.

```java
class DominioTrendsServiceTest {

	// Antes de cada test: umbrales chicos
	@BeforeEach
	void setUpUmbrales() {
		Normal.setVentasMinimasParaAscender(10);
		EnAuge.setVentasMinimasParaAscender(20);
		EnAuge.setLikesMinimasParaAscender(5);
		EnAuge.setDislikesMinimosParaDescender(3);
	}

	@Test
	void normal_pasa_a_en_auge_cuando_ventas_superan_mil() {
		Producto producto = productoMinimo();
		producto.registrarVenta(11);
		assertInstanceOf(EnAuge.class, producto.getEstado());
	}

	@Test
	void en_auge_vuelve_a_normal_cuando_dislikes_llegan_a_cinco_mil() {
		Producto producto = productoMinimo();
		producto.setEstado(new EnAuge());
		producto.setVentasAcumuladas(100);
		producto.setDislikes(2);
		producto.recibirDislike();
		assertInstanceOf(Normal.class, producto.getEstado());
	}

	@Test
	void en_auge_pasa_a_en_tendencia_cuando_ventas_y_likes_superan_umbrales() {
		Producto producto = productoMinimo();
		producto.setEstado(new EnAuge());
		producto.setVentasAcumuladas(21);
		producto.setLikes(5);
		producto.recibirLike();
		assertInstanceOf(EnTendencia.class, producto.getEstado());
	}

	@Test
	void en_tendencia_vuelve_a_normal_sin_ventas_en_veinticuatro_horas() {
		Producto producto = productoMinimo();
		producto.setEstado(new EnTendencia());
		producto.setFechaUltimaVenta(LocalDateTime.now().minusHours(25));
		producto.recibirLike();
		assertInstanceOf(Normal.class, producto.getEstado());
	}

	@Test
	void en_tendencia_se_mantiene_si_hubo_venta_reciente() {
		Producto producto = productoMinimo();
		producto.setEstado(new EnTendencia());
		producto.setFechaUltimaVenta(LocalDateTime.now().minusHours(2));
		producto.recibirLike();
		assertInstanceOf(EnTendencia.class, producto.getEstado());
	}

	// Un producto con lo mínimo para poder armar su detalle
	private static Producto productoMinimo() {
		Comercio comercio = new Comercio();
		comercio.setNombre("Comercio");
		Producto producto = new Producto();
		producto.setComercio(comercio);
		producto.setNombre("Producto");
		producto.setCategoria("Cat");
		producto.setPrecioBase(10.0);
		return producto;
	}
}
```

Cómo leerlo:

- **`@BeforeEach`** es un método que se ejecuta antes de cada test. Acá baja los umbrales. Sin eso, el primer test tendría que registrar 1001 ventas. Los nombres de los tests siguen diciendo "mil" y "cinco mil" porque nombran la regla del enunciado; los números reales son los del `@BeforeEach`.
- **`assertInstanceOf(EnAuge.class, producto.getEstado())`** verifica que el estado del producto sea un objeto de la clase `EnAuge`. Es la forma de preguntar "¿en qué estado quedó?".
- **Varios tests ponen el estado a mano** (`setEstado(new EnAuge())`) para arrancar directo en el caso que quieren probar, sin recorrer el camino. Era lo que con los `if` de M6 no se podía hacer.
- ⚠️ Un estado puesto a mano **no pasó por `cambiarEstado`**, así que no tomó la foto: sus valores iniciales quedan en cero y "en este estado" coincide con los totales. Por eso el segundo test carga 2 dislikes en el total, suma uno, y con 3 alcanza el umbral.

Los cinco pasan. Se ejecutaron sobre las clases de dominio.

💡 Podés cruzarte la misma verificación escrita con AssertJ: `assertThat(producto.getEstado()).isInstanceOf(EnAuge.class)`. Es equivalente.

### 3.2 Test de la API

`TrendsServiceApiIntegrationTest` levanta la aplicación completa dentro del test (`@SpringBootTest`) y le hace pedidos HTTP simulados, sin Postman. Un fragmento:

```java
@Test
void registrar_venta_test_endpoint_falla_si_cantidad_no_positiva() throws Exception {
	String body = """
		{
		  "productoId": 1,
		  "cantidadVendida": 0
		}
		""";

	mockMvc.perform(post("/trends-service/trends/productos/ventas/test")
			.contentType(MediaType.APPLICATION_JSON)
			.content(body))
		.andExpect(status().isBadRequest());
}
```

Manda un `POST` con cantidad 0 y espera un 400. Los demás tests de esa clase consultan el producto cargado al arrancar, suman un like y un dislike, y registran ventas, verificando los campos del JSON de respuesta.

Este test no se pudo ejecutar acá: necesita Spring.

> 🕳️ **Madriguera — `MockMvc`**
> Es la herramienta de Spring para hacerle pedidos HTTP a tu aplicación desde un test, sin abrir un puerto de verdad. `perform` hace el pedido y cada `andExpect` verifica algo de la respuesta.
> *Volvé al camino — esto se profundiza aparte, otro día.*

---

## 4. Los cinco casos obligatorios 🔴

| # | Caso del enunciado | Con qué se cubre |
|---|---|---|
| 1 | Recién lanzado: Normal | Postman, paso 1 de 2.1. El test de API consulta el producto recién cargado. `Producto` nace con `new Normal()` (M7) |
| 2 | Pasa a En auge al superar las ventas mínimas | `normal_pasa_a_en_auge_cuando_ventas_superan_mil` · Postman, pasos 2 y 3 |
| 3 | Baja a Normal por exceso de dislikes | `en_auge_vuelve_a_normal_cuando_dislikes_llegan_a_cinco_mil` · Postman, 2.2 |
| 4 | Pasa a En tendencia por ventas y likes | `en_auge_pasa_a_en_tendencia_cuando_ventas_y_likes_superan_umbrales` · Postman, pasos 4 a 6 |
| 5 | Vuelve a Normal por 24 horas sin ventas | `en_tendencia_vuelve_a_normal_sin_ventas_en_veinticuatro_horas` (y su contracara, `en_tendencia_se_mantiene_si_hubo_venta_reciente`). Con Postman no se puede ver sin esperar un día |

El caso 5 muestra para qué sirve un test: fabrica la situación (`setFechaUltimaVenta(…minusHours(25))`) en lugar de esperarla.

Con los umbrales reales del enunciado, los cinco casos también se verificaron sobre el dominio, con sus bordes: 1000 ventas siguen en Normal y 1001 suben; 4.999 dislikes no bajan y 5.000 sí; después de volver a Normal, la cuenta de ventas arranca de cero.

---

## 5. Un método para el parcial 🔴

Lo que se evalúa es **decidir y justificar**. Para un enunciado con esta forma, un orden que funciona:

**1. Leé los verbos y las condiciones.** "Supera", "recibe", "mientras está en", "en este nivel". Cada palabra define un borde (M8, sección 3.3). Si algo se puede leer de dos formas, elegí una y **decilo**.

**2. Buscá las tres señales de State** (M9, sección 5):

- un comportamiento que depende del estado del objeto;
- un estado que cambia en ejecución;
- si no hacés nada, un método lleno de condicionales o atributos que solo sirven para preguntar "¿cómo estoy?".

**3. Descartá en voz alta las alternativas.** No alcanza con llegar a la buena: hay que mostrar que barajaste las otras.

| Alternativa | Por qué no |
|---|---|
| Condicionales en la clase | Poco extensible y poco mantenible; rompe el principio abierto/cerrado |
| Subclases del propio objeto | Un objeto no cambia de clase, y el estado cambia en ejecución |

**4. Armá el State y tomá sus decisiones:**

- ¿Quién decide la transición? El estado.
- ¿Clase abstracta o interfaz? Abstracta si hay comportamiento común.
- ¿Un estado por objeto o compartidos? Según si guarda datos del contexto.
- ¿Dónde van los umbrales? Con nombre, en el estado que los usa.

**5. Buscá qué se repite entre los estados.** Si hay un esqueleto común, Template Method.

**6. Repasá con los principios** (la tabla de M4, sección 4). Nombrá el que cumplís en cada decisión.

**7. Escribilo con el molde:** "hago X porque priorizo Y; pago con Z".

Y recordá: **que funcione no alcanza.** La solución con `if` funcionaba.

> 📝 **Para el parcial, si te preguntan:** *"Justificá el diseño del Servicio de Tendencias en pocas líneas."*
> Modelé los niveles con el patrón State porque el detalle y las reglas de cambio dependen de un estado que varía en ejecución: `Producto` delega en su estado, cada estado conoce sus condiciones de salida y hace la transición. Priorizo la extensibilidad (un nivel nuevo es una clase, principio abierto/cerrado) y la cohesión de `Producto`; el formato `ícono - leyenda` va en la clase abstracta como Template Method para no duplicarlo. Pago con más clases y con estados que conocen al producto.

---

## 6. Qué te llevás de la unidad 🟡

| Tema | La idea en una línea |
|---|---|
| Principios SOLID | Vocabulario para revisar y justificar un diseño; se pueden romper, pero a conciencia |
| S | Una clase, una responsabilidad → alta cohesión |
| O | Agregar sin modificar → polimorfismo antes que `if` |
| L | El contrato es lo que se espera que el método haga, no solo su firma |
| I | Interfaces chicas; nadie conoce métodos que no usa |
| D | Depender de abstracciones; las dependencias se inyectan → bajo acoplamiento |
| Stateless / stateful | Un objeto que recuerda datos de otro no se comparte |
| State | Un estado que cambia en ejecución → una clase por estado; el objeto delega; el estado decide la transición |
| Template Method | El esqueleto en la clase abstracta; los pasos en las hijas |

---

## ✅ Checkpoint

1. En el recorrido de un `POST /ventas/test`, ¿quién suma la venta, quién decide el cambio de estado y quién arma el texto del detalle?
2. ¿Qué sabe el service sobre los niveles de tendencia?
3. Arrancás el proyecto, le das 5 likes al producto y después registrás 4 ventas y 6 ventas más. ¿En qué estado queda? ¿Por qué?
4. ¿Por qué al probar con Postman alcanzan 4 ventas para pasar a En auge, si el enunciado dice 1000?
5. ¿Qué hace el `@BeforeEach` del test de dominio y qué permitió escribirlo?
6. En un test se hace `producto.setEstado(new EnAuge())`. ¿Qué diferencia tiene ese estado con uno al que se llegó por una transición?
7. ¿Por qué el caso de las 24 horas se prueba con un test y no con Postman?
8. `GET /trends-service/trends/productos/abc` responde 500. ¿Por qué no 400?
9. Te dan un enunciado: una suscripción puede estar Activa, Suspendida o Cancelada, y lo que pasa al intentar renovarla depende de eso. Aplicá los pasos del método de la sección 5.
10. Justificá, con el molde, por qué los umbrales son atributos `static` con nombre.

---

## Qué viene después

Se terminó la clase desde cero. Lo que sigue, cuando lo pidas:

1. El **complemento** de la unidad, con las respuestas de los doce checkpoints.
2. El **apunte resumen**, para repasar.
3. La **bitácora**.

Y en la materia, la clase siguiente retoma este mismo servicio para cerrar la regla de las 24 horas con una tarea programada.

---

**FIN DEL MÓDULO 11**
