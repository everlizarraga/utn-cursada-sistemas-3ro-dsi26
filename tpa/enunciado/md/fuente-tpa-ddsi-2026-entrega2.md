# DonaTrack — TP Anual 2026 — Entrega 2: Arquitectura y Modelado en Objetos - Parte II

> Conversión fiel a Markdown de `Cátedra_Diseño_de_Sistemas_de_Información_-_TP_Anual_2026.docx` (25 páginas) — **archivo "entrega2": cubre las páginas 11 a 16**. El documento completo está fragmentado en 8 archivos: `general` · `entrega1` · `entrega2` (este) … `entrega6` · `anexo-links`.

**Notas de conversión:**

1. La Figura 2 se verificó visualmente en detalle y se representa en ASCII + descripción textual completa; el original está enlazado en su epígrafe.
2. Las fórmulas matemáticas se transcriben en notación LaTeX (`$...$`). La exportación de ecuaciones de Word arrastra artefactos de sintaxis (superíndices vacíos, espaciados espurios) que se normalizaron **sin alterar las fórmulas**. No todos los visores de Markdown renderizan LaTeX (GitHub y VS Code sí).
3. Errores del original transcriptos tal cual: `CantDonacionesTrimetre` (por "Trimestre") en la fórmula del algoritmo de prioridad; `Dist Levenshtein(Nombre. Desc)` con punto en lugar de coma entre argumentos; "(Servicio de Donantes)" en el tercer evento (el resto del documento lo llama "Servicio de Donaciones"); "las necesidad materiales" en la exposición REST.
4. El original enlaza "entrega anterior" a la sección Servicio de Notificaciones; al fragmentar, la referencia pasa a apuntar a `fuente-tpa-ddsi-2026-entrega1.md` (§ Servicio de Notificaciones).
5. Las notas al pie conservan la numeración del documento completo ([^2] a [^5]; la [^1] quedó en el archivo `general`). Subrayados de énfasis del original representados en negrita. Subtítulos sin estilo de heading promovidos a headings Markdown.

---

## ENTREGA 2: Arquitectura y Modelado en Objetos - Parte II

### Objetivos de la entrega

- Diseñar e implementar, de manera incremental, las nuevas funcionalidades.
- Incorporar nociones de ejecuciones de tareas asincrónicas y/o calendarizadas.
- Familiarizarse con el concepto de APIs como mecanismo de integración y su consumo, y exponer servicios a través de un protocolo de red.

### Unidades del Programa Vinculadas

- Unidad 2: Herramientas de Concepción y Comunicación del Diseño.
- Unidad 3: Diseño con Objetos.
- Unidad 6: Diseño de Arquitectura.
- Unidad 7: Integración de Sistemas.
- Unidad 8: Validación del Diseño.

### Alcance

- Servicio de Donaciones - Trazabilidad de las donaciones.
- Servicio de Notificaciones - Integración concreta con distintos medios de notificación.
- Servicio de Donaciones - Asignación de Necesidades Materiales.
- Servicio de Incentivos – Primera iteración del Servicio de Analítica de Donantes y Sistema de Recompensas.
- Exposición REST de los servicios.

### Dominio

#### Servicio de Donaciones - Estados de las donaciones

El sistema **deberá garantizar** la trazabilidad y auditoría de los estados de cada donación. Al momento de registrarse, la donación quedará en estado "En depósito", lo que indica que está disponible para ser asignada a una entidad beneficiaria.

Al día siguiente, cuando se ejecute el algoritmo de asignación (situación que se describe en una posterior entrega), si la donación es asignada a una entidad beneficiaria quedará en estado "Asignación realizada", en caso contrario permanece en el depósito.

La donación pasará a estar "Lista para entregar" cuando se haya planificado una ruta que incluya la donación. Pasará a "En traslado" cuando el camión asignado para la entrega haya iniciado el recorrido. Finalmente, cuando la entidad beneficiaria haya confirmado su entrega, quedará en estado "Entregada".

Si no se la pudo entregar el día estipulado, quedará en estado "Entrega fallida" y volverá al depósito. Si esto sucediera, se solicita registrar una justificación de por qué no se realizó la entrega, por ejemplo: "Tocamos timbre pero nadie respondió".

Las personas administradoras encargadas del depósito podrán cambiar el estado de una donación a "Vencida", en caso de que sea necesario.

```
                Algoritmo asigna              Hay una ruta                    Camión inicia
   Donación     entidad beneficiaria          planificada que                 el recorrido
   registrada                                 incluye la donación
●──────────▶(En depósito)──────────▶(Asignación realizada)──────────▶(Lista para entregar)──────────▶(En traslado)
                 ▲  ▲                                                                                   │      │
                 │  │                                                                Entidad beneficiaria│      │No se pudo
                 │  │                                                                confirma entrega    │      │entregar
                 │  │                                                                                    ▼      ▼
                 │  │                                            Retorna al depósito              (Entregada) (Entrega fallida)──▶◉
                 │  └────────────────────────────────────────────────────────────────────────────────────────────┘   │▲
                 │                                                Se vence la donación                          ┌────┘│
                 └───────────────────────────────────────────────────────────────────────▶(Vencida)────────────┘─────┘
```

**Descripción textual del diagrama (Fig. 2):** diagrama de estados UML de una donación, dispuesto horizontalmente. Desde el **estado inicial** (círculo lleno), la transición "Donación registrada" lleva a **"En depósito"**. De "En depósito" sale la transición "Algoritmo asigna entidad beneficiaria" hacia **"Asignación realizada"**; de allí, "Hay una ruta planificada que incluye la donación" hacia **"Lista para entregar"**; de allí, "Camión inicia el recorrido" hacia **"En traslado"**. Desde "En traslado" salen dos transiciones: "Entidad beneficiaria confirma entrega" hacia **"Entregada"**, y "No se pudo entregar" hacia **"Entrega fallida"**. Desde "Entrega fallida" salen dos transiciones: "Retorna al depósito", que vuelve a "En depósito", y una transición al **estado final** (círculo con anillo). "En depósito" tiene además la transición "Se vence la donación" hacia **"Vencida"**. Al estado final llegan las transiciones desde "Entregada", "Entrega fallida" y "Vencida".

*Figura 2 - [Diagrama de Estados de una donación.](https://drive.google.com/file/d/1-A44wwrcuuzcaC-UUhzi1MKrXzK4js-B/view?usp=sharing)*

#### Servicio de Donaciones - Asignación de las donaciones

Por cada donación que se encuentre en estado **"En Depósito"**, el sistema debe ejecutar un proceso de *matchmaking,* entendido como el mecanismo de evaluación y asignación entre donaciones y **necesidades materiales** compatibles. Su objetivo es determinar el destino más adecuado para cada donación, permitiendo satisfacer una **necesidad material** perteneciente a una Entidad Beneficiaria.

Se deben implementar dos algoritmos de *matchmaking,* cada uno con criterios de evaluación distintos. Estos algoritmos asignan un puntaje (*score*) normalizado entre 0 y 1 a cada posible cruce donación-necesidad.

Cabe aclarar que una donación únicamente podrá ser evaluada contra necesidades que soliciten exactamente la misma Subcategoría de bien.

Una vez calculados los puntajes, el sistema deberá ordenar los resultados y generar un ranking, proponiendo como máximo las diez (10) necesidades con mayor puntuación para cada donación.

Adicionalmente, el diseño de la solución debe contemplar la posibilidad de incorporar nuevos algoritmos de *matchmaking* en el futuro, permitiendo extender el sistema ante la aparición de nuevos requerimientos o criterios de asignación.

Hasta la actualidad, los algoritmos de puntuación disponibles son:

- **Algoritmo de Compatibilidad Semántica**: analiza la correspondencia entre las características del bien o bienes donado(s) y las necesidades declaradas. Favorece a aquellas cuya demanda coincida de forma más precisa con la donación recibida. La fórmula está dada por el siguiente polinomio:

$$S_{sem} = a_{1} \cdot \chi_{1}^{2} + a_{2} \cdot \chi_{2} + a_{3} \cdot \chi_{3}$$

**Las Variables (Valores Calculados)**

Las $\chi_{n}$ son las variables dinámicas que el motor calcula para cada par (Donación, Necesidad). Todas devuelven un valor en el intervalo [0 ; 1].

- $\chi_{1}$ **(Variable de Similitud Textual):** Es el resultado de aplicar la función matemática de Distancia de Levenshtein[^2] entre el nombre del bien y la descripción de la necesidad.

  $\chi_{1} = 1 - \frac{Dist\ Levenshtein(Nombre.\ Desc)}{max(Longitud(Nombre),\ Longitud(Desc))}$

  - Ejemplo: Si son idénticos, la distancia es 0, por ende $\chi_{1} = 1$. Si son totalmente distintos, tiende a 0.

- $\chi_{2}$ **(Variable de Cobertura de Volumen):** Penaliza el desperdicio. Se calcula a partir del ratio: $R = \frac{CantDonada}{CantRequerida}$

  - $R \leq 1 \Rightarrow \chi_{2} = R$
  - $R > 1 \Rightarrow \chi_{2} = \frac{1}{R}$

- $\chi_{3}$ **(Variable de Tipo de Necesidad):** Según el tipo de necesidad esta variable tomará distintos valores, pudiendo ser ajustados a futuro.

  - Si la necesidad es *Extraordinaria* $\Rightarrow \chi_{3} = 1$
  - Si la necesidad es *Recurrente* $\Rightarrow \chi_{3} = 0.5$

**Las Constantes**

Las $a_{n}$ son constantes configurables por el administrador del sistema. Determinan qué le importa más a la ONG. La regla de oro es que la suma de todos los pesos debe dar 1 (100%)

- $a_{1}$ **(Peso Textual):** Por ejemplo, 0.40. Le da un 40% de importancia a que la descripción haga "match" con el nombre.
- $a_{2}$ **(Peso del Volumen):** Por ejemplo, 0.40. Le da un 40% de importancia a que las cantidades coincidan.
- $a_{3}$ **(Peso del Tipo):** Por ejemplo, 0.20. Le da un 20% de importancia a la urgencia.

- **Algoritmo de Prioridad a sub-atendidos**: asigna prioridad a organizaciones que hayan recibido menos donaciones en el último trimestre.

$$S_{sub} = \frac{1}{1 + \alpha \cdot CantDonacionesTrimetre}$$

- $CantDonacionesTrimetre$: Cantidad de donaciones recibidas durante el trimestre por la entidad beneficiaria que publicó la necesidad.
- $\alpha$: Un factor de suavizado (ej. 0.1) para que si alguna entidad recibió únicamente 1 donación, su puntaje no caiga al 50% inmediatamente, sino que baje gradualmente.

A partir de los rankings generados por el sistema, este componente puede filtrar automáticamente las necesidades que hayan aparecido en el "Top 10" de la ejecución de ambos algoritmos para que una persona administradora confirme el destino final. Si no hubo coincidencias, entonces la interfaz mostrará ambos rankings por separado.

Para asegurarse de que la ejecución de los algoritmos no degrade el desempeño del sistema, se solicita que el mismo se realice en horarios de baja carga.

#### Servicio de Incentivos - Analítica de donantes

Este servicio tiene como objetivo consolidar y analizar los datos de donaciones realizadas en nuestro sistema para generar métricas de impacto y comportamiento, y a partir de ellas implementar un sistema de incentivos basado en misiones y categorías. Su finalidad es, por un lado, brindar a las personas donantes información clara y detallada sobre su participación en la plataforma y, por otro, incentivar el uso sostenido mediante elementos de ludificación[^3]. Asimismo, deberá poner a disposición de las personas administradoras información agregada que permita evaluar la evolución general del sistema.

La persona donante, ya sea humana o representante de una persona jurídica, además de contar con sus datos personales, podrá observar en su perfil sus totales históricos de donaciones, gráficos de evolución por período, comparaciones mensuales y el número total de organizaciones que ha ayudado con sus aportes. También podrá visualizar su posición en el ranking de donantes activos, así como indicadores que reflejen su impacto acumulado dentro de la plataforma.

#### Servicio de Incentivos - Recompensas

En paralelo, el servicio incorporará un sistema de incentivos asociado al cumplimiento de misiones. Se establecen tres categorías de donante: **Colaborador, Sostenedor y Transformador** y dicha categoría será visible públicamente junto al nombre de usuario.

Para subir de categoría, las personas donantes deberán completar una serie de misiones específicas. Las misiones se completan en **orden secuencial** dentro de cada categoría: al completar una misión, se desbloquea la siguiente.

Cada misión completada le otorga a la persona donante una ***insignia***, la cual podrá verse en su perfil en caso de que las configure como visibles.

Algunos ejemplos de misiones son:

- **Racha**: realizar una donación durante X meses consecutivos.
- **Completitud**: realizar donaciones de X categorías distintas.
- **Hábil Donador:** donación que supere X cantidad de bienes.
- **Donaciones Exitosas**: lograr X donaciones que sean recibidas exitosamente por una entidad beneficiaria.

El donante deberá poder visualizar en todo momento el progreso de su misión actual y la distancia restante respecto del objetivo establecido. Se deberá contemplar que ciertas misiones, como "Racha", pueden perder el progreso acumulado ante determinadas condiciones (por ejemplo, si no se realiza ninguna donación durante un mes completo).

En esta entrega, se solicita realizar la integración entre el Servicio de Donaciones y el Servicio de Incentivos, de modo que las donaciones impacten en el cálculo de progreso y permitan marcar como completadas aquellas misiones cuya condición dependa de la actividad de donación. En próximas entregas, se solicitará la integración con el Servicio de Logística.

#### Servicio de Incentivos - Difusión de Insignias y ranking mensual

Para incentivar el crecimiento orgánico de DonaTrack, se incorporará un mecanismo de automatización que permita publicar y difundir hitos relevantes de los donantes. Cada vez que una persona donante obtenga una insignia, el sistema activará automáticamente un flujo de procesamiento. Este flujo recibirá un texto descriptivo y generará una imagen asociada a la insignia obtenida. Posteriormente, publicará el contenido en una red social, mencionando al usuario correspondiente para dar visibilidad al logro[^4].

Adicionalmente, al cierre de cada mes, un flujo programado ejecutará un proceso de ranking mensual de donantes más activos, calculado en función de la cantidad de misiones cumplidas durante ese período (sin importar la categoría). Como resultado, el sistema persistirá el ranking del mes y destacará a los tres primeros en una sección visible de la aplicación.

#### Eventos e integración con medios de notificación (Parte I)

El sistema deberá enviar notificaciones a personas donantes y entidades beneficiarias cuando ocurra un evento considerado relevante.

Cada servicio que produzca dichos eventos deberá integrarse con el Servicio de Notificaciones para emitir el mensaje correspondiente. Para esta entrega, se requiere notificar en los siguientes casos:

- A una persona donante, cuando no registre interacción con la plataforma durante más de 20 días, con el objetivo de incentivar a realizar una nueva donación. (Servicio de Donaciones)
- A una entidad beneficiaria, cuando se le asigna una donación en base a sus necesidades recurrentes o extraordinarias. (Servicio de Donaciones)
- A una persona donante, cuando haya realizado una donación que acaba de ser asignada a una entidad beneficiaria. (Servicio de Donantes)
- A una persona donante, cuando haya cumplido una misión. (Servicio de Incentivos)
- A una persona donante, cuando haya cambiado de categoría. (Servicio de Incentivos)

En esta iteración, además, se solicita que se envíen notificaciones reales a las personas usuarias involucradas, a través de correo electrónico, SMS y/o WhatsApp, basándose en la simulación realizada en la entrega anterior (*ver `fuente-tpa-ddsi-2026-entrega1.md`, § Servicio de Notificaciones*).

#### Exposición REST de los servicios - Parte I

Se deberán exponer las siguientes operaciones en una *API REST*:

**Servicio de Donaciones - Gestión de Personas Donantes y Donaciones:**

- Operaciones CRUD[^5] sobre las donaciones.
- Operaciones CRUD sobre las personas donantes (jurídicas y humanas).
- Cambios de estado de una donación, garantizando trazabilidad y auditoría.

**Servicio de Donaciones - Gestión de Entidades Beneficiarias y Necesidades:**

- Operaciones CRUD sobre las entidades beneficiarias.
- Operaciones CRUD sobre las necesidad materiales (recurrentes y extraordinarias)
- Obtención del ranking generado por los algoritmos de asignación y selección de entidad beneficiaria final.
- Ejecución a demanda de los algoritmos de asignación de necesidades.

**Servicio de Incentivos:**

- Obtención de métricas de actividad de una persona donante (período actual y acumulado).
- Obtención de las misiones completadas por una persona donante.
- Obtención de las insignias para una persona donante.

### Requerimientos detallados

1. El sistema debe garantizar la trazabilidad de los estados de las donaciones, desde su recepción hasta su entrega.
2. El sistema debe garantizar el envío de notificaciones por distintos medios ante registro de inactividad por parte de una persona donante, asignación de donaciones a la entidad beneficiaria y a la persona donante al cumplir una misión.
3. El sistema debe garantizar la ejecución asincrónica de los algoritmos de asignación de donaciones presentes en el depósito.
4. El sistema debe permitir la gestión de incentivos a donantes.
5. El sistema debe permitir la realización de operaciones a través de los endpoints solicitados, mediante el desarrollo de una API REST.
6. El sistema debe incorporar un mecanismo de automatización para la publicación en redes sociales cuando una persona donante recibe una insignia.

### Entregables

1. **Modelo del Dominio:** diagrama de clases que contemple las funcionalidades requeridas.
2. **Diagrama de despliegue y componentes**.
3. **Justificaciones de Diseño**: Documento y Diagramas Complementarios que considere el equipo.
4. **Implementación** de requerimientos de la entrega actual.
5. **Implementación** del flujo automatizado de publicación y difusión de insignias.

### Pregunta de discusión

1. ¿Procesar las asignaciones de donaciones en tiempo real mejora realmente el sistema o introduce complejidad y problemas de escalabilidad que justifican un enfoque batch asincrónico?

---

[^2]: [https://es.wikipedia.org/wiki/Distancia_de_Levenshtein](https://es.wikipedia.org/wiki/Distancia_de_Levenshtein)

[^3]: El término ludificación refiere a la aplicación de dinámicas y elementos propios de los juegos en contextos no lúdicos con el objetivo de fomentar mayor participación y motivación de parte de los usuarios, haciendo las experiencias más entretenidas.

[^4]: Para esta implementación, se solicita la integración con una herramienta de automatización de flujos *"low-code"* (por ejemplo: n8n).

[^5]: [https://developer.mozilla.org/es/docs/Glossary/CRUD](https://developer.mozilla.org/es/docs/Glossary/CRUD)

**FIN DEL ARCHIVO FUENTE — DonaTrack — TP Anual 2026 — Entrega 2**
