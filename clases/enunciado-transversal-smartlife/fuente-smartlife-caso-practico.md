# SmartLife Platform — Sistema Integral Orientado a Servicios · Caso práctico anual

> Conversión fiel a Markdown de [DDSI UTN BA] SmartLife - Caso práctico.docx (20 páginas).

**Notas de conversión:**
1. **El original es un `.docx`** (export de Google Docs), no un PDF. La verificación visual se hizo rasterizando el documento completo (20 páginas) y revisando además las imágenes embebidas a su resolución original.
2. **Numeración duplicada del original, transcrita tal cual:** el número **1.2** aparece dos veces ("Introducción y objetivos" y "Consignas Generales del Trabajo" — la primera debería ser 1.1), y el número **4.5** aparece dos veces ("API REST Sugerida" y "Eventos Publicados").
3. **Jerarquía irregular del original:** "4.6. Casos de Prueba Obligatorios" está un nivel de título por debajo de sus secciones hermanas (4.1–4.5); se replica tal cual. "6.7. API REST Sugerida" no usa estilo de título en el original (es un párrafo común), pero visualmente cumple el rol de título de sección: se transcribe como título del mismo nivel que 6.6 y 6.8.
4. En la sección 7, varios ítems figuran internamente con estilo de título pero **renderizan como viñetas** en el documento; se transcriben como viñetas (lo que ve el lector).
5. **Subrayados del original → cursiva** (Markdown no tiene subrayado nativo).
6. Los encabezados de página del original llevan un banner institucional de la cátedra (sigla DDSI y nombre de la asignatura) y el texto "Caso práctico anual | SmartLife Platform – Sistema Integral Orientado a Servicios"; el pie lleva "Página N". No se replican por ser mobiliario de página, no contenido.
7. El docx contiene tres imágenes (portada, banner de encabezado y diagrama de despliegue); internamente numeradas 1, 2 y 4 — el hueco "image3" es de numeración interna del archivo, no hay contenido faltante.

---

## Portada

*(Página de portada: título del documento, logo y año.)*

**SmartLife Platform — Sistema Integral Orientado a Servicios**

*(Ilustración cuadrada de esquinas redondeadas, fondo azul oscuro: ciudad inteligente en estilo flat — edificios en tonos turquesa y blanco, torre de comunicaciones central con ondas de señal e íconos de conectividad.)*

# Caso práctico anual

-2026-

---

# 1. Introducción General

# 1.2. Introducción y objetivos

En el marco de la asignatura se propone el análisis, diseño e implementación del ecosistema **SmartLife**, una plataforma orientada a servicios destinada a gestionar distintos aspectos de una ciudad inteligente.

SmartLife integra soluciones para:

- Gestión de ventas e impuestos de comercios adheridos.
- Análisis de tendencias de consumo en tiempo real.
- Seguridad inteligente para hogares conectados.
- Registro transversal de errores y monitoreo técnico.

El Sistema estará compuesto por múltiples servicios desacoplados, cada uno con un dominio claramente definido y responsabilidades específicas. Estos servicios se comunicarán mediante:

- **APIs REST** para interacciones sincrónicas.
- **Eventos asincrónicos** publicados en un broker de mensajería común.

El objetivo del trabajo práctico es que los estudiantes:

- Diseñen una arquitectura orientada a servicios con bajo acoplamiento.
- Modelen dominios complejos aplicando principios de orientación a objetos.
- Implementen y justifiquen el uso de patrones de diseño en contextos reales.
- Apliquen principios SOLID y buenas prácticas de diseño.
- Justifiquen decisiones arquitectónicas mediante diagramas UML (despliegue y componentes) y documentación técnica.

SmartLife no debe entenderse como un Sistema monolítico, sino como un ecosistema compuesto por servicios autónomos que colaboran entre sí a través de contratos bien definidos.

El enfoque del trabajo será incremental: cada servicio se desarrollará y profundizará progresivamente, incorporando nuevos requerimientos y refinando las decisiones de diseño.

# 1.2. Consignas Generales del Trabajo

El desarrollo del ecosistema SmartLife deberá realizarse de manera incremental, abordando cada dominio de forma independiente y respetando la arquitectura general definida en este documento.

Para **cada servicio de dominio**, se deberá presentar:

### A. Modelado

- Diagrama de clases UML completo del dominio.
- Identificación explícita de los patrones de diseño utilizados.
- Justificación de relaciones, responsabilidades y decisiones de modelado.

### B. Implementación

- Implementación en código Java.
- Aplicación de principios SOLID.
- Separación en capas cuando corresponda.
- Persistencia desacoplada del dominio.
- Manejo adecuado de errores mediante el Logging SDK.

### C. Documento de Decisiones de Diseño

Se deberá llevar al día un documento técnico que explique:

- Qué patrones fueron utilizados y por qué.
- Qué alternativas se descartaron.
- Cómo se garantiza la extensibilidad futura.
- Qué principios arquitectónicos se aplicaron.
- Justificación de decisiones relevantes.

No se aceptarán implementaciones sin justificación de diseño.

## Integración Final

Una vez desarrollados todos los dominios de manera independiente, se deberá realizar una etapa de integración que contemple:

- Implementación del **Frontend Server**.
- Integración de todos los servicios mediante APIs REST.
- Configuración del broker de eventos.
- Verificación de publicación y consumo de eventos.
- Uso transversal del Logging SDK en todos los servicios.

La integración deberá respetar el diagrama de arquitectura definido en la Sección 3.

# 2. Visión Arquitectónica General del Ecosistema SmartLife

## 2.1. Enfoque Arquitectónico

SmartLife se concibe como un ecosistema de servicios autónomos, cada uno responsable de un dominio específico de la ciudad inteligente.

La arquitectura adoptada combina:

- Arquitectura orientada a servicios (SOA / microservicios)
- Comunicación sincrónica mediante APIs REST
- Comunicación asincrónica basada en eventos
- Desacoplamiento mediante broker de mensajería
- Componentes transversales reutilizables (Logging SDK)
- Separación de lógica de frontend

El sistema distingue claramente:

- **Clients**: navegadores web que consumen la plataforma.
- **Frontend Server**: servidor encargado de exponer la interfaz HTTP pública, devolver las vistas HTML a los navegadores y orquestar llamadas hacia los servicios internos.
- **Servicios de dominio**: Sales, Trends y Security.
- **Broker de eventos**: canal de comunicación asincrónica.
- **Logging SDK**: componente embebido dentro de cada servicio.

El cliente únicamente se comunica con el Frontend Server mediante HTTPS. El frontend, a su vez, interactúa con los servicios internos vía REST.

Cada servicio posee:

- Su propio modelo de dominio.
- Persistencia independiente.
- Autonomía de despliegue.
- Logging embebido mediante SDK.

No existe una base de datos compartida entre servicios.

## 2.2. Servicios que componen SmartLife

El ecosistema estará compuesto por los siguientes servicios:

### 1. Frontend Server

Responsable de:

- Exponer la API pública consumida por navegadores web
- Orquestar llamadas hacia los servicios internos.
- Centralizar autenticación y validaciones básicas.
- Actuar como cliente liviano desacoplado del dominio.

El Frontend Server no contiene lógica de negocio de dominio.

### 2. Sales Service

Responsable de:

- Gestión de productos.
- Registro de ventas.
- Cálculo de impuestos configurables.
- Notificación a organismos externos (SFFA y SVIBAA).
- Publicación del evento VentaRegistrada.

### 3. Trends Service

Responsable de:

- Determinar el nivel de tendencia de un producto.
- Gestionar transiciones de estado (Normal, En auge, En tendencia).
- Generar íconos y leyendas dinámicas.
- Consumir el evento VentaRegistrada.

### 4. Home Security Service

Responsable de:

- Procesar datos de sensores.
- Detectar amenazas (robo, incendio, gas, baja tensión).
- Ejecutar acciones configurables.
- Gestionar el estado del hogar (Seguro / En peligro).
- Publicar eventos de amenaza detectada.

### 5. Logging SDK (componente transversal)

Responsable de:

- Registrar excepciones en múltiples destinos.
- Ser embebido dentro de cada servicio.
- Publicar evento ErrorRegistrado en el broker.
- Permitir extensibilidad de destinos sin modificar código cliente.

Este componente no constituye un dominio funcional de negocio, sino un componente transversal.

## 2.3. Modelo de Comunicación

La comunicación entre servicios seguirá dos mecanismos claramente diferenciados:

### Comunicación Sincrónica (REST)

Utilizada cuando:

- Se requiere respuesta inmediata.
- Se necesita consulta directa de información.

Ejemplo:

- Registro de venta.
- Consulta de tendencia.

### Comunicación Asincrónica (Eventos)

Utilizada cuando:

- Se busca desacoplamiento.
- No se requiere respuesta inmediata.
- Se desea permitir que múltiples servicios reaccionen ante un mismo hecho.

Los eventos serán publicados en un **broker de mensajería común** (conceptualmente RabbitMQ o equivalente).

Ejemplo:

- VentaRegistrada
- AmenazaDetectada
- HogarEnPeligro

## 2.4. Principios Arquitectónicos Adoptados

El diseño del sistema deberá respetar los siguientes principios:

- Bajo acoplamiento entre servicios.
- Alta cohesión interna.
- Principio de Responsabilidad Única.
- Open/Closed Principle.
- Separación clara de dominios.
- Persistencia aislada por servicio.

## 2.5. Consideraciones de Extensibilidad

La arquitectura deberá permitir:

- Incorporar nuevos servicios sin modificar los existentes.
- Agregar nuevos tipos de eventos.
- Incorporar nuevos impuestos.
- Incorporar nuevos niveles de tendencia.
- Incorporar nuevos tipos de amenazas.
- Incorporar nuevos destinos de logging.

La evolución del Sistema no deberá requerir modificaciones invasivas sobre código ya existente.

# 3. Arquitectura General del Sistema

La arquitectura de SmartLife se basa en un conjunto de servicios autónomos desplegados de manera independiente y comunicados mediante APIs REST y un broker de mensajería para eventos asincrónicos.

Cada servicio se despliega como una unidad independiente y contiene su propia lógica de negocio y persistencia.

La siguiente figura representa el diagrama de despliegue general del sistema:

```
                       ┌──────────────────────────┐
                       │      «Client Device»     │
                       │   ┌───────────────────┐  │
                       │   │    Web Browser    │  │
                       │   └───────────────────┘  │
                       └────────────┬─────────────┘
                                    │ HTTPS
                                    ▼
                       ┌──────────────────────────┐
                       │         «Server»         │
                       │      Frontend Server     │
                       │   ┌───────────────────┐  │
                       │   │ SmartLife Web App │  │
                       │   └───────────────────┘  │
                       └─────┬───────┬───────┬────┘
                       REST  │  REST │  REST │
              ┌──────────────┘       │       └──────────────┐
              ▼                      ▼                      ▼
 ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
 │      «Server»       │ │      «Server»       │ │      «Server»       │
 │     Sales Node      │ │     Trends Node     │ │    Security Node    │
 │ ┌─────────────────┐ │ │ ┌─────────────────┐ │ │ ┌─────────────────┐ │
 │ │  Sales Service  │ │ │ │  Trends Service │ │ │ │ Security Service│ │
 │ │ ┌─────────────┐ │ │ │ │ ┌─────────────┐ │ │ │ │ ┌─────────────┐ │ │
 │ │ │ Logging SDK │ │ │ │ │ │ Logging SDK │ │ │ │ │ │ Logging SDK │ │ │
 │ │ └─────────────┘ │ │ │ │ └─────────────┘ │ │ │ │ └─────────────┘ │ │
 │ └─────────────────┘ │ │ └─────────────────┘ │ │ └─────────────────┘ │
 └──────────┬──────────┘ └──────────┬──────────┘ └──────────┬──────────┘
            │ Eventos               │ Eventos               │ Eventos
            └──────────────┐        │        ┌──────────────┘
                           ▼        ▼        ▼
                    ┌──────────────────────────────┐
                    │       «Message Broker»       │
                    │   ┌──────────────────────┐   │
                    │   │       Event Bus      │   │
                    │   └──────────────────────┘   │
                    └──────────────────────────────┘
```

**Descripción del diagrama (diagrama de despliegue UML):** en la cima hay un nodo «Client Device» que contiene el componente Web Browser. De él sale una flecha rotulada **HTTPS** hacia un nodo «Server» llamado **Frontend Server**, que contiene el componente **SmartLife Web App**. Del Frontend Server salen tres flechas rotuladas **REST**, una hacia cada uno de los tres nodos de dominio, todos estereotipados «Server»: **Sales Node** (contiene el componente Sales Service), **Trends Node** (contiene Trends Service) y **Security Node** (contiene Security Service). Dentro de cada componente de servicio hay anidado un componente **Logging SDK** (embebido — el SDK vive adentro de cada servicio, no como nodo aparte). De cada uno de los tres nodos de dominio sale una flecha rotulada **Eventos** que converge en un nodo inferior estereotipado «Message Broker», que contiene el componente **Event Bus**.

# 4. Servicio de Ventas (*Sales Service*)

## 4.1. Contexto del Dominio

La ciudad inteligente permite que los comercios adheridos registren todas sus ventas a través de la plataforma SmartLife. Cada venta debe calcular impuestos y notificar a distintos interesados.

## 4.2. Reglas de Negocio

Actualmente, los productos pueden clasificarse en productos Electrónicos y productos de Hogar.

A todos los productos se les debe aplicar el impuesto IVA. Además:

- A los productos electrónicos también se les aplica el EO
- A los productos de Hogar también se les aplica el EI

### *Cálculo de Impuestos*

- IVA = 0.21 * precioBase
- EO = 0.5 * precioBase + 4 * GananciasImpositivasEO
- EI = precioBase / 4 + 0.3 * GananciasImpositivasEI

*Ganancias Impositivas:*

- EO = 4
- EI = 3.5

***PrecioFinal = precioBase + suma(ImpuestosAplicados)***

Se debe considerar que:

- Los porcentajes y ganancias impositivas pueden cambiar en el futuro.
- Pueden agregarse nuevos impuestos por tipo de producto.

## 4.3. Observadores de Venta

Cuando se registra una venta, los siguientes interesados deben ser notificados:

1. *SFFA - Servicio de Facturación Ficticia Argentina*: este Sistema nos brinda una SDK para poder notificarle las ventas ocurridas y que pueda corroborar si se facturó correctamente por el comercio involucrado. La SDK para Java se encuentra disponible en su repositorio.
2. *SVIBAA - Servicio de Verificación de Impuestos Bien Aplicados*: este Sistema brindará una API REST para que le notifiquemos cada vez que ocurre una venta. Su intención es verificar si calculamos y aplicamos correctamente los impuestos. Por el momento desconocemos su interfaz pues aún está en etapa de desarrollo.

## 4.4. Casos de Uso

A continuación se listan los casos de uso mínimos:

- ***Gestionar productos***: los comercios deben poder dar de alta, modificar, eliminar y listar todos los productos que venden.
- ***Registrar ventas***: los comercios deben poder dar de alta ventas de sus productos. Cada venta puede involucrar uno o varios productos.
- ***Consultar precio de productos***: los comercios deben poder consultar los precios finales de sus productos.

## 4.5. API REST Sugerida

### Productos

- GET /sales-service/productos
- GET /sales-service/productos/{id}
- POST /sales-service/productos
- PUT /sales-service/productos

### Ventas

- POST /sales-service/ventas

### Precios

- GET /sales-service/productos/{id}/precio

## 4.5. Eventos Publicados

- ***VentaRegistrada***: se debe publicar este evento en el Broker que comunica todos los servicios de SmartLife, en el tópic "eventos". En el cuerpo se debe enviar el detalle completo de la venta en formato JSON.

### 4.6. Casos de Prueba Obligatorios

Se deben satisfacer, como mínimo, los siguientes casos de prueba:

- Venta de un producto **Electrónico** para verificar el cálculo conjunto de **IVA + EO**.
- Venta de un producto de **Hogar** para verificar el cálculo conjunto de **IVA + EI**.
- Venta compuesta por **dos productos electrónicos** para verificar el cálculo de impuestos por producto y el total de la venta.
- Venta compuesta por **productos de distinto tipo (Electrónico y Hogar)** para verificar la correcta aplicación de los impuestos correspondientes a cada uno.

Para todos los casos de prueba se deben utilizar los siguientes datos de ejemplo:

- Producto electrónico: **"Smart TV 50"**, precio base **100**.
- Producto de hogar: **"Cafetera Express"**, precio base **100**.

# 5. Servicio de Tendencias de Consumo (*Trends Service*)

## 5.1. Contexto del Dominio

La plataforma SmartLife debe mostrar indicadores de popularidad de productos vendidos en la ciudad inteligente. Estos indicadores serán visibles tanto en la plataforma SmartLife Marketplace como en dashboards gubernamentales.

Cada vez que un producto sea visualizado en la plataforma, se deberá mostrar un **ícono y una leyenda** que dependen de su nivel de tendencia de consumo.

Independientemente del nivel de tendencia, siempre se debe mostrar un detalle con el siguiente formato: ***icono - leyenda*** donde tanto el ícono como la leyenda variarán según el nivel de tendencia del producto.

## 5.2. Niveles de Tendencia

### Los niveles de tendencia posibles son:

### Normal

- Ícono: CHART (📊)
- Leyenda: "***Nombre del comercio – Nombre del producto – Categoría del producto***"
- Cuando un producto supera las **1000 ventas acumuladas en este nivel de tendencia**, pasa a considerarse **"En auge"**.

### En auge

- Ícono: ROCKET (🚀)
- Leyenda: "***Nombre del comercio – Nombre del producto (Categoría – Precio Base)***"
- Si el producto supera las **50.000 ventas acumuladas en ese nivel de tendencia** y tiene **más de 20.000 likes**, será considerado **"En tendencia"**.
- Si el producto recibe **5.000 dislikes mientras está en auge**, volverá a considerarse **Normal**.

### En tendencia

- Ícono: FIRE (🔥)
- Leyenda: ***"Nombre del producto – Nombre del comercio (Categoría – Precio Base)"***
- Si el producto **no registra ventas durante las últimas 24 horas**, volverá a considerarse **Normal**.

## 5.3. Consideraciones Técnicas

Para obtener los sustitutos Unicode de los íconos, se debe utilizar la siguiente web: https://apps.timwhitlock.info/emoji/tables/unicode

Se podrá considerar la siguiente clase auxiliar:

```java
public class Icono {

    public static Icono CHART = new Icono(new int[]{0xD83D, 0xDCCA});
    public static Icono ROCKET = new Icono(new int[]{0xD83D, 0xDE80});
    public static Icono FIRE = new Icono(new int[]{0xD83D, 0xDD25});

    private int[] internalEncoding;

    Icono(int[] internalEncoding){
        this.internalEncoding = internalEncoding;
    }

    public String texto() {
        return new String(internalEncoding, 0, internalEncoding.length);
    }
}
```

## 5.4. Casos de uso

A continuación se listan los casos de uso mínimos:

- ***Listar*** productos, cada uno con su correspondiente detalle.
- ***Actualizar el estado del producto*** según ventas, likes, dislikes y actividad reciente.

## 5.5. API REST sugerida

- GET /trends/productos/{id}
- GET /trends/productos
- POST /trends/productos/ventas/test (solamente con fines de testeo)
- POST /trends/productos/{id}/likes
- POST /trends/productos/{id}/dislikes

*IMPORTANTE*

- Los productos se gestionan en el Servicio de Ventas (Sales Service). Este servicio importará los productos desde allí, así como también importará los comercios.
- Los datos a importar de los productos desde el Servicio de Ventas serán: id, nombre, nombre de categoría, precio base y comercio.
- Los datos a importar de los comercios desde el Servicio de Ventas serán: id, nombre.

## 5.6. Eventos consumidos

El servicio deberá suscribirse al broker de eventos de SmartLife.

- ***VentaRegistrada*** (publicado por Sales Service): Se utilizará para actualizar el contador de ventas del producto y detectar tendencias de productos.

## 5.7. Casos de Prueba Obligatorios

Se deben satisfacer, como mínimo, los siguientes casos de prueba:

1. **"Smart TV 50" recién lanzado (estado Normal).**
2. **"Smart TV 50" pasa a "En auge" al superar las ventas mínimas.**
3. **"Smart TV 50" baja a Normal por exceso de dislikes.**
4. **"Smart TV 50" pasa a "En tendencia" por récord de ventas y likes.**
5. **"Smart TV 50" vuelve a Normal por no registrar ventas en las últimas 24 horas.**

**Datos de prueba obligatorios**

- Producto: **"Smart TV 50"**
- Comercio: **"ElectroMart"**
- Categoría: **"Electrónicos"**
- Precio base: **250000**

# 6. Servicio de Seguridad Inteligente (*Security Service*)

## 6.1. Contexto del Dominio

La plataforma SmartLife brinda servicios inteligentes para hogares conectados. Uno de los componentes fundamentales del ecosistema es el **Servicio de Seguridad del Hogar**, encargado de detectar amenazas e incidentes y de coordinar las acciones automáticas de respuesta.

El sistema debe procesar información proveniente de sensores instalados en los hogares y reaccionar de manera configurable según las preferencias del propietario.

Las amenazas e incidentes considerados en esta primera etapa son:

- Robo
- Incendio
- Fuga de gas
- Tensión de electricidad baja

## 6.2. Detección de amenazas e incidentes

### 6.2.1. Robo

Los sensores de movimiento y las cámaras de seguridad envían periódicamente datos al sistema. Ante la llegada de estos datos, el Sistema deberá ejecutar los siguientes pasos:

1. **Decodificar los datos recibidos**
   - Nivel de presencia humana
   - Grado de confiabilidad del dato
2. **Analizar el grado de riesgo:** El riesgo podrá ser:
   - Bajo
   - Medio
   - Alto
3. **Verificar si existe un robo:** Dependiendo del grado de riesgo aceptable configurado por el usuario, se decidirá si se detecta un evento de robo o no.

### 6.2.2. Incendio

Los sensores de humo enviarán datos periódicamente al Sistema. El Sistema deberá verificar si los valores se encuentran dentro del rango normal esperado. Si se detectan valores fuera del rango, se considerará un evento de incendio.

### 6.2.3. Fuga de Gas

El detector de gas realizará una verificación semanal. Si se detecta una fuga, se deberá generar un evento de fuga de gas.

### 6.2.4. Baja Tensión Eléctrica

Un dispositivo conectado a la red eléctrica medirá la tensión entrante y enviará los datos periódicamente. El Sistema deberá verificar si la tensión se encuentra dentro del rango esperado.

## 6.3. Reglas de Reacción ante Eventos

Ante la detección de amenazas o incidentes, el Sistema deberá reaccionar de la siguiente manera:

### Robo

- Deberá sonar la alarma del hogar.
- Opcionalmente:
  - Llamar a la policía.
  - Llamar a una persona confiable configurada por el usuario.

### Incendio

- Se deberá llamar a los bomberos y dejar un mensaje de voz generado por IA.
- Opcionalmente:
  - Activar los rociadores de agua si el hogar dispone de este componente.

### Fuga de Gas

- Mostrar un aviso en la pantalla central de control del hogar.

### Baja Tensión Eléctrica

- Mostrar un aviso en la pantalla central de control.
- Opcionalmente:
  - Activar el elevador de tensión si el hogar dispone de este componente.

## 6.4. Registro de Eventos

Todos los eventos detectados deberán registrarse, almacenando: Tipo de evento, fecha y hora, nivel de riesgo (si aplica), acciones ejecutadas. Estos eventos deberán poder visualizarse desde la pantalla central del hogar.

## 6.5. Información del Hogar

De cada hogar se deberá almacenar: dirección, teléfono, identificador en SmartLife, fecha de alta

### Además, se debe considerar que un hogar puede considerarse "seguro" o "en peligro":

- Se considera que un hogar está **en peligro** cuando ocurre algún evento de amenaza o accidente.
- El hogar sólo podrá volver a estar **seguro** cuando el usuario lo indique explícitamente.

Si el hogar está **en peligro**, **no se deberá mostrar su información** en la pantalla central de control. Si está **seguro**, se podrá mostrar sin restricciones.

## 6.6. Casos de Uso

- Procesar datos de sensores de movimiento y cámaras.
- Procesar datos de sensores de humo.
- Procesar datos del detector de gas.
- Procesar datos de tensión eléctrica.
- Detectar amenazas y accidentes.
- Ejecutar acciones configuradas por el usuario.
- Registrar eventos.
- Consultar eventos históricos.
- Consultar información del hogar (solo si está seguro).
- Cambiar manualmente el estado del hogar a "Seguro".

## 6.7. API REST Sugerida

- GET /security-service/eventos/{id}
- GET /security-service/hogares/{id}
- GET /security-service/hogares/{id}/eventos
- PUT /security-service/hogares/{id}/seguridad

## 6.8. Eventos Publicados

El servicio deberá publicar los siguientes eventos en el broker de SmartLife:

- **AmenazaDetectada** (tipo: robo, incendio, gas, tensión)
- **HogarEnPeligro**
- **HogarSeguro**

Estos eventos podrán ser consumidos por otros servicios, como SmartLife Government Dashboard.

## 6.9. Casos de Prueba Obligatorios

Se deben satisfacer, como mínimo, los siguientes casos de prueba:

1. Se detecta un robo con riesgo alto y se activa la alarma y llamadas configuradas.
2. Se detecta un incendio y se llaman a los bomberos y se activan los rociadores.
3. Se detecta una fuga de gas y se muestra una alerta en la pantalla central.
4. Se detecta baja tensión y se activa el elevador de tensión.
5. El hogar entra en estado En peligro y no se muestra su información.
6. El usuario marca manualmente el hogar como Seguro y se vuelve a mostrar la información.

# 7. Servicio de Logging Centralizado (Logging Service)

## 7.1. Contexto del Dominio

La plataforma SmartLife requiere un componente transversal que permita registrar errores (excepciones) ocurridos durante la ejecución de sus distintos servicios.

Este componente deberá ser reutilizable en múltiples proyectos Java, independientemente de su arquitectura (monolítica o basada en microservicios), y configurable según el destino donde se desee persistir la información de error.

El objetivo principal es desacoplar la lógica de registro de errores del resto de la aplicación.

## 7.2. Requisitos funcionales

El componente deberá:

- Registrar excepciones ocurridas en tiempo de ejecución.
- Permitir configurar el destino del registro.
- Permitir extender el sistema con nuevos destinos sin modificar el código existente.
- Registrar, como mínimo, la siguiente información:
  - Fecha y hora
  - Tipo de excepción
  - Mensaje de error
  - Stack trace
  - Nombre del servicio que generó el error

## 7.3. Destinos de Logging Soportados

En esta primera versión, el componente deberá permitir registrar errores en los siguientes destinos:

- **Consola (Terminal):** Mostrar el error formateado en la salida estándar.
- **Archivo**
  - Persistir el error en un archivo configurable.
  - El archivo deberá crearse si no existe.
  - Los registros deberán agregarse sin sobrescribir el contenido anterior.
- **Base de datos:** Se deberán soportar las siguientes bases de datos: MongoDB y MySQL**.** El diseño deberá permitir agregar nuevos motores de base de datos sin modificar la lógica central del componente.

## 7.4. Requisitos No Funcionales

- El componente deberá ser configurable mediante parámetros externos (por ejemplo, archivo de configuración o properties).
- No deberá depender directamente de implementaciones concretas.
- Deberá ser fácilmente testeable.

## 7.5. API Pública sugerida

El componente deberá exponer una interfaz pública similar a la siguiente:

```java
public interface Logger {
    void log(Exception exception);
}
```

El cliente del componente no deberá conocer la implementación concreta utilizada. Ejemplo de uso:

```java
Logger logger = LoggerFactory.create();
logger.log(e);
```

## 7.6. Casos de uso

Se deberán cumplir los siguientes casos de uso:

- Registrar excepción en consola.
- Registrar excepción en archivo.
- Registrar excepción en MongoDB.
- Registrar excepción en MySQL.
- Cambiar destino de logging sin modificar código cliente.

## 7.7. Eventos Publicados (Integración SmartLife)

En el contexto de SmartLife, este componente podrá utilizarse en:

- Sales Service
- Trends Service
- Home Security Service

Opcionalmente, el Logging Service podrá publicar un evento:

- **ErrorRegistrado**: Permitirá que otros servicios (como un dashboard de monitoreo) reaccionen ante fallas críticas.

## 7.8. Casos de Prueba Obligatorios

Se deberán satisfacer, como mínimo, los siguientes casos:

- Registrar una excepción en consola.
- Registrar una excepción en un archivo.
- Registrar una excepción en MongoDB.
- Registrar una excepción en MySQL.
- Cambiar la configuración sin modificar el código cliente.
- Agregar un nuevo destino (por ejemplo, PostgreSQL) sin modificar la interfaz Logger.

---

**FIN DEL ARCHIVO FUENTE — SmartLife Platform: Caso práctico anual 2026**
