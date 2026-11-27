# Clase desde cero — Clase 06 · Módulo 3: LSP e ISP

> **Versiones del código:** Java 21. Los ejemplos no usan Spring. Para ejecutarlos: poné las sentencias sueltas dentro de un `public static void main`, agregá `import java.util.List;` donde se usa `List`, y guardá el "antes" y el "después" en carpetas distintas, porque repiten nombres de clase.

---

## Sobre este documento

**Qué cubre:** el principio de **sustitución de Liskov** (la L) y el de **segregación de interfaces** (la I).

**Qué no cubre:** cómo se modela un objeto cuyo comportamiento cambia con el tiempo. Acá se llega hasta la puerta; se cruza en M7.

**Aviso:** el de Liskov es el más difícil de los cinco. Va despacio y con el caso primero. Si al final de la sección 1 te quedó una sola idea, que sea esta: **el contrato de un método no es solo su firma; es lo que se espera que haga.**

## De dónde venís

De M2: cohesión, clase Dios, y por qué conviene el polimorfismo antes que un `if` por tipo.

**Polimorfismo**, en una línea: varios objetos distintos entienden el mismo mensaje y cada uno lo resuelve a su manera; quien manda el mensaje no necesita saber cuál tiene enfrente.

---

## 1. L — Principio de sustitución de Liskov 🔴

El nombre viene de **Barbara Liskov**, una científica estadounidense de enorme influencia en la disciplina.

### 1.1 El caso que anda bien

Un banco tiene cuentas. De toda cuenta se puede retirar plata.

```java
abstract class BankAccount {
    abstract void withdraw(double amount);   // (500)
}
```

`BankAccount` es abstracta: dice **qué** se puede hacer (retirar), no **cómo**. Cada tipo de cuenta lo define.

Una cuenta común: solo deja retirar lo que hay.

```java
class RegularAccount extends BankAccount {
    private double balance;

    RegularAccount(double balance) {   // (1000)
        this.balance = balance;
    }

    @Override
    void withdraw(double amount) {
        if (amount > this.balance) {
            throw new IllegalStateException("Insufficient funds");
        }
        this.balance -= amount;
    }

    double getBalance() { return balance; }
}
```

Una cuenta con giro en descubierto: deja retirar más de lo que hay, hasta un límite, y puede quedar en negativo.

```java
class OverdraftAccount extends BankAccount {
    private double balance;
    private final double overdraftLimit;

    OverdraftAccount(double balance, double overdraftLimit) {   // (1000, 300)
        this.balance = balance;
        this.overdraftLimit = overdraftLimit;
    }

    @Override
    void withdraw(double amount) {
        if (amount > this.balance + this.overdraftLimit) {
            throw new IllegalStateException("Overdraft limit exceeded");
        }
        this.balance -= amount;
    }

    double getBalance() { return balance; }
}
```

Y el código que **usa** cuentas, sin saber de qué tipo son:

```java
class Payments {
    static void makePayment(BankAccount account, double amount) {   // (una cuenta, 500)
        account.withdraw(amount);
    }
}
```

```java
RegularAccount regular = new RegularAccount(1000);
Payments.makePayment(regular, 500);
System.out.println(regular.getBalance());
// Resultado esperado: 500.0

OverdraftAccount conGiro = new OverdraftAccount(1000, 300);
Payments.makePayment(conGiro, 1200);
System.out.println(conGiro.getBalance());
// Resultado esperado: -200.0 → quedó en negativo, dentro de su límite
```

A `makePayment` le da igual qué cuenta recibe. Le pasás una u otra y el programa sigue comportándose como se espera. **Una se puede sustituir por la otra.**

### 1.2 El caso que rompe

Ahora aparece una cuenta bloqueada:

```java
class LockedAccount extends BankAccount {
    @Override
    void withdraw(double amount) {
        throw new IllegalStateException("Account is locked");
    }
}
```

```java
Payments.makePayment(new LockedAccount(), 500);
// Resultado esperado: se lanza IllegalStateException con el mensaje "Account is locked"
```

Mirala bien. **Compila.** Tiene el método `withdraw`, con la misma firma. Para el compilador, es una `BankAccount` impecable.

Y sin embargo algo está mal. `makePayment` recibe "una cuenta", le pide retirar, y esta cuenta **nunca** lo deja. No hace lo que se esperaba de una cuenta.

### 1.3 El principio

Tres formas de decirlo, de la más formal a la más clara:

> **Cada clase que hereda de otra puede usarse como su superclase sin necesidad de conocer las diferencias entre las clases derivadas.** Lo mismo vale para las realizaciones de interfaces.

> **Las subclases deben poder reemplazar a sus padres sin romper el programa.**

> **Significa:** si un objeto de tipo Padre funciona en un programa, también debe funcionar perfectamente si se lo reemplaza por un objeto de tipo Hijo, **sin errores, excepciones ni resultados inesperados**.

Y la versión formal: *si S es subtipo de T, entonces los objetos de tipo T pueden ser reemplazados por objetos de tipo S sin afectar la corrección del programa* (principio de sustitución).

En una línea: **hay que usar bien la herencia y las realizaciones de interfaces.**

### 1.4 La idea central: el contrato es lo que se espera

Lo que cuesta ver es que "sin afectar la corrección del programa" **no quiere decir "que compile"**.

La clase base es una **promesa**. `BankAccount` promete: "a cualquiera de mis hijas le vas a poder pedir un retiro, y lo va a hacer". Sus hijas tienen que completar esa promesa.

- `RegularAccount` la cumple: retira.
- `OverdraftAccount` la cumple: retira, con otra regla.
- `LockedAccount` la **rompe**: tiene el método, cumple la forma, pero no respeta lo que el programa espera de una cuenta.

Podrías atrapar la excepción en `makePayment`. No arregla nada: el problema es que no todas las cuentas se comportan como se prometió.

> El **contrato** de un método no es solo su estructura (nombre, parámetros, tipo de retorno). Es también **qué se espera que haga**.

En limpio:

- La clase base **establece las expectativas** de comportamiento.
- Las subclases pueden cambiar el **cómo**, pero no pueden cambiar la **expectativa**. Si el método es `withdraw`, tiene que retirar.

### 1.5 "Pero la cuenta común tampoco retira si no hay saldo"

Buena objeción, y la diferencia es fina:

| | `RegularAccount` sin saldo | `LockedAccount` |
|---|---|---|
| ¿Retira? | No, **en una condición particular** | No, **nunca** |
| ¿El comportamiento esperado existe? | Sí: en condiciones normales, retira | No existe |
| ¿Cumple la promesa? | Sí | No |

Que un retiro falle por falta de saldo es parte de lo que se espera de una cuenta. Que una cuenta no pueda retirar **jamás** es otra cosa: es una clase metida en una jerarquía para un comportamiento que nunca va a tener. Y ahí la pregunta honesta es: **¿para qué la metí en la jerarquía?**

### 1.6 Las tres señales

Se rompe el principio cuando una subclase:

1. **Lanza excepciones en métodos que deberían ser válidos.** Es `LockedAccount`.
2. **Omite o ignora el comportamiento heredado.** El método existe, pero no hace nada, o devuelve siempre `false`.
3. **Modifica el significado o las condiciones de uso del método.**

Y dos reglas que salen del ejemplo:

- No todos los subtipos comparten necesariamente todos los comportamientos.
- **Si una operación no aplica a todas las variantes, no debe definirse en la clase base.**

### 1.7 Tres casos para afinar el criterio

**"Una cuenta que, al retirar, descuenta el doble."** ¿Rompe? No necesariamente. Si lo que se espera de `withdraw` es "reducir el saldo", esta cuenta lo hace, con una regla de negocio rara. Rara no es rota. Lo que rompe es querer hacer algo y que el método **nunca** te deje.

**"Un método `calcularArea()` que, en una subclase, devuelve el volumen."** Rompe. Sigue siendo polimórfico, compila y devuelve un número, pero no hace lo que el nombre promete. Cambió la expectativa.

**"Entonces, ¿alcanza con que todas devuelvan el mismo tipo de dato?"** No. Si no devolvés el tipo correcto, en Java directamente no compila; eso lo resuelve el compilador. El principio habla de lo que el compilador **no** ve: que lo devuelto sea coherente con lo que se esperaba.

### 1.8 ¿Y cómo se arregla la cuenta bloqueada?

Primera idea: "que `LockedAccount` no implemente el método, o que quede fuera de la jerarquía". Sirve a medias: si la sacás, **deja de ser polimórfica** con las demás, ya no se la puede tratar como "una cuenta". El problema no era dónde estaba el método.

El problema es más de fondo. Fijate en el indicador:

> **Indicador de problema: la jerarquía de herencia no representa correctamente el dominio.**

Pensalo desde el negocio. ¿Qué es una cuenta bloqueada? Nadie va al banco y dice "deme una cuenta bloqueada". Una cuenta bloqueada **era** una cuenta común, o una con giro, a la que le pasó algo. Y puede desbloquearse.

**"Bloqueada" no es un tipo de cuenta. Es un estado de una cuenta que ya existe.**

Se la modeló como subclase, y una subclase es para siempre: un objeto no cambia de clase. Lo que hacía falta era modelar un **cambio de comportamiento dinámico**: la misma cuenta, que hoy retira y mañana no, según su estado.

Hay una herramienta hecha para eso. Tiene nombre y la vas a ver en M7.

### 1.9 Cómo se usa esto

Una tranquilidad: muchas veces cumplís este principio **sin darte cuenta**. Si armás una interfaz, todas las clases la implementan y cada método hace, a su manera, lo que se espera, ya está cumplido.

Lo que tenés que entrenar es la alarma:

> Si en una clase estás implementando un método de una interfaz o de una clase padre **solo para lanzar una excepción o dejarlo vacío**, frená. Preguntate si ese método tiene que estar en esa interfaz, o si esa clase tiene que estar en esa jerarquía.

Heredar un método para no usarlo tiene nombre: **herencia rechazada**. Es una señal de que algo en el diseño huele mal.

> 📝 **Para el parcial, si te preguntan:** *"Tenés `Vehiculo` con el método `cargarNafta()`, y agregás `AutoElectrico`, que en ese método lanza una excepción. ¿Qué problema hay?"*
> Rompe el principio de sustitución de Liskov: `AutoElectrico` no puede reemplazar a un `Vehiculo` sin que el programa se comporte de forma inesperada, porque el método nunca hace lo que se espera. La jerarquía no representa bien el dominio; saco `cargarNafta()` de la clase base y lo dejo solo en los vehículos que cargan nafta.

---

## 2. I — Principio de segregación de interfaces 🔴

### 2.1 El caso

Una interfaz para máquinas de oficina, con todo lo que una máquina podría hacer:

```java
interface Machine {
    void print();
    void scan();
    void fax();
}
```

Y una impresora vieja, que solo imprime:

```java
class OldPrinter implements Machine {
    @Override
    public void print() {
        System.out.println("Printing...");
    }

    @Override
    public void scan() {
        throw new UnsupportedOperationException("Cannot scan");
    }

    @Override
    public void fax() {
        throw new UnsupportedOperationException("Cannot fax");
    }
}
```

```java
Machine vieja = new OldPrinter();
vieja.print();
// Resultado esperado: Printing...
vieja.scan();
// Resultado esperado: se lanza UnsupportedOperationException con el mensaje "Cannot scan"
```

Se parece a la cuenta bloqueada: métodos que existen para lanzar una excepción. Pero acá el foco está en otro lado. El problema no es la impresora: es que **la interfaz quedó demasiado grande**. Tiene métodos que varias de las clases que la implementan no van a usar nunca.

### 2.2 El principio

> **Los clientes de un componente solo deberían conocer de este aquellos métodos que realmente usan, y no aquellos que no necesitan usar.**

> **Muchas interfaces específicas para cada cliente son mejores que una interfaz de propósito general.**

**Cliente**, acá: cualquier código que usa a otro. Quien usa una impresora es cliente de la impresora.

**Segregar:** separar, partir.

La recomendación: propiciar un **diseño orientado a interfaces**, para mantener el acoplamiento entre clases al mínimo, y **evitar interfaces extensas**, con muchos métodos.

### 2.3 Aplicando el principio

Se parte la interfaz grande en interfaces chicas, más cohesivas:

```java
interface Printer {
    void print();
}

interface Scanner {
    void scan();
}

class SimplePrinter implements Printer {
    @Override
    public void print() {
        System.out.println("Printing...");
    }
}
```

`SimplePrinter` solamente imprime. Lo que no necesita, no lo implementa. Ya no hay excepciones de relleno.

¿Y una máquina que hace las dos cosas? Implementa las dos interfaces:

```java
class MultiFunction implements Printer, Scanner {
    @Override
    public void print() {
        System.out.println("Printing...");
    }

    @Override
    public void scan() {
        System.out.println("Scanning...");
    }
}
```

```java
MultiFunction multi = new MultiFunction();
multi.print();
// Resultado esperado: Printing...
multi.scan();
// Resultado esperado: Scanning...
```

Esto se puede porque en Java una clase **hereda de una sola clase** (herencia simple), pero **puede implementar varias interfaces**.

```
        ANTES                                  DESPUÉS
 ┌─────────────────────┐            ┌──────────────┐   ┌──────────────┐
 │ «interface» Machine │            │ «interface»  │   │ «interface»  │
 │  print()            │            │   Printer    │   │   Scanner    │
 │  scan()             │            │   print()    │   │   scan()     │
 │  fax()              │            └──────△───────┘   └──────△───────┘
 └──────────△──────────┘                   ╎    ╲             ╎
            ╎                              ╎      ╲           ╎
        OldPrinter                   SimplePrinter   MultiFunction
   (scan y fax: excepción)          (solo lo suyo)   (las dos)
```

### 2.4 Cómo se detecta

La señal es **una interfaz que empieza a tener muchos métodos**. Cuando la veas, mirá qué pasa con las clases que la implementan. Suelen pasar dos cosas juntas:

1. Empezás a sumar clases que la implementan.
2. Algunas de esas clases **no implementan de verdad** alguno de los métodos.

Y ahí no estás rompiendo un principio, sino varios a la vez:

| Principio | Por qué se rompe |
|---|---|
| Segregación de interfaces | La interfaz obliga a conocer métodos que no se usan |
| Sustitución de Liskov | Hay métodos que no cumplen lo que se espera de ellos |
| Responsabilidad única | Una interfaz que hace de todo no tiene una sola responsabilidad |

Los principios no son cinco cajas separadas: un mismo error de diseño suele hacer ruido en más de uno.

### 2.5 El diseño se refina

Es normal que en una primera pasada se te escape: armás una interfaz, crece, y de golpe te encontrás con esto. No pasa nada. Lo que se espera es que **después lo refines**: que revises el diseño y limpies estas cosas. Eso es lo que se evalúa.

> **Molde:** "Parto [Machine] en [Printer] y [Scanner] porque priorizo que cada clase conozca solo lo que usa (bajo acoplamiento); pago con más interfaces."

> 📝 **Para el parcial, si te preguntan:** *"Tu interfaz `Notificable` tiene `notificar()` y `validar()`, y uno de los medios deja `validar()` vacío porque no lo necesita. ¿Lo dejás así?"*
> No: separo `validar()` en otra interfaz, que implementan solo los medios que validan. Así cumplo la segregación de interfaces y dejo de romper Liskov con un método que no hace lo que promete. Pago con una interfaz más.

---

## Lo que queda abierto

Tres hilos, los tres para más adelante:

- **"Es un estado, no un tipo."** ¿Cómo se modela un objeto cuyo comportamiento cambia según su estado? → M7.
- **Implementar un método para dejarlo vacío, ¿está siempre mal?** Acá quedó como señal de alarma. En M8 vas a ver un caso en el que la respuesta es "depende".
- **Herencia rechazada.** Vuelve en M10, como uno de los problemas que evita un patrón.

---

## ✅ Checkpoint

1. `LockedAccount` compila y tiene el método `withdraw`. ¿Por qué igual rompe el principio de sustitución?
2. ¿Qué quiere decir que "la clase base es una promesa"?
3. ¿Cuál es la diferencia entre una cuenta que no deja retirar por falta de saldo y una que no deja retirar nunca?
4. Nombrá las tres señales de que una subclase rompe el principio.
5. Una subclase redefine `calcularDescuento()` y devuelve el precio final en lugar del descuento. Compila y devuelve un número. ¿Hay problema?
6. ¿Por qué "bloqueada" no es un tipo de cuenta? ¿Qué te dice eso sobre la jerarquía?
7. ¿Qué es la herencia rechazada?
8. ¿Cuál es la señal de que una interfaz necesita partirse?
9. Tenés una interfaz `Empleado` con `trabajar()`, `cobrarSueldo()` y `conducirCamion()`. La implementan `Administrativo` y `Chofer`. ¿Qué principios se rompen y cómo lo arreglás?
10. ¿Por qué en Java una clase puede ser a la vez `Printer` y `Scanner`?

---

## Qué viene después

**M4 — DIP y los cinco juntos.** El último principio, el de inversión de dependencias, y los cinco aplicados a un mismo caso para ver cómo se usan al justificar.

---

**FIN DEL MÓDULO 3**
