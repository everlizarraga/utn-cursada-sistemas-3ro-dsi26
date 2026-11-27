# Apunte maestro — Preclase 06 · Entidades y value objects

> **Versiones de los ejemplos:** Java 21. Los value objects se escriben como `record` (se explica en la sección 2), que existe desde Java 16.

---

## Sobre este apunte

**Dominio:** el problema concreto que el sistema modela, con sus reglas (un e-commerce, un sistema bancario, un registro de donaciones).

**Objeto de dominio:** un objeto que representa algo de ese problema (una persona, una dirección, una venta), no algo técnico (una pantalla, una conexión a la base de datos).

**Qué cubre:** la diferencia entre dos tipos de objetos de dominio, las **entidades** y los **value objects** (en castellano, *objetos de valor*). Se comparan en seis aspectos: cómo se decide si dos objetos son iguales, cuánto viven, si pueden cambiar, cómo reconocer cuál es cuál, cómo se guardan en una base de datos y cuál conviene preferir. Cierra con un resumen en ocho puntos.

**Qué no cubre:** cómo se implementa todo esto con una herramienta de persistencia. Eso llega con la parte de persistencia de la materia.

**Persistencia:** guardar los objetos para que sobrevivan al cierre del programa, típicamente en una base de datos.

---

## 1. El punto de partida: dos situaciones de la vida 🔴

Pensá en dos situaciones.

**Primera.** En tu curso hay dos personas que se llaman Ana. Mismo nombre, y supongamos que hasta viven en la misma dirección. ¿Son la misma persona? No. Cada una es *alguien*: tiene su propia identidad, más allá de los datos que comparta con la otra. Si una se cambia el nombre, sigue siendo ella.

**Segunda.** Te deben un billete de mil pesos. ¿Te importa *cuál* billete te dan? No. Mientras valga mil, cualquiera sirve. El billete no es *alguien*: lo que importa es lo que vale, y uno se puede cambiar por otro igual sin que nada se pierda.

Esas dos intuiciones son exactamente la diferencia entre los dos tipos de objetos:

| | Como la persona | Como el billete |
|---|---|---|
| Nombre técnico | **Entidad** | **Value object** |
| ¿Qué la define? | Su **identidad** | Sus **valores** |
| ¿Dos con los mismos datos son la misma? | No | Sí, son intercambiables |

Todo lo que sigue sale de esta diferencia.

---

## 2. Tres formas de decidir si dos objetos son "iguales" 🔴

En programación, "¿son iguales estos dos objetos?" tiene tres respuestas posibles, según qué se compare.

| Tipo de igualdad | Dos objetos son iguales si… | A quién se aplica |
|---|---|---|
| **Por referencia** | son **el mismo objeto** en memoria (dos variables apuntan al mismo lugar) | A las dos: entidades y value objects |
| **Por identificador** | tienen el **mismo id** | A las **entidades** |
| **Estructural** | **todos sus atributos** son iguales | A los **value objects** |

**Id (identificador):** un atributo cuyo único trabajo es distinguir a un objeto de todos los demás, como un número de legajo o de DNI.

La clave está en las dos últimas filas:

- Una **entidad** tiene identidad propia. Dos entidades con exactamente los mismos datos, salvo el id, **no son equivalentes**: son las dos Anas.
- Un **value object** no tiene id. Dos value objects con los mismos atributos son **intercambiables**: son dos billetes de mil.

### 2.1 Las tres igualdades en Java

En Java las tres se ven así:

- `==` entre dos objetos compara **referencias**: da `true` solo si las dos variables apuntan al mismo objeto.
- `equals(...)` es el método que cada clase define para decir cuándo dos de sus objetos son iguales. Ahí se elige entre **identificador** y **estructural**. Si una clase no redefine `equals`, hereda el de `Object`, que compara por referencia (igual que `==`). Por eso la entidad tiene que redefinirlo para comparar por id.

Primero, el value object. Una dirección se define por su ciudad y su código postal, nada más:

```java
// Value object: equals, hashCode y toString comparan TODOS los atributos (igualdad estructural)
record Direccion(String ciudad, String codigoPostal) { }
```

**`record`:** una forma corta de declarar en Java una clase cuyos atributos se fijan al crearla y no cambian más. Java le genera automáticamente el constructor, los métodos para leer cada atributo, `equals`, `hashCode` y `toString`.

**`hashCode`:** un número que Java calcula a partir del objeto y que usa para guardarlo y buscarlo rápido en colecciones como `HashSet` o `HashMap`. Regla: si dos objetos son iguales según `equals`, tienen que dar el mismo `hashCode`.

**`toString`:** el método que da el texto con el que se imprime el objeto.

Ahora la entidad. Una persona tiene id, y **su `equals` mira solo el id**:

```java
import java.util.Objects;

class Persona {
    private final Long id;
    private String nombre;
    private Direccion direccion;    // la entidad CONTIENE un value object

    Persona(Long id, String nombre, Direccion direccion) {   // (1L, "Ana", dirección en CABA)
        this.id = id;
        this.nombre = nombre;
        this.direccion = direccion;
    }

    void mudarseA(Direccion nueva) { this.direccion = nueva; }             // (dirección en La Plata)
    void cambiarNombre(String nuevoNombre) { this.nombre = nuevoNombre; }  // ("Ana Laura")

    String getNombre() { return nombre; }
    Direccion getDireccion() { return direccion; }

    // Igualdad por identificador: solo compara el id
    @Override
    public boolean equals(Object otro) {        // (otra Persona)
        if (this == otro) return true;
        if (!(otro instanceof Persona p)) return false;
        return Objects.equals(this.id, p.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

**`instanceof Persona p`:** pregunta si `otro` es una `Persona` y, si lo es, la deja disponible con el nombre `p` para usarla en la línea siguiente.

**`Objects.equals` / `Objects.hash`:** métodos de Java que comparan dos valores y calculan el `hashCode` sin fallar si alguno es `null`.

Y ahora las tres igualdades funcionando:

```java
Direccion d1 = new Direccion("CABA", "1414");
Persona ana = new Persona(1L, "Ana", d1);

// --- Igualdad por referencia ---
Persona otraVariable = ana;                 // no crea nada: apunta al mismo objeto
System.out.println(ana == otraVariable);
// Resultado esperado: true → es literalmente el mismo objeto

// --- Igualdad por identificador (entidad) ---
Persona otraAna = new Persona(2L, "Ana", d1);       // mismos datos, OTRO id
System.out.println(ana.equals(otraAna));
// Resultado esperado: false → son las dos Anas del curso: distinta persona

Persona anaConOtrosDatos = new Persona(1L, "Ana Pérez", new Direccion("Rosario", "2000"));
System.out.println(ana.equals(anaConOtrosDatos));
// Resultado esperado: true → mismo id: es la misma persona, aunque los datos difieran

// --- Igualdad estructural (value object) ---
Direccion d2 = new Direccion("CABA", "1414");      // otro objeto, mismos valores
System.out.println(d1 == d2);
// Resultado esperado: false → son dos objetos distintos en memoria…
System.out.println(d1.equals(d2));
// Resultado esperado: true → …pero valen lo mismo: son intercambiables
```

```
// ¿CÓMO FUNCIONA?
// 1. ana y otraVariable son dos nombres para UN objeto → == da true.
// 2. ana y otraAna son dos objetos con id distinto → equals de Persona mira el id → false.
// 3. ana y anaConOtrosDatos tienen el mismo id → equals da true aunque nombre y dirección cambien.
// 4. d1 y d2 son dos objetos distintos (== da false), pero el equals del record compara
//    ciudad y código postal → true. Para el dominio, son la misma dirección.
```

> 📝 **Para el parcial, si te preguntan:** *"Dos objetos `Persona` tienen el mismo nombre y la misma dirección, pero distinto id. ¿Cómo implementás `equals` y qué devuelve?"*
> Implemento `equals` por identificador porque `Persona` es una entidad: compara solo el id, así que devuelve `false` aunque los datos coincidan. A `Direccion`, que es un value object, le dejo la igualdad estructural de un `record`; la igualdad por referencia vale para los dos.

---

## 3. Cuánto vive cada uno 🟡

**La entidad vive en continuidad.** Nace, cambia y sigue siendo la misma: Ana se muda, se cambia el nombre, y es la misma persona. Tiene una **historia de cambios**, aunque el sistema no la guarde en ningún lado.

**El value object tiene vida cero.** Se crea y se descarta sin ceremonia. Es la consecuencia directa de ser intercambiable: si un billete de mil vale lo mismo que otro, podés tirar el viejo, usar uno nuevo y no pasa nada. No hay "historia" del billete que importe.

De acá sale una regla importante: **un value object no puede existir solo.** Siempre pertenece a una o a varias entidades, y sus datos solo tienen sentido en el contexto de esas entidades.

Mirá estas tres preguntas sobre dinero:

| Pregunta | ¿Tiene sentido? | Por qué |
|---|---|---|
| "¿Cuánta plata?" | No | Plata… ¿de quién? El valor suelto no dice nada |
| "¿Cuánta plata tiene Pedro?" | Sí | La plata está en el contexto de una entidad (Pedro) |
| "¿Cuánta plata tienen todos nuestros usuarios?" | Sí | En el contexto de varias entidades |

Consecuencia práctica: **un value object nunca se guarda por separado.** Se guarda siempre como parte de la entidad a la que pertenece (sección 6).

---

## 4. Inmutabilidad: el value object no cambia 🔴

Ana se muda a La Plata. ¿Le cambiás la ciudad al objeto `Direccion` que tiene, o le das una `Direccion` nueva? Lo segundo: el value object no se toca, se reemplaza.

**Inmutable:** un objeto que, una vez creado, no se puede modificar. Si querés "cambiarlo", creás otro nuevo con los valores nuevos.

La regla es:

- Los **value objects** deben ser **inmutables**. Para "modificar" uno, se crea uno nuevo a partir del anterior.
- Las **entidades**, casi siempre, son **mutables**: cambian a lo largo de su vida (sección 3).

### 4.1 Cómo se ve en Java

El `record` ya es inmutable: no tiene setters y sus atributos no se pueden reasignar.

**Setter:** un método cuyo único trabajo es cambiar el valor de un atributo (por ejemplo, `setCiudad("La Plata")`).

Para "cambiar" una dirección, se agrega un método que **devuelve una dirección nueva**:

```java
record Direccion(String ciudad, String codigoPostal) {

    // No modifica esta dirección: arma y devuelve OTRA con la ciudad nueva.
    Direccion conCiudad(String nuevaCiudad) {               // ("La Plata")
        return new Direccion(nuevaCiudad, this.codigoPostal);
    }
}
```

```java
Direccion d1 = new Direccion("CABA", "1414");
Direccion d3 = d1.conCiudad("La Plata");

System.out.println(d1);
// Resultado esperado: Direccion[ciudad=CABA, codigoPostal=1414] → el original no cambió
System.out.println(d3);
// Resultado esperado: Direccion[ciudad=La Plata, codigoPostal=1414] → es un objeto nuevo

// La entidad sí cambia: le reemplazamos su value object por el nuevo.
Persona ana = new Persona(1L, "Ana", d1);
Persona mismaAnaEnOtroObjeto = new Persona(1L, "Ana", d1);
ana.mudarseA(d3);
ana.cambiarNombre("Ana Laura");
System.out.println(ana.equals(mismaAnaEnOtroObjeto) + " " + ana.getNombre());
// Resultado esperado: true Ana Laura → cambió nombre y dirección, pero el id es el mismo: sigue siendo la misma persona
```

```
// ¿CÓMO FUNCIONA?
// 1. conCiudad no toca d1: crea una Direccion nueva (d3) con la ciudad cambiada.
// 2. La Persona es mutable: mudarseA reemplaza su dirección vieja por la nueva, y
//    cambiarNombre le cambia el nombre. Comparada con otro objeto que tiene el mismo id,
//    equals sigue dando true: la identidad sobrevive a los cambios.
// 3. Quien cambió fue la ENTIDAD (ahora apunta a otra dirección). El value object viejo
//    no cambió nunca: simplemente se dejó de usar. Vida cero.
```

> 🕳️ **Madriguera — inmutable "por fuera"**
> El `record` no deja reasignar sus atributos, pero si uno de ellos es un objeto mutable (por ejemplo, una `List`), su contenido sí puede cambiar. Para un value object, usá atributos inmutables.
> *Volvé al camino — esto se profundiza aparte, otro día.*

### 4.2 Por qué tiene que ser así

Hay gente que sostiene que esta regla es menos estricta que la anterior (la de no existir solo) y que, en algunos casos, un value object puede ser mutable. Es una postura extendida, que incluso sostuvieron en algún momento quienes hoy la rechazan. El argumento en contra es este:

1. Si un value object puede **cambiar**, entonces tiene un antes y un después: tiene **ciclo de vida**.
2. Si tiene ciclo de vida, hay que poder seguirlo a través de sus cambios: tiene **identidad**.
3. Pero un value object, por definición, **no tiene identidad**. Contradicción.

Dicho de otra forma: un value object es una **foto** de un estado, con vida cero, y nada más. Por eso representa una sola variante de ese estado y no debería cambiar. Si cambia, ya no es una foto: es alguien.

**Regla práctica:** si no podés hacer que un value object sea inmutable, entonces **no es un value object**. Probablemente sea una entidad.

> 📝 **Para el parcial, si te preguntan:** *"Un compañero quiere agregarle `setCiudad` a `Direccion` para corregir direcciones mal cargadas. ¿Lo aceptás?"*
> No: priorizo que `Direccion` sea inmutable y, para corregirla, creo una nueva con `conCiudad` y se la asigno a la persona; pago con crear un objeto nuevo en cada cambio. Si pudiera cambiar tendría ciclo de vida, y seguirlo exige identidad, que un value object no tiene; si no se puede hacer inmutable, es una entidad.

---

## 5. Cómo reconocer un value object 🔴

**No hay una característica objetiva** que te diga "esto es un value object". Depende del **dominio**: el mismo concepto puede ser entidad en un sistema y value object en otro.

### 5.1 El mismo concepto, dos sistemas

| Sistema | ¿Qué es el dinero? | Por qué |
|---|---|---|
| Una aplicación común (un e-commerce, una billetera) | **Value object** | Un billete de mil es igual a cualquier otro: lo que importa es el monto |
| Un sistema que sigue el flujo de efectivo en todo el país | **Entidad** (podría llamarse `Billete`) | Para hacer estadísticas hay que seguir **cada billete en particular**: cuál pasó por dónde |

Nada del dinero en sí cambió entre una fila y la otra. Cambió **qué necesita el dominio**.

### 5.2 Dos pruebas para decidir

**Prueba del reemplazo.** ¿Podés cambiar una instancia por otra con los mismos atributos sin que nada se rompa? Si la respuesta es sí, probablemente sea un value object.

**Prueba del entero.** ¿Importa *cuál* número 5 estás usando? No: todos los 5 son iguales. Los enteros se comportan como value objects. Entonces preguntate: **¿este concepto, en mi dominio, se comporta como un entero?** Si la respuesta es sí, es un value object.

| Concepto en un e-commerce | ¿Se comporta como un entero? | Resultado |
|---|---|---|
| Un monto de dinero | Sí: un 1.000 es igual a otro 1.000 | Value object |
| Una dirección de envío (ciudad + código postal) | Sí, si a nadie le importa cuál es "esa" dirección | Value object |
| Un cliente | No: dos clientes con los mismos datos siguen siendo dos clientes | Entidad |

> 📝 **Para el parcial, si te preguntan:** *"La dirección de un cliente, ¿la modelás como entidad o como value object?"*
> La modelo como value object si en mi dominio dos direcciones con la misma ciudad y el mismo código postal son intercambiables (prueba del reemplazo, prueba del entero): priorizo la simplicidad, porque no necesita id, se compara por valor y no tiene historia. Si el dominio necesita seguir cada dirección en particular, la hago entidad, y pago con un id, un ciclo de vida y más complejidad.

---

## 6. Cómo se guarda un value object en una base de datos 🟡

Un ejemplo con dos clases:

| Clase | Tipo | Atributos |
|---|---|---|
| `Persona` | Entidad | `id`, `nombre`, `direccion` |
| `Direccion` | Value object | `ciudad`, `codigoPostal` |

Hay dos formas de guardarlas en tablas. Una está mal.

### 6.1 La forma incorrecta: una tabla aparte para el value object

```
     PERSONA                               DIRECCION
┌────┬────────┬──────────────┐       ┌────┬─────────┬───────────────┐
│ id │ nombre │ direccion_id │──────►│ id │ ciudad  │ codigo_postal │
├────┼────────┼──────────────┤       ├────┼─────────┼───────────────┤
│ 1  │ Ana    │ 10           │       │ 10 │ CABA    │ 1414          │
└────┴────────┴──────────────┘       └────┴─────────┴───────────────┘
                                        ▲
                                        └── la tabla obliga a darle un id a la dirección
```

La columna `direccion_id` guarda el id de la fila de `DIRECCION` que le corresponde a esa persona.

Este diseño tiene dos problemas, y los dos rompen la definición de value object:

1. **Le da identidad.** Para tener tabla propia, cada fila necesita un identificador, así que `Direccion` tendría que tener un `id`. Pero un value object **no tiene identidad** (sección 2).
2. **Le da vida propia.** Si se borra la fila de Ana de la tabla `PERSONA`, nada obliga a que se borre su fila en `DIRECCION`. La dirección puede **sobrevivir a su dueño**. Pero un value object **no puede existir solo** (sección 3).

### 6.2 La forma correcta: el value object adentro de la tabla de su entidad

```
                     PERSONA
┌────┬────────┬─────────┬───────────────┐
│ id │ nombre │ ciudad  │ codigo_postal │
├────┼────────┼─────────┼───────────────┤
│ 1  │ Ana    │ CABA    │ 1414          │
└────┴────────┴─────────┴───────────────┘
              └─────── Direccion ───────┘
```

Los atributos de la dirección son **columnas de la tabla de la persona**. Así:

- la dirección no tiene id → no tiene identidad;
- si se borra la fila de Ana, su dirección se va con ella → su vida depende por completo de la entidad.

**La analogía del entero, otra vez.** Nadie crea una tabla para guardar un solo número entero: el número va como columna en la tabla que lo necesita. Con un value object pasa lo mismo.

**Regla:** no crees tablas propias para los value objects. Ponelos **adentro de la tabla de la entidad** a la que pertenecen.

> 🕳️ **Madriguera — cómo se hace esto en Java**
> Las herramientas de persistencia de Java tienen una forma de marcar una clase como "se guarda adentro de la tabla de otra" (se la llama *embebible*).
> *Volvé al camino — esto se profundiza aparte, otro día.*

---

## 7. Preferí value objects 🟡

Cuando el dominio lo permite, **conviene modelar con value objects antes que con entidades**.

**Lógica de negocio:** las reglas del dominio (cómo se calcula un precio, cuándo una dirección es válida), a diferencia del código técnico.

- Son **inmutables** y **livianos**: no hay que seguir su historia ni cuidar su identidad. Es fácil trabajar con ellos.
- Conviene poner **la mayor parte de la lógica de negocio en los value objects**. Las entidades quedan como **envoltorios** que coordinan esa lógica y aportan el comportamiento de más alto nivel.

**Un concepto puede cambiar de bando.** Algo que arrancaste modelando como entidad puede resultar ser un value object. Si en tu sistema `Direccion` tenía su propio id y su propia tabla, pero las direcciones no tienen identidad y se usan de forma intercambiable, conviene convertirla en value object: sacarle el id y meter sus columnas en la tabla de la persona (sección 6.2).

> 📝 **Para el parcial, si te preguntan:** *"Entre entidad y value object, ¿qué conviene preferir y por qué?"*
> Conviene preferir value objects siempre que el dominio lo permita, porque son inmutables y livianos, y son el mejor lugar para la lógica de negocio; las entidades quedan como envoltorios de más alto nivel. Pago con no poder seguir cada instancia en particular, así que, si el dominio lo necesita, uso una entidad.

---

## 8. Resumen: ocho diferencias 🔴

| # | Aspecto | Entidad | Value object |
|---|---|---|---|
| 1 | Identidad | Tiene identidad propia | No tiene |
| 2 | Igualdad | Por identificador (y por referencia) | Estructural (y por referencia) |
| 3 | Vida | Tiene historia: vive en continuidad | Vida cero: se crea y se descarta |
| 4 | Independencia | Existe por sí misma | Siempre pertenece a una o varias entidades; no vive sola |
| 5 | Cambios | Casi siempre mutable | Debe ser inmutable |
| 6 | Cómo reconocerlo | No se comporta como un entero | Se comporta como un entero (prueba del entero) |
| 7 | Base de datos | Tiene su tabla | No tiene tabla propia: va adentro de la de su entidad |
| 8 | Preferencia | Solo cuando hace falta identidad | **Preferirlo** siempre que el dominio lo permita |

---

## Checkpoint

1. Dos objetos `Persona` tienen el mismo nombre, la misma dirección y distinto id. ¿Son iguales? ¿Y dos `Direccion` con la misma ciudad y el mismo código postal? Justificá con el tipo de igualdad de cada uno.
2. En un sistema de turnos médicos, cada vez que el paciente reprograma se reemplaza el `Horario` del turno (día y hora). ¿Hace falta guardar la historia de ese `Horario`? ¿Qué te dice eso sobre si es entidad o value object?
3. En un sistema de expensas, alguien propone una tabla `MONTO` con montos sueltos, sin dueño. ¿Qué regla del value object rompe? ¿Dónde guardarías ese monto?
4. Tu `Direccion` tiene `setCodigoPostal`. Usá la cadena "cambia → ciclo de vida → identidad" para decidir si sigue siendo value object y qué harías.
5. Un sistema registra cada billete que imprime el Banco Central y sigue por qué sucursales pasa. ¿El billete es entidad o value object? ¿Y en un e-commerce?
6. Aplicá la prueba del entero a un "rango de fechas" (desde–hasta) en un sistema de reservas.
7. Un compañero modeló `Direccion` con tabla propia y una columna `direccion_id` en `PERSONA`. Borrás a una persona: ¿qué pasa con su dirección? ¿Qué dos partes de la definición rompe ese diseño y cómo lo corregís?
8. Tenés que calcular el total de un `Pedido` sumando los montos de sus ítems. ¿Ponés esa lógica en `Pedido` (entidad) o en un `Monto` (value object)? Justificá qué papel le queda a `Pedido`.

---

**FIN DEL APUNTE MAESTRO — Preclase 06 · Entidades y value objects**
