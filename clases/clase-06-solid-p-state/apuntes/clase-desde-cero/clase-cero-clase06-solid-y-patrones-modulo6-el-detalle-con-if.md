# Clase desde cero — Clase 06 · Módulo 6: El detalle con `if`

> **Versiones del código:** Java 21. El código de este módulo es una **versión de estudio**: no está en el proyecto final. Existe para ver el problema.

---

## Sobre este documento

**Qué cubre:** la primera solución para `detalle()` y para los cambios de nivel, hecha con condicionales. Funciona. El módulo muestra por qué igual es un mal diseño, con el vocabulario para decirlo, y por qué la primera salida que se le ocurre a cualquiera (herencia de `Producto`) tampoco sirve.

**Qué no cubre:** la solución buena. Es M7.

**Cómo leer el código.** Se construye de a poco. Lo que está marcado como `// completado para el estudio` es lo que hubo que agregar para que la versión funcione entera; es justamente la parte que más se complica, y eso es parte de lo que el módulo quiere mostrar. La regla de las 24 horas queda afuera a propósito (vuelve en M8).

## De dónde venís

De M0: los tres niveles y sus reglas. De M2: el principio abierto/cerrado y por qué un `if` que crece es una señal. De M5: el `Producto` con sus cuatro métodos sin cuerpo.

---

## 1. Primer paso: como si todo fuera Normal 🟡

Lo más simple es arrancar suponiendo que el producto siempre está en Normal. El detalle es: ícono de gráfico, guion, comercio, producto y categoría.

```java
public String detalle() {
    return Icono.CHART.texto() + " - " + comercio.getNombre() + " - " + nombre + " - " + categoria;
}
// Resultado esperado para el producto de prueba: 📊 - ElectroMart - Smart TV 50 - Electrónicos
```

`Icono` es la clase que trae el enunciado; `Icono.CHART.texto()` devuelve el emoji como texto.

---

## 2. Segundo paso: aparece En auge 🔴

El enunciado dice que cuando el producto supera las 1000 ventas pasa a En auge, y ahí el detalle es otro. Primer intento, directo:

```java
public String detalle() {
    if (ventasAcumuladas > 1000) {
        // En auge
        return Icono.ROCKET.texto() + " - " + comercio.getNombre() + " - " + nombre
            + " (" + categoria + " - " + formatoPrecio(precioBase) + ")";
    }
    // Normal
    return Icono.CHART.texto() + " - " + comercio.getNombre() + " - " + nombre + " - " + categoria;
}
```

*(`formatoPrecio` es un método auxiliar que escribe el precio sin decimales cuando no los tiene: `250000` y no `250000.0`. Está completo en la sección 4.)*

Parece que anda. No anda.

Leé de nuevo la regla de En auge: *"si recibe 5.000 dislikes mientras está en auge, vuelve a Normal"*. Un producto puede **volver** a Normal. Y cuando vuelve, sigue teniendo más de 1000 ventas en total, así que este `if` lo seguiría mostrando En auge.

El enunciado ya lo avisaba: los umbrales son "**en este nivel**". No sirven los totales. Hace falta saber dos cosas que hoy el producto no sabe:

1. **En qué nivel está** ahora.
2. **Cuánto pasó desde que entró** a ese nivel.

---

## 3. Tercer paso: los atributos que hacen falta 🔴

Para saber en qué nivel está, lo más inmediato son un par de `boolean`. Para contar "en este nivel", contadores aparte de los totales.

```java
// En qué nivel está el producto. Si los dos son false, está en Normal.
private boolean estaEnAuge;
private boolean estaEnTendencia;

// Lo que pasó desde que entró al nivel actual.
private int ventasEnEsteNivel;
private int likesEnEsteNivel;
private int dislikesEnEsteNivel;
```

💡 Otra forma de guardar el nivel es un **enumerado** (`enum Nivel { NORMAL, EN_AUGE, EN_TENDENCIA }`) en lugar de dos `boolean`. Es más prolijo, y todo lo que sigue se mantiene igual: cambia `if (estaEnAuge)` por `if (nivel == Nivel.EN_AUGE)`, y nada más.

Y acá aparece el costo escondido. Estos atributos no se mantienen solos: **cada evento tiene que actualizarlos.** Cada vez que llega una venta, un like o un dislike, hay que sumar al total, sumar al contador del nivel y revisar si corresponde cambiar de nivel.

---

## 4. La versión completa 🔴

```java
public class Producto {

    private Long id;
    private Comercio comercio;
    private String nombre;
    private String categoria;
    private double precioBase;
    private int ventasAcumuladas;
    private int likes;
    private int dislikes;

    // En qué nivel está el producto. Si los dos son false, está en Normal.
    private boolean estaEnAuge;
    private boolean estaEnTendencia;

    // Lo que pasó desde que entró al nivel actual.
    private int ventasEnEsteNivel;
    private int likesEnEsteNivel;
    private int dislikesEnEsteNivel;

    public String detalle() {
        if (estaEnTendencia) {
            return Icono.FIRE.texto() + " - " + nombre + " - " + comercio.getNombre()
                + " (" + categoria + " - " + formatoPrecio(precioBase) + ")";
        } else if (estaEnAuge) {
            return Icono.ROCKET.texto() + " - " + comercio.getNombre() + " - " + nombre
                + " (" + categoria + " - " + formatoPrecio(precioBase) + ")";
        } else {
            return Icono.CHART.texto() + " - " + comercio.getNombre() + " - " + nombre + " - " + categoria;
        }
    }

    // completado para el estudio: cada evento mantiene los contadores y revisa el cambio de nivel
    public void registrarVenta(int cantidad) {   // (3)
        ventasAcumuladas += cantidad;
        ventasEnEsteNivel += cantidad;
        if (estaEnAuge) {
            if (ventasEnEsteNivel > 50000 && likesEnEsteNivel > 20000) {
                pasarAEnTendencia();
            }
        } else if (!estaEnTendencia) {
            if (ventasEnEsteNivel > 1000) {
                pasarAEnAuge();
            }
        }
    }

    public void recibirLike() {
        likes++;
        likesEnEsteNivel++;
        if (estaEnAuge && ventasEnEsteNivel > 50000 && likesEnEsteNivel > 20000) {
            pasarAEnTendencia();
        }
    }

    public void recibirDislike() {
        dislikes++;
        dislikesEnEsteNivel++;
        if (estaEnAuge && dislikesEnEsteNivel >= 5000) {
            pasarANormal();
        }
    }

    // completado para el estudio: los cambios de nivel
    private void pasarAEnAuge() {
        estaEnAuge = true;
        estaEnTendencia = false;
        reiniciarContadores();
    }

    private void pasarAEnTendencia() {
        estaEnAuge = false;
        estaEnTendencia = true;
        reiniciarContadores();
    }

    private void pasarANormal() {
        estaEnAuge = false;
        estaEnTendencia = false;
        reiniciarContadores();
    }

    private void reiniciarContadores() {
        ventasEnEsteNivel = 0;
        likesEnEsteNivel = 0;
        dislikesEnEsteNivel = 0;
    }

    private static String formatoPrecio(double precioBase) {   // (250000.0)
        if (precioBase == (long) precioBase) {
            return String.format(Locale.US, "%d", (long) precioBase);
        }
        return String.format(Locale.US, "%s", precioBase);
    }

    // getters y setters
}
```

```java
// Con el producto de prueba (Smart TV 50, ElectroMart, Electrónicos, 250000):
tv.detalle();
// Resultado esperado: 📊 - ElectroMart - Smart TV 50 - Electrónicos

tv.registrarVenta(1000);    // 1000 no supera 1000 → sigue en Normal
tv.registrarVenta(1);       // 1001 → En auge
tv.detalle();
// Resultado esperado: 🚀 - ElectroMart - Smart TV 50 (Electrónicos - 250000)

// 5000 dislikes mientras está en auge → vuelve a Normal
// 1001 ventas más → En auge otra vez
// 20.001 likes y 50.001 ventas en auge → En tendencia
tv.detalle();
// Resultado esperado: 🔥 - Smart TV 50 - ElectroMart (Electrónicos - 250000)
```

**Funciona.** Se ejecutó contra los mismos casos que la solución final y los pasa.

---

## 5. Qué problemas tiene 🔴

Antes de seguir, intentá encontrarlos vos. Mirá el código de la sección 4 y pensá: ¿qué pasa si mañana piden un cuarto nivel, entre Normal y En auge?

Estos son, con el nombre que tienen en la materia.

### 5.1 Poco extensible

Para sumar un nivel hay que:

- agregar otro `boolean` y otro método `pasarA…`;
- abrir `detalle()` y agregarle una rama;
- abrir `registrarVenta`, `recibirLike` y `recibirDislike`, y revisar sus condiciones una por una.

Un nivel nuevo obliga a **modificar** casi todos los métodos de la clase. Es exactamente lo que el **principio abierto/cerrado** pide evitar: no está cerrada a la modificación.

⚠️ La palabra es **extensible**, no "escalable". Para el código y los objetos se habla de **extensibilidad**. **Escalabilidad** es otra cosa: es una cualidad de la arquitectura (que el sistema aguante más carga), y no se usa para decir que una clase es fácil de ampliar.

### 5.2 Poco mantenible

Todo lo de todos los niveles está mezclado en los mismos métodos. Para cambiar un detalle de **un** nivel (el umbral de En auge, por ejemplo) hay que meterse en métodos que también resuelven los otros dos. Tocás una condición y, sin querer, rompés otra.

### 5.3 Difícil de testear

Para probar "la leyenda de En tendencia" no podés ir directo a ese caso. Tenés que armar un producto y hacerlo pasar por todas las condiciones necesarias hasta que caiga en esa rama.

Además, la **complejidad ciclomática** es alta.

**Complejidad ciclomática:** una medida de cuántos caminos distintos puede seguir la ejecución de un método. Cada `if` suma caminos. Más caminos = más casos para probar y más formas de equivocarse.

### 5.4 Repetición

Las tres ramas de `detalle()` son casi iguales. La condición del ascenso a En tendencia está escrita dos veces (en `registrarVenta` y en `recibirLike`). Los `5000`, `50000` y `20000` están sueltos en el código.

### 5.5 ¿Mal asignada la responsabilidad?

Es discutible, pero se puede sostener. `Producto` terminó sabiendo todo: sus datos, cómo es la leyenda de cada nivel, cuándo se pasa de uno a otro y cómo se reinician los contadores. Va camino a ser una clase Dios, y los métodos son cada vez más largos.

### 5.6 Lo que **no** es el problema

- **No es un modelo anémico.** Al contrario: el comportamiento está en el dominio, en `Producto`, y el service solo delega. Un modelo anémico sería tener `Producto` con puros getters y setters y toda esta lógica en el service.
- **No es la concatenación de strings.** Que el texto se arme con `+` en varias líneas es un detalle de implementación. Se puede escribir más lindo y el diseño seguiría igual de mal. Cuando te pidan los problemas de un diseño, eso no cuenta: hay cosas más graves.

| Problema | Cualidad o principio afectado |
|---|---|
| Un nivel nuevo obliga a tocar casi todos los métodos | Extensibilidad · abierto/cerrado |
| Todo mezclado: tocar un nivel puede romper otro | Mantenibilidad |
| Hay que armar todo el recorrido para probar un caso | Testeabilidad |
| Ramas casi iguales, condiciones y números repetidos | Código duplicado |
| `Producto` sabe demasiado | Cohesión · responsabilidad única |

---

## 6. "Pero funciona" 🔴

Sí, funciona. Y esa es la trampa.

> **¿Esto funciona? Sí. ¿Es lo mejor que podemos hacer? No.**

En el parcial pasa siempre: "yo lo hice así, y fijate que anda". Que ande es el piso. Lo que se busca es **la mejor solución posible**: haber barajado alternativas y elegir la más extensible, la más mantenible, la más testeable, la que cumple los principios. Y poder decir por qué.

> 📝 **Para el parcial, si te preguntan:** *"Tu compañero resolvió el detalle del producto con un `if` por nivel dentro de `Producto`. Funciona. ¿Qué le decís?"*
> Que funciona pero es poco extensible y poco mantenible: agregar un nivel obliga a modificar `detalle()` y los tres métodos de eventos, lo que rompe el principio abierto/cerrado, y tocar la lógica de un nivel puede romper la de otro. Además es difícil de testear, porque toda la lógica está concentrada en los mismos métodos.

---

## 7. La primera salida que se te ocurre: herencia de `Producto` 🔴

Si el problema es que hay tres comportamientos mezclados en una clase, la idea natural viene de M2: polimorfismo. Una clase por caso.

```
              ┌──────────────────────┐
              │ «abstract» Producto  │
              │      detalle()       │
              └──────────△───────────┘
           ┌─────────────┼──────────────┐
   ProductoNormal   ProductoEnAuge   ProductoEnTendencia
```

Cada subclase redefine `detalle()` y listo, sin `if`.

Se descarta rápido, por una razón de fondo:

> **Un objeto no puede cambiar de clase.** Si un producto se instancia como `ProductoNormal`, nace `ProductoNormal` y muere `ProductoNormal`.

Y acá el producto **tiene** que cambiar: hoy es normal, la semana que viene está en auge, después vuelve. Con herencia de `Producto`, pasar de un nivel a otro obligaría a destruir el objeto y crear uno de otra clase, copiándole todos los datos.

Es el mismo error que la cuenta bloqueada de M3: se modeló como **tipo** algo que es un **estado**.

| | ¿Sirve? | Por qué |
|---|---|---|
| `if` por nivel dentro de `Producto` | Funciona, mal diseñado | Poco extensible, poco mantenible, difícil de testear |
| Una subclase de `Producto` por nivel | No | El nivel cambia en ejecución, y un objeto no cambia de clase |

---

## Lo que queda abierto

Hace falta algo que tenga las dos cosas a la vez:

- **una clase por nivel**, para que cada comportamiento esté separado y agregar un nivel sea agregar una clase;
- y que **el producto pueda cambiar de nivel** sin dejar de ser el mismo objeto.

La pista está en cómo lo dijimos recién: lo que cambia no es el producto. Es **su estado**.

---

## ✅ Checkpoint

1. ¿Por qué `if (ventasAcumuladas > 1000)` no alcanza para saber si un producto está En auge?
2. ¿Qué dos cosas necesita saber el producto que no se pueden sacar de los totales?
3. Piden agregar el nivel "Destacado" entre Normal y En auge. Enumerá qué habría que modificar en la versión con `if`.
4. ¿Qué diferencia hay entre "extensible" y "escalable"?
5. ¿Por qué esta versión es difícil de testear?
6. ¿Es un modelo anémico? Justificá.
7. Un compañero dice que el problema principal es que el texto se arma concatenando con `+`. ¿Qué le respondés?
8. ¿Por qué no sirve hacer `ProductoNormal`, `ProductoEnAuge` y `ProductoEnTendencia` como subclases de `Producto`?
9. ¿Qué tienen en común este caso y el de `LockedAccount`?

---

## Qué viene después

**M7 — State I: una clase por estado.** El patrón que resuelve exactamente esto.

---

**FIN DEL MÓDULO 6**
