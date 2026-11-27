# Clase desde cero — Clase 06 · Módulo 1: Componentes con estado y sin estado

---

## Sobre este documento

**Qué cubre:** qué es el estado de un componente, qué significa que un componente (o un objeto) sea *stateless* (sin estado) o *stateful* (con estado), y qué tiene que ver eso con poder reutilizarlo.

**Qué no cubre:** cómo se diseña un sistema entero con o sin estado. Es un tema que la materia retoma más adelante; acá va lo justo para usarlo en M9.

**Es un módulo corto.** Deja una sola pregunta en la cabeza, y esa pregunta vuelve.

## De dónde venís

Sabés qué es un componente (clase 01) y qué es un atributo de un objeto.

---

## 1. Qué es el estado 🟡

Una comparación de apoyo. Pensá en dos personas que atienden al público.

**La de la ventanilla de informes.** Le preguntás dónde queda el aula 305 y te contesta. No sabe quién sos ni qué le preguntaste ayer. Mañana le hacés la misma pregunta y te da la misma respuesta. Podría atenderte cualquier otra persona de esa ventanilla y sería igual.

**Tu médica de cabecera.** Te conoce: sabe qué te recetó la vez pasada, y lo que te diga hoy depende de eso. Si te atiende otra persona sin tu historia, no es lo mismo.

La diferencia entre las dos es el **estado**.

> El **estado** de una aplicación, o de cualquier otra cosa, hace referencia a su condición o cualidad de existir en un momento determinado: es su capacidad de estar. Que un sistema tenga estado depende de dos cosas: del tiempo durante el cual se registra la interacción con él, y de la forma en que hay que guardar esa información.
>
> — Red Hat, *Sistemas con estado y sin estado*

Dicho simple: tener estado es **recordar**.

---

## 2. Sin estado: *stateless* 🟡

Un proceso, una aplicación o, en general, un **componente sin estado** es uno que está **aislado** de lo que pasó antes:

- no guarda información sobre las operaciones anteriores, ni hace referencia a ellas;
- cada operación se hace **desde cero**, como si fuera la primera vez.

Es la ventanilla de informes.

### 2.1 Objetos sin estado

Llevado a objetos:

- Un objeto *stateless* **no debería tener estado interno**. O, si lo tiene, ese estado **no debería condicionar** cómo responde a los distintos pedidos que recibe.
- Si pensamos nuestros objetos como *stateless*, llegamos a que son **reutilizables**: no dependen de otros objetos para sobrevivir. Tienen sentido por sí mismos.

La palabra clave es **reutilizable**: como no recuerda nada de nadie, el mismo objeto le sirve a cualquiera.

---

## 3. Con estado: *stateful* 🟡

Una aplicación, un proceso o, en general, un **componente con estado** es uno al que se puede volver una y otra vez, y **recuerda "quiénes somos" y "qué hicimos antes"**:

- sus operaciones se hacen con el contexto de las anteriores;
- la operación actual puede verse afectada por lo que pasó antes.

Es la médica de cabecera.

### 3.1 Objetos con estado

Llevado a objetos:

- Si pensamos nuestros objetos como *stateful*, llegamos a que **generalmente no son reutilizables**. Como quedan, al menos, levemente acoplados a algún otro objeto, no le sirven a un tercero para hacer sus operaciones.

Fijate en el "generalmente": no es una ley, es lo que suele pasar.

---

## 4. Las dos caras, lado a lado 🟡

| | Sin estado (*stateless*) | Con estado (*stateful*) |
|---|---|---|
| ¿Recuerda lo anterior? | No | Sí: "quiénes somos" y "qué hicimos" |
| Cada operación | Arranca de cero | Depende del contexto anterior |
| El objeto | Sin estado interno, o con uno que no condiciona su respuesta | Con estado que condiciona su respuesta |
| ¿Queda atado a otro objeto? | No: tiene sentido propio | Sí, al menos levemente |
| ¿Se puede reutilizar entre varios? | Sí | Generalmente no |

Un ejemplo de apoyo, con piezas que ya conocés de la clase 04:

- Un **service** recibe un pedido, lo resuelve y no recuerda nada del pedido anterior. Un solo objeto service atiende a todos. Se comporta como *stateless*.
- Un objeto que **acumula datos de un cliente en particular** (lo que fue eligiendo, cuánto lleva gastado) no le sirve a otro cliente: quedó atado al primero. Se comporta como *stateful*.

> 📝 **Para el parcial, si te preguntan:** *"Tenés un objeto que hoy usa una sola clase. ¿Lo podés compartir entre todas las instancias de esa clase?"*
> Solo si no guarda estado de quien lo usa. Si es stateless, lo comparto: priorizo no crear objetos de más. Si guarda datos de quien lo usa (es stateful), cada uno necesita el suyo; pago con más instancias.

---

## Lo que queda abierto

Guardate esta pregunta:

> **Un objeto que guarda datos de otro objeto, ¿se puede compartir entre varios?**

Con lo de este módulo ya la podés contestar en general. En M9 te la vas a cruzar en un caso concreto, con una decisión de diseño que depende de la respuesta.

---

## ✅ Checkpoint

1. Con tus palabras, ¿qué es el estado de un componente?
2. ¿Qué dos cosas caracterizan a un componente sin estado?
3. Un objeto tiene atributos, pero responde siempre igual sin importar lo que pasó antes. ¿Puede considerarse *stateless*? Justificá con la definición.
4. ¿Por qué un objeto *stateful* generalmente no es reutilizable?
5. Un objeto `Carrito` guarda los productos que fue eligiendo un cliente. ¿Lo compartirías entre todos los clientes? ¿Qué sería, stateless o stateful?
6. Un objeto `CalculadoraDeEnvio` recibe un peso y una distancia, y devuelve un costo. No guarda nada. ¿Cuántas instancias necesitás para atender a mil clientes?

---

## Qué viene después

**M2 — SRP y OCP.** Los dos primeros principios SOLID: que cada clase haga una sola cosa, y que agregar algo nuevo no obligue a tocar lo que ya anda.

---

**FIN DEL MÓDULO 1**
