# Clase desde cero — Clase 06 · Módulo 4: DIP y los cinco juntos

> **Versiones del código:** Java 21. Los ejemplos no usan Spring. Para ejecutarlos: poné las sentencias sueltas dentro de un `public static void main`, agregá `import java.util.List;` donde se usa `List`, y guardá el "antes" y el "después" en carpetas distintas, porque repiten nombres de clase.

---

## Sobre este documento

**Qué cubre:** el principio de **inversión de dependencias** (la D), qué principio apunta a la cohesión y cuál al acoplamiento, y los cinco principios aplicados a un mismo caso.

**Qué no cubre:** cómo hace Spring para inyectar dependencias por vos (preclase 04; se ve aplicado en M5).

## De dónde venís

De M2 y M3: los cuatro primeros principios. De la preclase 04: la inyección de dependencias.

**Acoplamiento**, en una línea: cuánto depende una clase de otra. Bajo acoplamiento = puedo cambiar una sin tener que tocar la otra.

**Inyección de dependencias**, en una línea: una clase no crea los objetos que necesita; los recibe desde afuera, por ejemplo en su constructor.

---

## 1. D — Principio de inversión de dependencias 🔴

### 1.1 El caso

Una aplicación que se conecta a una base de datos MySQL:

```java
class MySQLDatabase {
    void connect() {
        System.out.println("Connecting to MySQL");
    }
}

class Application {
    private final MySQLDatabase db;

    Application() {
        this.db = new MySQLDatabase();
    }

    void start() {
        db.connect();
    }
}
```

```java
new Application().start();
// Resultado esperado: Connecting to MySQL
```

Mirá el constructor de `Application`: adentro hay un `new MySQLDatabase()`.

Pregunta: **¿dónde está escrito con qué base de datos se conecta la aplicación?** Adentro de la propia `Application`. Si mañana hay que pasar a otra base, hay que abrir `Application` y cambiarle el código.

`Application` quedó **pegada** a `MySQLDatabase`. Eso es acoplamiento: no a "una base de datos", sino a **esa** base en particular.

### 1.2 El principio

> **Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones.** Es una forma de desacoplar módulos.

Más corto:

> **Depender de abstracciones, no de implementaciones concretas.**

Y formalmente: *una clase de mayor nivel de abstracción ("de una capa superior") no debería depender de clases de bajo nivel de forma directa, sino que solamente debería utilizarlas a través de sus interfaces.*

**Abstracción**, acá: una clase abstracta o una interfaz. Algo que dice *qué* se puede hacer sin decir *cómo*.

La sugerencia práctica para lograrlo: **usar inyección de dependencias**.

### 1.3 Aplicando el principio

Dos cambios. Primero, aparece una abstracción, `Database`, y la base concreta pasa a ser un caso de ella:

```java
abstract class Database {
    abstract void connect();
}

class MySQLDatabase extends Database {
    @Override
    void connect() {
        System.out.println("Connecting to MySQL");
    }
}
```

Segundo, `Application` deja de crear su base: **la recibe por parámetro**, y la recibe como `Database`.

```java
class Application {
    private final Database db;

    Application(Database db) {   // (una MySQLDatabase)
        this.db = db;
    }

    void start() {
        db.connect();
    }
}
```

```java
Application app = new Application(new MySQLDatabase());
app.start();
// Resultado esperado: Connecting to MySQL
```

¿Y si mañana hay que conectarse a PostgreSQL? Se escribe la clase nueva y se le pasa esa:

```java
class PostgresDatabase extends Database {
    @Override
    void connect() {
        System.out.println("Connecting to Postgres");
    }
}
```

```java
Application otra = new Application(new PostgresDatabase());
otra.start();
// Resultado esperado: Connecting to Postgres
```

```
// ¿CÓMO FUNCIONA?
// 1. Application ya no tiene ningún "new" de una base concreta. Solo sabe que recibe una Database.
// 2. Quien construye la Application decide cuál le pasa: se le INYECTA la dependencia desde afuera.
// 3. Para cambiar de MySQL a Postgres, la clase Application no se tocó.
```

Es lo mismo que pasó con `ReportSaver` en M2: una vez que algo es una abstracción, quien lo usa puede recibirlo desde afuera.

```
        ANTES                                      DESPUÉS
 ┌───────────────┐                        ┌───────────────┐      ┌──────────────────────┐
 │  Application  │                        │  Application  │─────►│ «abstract» Database  │
 │ new MySQL...  │                        │ (la recibe)   │      │      connect()       │
 └───────┬───────┘                        └───────────────┘      └──────────△───────────┘
         │ depende de la concreta                                    ┌──────┴───────┐
         ▼                                                    MySQLDatabase   PostgresDatabase
 ┌───────────────┐
 │ MySQLDatabase │                        Las dos partes dependen de la abstracción
 └───────────────┘
```

De ahí el nombre. Antes, la flecha iba de `Application` (alto nivel) a `MySQLDatabase` (bajo nivel). Ahora las dos miran a `Database`: la dependencia hacia lo concreto se **invirtió**.

### 1.4 "¿Por qué `Database` es abstracta?"

Porque "conectarse a una base de datos", así en general, no existe: la forma de conectarse es distinta para cada tipo de base. No tiene sentido que `Database` traiga un `connect()` con código, ni que alguien haga `new Database()`. Existe para definir el contrato y para que las concretas sean intercambiables. (Es el mismo razonamiento que con `Shape` en M2.)

### 1.5 "¿Alto nivel y bajo nivel son niveles tecnológicos?"

No solamente. El ejemplo de la base es muy tecnológico, pero la idea vale igual en el modelado.

Pensá en un reporte que lista donaciones. ¿Cómo le llegan las donaciones al reporte?

- **Mal:** el reporte, por su cuenta, va a buscarlas (se conecta, consulta). Queda atado a de dónde salen los datos.
- **Bien:** al reporte **le llegan** las donaciones desde afuera, por ejemplo en su constructor, como una lista. El reporte no sabe ni le importa de dónde vinieron.

El reporte se dedica a armar el reporte; conseguir los datos es problema de otro, que se los entrega. Es también lo que hace que cada capa trabaje con lo suyo y no "se saltee" capas.

> **Molde:** "[Application] recibe una [Database] por constructor en lugar de crearla, porque priorizo el bajo acoplamiento: puedo cambiar la implementación sin tocar [Application]. Pago con que alguien, afuera, tiene que armarla y pasársela."

> 📝 **Para el parcial, si te preguntan:** *"En tu diseño, `GeneradorDeReportes` hace `new RepositorioMySQL()` en su constructor. ¿Qué le cambiarías?"*
> Le haría recibir por constructor una interfaz `Repositorio`, en lugar de crear la clase concreta: así depende de una abstracción (principio de inversión de dependencias) y queda desacoplado del tipo de base. Priorizo el bajo acoplamiento, y de paso puedo pasarle un repositorio falso para testearlo; pago con que quien lo construye tiene que inyectarle la dependencia.

---

## 2. Qué principio apunta a qué 🔴

Cuando diseñás, hay tres cosas que buscás siempre: que el diseño sea **simple**, que tenga **alta cohesión** y que tenga **bajo acoplamiento**. Decirlo es fácil. Los principios son el **cómo**.

| Si querés… | Mirá… | Porque… |
|---|---|---|
| **Alta cohesión** | Responsabilidad única (S) | Te hace separar lo que no va junto |
| **Bajo acoplamiento** | Inversión de dependencias (D) | Evita que una clase quede pegada a una implementación concreta |
| **Bajo acoplamiento** | Segregación de interfaces (I) | Hace que cada clase conozca solo los métodos que usa |

⚠️ No lo des vuelta: la D **baja** el acoplamiento, no lo sube. Es fácil confundirse porque el principio habla todo el tiempo de "dependencias". Habla de ellas para sacarlas del medio.

Entonces, cuando revises un diseño:

- **¿Cohesión?** Mirá qué clases tenés y cómo están repartidas las responsabilidades. Si una tiene demasiado, ahí falta una abstracción que se lleve una parte.
- **¿Acoplamiento?** Buscá los `new` de clases concretas metidos adentro de otras clases, y las interfaces gordas.

---

## 3. Los cinco, sobre un mismo caso 🔴

Vale más ver los cinco aplicados a una sola cosa que cinco ejemplos sueltos. El caso: **las notificaciones del TPA**.

**Paso 1 — Responsabilidad única.** La notificación no se envía a sí misma. Aparece un **notificador**, cuya única responsabilidad es enviar. Y, un nivel más arriba, las notificaciones viven en un **servicio propio**: el mismo principio, aplicado a componentes.

**Paso 2 — Abierto/cerrado.** ¿Por qué medios se notifica? Mail, WhatsApp, SMS. ¿Pueden sumarse otros? Sí. Entonces conviene una estructura en la que cada medio sea una clase. El día que haya que sumar Telegram, se agrega una clase `Telegram` y no se toca ninguna de las otras.

**Paso 3 — Sustitución de Liskov.** ¿Esos medios son sustituibles entre sí? Sí, si a todos se les manda el mismo mensaje `notificar`, reciben el mismo parámetro, devuelven lo mismo y, sobre todo, **todos hacen lo que se espera**: notificar.

**Paso 4 — Segregación de interfaces.** ¿Qué métodos tiene la interfaz que comparten? Si es solo `notificar`, está bien. Supongamos que además alguien le puso `validar`, y que uno de los medios no lo implementa porque esa validación ya se hace en otra capa. Ahí hay dos avisos: se está rompiendo Liskov, y conviene partir en dos interfaces. Todo lo que es notificar, en una; lo otro, aparte.

**Paso 5 — Inversión de dependencias.** Cuando se usa el notificador, no tiene que tener escrito adentro por qué medio notifica. Se lo **inyectan** al construirlo. No hay una clase `NotificadorWhatsApp` con el medio fijo: hay un notificador, y desde afuera se le dice cómo comportarse.

```
                          ┌──────────────────────────────┐
   Notificacion           │        Notificador           │  ← S: enviar es su única tarea
   (solo los datos)       │  - medio: MedioDeNotificacion│  ← D: el medio se inyecta
                          └──────────────┬───────────────┘
                                         │
                                         ▼
                          ┌──────────────────────────────┐
                          │ «interface»                  │  ← I: una interfaz chica,
                          │ MedioDeNotificacion          │       con lo que todos usan
                          │   notificar(notificacion)    │
                          └──────────────△───────────────┘
                              ┌──────────┼───────────┬────────────┐
                            Mail     WhatsApp       SMS       Telegram   ← O: sumar uno = una clase
                              └──── todos notifican de verdad ────┘      ← L: son sustituibles
```

*(Los nombres del diagrama son ilustrativos: usá los de tu equipo.)*

Dos cosas para llevarte de este recorrido:

- Es muy probable que en tu notificador ya hayas cumplido la mayoría **sin darte cuenta**. Ahora podés nombrarlos.
- Y si alguno no se cumple, ya sabés cuál revisar.

---

## 4. Cómo se usa todo esto 🔴

**No hace falta saberlos de memoria.** Hace falta entender a qué apunta cada uno, para mirar tu diseño y ver si lo estás aplicando o rompiendo.

**En una primera versión es normal que algunos queden para mejorar.** El diseño se itera: se hace una pasada, se revisa contra los principios, se refina.

**No se pregunta "explique el principio X".** Lo que se evalúa es cómo resolvés: que al diseñar te des cuenta de que algo los rompe, y que cuando justifiques una decisión puedas decir "acá estoy aplicando tal principio".

Una hoja de ruta para revisar cualquier diseño:

| Pregunta | Principio |
|---|---|
| ¿Alguna clase hace demasiado? ¿Hay un verbo complejo que merece su propia clase? | S |
| Si mañana aparece un caso nuevo, ¿agrego una clase o tengo que abrir un `if`? | O |
| ¿Alguna subclase lanza una excepción o deja vacío un método heredado? | L |
| ¿Alguna interfaz tiene métodos que no todas sus clases usan? | I |
| ¿Alguna clase hace `new` de una implementación concreta que podría recibir desde afuera? | D |

---

## Lo que queda abierto

Todo lo del principio de inversión de dependencias lo viste "a mano": alguien hace `new Application(new MySQLDatabase())`.

En un proyecto Spring casi no escribís `new`. ¿Dónde está el principio, entonces? En M5 lo vas a ver apenas mires el controller.

---

## ✅ Checkpoint

1. En la primera versión de `Application`, ¿a qué quedó acoplada exactamente y por qué línea?
2. Enunciá el principio de inversión de dependencias en su versión corta.
3. ¿Qué dos cambios se hicieron para aplicarlo en el ejemplo?
4. ¿Por qué se llama "inversión"? Explicalo con las flechas del diagrama.
5. ¿Por qué `Database` es abstracta y no tiene sentido instanciarla?
6. Un `GeneradorDeInformes` consulta él mismo la base para traer las ventas. ¿Qué principio rompe y cómo lo cambiás?
7. ¿Qué principio mirás si querés subir la cohesión? ¿Y cuáles dos si querés bajar el acoplamiento?
8. Aplicá los cinco principios, uno por uno, a un "exportador de reportes" que hoy exporta a PDF y a CSV.
9. ¿Qué se espera de vos respecto de estos principios en el parcial?

---

## Qué viene después

**M5 — Las capas del Trend Service.** Arranca el ejercicio: el servicio nuevo, de afuera hacia adentro, hasta chocar con el método que todavía no sabemos escribir.

---

**FIN DEL MÓDULO 4**
