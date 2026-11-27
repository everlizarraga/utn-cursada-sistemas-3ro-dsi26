# DonaTrack — TP Anual 2026 — Entrega 1: Arquitectura y Modelado en Objetos - Parte I

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega1": cubre las páginas 7 a 10**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` (este) … `entrega6` · `anexo-links`.

**Notas de conversión:**

1. El original enlaza "requerimientos mínimos" (sección Bocetos) a una sección interna del documento; al fragmentar, la referencia pasa a apuntar al archivo `fuente-tpa-ddsi-2026-general.md` (§ Requerimientos mínimos de UI/UX). El enlace externo al archivo de prueba CSV se conserva inline.
2. La tabla del formato CSV tiene en el original una última fila de dos celdas combinadas (3 columnas cada una) con notas aclaratorias; Markdown no soporta celdas combinadas, así que esas dos notas se transcriben como texto inmediatamente debajo de la tabla (estructura verificada contra el XML del docx).
3. Un encabezado vacío del Word (salto de página) se omite. Subtítulos sin estilo de heading promovidos a headings Markdown replicando la jerarquía visual. Subrayados de énfasis del original representados en cursiva/negrita (Markdown no tiene subrayado).

---

## ENTREGA 1: Arquitectura y Modelado en Objetos - Parte I

### Objetivos de la entrega

- Entrar en contacto con el dominio y sus principales abstracciones.
- Incorporar de forma paulatina conceptos y principios de Diseño.
- Familiarizarse con el entorno de desarrollo y las principales tecnologías a ser aplicadas a lo largo del Trabajo Práctico.
- Familiarizarse con la arquitectura del sistema.
- Incorporar nociones de Diseño UI/UX.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño.
- Unidad 3: Diseño con Objetos.
- Unidad 4: Diseño de Interfaz de Usuario.
- Unidad 6: Diseño de Arquitectura.
- Unidad 8: Validación del Diseño.

### Alcance

- Servicio de Donaciones - Gestión de Donantes y Donaciones.
- Servicio de Donaciones - Importación masiva de donantes mediante archivo CSV.
- Servicio de Donaciones - Gestión de Entidades Beneficiarias y Necesidades.
- Servicio de Notificaciones - Primera iteración.
- Bocetos de interfaz de usuario.

### Dominio

#### Servicio de Donaciones - Donantes

Las personas donantes son personas humanas o jurídicas que desean aportar a las entidades beneficiarias. Estas podrán registrarse en la plataforma previo a llevar una donación al depósito. A las personas humanas se les solicita nombre, apellido, edad, número de documento, género y dirección y al menos un medio de contacto (en forma obligatoria correo electrónico y en forma opcional teléfono y/o WhatsApp). A su vez, podrá determinar cuál de ellos será su medio de contacto predeterminado para recibir notificaciones del sistema.

Por otra parte, las personas jurídicas deben indicar razón social, su tipo (Gubernamental, ONG, Empresa, Institución), rubro y al menos un medio de contacto. Cada organización tendrá personas representantes habilitadas a operar en su nombre.

#### Servicio de Donaciones - Registro de personas donantes

Las personas donantes (o en caso de las jurídicas, un representante) se acercarán al depósito con el objetivo de ingresar una donación. En caso de que no tengan un usuario en la plataforma, una persona administradora les pedirá los datos de registro (*ver sección anterior*) y se les enviará un correo electrónico de bienvenida para que accedan por primera vez.

#### Servicio de Donaciones - Donaciones y segmentación

Una vez registrada la persona donante, o confirmado que ya cuenta con un usuario, la persona administradora que esté en el depósito en ese momento completará el formulario de la donación en su nombre.

Se debe incluir una descripción general y los bienes que contiene. De cada bien se conoce una descripción y, opcionalmente, se le asocia una foto. Estos pertenecen a una categoría (mobiliario, alimentos, vestimenta, etc.). Para cada categoría existen múltiples subcategorías.

La subcategoría constituye la unidad mínima de asignación dentro del sistema, permitiendo identificar con precisión qué bien se necesita o se dona. Por ejemplo, dentro de la categoría "Alimentos" pueden definirse subcategorías como fideos secos, arroz, legumbres secas, aceite vegetal; y dentro de "Vestimenta" pueden existir subcategorías como camperas de abrigo, remeras, pantalones o ropa infantil.

Existen algunas categorías en las que es necesario conocer si su estado es usado o no, como por ejemplo en bienes mobiliarios o vestimenta. En caso de que los bienes sean perecederos, se debe ingresar la fecha de vencimiento. En todos los casos, se deberá contabilizar la cantidad de un mismo producto en una unidad determinada (kilogramos, unidades o según corresponda).

Se registrará la totalidad de los bienes a donar en una única carga dentro del sistema, a partir de la cual el sistema realizará automáticamente una segmentación interna, generando múltiples **posibles donaciones independientes** agrupadas obligatoriamente por subcategorías. De este modo, cada donación resultante quedará asociada a una única subcategoría, constituyendo la unidad mínima de asignación y garantizando coherencia en el proceso automático de vinculación con las necesidades correspondientes.

En el caso de bienes perecederos, el sistema podrá generar donaciones separadas cuando existan diferencias en la fecha de vencimiento. Asimismo, para aquellos bienes no perecederos cuyo estado sea relevante (como mobiliario o vestimenta) deberá consignarse si se trata de artículos nuevos o usados, a fin de asegurar una correcta evaluación y asignación posterior.

Se proveen a continuación ejemplos concretos:

- La oficina corporativa de Arcos Plateados está en proceso de mudanza y quiere donar un conjunto de muebles usados: seis sillas y una mesa rectangular.
- Una planta industrial de pastas secas desea donar 100 paquetes de fideos y 50 tetra-packs de tomate que vencen el 01/01/2027.

#### Servicio de Donaciones - Entidades beneficiarias y necesidades

Las entidades beneficiarias son organizaciones sin fines de lucro que se registran para recibir donaciones. Pueden ser escuelas rurales, comedores, espacios de tutoría de niños, entre otros. De cada entidad se conoce su razón social, dirección completa, teléfono y correos de las personas representantes designadas.

Las entidades beneficiarias podrán registrar sus necesidades materiales indicando subcategoría (sillas, ropa de abrigo, arroz, frutas, entre otros) y una breve descripción. La plataforma distinguirá entre necesidades **recurrentes** (consumos habituales) y **extraordinarias** (situaciones puntuales o emergencias).

- **Necesidades extraordinarias:** surgen ante situaciones excepcionales (como mudanzas, inundaciones, incendios o vencimientos próximos de insumos).
  - Ejemplo: la escuela rural N°10, tras una inundación en un aula, necesita 30 bancos y 30 sillas para reponer la pérdida.
  - La cantidad solicitada puede cubrirse mediante donaciones parciales. Por ejemplo, una persona dona 2 sillas, otra dona 20, y así sucesivamente hasta alcanzar las 30 sillas requeridas. La necesidad se considera satisfecha cuando **se recibe una cantidad de bienes igualando o superando la cantidad requerida**.
- **Necesidades recurrentes:** están vinculadas al funcionamiento habitual de la organización e implican bienes de consumo periódico. Se satisfacen dentro del período correspondiente (por ejemplo, mensual), según la cantidad objetivo definida para ese período.
  - Ejemplo: el comedor infantil "Escobar Sonrisas" requiere 100 paquetes de fideos por semana para su funcionamiento habitual. La necesidad se satisface dentro de cada período (semanal), según la cantidad objetivo establecida.

#### Servicio de Donaciones - Importación masiva de personas donantes por CSV

Dado que la ONG ya cuenta con un histórico de personas donantes, se debe permitir la migración de su información en forma masiva importando un archivo .csv. Cada línea representará una persona donante (humana o jurídica) e incluirá los campos mínimos para identificarla y contactarla. En caso de que un registro ya exista (esto quiere decir que el correo electrónico ya se encuentra registrado en el servicio) se deberá actualizar su información; en caso contrario, se lo deberá crear el usuario y enviarle sus credenciales de acceso.

El archivo posee el siguiente formato:

| **TipoPersona** | **TipoDoc** | **Documento** | **Nombre/Razón Social** | **Email** | **Teléfono** |
|---|---|---|---|---|---|
| HUMANA | DNI | 12345678 | Ana Pérez | ana@mail.com | +54 11 5555-5555 |
| JURIDICA | CUIT | 30-12345678-9 | Arcos Plateados S.A. | contacto@empresa.com | +54 11 4444-4444 |

*(La tabla original cierra con una fila de dos celdas combinadas con estas notas:)*

- Con estos datos debe ser posible ubicar a la persona donante en el sistema. En caso contrario, se le debe crear un usuario.
- Se puede utilizar este [archivo de prueba](https://drive.google.com/file/d/1UOmqq0CZzBJdQ0SmdofQ2RNzcuCb61rp/view?usp=sharing) de 20.000 filas.

#### Servicio de Notificaciones

Para esta entrega, se solicita exponer un componente notificador que, dado un destinatario, un mensaje y un medio de notificación (correo electrónico, SMS y WhatsApp), pueda realizar el envío. En esta iteración, se solicita simular la llamada a los servicios externos y marcar a las notificaciones como completadas. En próximas iteraciones se realizará la integración real.

#### Bocetos de interfaz de usuario

Nuestro sistema contará con una interfaz web accesible para personas donantes, entidades beneficiarias y personas administradoras de la plataforma. Con el objetivo de familiarizarse con ella, sus flujos, y usuarios finales, se solicita realizar bocetos de las principales interfaces de usuario del sistema, utilizando como punto de partida la especificación de requerimientos mínimos (*ver `fuente-tpa-ddsi-2026-general.md`, § Requerimientos mínimos de UI/UX*).

### Requerimientos detallados

*Requerimientos de dominio*

1. El sistema deberá permitir la gestión de personas donantes.
2. El sistema deberá permitir la gestión de las donaciones resultantes.
3. El sistema deberá permitir la gestión de entidades beneficiarias y sus necesidades.
4. El sistema deberá permitir la importación masiva de donantes en CSV.
5. El sistema deberá permitir el envío de notificaciones en forma simulada a través de distintos medios.

*Requerimientos de implementación*

6. El sistema deberá implementarse como una aplicación multimódulo.
7. El Servicio de Donaciones deberá exponer un endpoint web simple que al invocarlo mediante un GET retorne el mensaje: "Hola desde el servicio de Donaciones."

### Entregables

1. **Modelo del Dominio:** diagrama de clases inicial que contemple las funcionalidades requeridas. Se solicita realizar un diagrama de clases por servicio.
2. **Diagramas de Arquitectura**: diagrama de despliegue, componentes y/o cualquier otro tipo de diagrama que refleje la arquitectura física y lógica de la entrega actual.
3. **Justificaciones de Diseño Iniciales.**
4. **Diagrama General de Casos de Uso.**
5. **Bocetos de interfaz de usuario** que cumplan con los requerimientos detallados (se sugiere la utilización de IA).
6. **Implementación** de los requerimientos.

### Pregunta de discusión

1. ¿Un modelo de dominio rico es una inversión necesaria para capturar la complejidad del negocio o una sobreingeniería innecesaria frente a un modelo anémico más simple?

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 1**
