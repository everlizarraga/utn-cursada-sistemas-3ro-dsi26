# DonaTrack — TP Anual 2026 — General (portada, contexto y requerimientos mínimos de UI/UX)

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "general": cubre las páginas 1 a 6** (portada, contexto general y requerimientos mínimos de UI/UX). El documento completo está fragmentado en 8 archivos: `general` (este) · `entrega1` … `entrega6` · `anexo-links`.

**Notas de conversión:**

1. El encabezado de página del Word (texto repetido "Trabajo Práctico Anual 2026" + imágenes de membrete) y los pies de página se omiten como mobiliario de página; no son contenido del documento.
2. Los encabezados vacíos del Word (headings sin texto usados como salto de página) se omiten.
3. Los subtítulos del original que no usan estilo de heading de Word ("Marco Institucional", "Acceso", etc.) se promovieron a headings Markdown replicando la jerarquía visual del documento.
4. La ilustración de la portada no pudo verificarse visualmente en detalle por una limitación del entorno de conversión; se describe solo lo confirmado (composición y paleta). La Figura 1 sí se verificó visualmente en detalle y se representa en ASCII simplificado + descripción textual completa; el original está enlazado en su epígrafe.
5. Errores y particularidades del original se transcriben tal cual (p. ej., "12 de Octubre" y "16 de Noviembre" con mayúscula en la tabla de entregas).

---

## Portada

**DonaTrack - Sistema de Gestión y Trazabilidad de Donaciones**

*(Ilustración central de la portada: imagen cuadrada, fondo crema, ilustración en tonos marrones/anaranjados cálidos — logo/arte del sistema DonaTrack.)*

Trabajo Práctico Anual Integrador

-2026-

---

## Contexto general

### Marco Institucional

UTN Solidaria es una iniciativa de la Subsecretaría de Asuntos Estudiantiles de nuestra Facultad, orientada a acompañar y asistir a personas en situación de vulnerabilidad a través de distintas acciones solidarias organizadas por estudiantes y voluntarios. Se constituye como un espacio de articulación entre estudiantes, docentes y graduados, con el propósito de canalizar acciones solidarias que generen un impacto positivo y sostenible en la sociedad.

El área busca complementar la formación académica de los futuros profesionales, impulsando valores como la responsabilidad social, la empatía y el trabajo colaborativo. En este marco, UTN Solidaria se posiciona como un puente entre la universidad y la comunidad, promoviendo la participación activa frente a problemáticas sociales y fomentando el desarrollo de soluciones concretas desde una perspectiva interdisciplinaria.

Entre sus principales líneas de acción se destaca el reparto de viandas a personas en situación de vulnerabilidad en los alrededores de la sede Medrano y de donaciones recibidas de alimentos no perecederos, ropa, abrigo, colchones y frazadas, el acompañamiento a instituciones educativas y comunitarias como el Hospital Gandulfo y un hogar de niños, y la generación de espacios de voluntariado que permitan a los participantes involucrarse de manera directa con diversos contextos sociales. Su trabajo se sostiene gracias al compromiso de los voluntarios y a las donaciones de quienes confían y acompañan cada una de las propuestas.

En el marco del presente trabajo práctico de grado, se propone analizar y modelar los distintos procesos que conforman UTN Solidaria, utilizando esta iniciativa como caso de estudio, y llevarla a la práctica mediante el diseño y desarrollo de una solución tecnológica que integre herramientas y enfoques propios de la Ingeniería en Sistemas de Información.

De este modo, se busca articular la formación tecnológica con el compromiso social, contribuyendo a la formación de profesionales no solo altamente capacitados, sino también conscientes de su rol en la sociedad y comprometidos con la transformación de su entorno.

### Contexto

Una organización sin fines de lucro dedicada a la recolección y distribución de donaciones de bienes materiales enfrenta dificultades para gestionar y dar trazabilidad a los recursos que recibe. La falta de un sistema unificado provoca desorden, duplicación de registros y poca claridad sobre el destino de las donaciones, perjudicando la transparencia y eficiencia.

### Nuestro sistema

A partir de la problemática identificada y presentada en la sección anterior, se propone el diseño y desarrollo de ***DonaTrack***: una solución digital orientada a organizar, registrar y monitorear las donaciones desde su recepción en el depósito de la organización hasta su entrega a entidades beneficiarias que las requieran. El objetivo del sistema será mejorar la distribución de recursos y, al mismo tiempo, fortalecer la confianza de personas donantes y entidades beneficiarias de las donaciones.

En este marco, diseñaremos e implementaremos una arquitectura distribuida en servicios:

- un ***servicio de gestión de personas donantes, entidades beneficiarias y donaciones (en adelante, Servicio de Donaciones)***, que permitirá el alta, baja y modificación de personas donantes (humanas o jurídicas), registro de donaciones con trazabilidad y auditoría de estados y de entidades beneficiarias.
- un ***servicio de logística y gestión de camiones y entregas (en adelante, Servicio de Logística)***, que garantizará la generación de rutas de los camiones de la organización para la entrega de las donaciones y la trazabilidad de las mismas durante este proceso.
- un ***servicio de incentivos a donantes y misiones* (en adelante, Servicio de Incentivos)**, que integrará funcionalidades de analítica para procesar la actividad de donación, calcular el progreso de los donantes y otorgar incentivos simbólicos como insignias y ascensos de categoría.
- un ***servicio de notificaciones***, que permitirá envío de notificaciones por distintos medios ante cambios de estado de las donaciones, asignaciones, entregas de donaciones realizadas y recompensas desbloqueadas.
- un ***servicio de autenticación***;
- un **componente de *front* para *server-side rendering* (se explicará en la entrega V).**

A modo orientativo, se tiene este diagrama de despliegue (Fig. 1) como contexto general del sistema. El mismo no es definitivo y sufrirá modificaciones conforme avance el desarrollo del sistema.

```
┌─ Computadora Personal ──┐
│   [Navegador Web]       │
└────────────┬────────────┘
             │ HTTPS
┌╌ FrontEnd y Orquestación ╌┐         ┌╌ Autenticación ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐
╎ ┌─ Servidor Frontend ────┐ ╎        ╎ ┌─ Servidor de Autenticación ─┐ ╎
╎ │   [App Frontend]       │╌╎╌╌╌╌╌╌╌▶╎ │  [Servicio Autenticación]   │ ╎
╎ └───────────┬────────────┘ ╎        ╎ └─────────────────────────────┘ ╎
└╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘        └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘
              │ HTTP - API REST  (cuatro líneas independientes,
              │                   una por cada servicio del Dominio)
┌╌ Dominio ╌╌╌┴╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐
╎ ┌─ Servidor Gestión de Donantes, ─────────────────┐ ╎
╎ │  Donaciones y Entidades Beneficiarias           │ ╎
╎ │  [Servicio de Gestión de Donantes,              │─╎── TCP / IP ──┐
╎ │   Donaciones y Entidades Beneficiarias]         │ ╎              │
╎ └─────────────────────────────────────────────────┘ ╎              │
╎ ┌─ Servidor Logística y Gestión ──────────────────┐ ╎   ┌╌ Persistencia ╌╌╌╌╌╌╌╌╌╌╌╌╌┐
╎ │  de Camiones y Entregas                         │ ╎   ╎ ┌─ Servidor de ───────────┐ ╎
╎ │  [Servicio de Logística y Gestión               │─╎── TCP/IP ──▶ Base de Datos    │ ╎
╎ │   de Camiones y Entregas]                       │ ╎   ╎ │  [Motor de Base de      │ ╎
╎ └─────────────────────────────────────────────────┘ ╎   ╎ │   Datos (MySQL8)]       │ ╎
╎ ┌─ Servidor de Incentivos ────────────────────────┐ ╎   ╎ └─────────────────────────┘ ╎
╎ │  a Donantes y Misiones                          │─╎── TCP/IP ──┘                    ╎
╎ │  [Servicio de Incentivos a Donantes y Misiones] │ ╎   └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘
╎ └─────────────────────────────────────────────────┘ ╎              │
╎ ┌─ Servidor de Notificaciones ────────────────────┐ ╎              │
╎ │  [Servicio de Notificaciones]                   │─╎── TCP/IP ────┘
╎ └─────────────────────────────────────────────────┘ ╎
└╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘
                                      ┌┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┐
                                      ┆ Nota (junto al Servidor de Base   ┆
                                      ┆ de Datos): "Para simplicidad en   ┆
                                      ┆ el desarrollo y despliegue de la  ┆
                                      ┆ solución, se tendrá una única     ┆
                                      ┆ base de datos relacional, con un  ┆
                                      ┆ esquema por servicio."            ┆
                                      └┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
```

**Descripción textual del diagrama (Fig. 1):** diagrama de despliegue UML. Contiene cinco agrupamientos dibujados con recuadros punteados y un nodo suelto:

- Nodo **"Computadora Personal"**, con el componente **"Navegador Web"**.
- Agrupamiento **"FrontEnd y Orquestación"**: nodo **"Servidor Frontend"**, con el componente **"App Frontend"**.
- Agrupamiento **"Autenticación"**: nodo **"Servidor de Autenticación"**, con el componente **"Servicio Autenticación"**.
- Agrupamiento **"Dominio"**: cuatro nodos, cada uno con un componente de servicio homónimo:
  - **"Servidor Gestión de Donantes, Donaciones y Entidades Beneficiarias"** → componente **"Servicio de Gestión de Donantes, Donaciones y Entidades Beneficiarias"**;
  - **"Servidor Logística y Gestión de Camiones y Entregas"** → componente **"Servicio de Logística y Gestión de Camiones y Entregas"**;
  - **"Servidor de Incentivos a Donantes y Misiones"** → componente **"Servicio de Incentivos a Donantes y Misiones"**;
  - **"Servidor de Notificaciones"** → componente **"Servicio de Notificaciones"**.
- Agrupamiento **"Persistencia"**: nodo **"Servidor de Base de Datos"**, con el componente **"Motor de Base de Datos (MySQL8)"**.
- Una **nota UML** (símbolo de hoja) junto al Servidor de Base de Datos, con el texto: *"Para simplicidad en el desarrollo y despliegue de la solución, se tendrá una única base de datos relacional, con un esquema por servicio."*

Conexiones:

- **Navegador Web — App Frontend:** línea etiquetada **"HTTPS"**, con conector de interfaz (círculo) sobre la línea.
- **App Frontend — Servicio de Autenticación:** línea **punteada** (dependencia) que va del Servidor Frontend hacia el Servidor de Autenticación.
- **App Frontend — servicios del Dominio:** cuatro líneas independientes, una hacia cada uno de los cuatro servicios, cada una etiquetada **"HTTP - API REST"** y con conector de interfaz (círculo) sobre la línea.
- **Servicios del Dominio — Motor de Base de Datos:** cada uno de los cuatro servidores del Dominio se conecta al motor de base de datos con una línea etiquetada **"TCP/IP"** (en el original, la del servidor de gestión de donantes figura escrita "TCP / IP", con espacios).

*Figura 1 - [Diagrama de Despliegue Inicial (orientativo)](https://drive.google.com/file/d/1AwV8na0j5arJpZfjJ9cgJ-m6goKWfYlG/view?usp=drive_link)*

Es importante destacar que en el actual diagrama de despliegue se omite la integración entre servicios. A medida que los equipos desarrollen las correspondientes entregas, se otorgarán detalles adicionales respecto a la misma.

### Entregas

El trabajo se organiza en seis entregas. Las primeras incorporan funcionalidades de manera incremental, mientras que, a medida que avanza el desarrollo, las entregas se orientan a refinar el diseño e integrar herramientas y aspectos tecnológicos necesarios para su implementación real (por ejemplo, persistencia, exposición de una API REST, observabilidad, integración con una interfaz de usuario y seguridad).

Las entregas previstas se muestran a continuación, aunque pueden sufrir algunas modificaciones en su alcance o fechas: (\*)

| **Nro.** | **Título** | **Semana de entrega propuesta** |
|---|---|---|
| **1** | Arquitectura y Modelado en Objetos - Parte I y Diseño de la Interfaz de Usuario | Semana del 20 de abril |
| **2** | Arquitectura y Modelado en Objetos - Parte II | Semana del 25 de mayo |
| **3** | Arquitectura y Modelado en Objetos - Parte III | Semana del 29 de junio |
| **4** | Persistencia y Maquetado de Interfaz de Usuario | Semana del 7 de septiembre |
| **5** | Arquitectura Web MVC | Semana del 12 de Octubre |
| **6** | Despliegue, Observabilidad y Seguridad | Semana del 16 de Noviembre |

*(\*) - Estas fechas son a modo de referencia, consultar con el cronograma del curso asignado.*

---

## Requerimientos mínimos de UI/UX

### Acceso

1. El sistema debe contar con una *landing page*[^1] accesible públicamente que permita:
   - Presentar el propósito y objetivos de DonaTrack.
   - Mostrar ejemplos destacados de donaciones realizadas en el último mes.
   - Incluir enlaces de acceso a:
     - i. Visualización de fotos de donaciones entregadas sin login.
     - ii. Registro o inicio de sesión para personas donantes y beneficiarias.
     - iii. Información legal y de privacidad.
2. El sistema debe mostrar las donaciones ya entregadas a entidades beneficiarias en un mapa interactivo y permitir ver sus detalles al hacer clic en cada marcador.
3. El sistema debe permitir el registro de personas donantes y entidades beneficiarias.
4. El sistema debe permitir el inicio de sesión de personas donantes, entidades beneficiarias y personas administradoras.

### Persona donante

5. La persona donante debe poder filtrar sus donaciones realizadas por estado y categoría o subcategoría/s de bienes entregados.
6. La persona donante debe poder navegar por las entidades beneficiarias registradas.
7. La persona humana donante debe poder acceder a una sección de Incentivos y consultar misiones a realizar e insignias obtenidas.
8. La persona donante debe recibir notificaciones cuando una donación realizada por ella es asignada, cuando cumplió una misión, cuando sube de categoría o cuando la entidad beneficiaria asignada recibe la donación realizada.
9. La persona donante debe poder seguir en un mapa las entregas activas de las donaciones que realizó, visualizando el/los camiones asociados con ubicación y última actualización.

### Entidad beneficiaria

10. La entidad beneficiaria debe poder registrar necesidades materiales concretas.
11. La entidad beneficiaria debe poder ver el estado de las donaciones asignadas a ella.
12. La entidad beneficiaria debe poder confirmar la recepción de una donación, cargando fotos de la misma.
13. La entidad beneficiaria debe recibir notificaciones en base a la asignación de donaciones y confirmación de recepción de entrega.
14. La entidad beneficiaria debe poder seguir en un mapa las entregas activas de las donaciones que debe recibir, visualizando el/los camiones asociados con ubicación y última actualización.

### Persona administradora

15. La persona administradora debe registrar personas donantes y donaciones que haya recibido en el depósito, asociándolas a la persona donante correspondiente.
16. La persona administradora debe poder actualizar el estado de las donaciones disponibles en el depósito, en caso de que estén vencidas.
17. La persona administradora debe poder seleccionar la entidad beneficiaria final de una donación pendiente de asignación, a partir del resultado de ejecución de los algoritmos de selección.
18. La persona administradora debe poder administrar los camiones disponibles.
19. La persona administradora debe poder visualizar el ranking mensual de donantes más activos y el historial de rankings anteriores.
20. La persona administradora debe poder importar personas donantes ya registradas para otorgarles un usuario desde archivos CSV con más de 10.000 filas.

---

[^1]: El término landing page significa **página de aterrizaje o de destino**. Su misión es ser el lugar donde "aterrizan" los usuarios luego de interactuar con una campaña de atracción que los lleva a la plataforma web.

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — General**
