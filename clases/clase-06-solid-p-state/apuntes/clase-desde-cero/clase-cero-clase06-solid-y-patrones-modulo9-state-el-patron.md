# Clase desde cero — Clase 06 · Módulo 9: State III — el patrón en general

> **Versiones del código:** Java 21. Los bloques de las secciones 3 y 4 son **esquemas genéricos** del patrón: muestran la forma, no son un programa para ejecutar.

---

## Sobre este documento

**Qué cubre:** el patrón State mirado desde arriba, ya sin el ejercicio pegado: por qué el acoplamiento entre el contexto y sus estados es válido, si los estados se pueden compartir, las tres estructuras posibles del patrón, qué aporta y qué problemas evita.

**Qué no cubre:** código nuevo del proyecto. Lo de M7 y M8 no cambia.

## De dónde venís

De M7 y M8: el patrón aplicado, con `Producto` como contexto y `Normal`, `EnAuge` y `EnTendencia` como estados. De M1: la pregunta "un objeto que guarda datos de otro, ¿se puede compartir?".

---

## 1. "¿Esto no es mucho acoplamiento?" 🔴

Mirá quién conoce a quién:

- `Producto` conoce a `EstadoTendencia` (tiene un atributo de ese tipo).
- Los estados conocen a `Producto` (lo reciben por parámetro, le piden datos, le cambian el estado).
- Los estados se conocen entre sí (`Normal` crea un `EnAuge`).

Venimos de cinco módulos diciendo que hay que bajar el acoplamiento. ¿Esto no va en contra?

No, y la razón es importante:

> **Los estados existen únicamente para resolverle un problema al producto.** Son objetos fuertemente dependientes de él: estas clases jamás existirían si `Producto` no existiera.

El acoplamiento acá es **necesario y válido**. No es un descuido: es el precio de haber repartido en varias clases un comportamiento que, en el fondo, es de una sola cosa. Y está reducido al mínimo: el producto conoce solo la abstracción, nunca pregunta qué estado concreto tiene.

Distinto sería que `Producto` conociera todo sobre `Comercio`, o que `Comercio` tuviera que conocer a `Producto` de vuelta. Ahí sí hay dos cosas independientes, y atarlas de más es un problema.

**El criterio:** el acoplamiento no se juzga contando flechas. Se juzga preguntando si las dos clases **tienen razón de existir por separado**.

### 1.1 "¿Y si el producto lleva la cuenta y solo le avisa al estado cuándo cambiar?"

Es una alternativa razonable a primera vista: que el producto sepa cuántas ventas lleva y, cuando pasa cierto número, le diga a su estado "cambiá".

El problema es dónde queda la **decisión**. Para saber cuándo avisar, el producto tendría que tener el `if`: "si pasé de tantas…". Y ese número depende del estado: en Normal es uno, en auge es otro, y en auge además hay una segunda condición. Si dos estados tienen condiciones distintas, el producto tiene que saber las de todos.

Todo lo que se ganó, que cada estado tenga su propia lógica para saber a dónde ir, volvería a `Producto`. Sería casi el problema de M6 otra vez.

---

## 2. ¿Un estado por producto, o estados compartidos? 🔴

Hoy cada producto tiene **su propio** objeto estado. Si hay mil productos en Normal, hay mil objetos `Normal`.

La pregunta es natural: si todos los `Normal` se comportan igual, ¿por qué no tener **uno solo** y que todos los productos en Normal apunten a ese?

Acá vuelve M1.

> **Un objeto que guarda datos de otro objeto, ¿se puede compartir entre varios?**

Mirá qué guarda cada estado de este proyecto: `ventasIniciales`, `likesIniciales`, `dislikesIniciales`. Es la **foto del producto** al entrar. Esos datos son de **ese** producto.

Entonces estos estados son **stateful**: tienen estado interno que condiciona su respuesta, y quedaron atados a un producto en particular. No se pueden compartir. El producto A y el producto B, los dos en Normal, necesitan cada uno su `Normal`, porque cada uno entró con una cantidad de ventas distinta.

```
   ESTADOS CON DATOS PROPIOS (este proyecto)        ESTADOS SIN DATOS PROPIOS (otra forma)

   Producto A ──► Normal (foto: 0 ventas)           Producto A ──┐
   Producto B ──► Normal (foto: 1001 ventas)        Producto B ──┼──► Normal  (uno solo, compartido)
   Producto C ──► EnAuge (foto: 2300 ventas)        Producto C ──► EnAuge
```

¿Se podría hacer de la otra forma? Sí: si los estados **no tuvieran atributos** propios de un producto, serían **stateless**, y por lo tanto reutilizables. Uno solo de cada clase alcanzaría para todos los productos. Para eso, la información de "cuánto llevaba al entrar" tendría que vivir en otro lado.

Las dos formas son válidas. La decisión depende de si el estado necesita recordar algo de su contexto.

Una conexión con la preclase 06: un estado sin datos propios, intercambiable por cualquier otro de su clase, se comporta como un **value object**. Los de este proyecto no: cada instancia depende de un producto en particular, y no da lo mismo cuál es. Quedan del lado de las entidades.

> 📝 **Para el parcial, si te preguntan:** *"En tu State, ¿cada objeto tiene su propia instancia de estado o comparten una?"*
> Cada uno tiene la suya, porque el estado guarda datos propios de su contexto (cuánto llevaba al entrar): es stateful y no se puede compartir. Si los estados no guardaran nada del contexto, compartiría una instancia por clase; priorizo tener la lógica de conteo dentro del estado y pago con más objetos en memoria.

---

## 3. Las tres estructuras del patrón 🔴

El patrón se puede armar de tres formas. Cambian dos cosas: si `Estado` es una clase abstracta o una interfaz, y **cómo llega el estado a hablarle a su contexto**.

En los esquemas, `actuar()` representa cualquier método cuyo comportamiento depende del estado.

### 3.1 Primera: estado abstracto, con asociación en los dos sentidos

El estado **guarda** al contexto como atributo.

```
 ┌─────────────────────────┐            ┌──────────────────────┐
 │        Contexto         │ ─────────► │ «abstract» Estado    │
 ├─────────────────────────┤ ◄───────── ├──────────────────────┤
 │ - estado: Estado        │            │ # contexto: Contexto │
 ├─────────────────────────┤            ├──────────────────────┤
 │ + actuar()              │            │ + actuar()           │
 │ + cambiarEstado(estado) │            └──────────△───────────┘
 └─────────────────────────┘               ┌───────┼────────┐
                                    EstadoConcretoA  ...  EstadoConcretoN
                                         ╎ - - - - - - - - - ►  (cada uno puede crear al siguiente)
```

```java
public class Contexto {
      private Estado estado;

      public Contexto(){
            this.estado = new EstadoConcretoA(this);   // el estado nace sabiendo de quién es
      }

      public void actuar(){
            this.estado.actuar();
      }

      public void cambiarEstado(Estado estado){
            this.estado = estado;
      }
}
```

```java
public class EstadoConcretoA extends Estado {

      // constructor que recibe el contexto: omitido

      @Override
      public void actuar(){
            //hacer algo
            if(this.cumpleCondicionParaCambiarDeEstado()){
                  super.contexto.cambiarEstado(new EstadoConcretoB(super.contexto));
            }
      }

      private boolean cumpleCondicionParaCambiarDeEstado(){
            //verificar si se cumple la condición y devolver el valor
      }
}
```

*(Esquema ajustado respecto de la lectura de la cátedra: ahí, al crear el estado siguiente, falta pasarle el contexto.)*

**Consideraciones:**

- Existe **una instancia de estado concreto por cada instancia de Contexto**.
- El estado tiene al contexto como atributo protegido.

### 3.2 Segunda: estado abstracto, con asociación en un solo sentido

El estado **no guarda** al contexto: lo **recibe por parámetro** cada vez que lo necesita.

```
 ┌─────────────────────────┐            ┌──────────────────────┐
 │        Contexto         │ ─────────► │ «abstract» Estado    │
 ├─────────────────────────┤ ◄ - - - -  ├──────────────────────┤
 │ - estado: Estado        │  (lo usa,  │ + actuar(contexto)   │
 ├─────────────────────────┤  no lo     └──────────△───────────┘
 │ + actuar()              │  guarda)      ┌───────┼────────┐
 │ + cambiarEstado(estado) │      EstadoConcretoA  ...  EstadoConcretoN
 └─────────────────────────┘
```

```java
public class Contexto {
      private Estado estado;

      public Contexto(){
            this.estado = new EstadoConcretoA();
      }

      public void actuar(){
            this.estado.actuar(this);          // se pasa a sí mismo
      }

      public void cambiarEstado(Estado estado){
            this.estado = estado;
      }
}
```

```java
public class EstadoConcretoA extends Estado {

      @Override
      public void actuar(Contexto contexto){
            //hacer algo
            if(this.cumpleCondicionParaCambiarDeEstado(contexto)){
                  contexto.cambiarEstado(new EstadoConcretoB());
            }
      }

      private boolean cumpleCondicionParaCambiarDeEstado(Contexto contexto){
            //verificar si se cumple la condición y devolver el valor
      }
}
```

**Consideraciones:**

- **No es necesario** que exista una instancia de estado por cada Contexto: los estados **pueden ser reutilizables**.
- El estado no tiene al contexto como atributo.
- El método del estado necesita recibir el contexto por parámetro para poder enviarle mensajes.

### 3.3 Tercera: estado como interfaz

Igual que la segunda, pero `Estado` es una **interfaz**, y los estados concretos la implementan.

```
 ┌─────────────────────────┐            ┌──────────────────────┐
 │        Contexto         │ ─────────► │ «interface» Estado   │
 ├─────────────────────────┤ ◄ - - - -  ├──────────────────────┤
 │ - estado: Estado        │            │ + actuar(contexto)   │
 ├─────────────────────────┤            └──────────△───────────┘
 │ + actuar()              │                       ╎ (implementan)
 │ + cambiarEstado(estado) │         EstadoConcretoA  ...  EstadoConcretoN
 └─────────────────────────┘
```

El código de `Contexto` es el mismo de la segunda. Lo único que cambia en el estado concreto es la primera línea:

```java
public class EstadoConcretoA implements Estado {
      // ... igual que en la segunda
}
```

**Consideraciones:**

- Los estados pueden ser reutilizables.
- El método del estado necesita recibir el contexto por parámetro.

### 3.4 Las tres, lado a lado

| | Primera | Segunda | Tercera |
|---|---|---|---|
| `Estado` es | Clase abstracta | Clase abstracta | Interfaz |
| Relación con el contexto | En los dos sentidos | Solo del contexto al estado | Solo del contexto al estado |
| ¿El estado guarda al contexto? | Sí, como atributo | No: lo recibe por parámetro | No: lo recibe por parámetro |
| ¿Estados reutilizables? | No: uno por contexto | Pueden serlo | Pueden serlo |

### 3.5 ¿Cuál es la del ejercicio?

La **segunda**: `EstadoTendencia` es una clase abstracta, y cada método recibe el producto por parámetro (`detalle(producto)`, `nuevaVentaDe(producto)`). El estado no guarda una referencia al producto.

- Es abstracta y no interfaz porque tiene comportamiento común: la foto, las restas, `cambiarEstado` (M8).
- En lugar de un método `cambiarEstado` en el contexto, usa el `setEstado` que genera Lombok en `Producto`. Ojo con el nombre: el `cambiarEstado` del proyecto vive en `EstadoTendencia`, no en `Producto`, y además toma la foto.

⚠️ Con un matiz que conecta con la sección 2. La segunda estructura **permite** estados reutilizables, pero no los garantiza. Acá no lo son: no guardan al producto, pero sí guardan **datos** del producto (la foto). Que un estado se pueda compartir depende de que no tenga nada propio de un contexto, no solo de cómo le llega la referencia.

---

## 4. Qué aporta y qué problemas evita 🔴

### 4.1 Qué proporciona su uso

- **Mayor cohesión a la clase Contexto.** `Producto` deja de ocuparse de las reglas de cada nivel.
- **Mayor mantenibilidad**, porque el comportamiento de cada estado es fácil de localizar.
- **Extensibilidad** para incorporar nuevos estados, es decir, nuevos comportamientos.

Es lo que viste en M7, sección 3, ahora dicho en general.

### 4.2 Los *code smells* que evita

**Code smell** ("olor del código"): una señal, visible en el código, de que probablemente hay un problema de diseño debajo. No es un error: el programa funciona. Es un aviso.

El patrón State soluciona o evita de forma directa tres:

| Code smell | Qué es | Dónde estaba en M6 |
|---|---|---|
| **Métodos largos** | Métodos que hacen demasiado y cuesta leer | `detalle()` con una rama por nivel; los métodos de eventos, llenos de condiciones |
| **Clase Dios** | Una clase que concentra demasiada responsabilidad (M2) | `Producto` sabía sus datos, las leyendas, las reglas y los contadores |
| **Obsesión primitiva** | Representar con tipos primitivos (`boolean`, `int`) o enumerados algo que merece ser un objeto | `estaEnAuge`, `estaEnTendencia` y los contadores por nivel |

El tercero es el más propio de este patrón. Fijate que cambiar los `boolean` por un `enum` no lo arregla: el nivel seguiría siendo un **dato** que alguien tiene que mirar con un `if`. Lo que lo arregla es darle **comportamiento**: que el nivel sea un objeto que sabe qué hacer.

---

## 5. Cuándo State, en una mirada 🔴

Juntando todo, estas son las señales de que un problema pide este patrón:

1. Hay un objeto cuyo **comportamiento depende de su estado**.
2. Ese estado **cambia en tiempo de ejecución**.
3. Si lo resolvés sin el patrón, te queda un **método lleno de condicionales** sobre el estado, o varios atributos (`boolean`, `enum`) que solo sirven para preguntar "¿en qué situación estoy?".

Y las dos trampas a evitar:

- Resolverlo con **herencia del propio objeto** (un objeto no cambia de clase).
- Meter en una jerarquía, como **tipo**, algo que en el dominio es un **estado** (la cuenta bloqueada).

> **Molde:** "Uso State porque el comportamiento de [X] depende de un estado que cambia en ejecución. Elijo [clase abstracta / interfaz] porque los estados [comparten / no comparten] comportamiento, y [cada contexto tiene su estado / los estados se comparten] porque [guardan / no guardan] datos del contexto."

---

## Lo que queda abierto

Queda un hilo de M7: los tres estados repiten el formato `ícono - leyenda`. Es chico, pero es repetición. → M10.

---

## ✅ Checkpoint

1. `Producto` y sus estados se conocen mutuamente. ¿Por qué ese acoplamiento es válido?
2. ¿Con qué pregunta se juzga si un acoplamiento es un problema?
3. ¿Por qué no conviene que el producto lleve la cuenta y le avise al estado cuándo cambiar?
4. Los estados de este proyecto, ¿son stateless o stateful? ¿Qué guardan?
5. ¿Qué tendría que cumplirse para que todos los productos en Normal compartan un solo objeto `Normal`?
6. Describí las tres estructuras del patrón en una línea cada una.
7. ¿En cuál de las tres el estado guarda al contexto como atributo? ¿Qué consecuencia tiene sobre la reutilización?
8. ¿Cuál de las tres usa el ejercicio? ¿Por qué sus estados igual no son reutilizables?
9. ¿Qué es un code smell? Nombrá los tres que este patrón evita.
10. ¿Por qué reemplazar dos `boolean` por un `enum` no resuelve la obsesión primitiva?
11. Un semáforo cambia entre rojo, amarillo y verde, y lo que hace al recibir "avanzar" depende del color. ¿Pide State? Justificá con las tres señales.

---

## Qué viene después

**M10 — Template Method.** Un segundo patrón, chico, que saca la repetición que quedó en los tres estados y deja el código en su forma final.

---

**FIN DEL MÓDULO 9**
