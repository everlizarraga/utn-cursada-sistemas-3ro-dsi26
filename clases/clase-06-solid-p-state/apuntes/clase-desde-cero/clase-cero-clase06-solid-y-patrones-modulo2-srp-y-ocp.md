# Clase desde cero — Clase 06 · Módulo 2: SRP y OCP

> **Versiones del código:** Java 21. Los ejemplos no usan Spring. Para ejecutarlos: poné las sentencias sueltas dentro de un `public static void main`, agregá `import java.util.List;` donde se usa `List`, y guardá el "antes" y el "después" en carpetas distintas, porque repiten nombres de clase.

---

## Sobre este documento

**Qué cubre:** qué son los principios SOLID y los dos primeros: el de **responsabilidad única** (la S) y el de **abierto/cerrado** (la O). Cada uno con su caso, su ejemplo antes y después, y cómo usarlo para justificar.

**Qué no cubre:** los otros tres principios (M3 y M4).

## De dónde venís

Sabés qué son la cohesión y el acoplamiento (preclase 03), y qué son la herencia, las interfaces y el polimorfismo (Paradigmas).

**Cohesión**, en una línea: qué tan relacionadas entre sí están las cosas que hace una clase. Alta cohesión = hace una sola cosa, y todo lo que tiene sirve para eso.

---

## 1. Qué son los principios SOLID 🔴

Son **cinco principios básicos de la programación orientada a objetos y del diseño de sistemas**. Ayudan a llegar a mejores diseños siguiendo una serie de reglas.

Su objetivo, dicho al revés: **evitar generar código difícil de mantener**. A ese código se le dice "código sucio".

| Letra | Principio | En inglés |
|---|---|---|
| **S** | Responsabilidad única | *Single Responsibility Principle* (SRP) |
| **O** | Abierto/cerrado | *Open Closed Principle* (OCP) |
| **L** | Sustitución de Liskov | *Liskov Substitution Principle* (LSP) |
| **I** | Segregación de interfaces | *Interface Segregation Principle* (ISP) |
| **D** | Inversión de dependencias | *Dependency Inversion Principle* (DIP) |

Dos aclaraciones:

- **Son principios de objetos.** Nacen en el paradigma orientado a objetos, aunque después la misma idea se pueda llevar a componentes más grandes (un servicio entero).
- **Hay dos formas de mirarlos.** Se pueden mirar desde cómo está **implementada** una solución, o desde cómo está **modelada**. En esta materia se miran desde el modelado. Si los ves en otra materia con otro enfoque, son los mismos cinco.

---

## 2. S — Principio de responsabilidad única 🔴

### 2.1 El caso

Tenés una clase `Report`, un reporte. Sabe hacer dos cosas: generarse y guardarse en un archivo.

```java
class Report {
    void generate() {
        // Genera el reporte
    }

    void saveToFile() {
        // Guarda el reporte en un archivo
    }
}
```

Hacete esta pregunta: **¿qué hace la clase `Report`?**

"Genera el reporte **y** lo guarda." Esa "y" es la señal. Cuando para contar qué hace una clase tenés que enumerar, probablemente le diste más de una responsabilidad.

### 2.2 El principio

> **Cada clase debe tener responsabilidad sobre una sola parte de la funcionalidad del software.** Esa responsabilidad debe estar encapsulada por la clase, y todos sus servicios deben estar estrechamente alineados con ella.

Es otra forma de decir que la clase tiene que ser **cohesiva**.

Lo que este principio evita tiene nombre: la **clase Dios** (*god class*). Es una clase que concentra muchísima responsabilidad y no es cohesiva. Tiene dos problemas:

- **Mantenibilidad.** Cualquier cambio, sea de lo que sea, cae en esa misma clase. Siempre estás tocando el mismo archivo.
- **Cohesión.** Ya nadie puede decir en una frase qué hace.

### 2.3 Aplicando el principio

Se separa la lógica de **generación** de la lógica de **guardado**:

```java
class Report {
    void generate() {
        // Genera el reporte
    }
}

class ReportSaver {
    void save(Report report) {   // (el reporte de ventas de marzo)
        // Guarda el reporte en un archivo
    }
}
```

Ahora cada clase se describe sin "y": `Report` genera, `ReportSaver` guarda.

### 2.4 "¿Y por qué una clase? ¿No alcanza con una función suelta?"

Es una buena objeción: si `ReportSaver` solo guarda, ¿para qué una clase entera?

Dos respuestas.

**Primera.** En objetos, el comportamiento vive en alguna clase. Si la sacás de `ReportSaver`, ¿dónde la ponés? ¿En una clase "útiles" que junta cosas sueltas? Esa clase tampoco sería cohesiva.

**Segunda, y más importante.** Hasta acá dijimos que el reporte "se guarda", pero no **cómo**. ¿Y si mañana hay que guardarlo en PDF, y también en XLS? Ahí `ReportSaver` deja de ser una clase y pasa a ser una **interfaz**, con una implementación por cada forma de guardar:

```java
interface ReportSaver {
    void save(Report report);   // (el reporte de ventas de marzo)
}

class PdfReportSaver implements ReportSaver {
    @Override
    public void save(Report report) {
        System.out.println("Guardado como PDF");
    }
}

class XlsReportSaver implements ReportSaver {
    @Override
    public void save(Report report) {
        System.out.println("Guardado como XLS");
    }
}
```

```java
Report report = new Report();
report.generate();

ReportSaver saver = new PdfReportSaver();
saver.save(report);
// Resultado esperado: Guardado como PDF

saver = new XlsReportSaver();
saver.save(report);
// Resultado esperado: Guardado como XLS
```

Con el guardado adentro de `Report`, esto no se podía hacer sin llenar `Report` de condicionales. Separar la responsabilidad fue lo que lo hizo posible.

### 2.5 Cómo se ve en el TPA

Dos casos del TPA:

- **El notificador.** Una `Notificacion` no "se notifica a sí misma". Hay un comportamiento, enviar, que es lo bastante complejo como para tener su propia abstracción: un notificador. Por un lado está la notificación; por el otro, quien la envía.
- **La segmentación de donaciones.** Si la `Donacion` tiene un método `segmentar()`, vale la misma pregunta: si se creó un notificador para enviar, ¿por qué no un segmentador para dividir donaciones? No es obligatorio hacerlo así. Es la pregunta que hay que hacerse.

Una pista para detectarlo: **cuando aparece un verbo con comportamiento complejo** (notificar, segmentar, exportar), probablemente haya una clase esperando: notificador, segmentador, exportador.

**Y un nivel más arriba.** El principio vale también para componentes. "Este servicio recibe la donación, la segmenta y además manda las notificaciones" es una clase Dios, pero de servicios. Por eso en la arquitectura del TPA hay un servicio específico para notificaciones: es la misma separación, a otra escala.

### 2.6 Cuánto separar

No hay un número. Cuánto más o cuánto menos se separa es una decisión. Lo que importa es que sepas que el principio existe, que lo podés no cumplir, y que si no lo cumplís sea a conciencia (M0, sección 1.1).

> **Molde:** "Saco [el envío] de [Notificacion] a una clase propia porque priorizo la cohesión; pago con una clase más."

> 📝 **Para el parcial, si te preguntan:** *"Tu clase `Donacion` tiene el método `segmentar()`, con bastante lógica. ¿Lo dejás ahí?"*
> Lo saco a una clase `SegmentadorDeDonaciones`, porque segmentar es una responsabilidad distinta de ser una donación: priorizo la cohesión de `Donacion` (principio de responsabilidad única) y evito que crezca hacia una clase Dios. Pago con una clase más y con que la donación ya no se segmenta sola.

---

## 3. O — Principio abierto/cerrado 🔴

### 3.1 El caso

Hay que calcular el área de distintas figuras. Primera versión: un método que recibe la figura, mira de qué tipo es y calcula.

```java
class Figura {
    String type;
    double radius;
    double side;

    Figura(String type, double radius, double side) {   // ("circle", 2, 0)
        this.type = type;
        this.radius = radius;
        this.side = side;
    }
}

class AreaCalculator {
    double calculateArea(Figura shape) {   // (un círculo de radio 2)
        if (shape.type.equals("circle")) {
            return Math.PI * shape.radius * shape.radius;
        } else if (shape.type.equals("square")) {
            return shape.side * shape.side;
        }
        throw new IllegalArgumentException("Figura desconocida");
    }
}
```

```java
System.out.println(new AreaCalculator().calculateArea(new Figura("circle", 2, 0)));
// Resultado esperado: 12.566370614359172
System.out.println(new AreaCalculator().calculateArea(new Figura("square", 0, 3)));
// Resultado esperado: 9.0
```

Funciona. Ahora piden agregar el triángulo. ¿Qué hay que hacer?

**Abrir `calculateArea` y agregarle otro `else if`.** Y ahí está el problema: para sumar algo nuevo tuviste que **modificar** un método que ya andaba. Si al tocarlo te equivocás en algo, podés romper el cálculo del círculo y del cuadrado, que no tenían nada que ver con tu cambio.

### 3.2 El principio

> **Las entidades deben estar abiertas para la expansión, pero cerradas para su modificación.**

Leído rápido parece una contradicción. Se entiende partiéndolo:

- **Abierto a la expansión:** se puede agregar comportamiento nuevo.
- **Cerrado a la modificación:** agregarlo no obliga a tocar el código que ya existe.

¿Con qué se logra? Con **herencia** y con **interfaces**. La sugerencia concreta es **evitar el uso excesivo de `switch`** (y de cadenas de `if`) y **propiciar el polimorfismo** entre objetos.

### 3.3 Aplicando el principio

Cada figura pasa a ser una clase que sabe calcular su propia área:

```java
abstract class Shape {
    abstract double area();
}

class Circle extends Shape {
    private final double radius;

    Circle(double radius) {   // (2)
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}

class Square extends Shape {
    private final double side;

    Square(double side) {   // (3)
        this.side = side;
    }

    @Override
    double area() {
        return side * side;
    }
}
```

`Shape` es abstracta y su `area()` no tiene cuerpo, porque no existe "el área de una figura" si no se dice cuál figura. Lo que hace `Shape` es **obligar** a cada hija a definir la suya.

Ahora sí, el triángulo:

```java
class Triangle extends Shape {
    private final double base;
    private final double height;

    Triangle(double base, double height) {   // (4, 5)
        this.base = base;
        this.height = height;
    }

    @Override
    double area() {
        return base * height / 2;
    }
}
```

```java
List<Shape> figuras = List.of(new Circle(2), new Square(3), new Triangle(4, 5));
for (Shape figura : figuras) {
    System.out.println(figura.area());
}
// Resultado esperado:
// 12.566370614359172
// 9.0
// 10.0
```

```
// ¿CÓMO FUNCIONA?
// 1. El for no sabe qué figura tiene en la mano: solo sabe que es una Shape y le pide area().
// 2. Cada objeto responde con SU cálculo (polimorfismo).
// 3. Para sumar Triangle se escribió una clase nueva. Circle y Square no se abrieron:
//    es imposible haberlos roto.
```

```
        ANTES                                   DESPUÉS
 ┌───────────────────────┐            ┌──────────────────────┐
 │    AreaCalculator     │            │   «abstract» Shape   │
 │  calculateArea(shape) │            │       area()         │
 │   if circle  ...      │            └──────────△───────────┘
 │   if square  ...      │               ┌───────┼────────┐
 │   if ???  ← se toca   │            Circle   Square   Triangle  ← se agrega
 └───────────────────────┘
  figura nueva = modificar             figura nueva = una clase más
```

El mismo razonamiento vale para un exportador: si hay que exportar en PDF, XLS y CSV, no va un método con un `switch` por formato. Va una clase por formato, todas con el mismo método. El día que pidan HTML, se agrega una clase y no se toca ninguna otra.

### 3.4 "¿Y si le agrego un método a la interfaz?"

Ojo con esto. Si a una interfaz que ya implementan varias clases le agregás un método, **estás modificando el contrato**: obligás a tocar todas las clases que la implementan para que lo definan. Eso rompe el principio.

No quiere decir que no se pueda. Si el método nuevo lo tienen que tener **todas**, es un cambio que hay que hacer. Pero si lo necesitan solo algunas, hay una salida mejor: **una interfaz nueva**, que implementan únicamente las clases que la necesitan. (Esa idea tiene nombre propio y es otro principio: M3.)

> **Molde:** "Modelo [cada formato] como una clase que implementa [Exportador] porque priorizo la extensibilidad: un formato nuevo es una clase nueva y no toco las que ya andan. Pago con más clases."

> 📝 **Para el parcial, si te preguntan:** *"Hoy se notifica por mail y por WhatsApp, y pueden sumarse medios. ¿Cómo lo diseñás?"*
> Con una interfaz común y una clase por medio, en lugar de un método con un `if` por medio: cumple el principio abierto/cerrado, porque sumar Telegram es agregar una clase sin modificar las existentes. Priorizo la extensibilidad y no arriesgo lo que ya funciona; pago con más clases.

---

## 4. Los dos juntos 🟡

No compiten: suelen aparecer uno detrás del otro. En el ejemplo del reporte, primero se separó el guardado (responsabilidad única) y eso habilitó tener varias formas de guardar sin tocar nada (abierto/cerrado).

| | Responsabilidad única | Abierto/cerrado |
|---|---|---|
| Pregunta que hace | ¿Esta clase hace una sola cosa? | ¿Puedo agregar un caso nuevo sin tocar lo que ya anda? |
| Señal de alarma | Para decir qué hace la clase, enumero | Un `if` o un `switch` que crece con cada caso nuevo |
| Qué evita | La clase Dios | Romper lo existente al agregar |
| Cualidad que cuida | Cohesión | Extensibilidad |

---

## Lo que queda abierto

El `if` de las figuras preguntaba **qué tipo de cosa** tenía enfrente, y el tipo de una figura no cambia: un círculo es siempre un círculo.

¿Y si el `if` pregunta **en qué situación está** un objeto, y esa situación **cambia** mientras el programa corre? Un producto que hoy es normal y mañana está en auge. Eso es M6.

---

## ✅ Checkpoint

1. ¿Cuál es el objetivo de los principios SOLID, dicho en una frase?
2. ¿Cómo te das cuenta, con una sola pregunta, de que una clase tiene más de una responsabilidad?
3. ¿Qué es una clase Dios y qué dos problemas trae?
4. Tenés una clase `Factura` con los métodos `calcularTotal()`, `imprimir()` y `enviarPorMail()`. ¿Qué harías y cómo lo justificás?
5. Explicá "abierto a la expansión, cerrado a la modificación" con el ejemplo de las figuras.
6. ¿Por qué `Shape` es abstracta y su `area()` no tiene cuerpo?
7. Le agregás el método `perimetro()` a una interfaz que ya implementan cuatro clases. ¿Rompe el principio abierto/cerrado? ¿Siempre está mal hacerlo?
8. ¿Qué relación hay entre haber separado `ReportSaver` y poder guardar en PDF y en XLS?

---

## Qué viene después

**M3 — LSP e ISP.** El principio más difícil de los cinco, el de sustitución de Liskov, y su vecino, el de segregación de interfaces.

---

**FIN DEL MÓDULO 2**
