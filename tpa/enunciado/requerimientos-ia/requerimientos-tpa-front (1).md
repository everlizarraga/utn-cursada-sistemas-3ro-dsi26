# Requerimientos del TPA — Front (cliente liviano e interfaz de usuario)

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | **Componente de front para server-side rendering** (cliente liviano desacoplado) y la interfaz de usuario del sistema |
| Qué hace (según el enunciado) | La interfaz web para personas donantes, entidades beneficiarias y personas administradoras; desde la E5, un proyecto aparte que consume las APIs REST de los servicios y renderiza las vistas con un motor de plantillas |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Nuestro sistema; Fig. 1; requerimientos mínimos de UI/UX y su nota al pie 1), E1 (objetivos de UI/UX, bocetos, datos de registro y medio de contacto predeterminado), E2 (perfil, incentivos, ranking, rankings de asignación, Vencida, información agregada, pesos a1–a3, medios de notificación), E3 (mapas y Req. de dominio 4, monitoreo, recepción, "No recibida", enlace al mapa de la notificación de inicio de ruta), E4 (maquetado HTML/CSS y sus consideraciones), E5 (cliente liviano, autenticación, bonus SSO), E6 (despliegue público y lo transversal), Anexo (Heurísticas de Nielsen, WCAG, Ley de Accesibilidad) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

**Importante:** la E5 pide implementar **todos** los requerimientos mínimos de UI/UX (FRO-08): son las filas **FRO-10 a FRO-20, FRO-24 a FRO-28 y FRO-30 a FRO-35**. Las demás filas de §2 a §5 son vistas que piden otras entregas. La columna "Servicio" indica qué servicio provee los datos, para buscar el detalle en el archivo de ese módulo.

**Numeración:** FRO-57 se agregó en la revisión, en la sección que le corresponde; los demás IDs no cambiaron porque los citan otros archivos.

---

## 1. El cliente liviano (E5)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| FRO-01 | La arquitectura incluye **un componente de front para server-side rendering** ("se explicará en la entrega V"). En la Fig. 1 (orientativa: "no es definitivo"), el **App Frontend** corre en un **Servidor Frontend** (agrupamiento "FrontEnd y Orquestación"); el **navegador se conecta por HTTPS** y el front llama a **cada uno de los cuatro servicios de dominio por HTTP - API REST**. Ver TRA-02. | Gral · Nuestro sistema; Fig. 1 |
| FRO-02 | "Se deberá **crear un nuevo proyecto independiente** para la implementación de la interfaz gráfica de usuario." | E5 · Cliente Liviano desacoplado |
| FRO-03 | "El cliente será **desacoplado de la lógica de negocio**, **consumiendo las APIs REST desarrolladas en entregas anteriores**." | E5 · Cliente Liviano desacoplado |
| FRO-04 | Para la generación de las interfaces **se deberá utilizar un motor de plantillas (template engine)**. | E5 · Cliente Liviano desacoplado |
| FRO-05 | Las vistas **deberán renderizar dinámicamente los datos obtenidos de las APIs**. | E5 · Cliente Liviano desacoplado |
| FRO-06 | Objetivos de la E5: **incorporar patrones de arquitectura MVC** a través de la implementación de un **Cliente Liviano**, y aplicar principios de **diseño centrado en el usuario (UI/UX)**. | E5 · Objetivos |
| FRO-07 | "Se deberá incorporar un servicio de Autenticación, encargado de la **gestión de tokens de autorización desde el servidor frontend hacia los servicios de aplicación** (donde reside la lógica de negocio)." En la Fig. 1, una dependencia punteada va del App Frontend al Servicio Autenticación. Ver AUT-02 y AUT-03. | E5 · Servicio de Autenticación; Gral · Fig. 1 |
| FRO-08 | "**Se deberán implementar todos los requerimientos detallados en esta sección**." En el PDF, "esta sección" es un hipervínculo a "Requerimientos mínimos de UI/UX" (parte general). | E5 · Requerimientos detallados |
| FRO-09 | **Entregable:** implementación de un **cliente liviano desacoplado, renderizando las vistas generadas**. | E5 · Entregable 1 |
| FRO-57 | **Bonus E5:** implementación de un **SSO con soporte de Social-Login** (toca la pantalla de inicio de sesión). Ver AUT-05. | E5 · Entregable 2 |

## 2. Acceso (UI/UX 1–4)

| ID | Qué pide el enunciado | Origen | Servicio |
|---|---|---|---|
| FRO-10 | El sistema **debe contar con una landing page accesible públicamente** que permita **presentar el propósito y objetivos de DonaTrack**. (Landing page = "página de aterrizaje o de destino", donde "aterrizan" los usuarios después de una campaña de atracción.) | Gral · UI/UX 1; nota al pie 1 | — |
| FRO-11 | La landing permite **mostrar ejemplos destacados de donaciones realizadas en el último mes**. | Gral · UI/UX 1 | Donaciones |
| FRO-12 | La landing incluye **enlaces de acceso** a: (i) **visualización de fotos de donaciones entregadas, sin login**; (ii) **registro o inicio de sesión para personas donantes y beneficiarias**; (iii) **información legal y de privacidad**. *(Sobre el origen de las fotos, ver la Observación 2 y la Observación 10 de Logística.)* | Gral · UI/UX 1 | Donaciones / Logística; Autenticación |
| FRO-13 | El sistema **debe mostrar las donaciones ya entregadas a entidades beneficiarias en un mapa interactivo** y **permitir ver sus detalles al hacer clic en cada marcador**. *(Ver la Observación 10 de Logística.)* | Gral · UI/UX 2 | Donaciones / Logística |
| FRO-14 | El sistema **debe permitir el registro de personas donantes y entidades beneficiarias**. Datos a pedir: ver DON-03 a DON-06 y DON-32. La persona humana **podrá** elegir su medio de contacto predeterminado (DON-04, NOT-05). *(Ver la Observación 5 de Autenticación.)* | Gral · UI/UX 3; E1 · Donantes | Donaciones; Autenticación |
| FRO-15 | El sistema **debe permitir el inicio de sesión de personas donantes, entidades beneficiarias y personas administradoras**. *(Ver la Observación 5 de Autenticación.)* | Gral · UI/UX 4 | Autenticación |

## 3. Persona donante (UI/UX 5–9)

| ID | Qué pide el enunciado | Origen | Servicio |
|---|---|---|---|
| FRO-16 | La persona donante **debe poder filtrar sus donaciones realizadas por estado y categoría o subcategoría/s** de bienes entregados. | Gral · UI/UX 5 | Donaciones |
| FRO-17 | La persona donante **debe poder navegar por las entidades beneficiarias registradas**. | Gral · UI/UX 6 | Donaciones |
| FRO-18 | La **persona humana** donante **debe poder acceder a una sección de Incentivos** y **consultar misiones a realizar e insignias obtenidas**. | Gral · UI/UX 7 | Incentivos |
| FRO-19 | La persona donante **debe recibir notificaciones** cuando una donación realizada por ella **es asignada**, cuando **cumplió una misión**, cuando **sube de categoría** o cuando **la entidad beneficiaria asignada recibe la donación**. Las notificaciones reales van "a través de correo electrónico, SMS y/o WhatsApp" (E2). *(Inferencia del relevamiento: ningún requerimiento pide ver las notificaciones en la web; ver la Observación 8 de Notificaciones.)* Ver NOT-18. | Gral · UI/UX 8; E2 · Eventos (Parte I) | Notificaciones |
| FRO-20 | La persona donante **debe poder seguir en un mapa las entregas activas** de las donaciones que realizó, visualizando **el/los camiones asociados con ubicación y última actualización**. La E3 pide mostrar a donante y entidad "en tiempo real… la localización de los camiones para poder estar al tanto de su llegada". Ver LOG-26. | Gral · UI/UX 9; E3 · Req. de dominio 4 | Logística |
| FRO-21 | La persona donante (humana o representante de jurídica), además de sus datos personales, **podrá observar en su perfil** sus **totales históricos de donaciones, gráficos de evolución por período, comparaciones mensuales y el número total de organizaciones que ha ayudado**. **También podrá visualizar** su **posición en el ranking de donantes activos** e **indicadores de su impacto acumulado**. Ver INC-04 e INC-05. | E2 · Incentivos - Analítica | Incentivos |
| FRO-22 | El donante **deberá poder visualizar en todo momento el progreso de su misión actual y la distancia restante**; sus **insignias podrán verse en el perfil si las configura como visibles**; su **categoría es visible públicamente junto al nombre de usuario**. Ver INC-07, INC-10 e INC-12. | E2 · Incentivos - Recompensas | Incentivos |
| FRO-23 | El sistema **destacará a los tres primeros del ranking mensual en una sección visible de la aplicación**. *(El enunciado no dice quién ve esa sección; ver la Observación 7 de Autenticación.)* Ver INC-25. | E2 · Difusión de Insignias y ranking mensual | Incentivos |

## 4. Entidad beneficiaria (UI/UX 10–14)

| ID | Qué pide el enunciado | Origen | Servicio |
|---|---|---|---|
| FRO-24 | La entidad beneficiaria **debe poder registrar necesidades materiales concretas**. Datos a pedir: ver DON-33 a DON-37. | Gral · UI/UX 10 | Donaciones |
| FRO-25 | La entidad beneficiaria **debe poder ver el estado de las donaciones asignadas a ella**. | Gral · UI/UX 11 | Donaciones |
| FRO-26 | La entidad beneficiaria **debe poder confirmar la recepción de una donación, cargando fotos de la misma**. La E3: "la entidad deberá confirmar la recepción en el sistema… Luego, la entidad deberá cargar fotos"; el sistema debe "gestionar la recepción de la entrega por parte de las entidades beneficiarias en todos los casos". Ver LOG-16, LOG-17 y la Observación 10 de Logística. | Gral · UI/UX 12; E3 · Trazabilidad; E3 · Req. de dominio 5 | Logística (y Donaciones por el estado "Entregada", DON-44) |
| FRO-27 | La entidad beneficiaria **debe recibir notificaciones** en base a **la asignación de donaciones y la confirmación de recepción de entrega**. Ver NOT-19. | Gral · UI/UX 13 | Notificaciones |
| FRO-28 | La entidad beneficiaria **debe poder seguir en un mapa las entregas activas** de las donaciones que debe recibir, visualizando **el/los camiones asociados con ubicación y última actualización**. La E3 lo pide "en tiempo real". Ver LOG-26. | Gral · UI/UX 14; E3 · Req. de dominio 4 | Logística |
| FRO-29 | "**Si** la entidad informa que no recibió la entrega en el día correspondiente, la misma se marcará como 'No recibida'." *(Inferencia del relevamiento: el enunciado no dice por qué canal lo informa.)* Ver LOG-18. | E3 · Trazabilidad; E3 · Req. de dominio 5 | Logística |

## 5. Persona administradora (UI/UX 15–20)

| ID | Qué pide el enunciado | Origen | Servicio |
|---|---|---|---|
| FRO-30 | La persona administradora **debe registrar personas donantes y donaciones que haya recibido en el depósito**, asociándolas a la persona donante correspondiente. Ver DON-07, DON-08, DON-19 a DON-28 y DON-30. | Gral · UI/UX 15 | Donaciones |
| FRO-31 | La persona administradora **debe poder actualizar el estado de las donaciones disponibles en el depósito, en caso de que estén vencidas**. La E2: "podrán cambiar el estado de una donación a 'Vencida', en caso de que sea necesario". Ver DON-46, DON-48 y la Observación 4 de Donaciones. | Gral · UI/UX 16; E2 · Estados de las donaciones | Donaciones |
| FRO-32 | La persona administradora **debe poder seleccionar la entidad beneficiaria final** de una donación pendiente de asignación, **a partir del resultado de ejecución de los algoritmos de selección**. El sistema genera "un ranking, proponiendo como máximo las diez (10) necesidades con mayor puntuación para cada donación" *(Inferencia del relevamiento: uno por algoritmo, por "ambos rankings")*; el sistema **puede** filtrar las que aparecen en el Top 10 de ambos para que la persona administradora **confirme el destino final**; **si no hay coincidencias, la interfaz mostrará ambos rankings por separado**. Ver DON-53, DON-61 y DON-64. | Gral · UI/UX 17; E2 · Asignación de las donaciones | Donaciones |
| FRO-33 | La persona administradora **debe poder administrar los camiones disponibles**. Datos del camión: ver LOG-02. Ver LOG-04. | Gral · UI/UX 18 | Logística |
| FRO-34 | La persona administradora **debe poder visualizar el ranking mensual de donantes más activos y el historial de rankings anteriores**. Ver INC-26. | Gral · UI/UX 19 | Incentivos |
| FRO-35 | La persona administradora **debe poder importar personas donantes ya registradas para otorgarles un usuario, desde archivos CSV con más de 10.000 filas**. Ver DON-17 y AUT-11. | Gral · UI/UX 20 | Donaciones; Autenticación |
| FRO-36 | "Para permitir el seguimiento en tiempo real de las entregas **por todos los interesados**, el sistema **deberá mostrar en un dashboard administrativo la posición actual de los camiones y su avance sobre la ruta asignada en tiempo real**." Ver LOG-22. | E3 · Monitoreo en tiempo real | Logística |
| FRO-37 | El servicio **deberá poner a disposición de las personas administradoras información agregada** que permita **evaluar la evolución general del sistema**. Ver INC-03. | E2 · Incentivos - Analítica | Incentivos |
| FRO-38 | Los casos de entregas **"No recibida"** "serán revisados por las personas administradoras". *(Inferencia del relevamiento: el enunciado no dice si la revisión se hace desde la web.)* Ver LOG-18. | E3 · Trazabilidad de las entregas | Logística |
| FRO-39 | Los pesos **a1, a2, a3** del algoritmo de compatibilidad semántica son "constantes configurables por el administrador del sistema". *(Inferencia del relevamiento: el enunciado no dice si se configuran desde la web.)* Ver DON-59. | E2 · Asignación de las donaciones | Donaciones |

## 6. Bocetos y maquetado (E1 y E4)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| FRO-40 | Objetivo de la E1: "Incorporar nociones de Diseño UI/UX". "Con el objetivo de familiarizarse con ella, sus flujos, y usuarios finales", se solicita realizar **bocetos de las principales interfaces de usuario** del sistema (para donantes, entidades y administradoras), "**utilizando como punto de partida la especificación de requerimientos mínimos**". Entregable 5: "Bocetos de interfaz de usuario **que cumplan con los requerimientos detallados** (se sugiere la utilización de IA)". *(Ver la Observación 9.)* | E1 · Objetivos; Alcance; Bocetos de interfaz de usuario; Entregable 5 |
| FRO-41 | **Se deberán implementar los bocetos** de interfaz de usuario planteados en la Entrega 1. | E4 · Req. 4 |
| FRO-42 | **Maquetado e implementación en HTML** de las interfaces requeridas, **considerando la navegabilidad entre interfaces y aplicando estilos**. Objetivos: nociones de maquetado web con HTML5 y de estilos con CSS. | E4 · Entregable 6; Objetivos |

## 7. Consideraciones para el maquetado (E4)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| FRO-43 | **UI orientada a la usabilidad:** la interfaz **debe ser diseñada** bajo principios de **usabilidad heurística**, priorizando una **curva de aprendizaje mínima** para usuarios sin experiencia previa. (El anexo enlaza las Heurísticas de Nielsen.) | E4 · Consideraciones para el Maquetado; Anexo |
| FRO-44 | **Arquitectura de navegación optimizada:** **se debe implementar** un sistema de rutas y jerarquías que permita acceder a las funcionalidades clave con una **profundidad de navegación máxima de tres niveles**. | E4 · Consideraciones para el Maquetado |
| FRO-45 | **Familiaridad del diseño:** el diseño **debe adherirse** a *design patterns* establecidos en sistemas similares (por ejemplo, **Material Design** y **Human Interface Guidelines**) "para aprovechar modelos mentales existentes". | E4 · Consideraciones para el Maquetado |
| FRO-46 | **Microcopy y ayudas visuales:** los flujos críticos **deben incluir** **etiquetas, tooltips, placeholders y onboarding hints** "que faciliten el entendimiento funcional del sistema". | E4 · Consideraciones para el Maquetado |
| FRO-47 | **Gestión de estados e interacciones:** toda acción del usuario **debe estar acompañada** por **notificaciones no intrusivas (toasts, modals, banners)** que informen resultados o errores. | E4 · Consideraciones para el Maquetado |
| FRO-48 | **Indicadores asincrónicos:** **se deben renderizar** **loaders, skeleton screens o spinners** durante procesos con latencias perceptibles por el usuario (**mayores a 300 ms**). | E4 · Consideraciones para el Maquetado |
| FRO-49 | **Layout adaptable (responsive):** la UI **debe implementarse** usando **media queries, flexbox o sistemas de grillas**, con adaptabilidad fluida entre breakpoints **móviles, tablet y desktop**. | E4 · Consideraciones para el Maquetado |
| FRO-50 | **Integridad funcional cross-device:** todos los componentes interactivos **deben permanecer** accesibles y operables **sin distorsión ni superposición**, independientemente del tamaño o resolución de pantalla. | E4 · Consideraciones para el Maquetado |
| FRO-51 | **Normas WCAG:** **se deben seguir** las Web Content Accessibility Guidelines (**mínimo nivel AA**), con soporte **ARIA**, **foco visible** y **estructuras semánticas HTML** correctas. (El anexo enlaza WCAG 2.1 y la Ley de Accesibilidad en las Páginas Web.) | E4 · Consideraciones para el Maquetado; Anexo |
| FRO-52 | **Interacción móvil optimizada:** todos los elementos clickeables **deben respetar** una *hit* área mínima de **48x48 px**, "según recomendaciones de accesibilidad en entornos táctiles". | E4 · Consideraciones para el Maquetado |
| FRO-53 | **Estilo visual unificado:** el diseño **debe regirse** por un sistema que asegure coherencia en **tokens de diseño** (colores, tipografías, espaciados y bordes). | E4 · Consideraciones para el Maquetado |

## 8. Otros

| ID | Qué pide el enunciado | Origen | Servicio |
|---|---|---|---|
| FRO-54 | La notificación de **inicio de ruta** **deberá incluir un enlace al mapa interactivo** para seguir la entrega en tiempo real: la pantalla de destino es del front. Ver LOG-31 y NOT-15. | E3 · Eventos - Parte II | Logística (mapa); Notificaciones (enlace) |
| FRO-55 | El sistema desplegado en la nube **deberá poder ser accedido por el público general**. Ver TRA-20. | E6 · Req. 1 | — |
| FRO-56 | Pregunta de discusión de la E5 (SSR vs. SPA). Ver TRA-38. | E5 · Pregunta de discusión | — |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **Incentivos solo para la persona humana.** La UI/UX 7 limita la sección de Incentivos a la persona humana donante; la E2 dice que el perfil con métricas es de la persona donante "ya sea humana o representante de una persona jurídica", y la visualización del progreso (FRO-22) tampoco distingue. Ver la Observación 1 de Incentivos.
2. **Fotos.** ¿Las "fotos de donaciones entregadas" (UI/UX 1.i) son las que carga la entidad al recibir (UI/UX 12; E3), las de los bienes cargadas en el depósito (E1: "opcionalmente, se le asocia una foto"), o ambas? Tampoco se dice si el mapa de la UI/UX 2 es público.
3. **¿Cuántas vistas de mapas y monitoreo?** El monitoreo es "para permitir el seguimiento en tiempo real… por todos los interesados", pero va en un "dashboard administrativo"; el Req. de dominio 4 lo pide para donante y entidad; las UI/UX 9 y 14 hablan de "ubicación y última actualización", no de "tiempo real". Además, "mapa interactivo" nombra tanto el de donaciones entregadas (UI/UX 2) como el del enlace de inicio de ruta. Ver la Observación 2 de Logística.
4. **"Información legal y de privacidad"** (UI/UX 1.iii). ¿Es una página propia o alcanza con enlazar la Ley de Protección de los Datos Personales del anexo?
5. **Pantallas del chofer.** "El chofer deberá indicar en el sistema que dará por inicio su ruta" y "El sistema debe permitir a los choferes… informar del comienzo de su ruta" (E3); pero la E1 y la UI/UX 4 nombran solo a donantes, entidades y administradoras. ¿Hay pantallas para el chofer en el front? Ver la Observación 3 de Logística.
6. **Títulos de las entregas.** E1: la tabla dice "Arquitectura y Modelado en Objetos - Parte I y Diseño de la Interfaz de Usuario"; el encabezado, "Arquitectura y Modelado en Objetos - Parte I". E4: la tabla dice "Persistencia y Maquetado de Interfaz de Usuario"; el encabezado, "Persistencia y Diseño y Maquetado de Interfaz de Usuario". Ver la Observación 1 de Transversal.
7. **Las consideraciones de la E4 en la E5.** Las 11 consideraciones de maquetado están en la E4; la E5 pide "un nuevo proyecto independiente" con "motor de plantillas", y su "esta sección" enlaza solo a los requerimientos de UI/UX. ¿Las consideraciones siguen siendo exigibles en el cliente liviano? ¿El HTML de la E4 se reutiliza como plantillas en la E5, o es un maquetado estático aparte?
8. **"Ejemplos destacados" en una página pública.** ¿Con qué criterio algo es "destacado"? ¿Qué datos del donante y de la entidad se muestran en una página pública (privacidad, UI/UX 1.iii)?
9. **Bocetos: ¿requerimientos mínimos o detallados?** La sección de la E1 dice "punto de partida la especificación de requerimientos mínimos"; el entregable dice "que cumplan con los requerimientos detallados" (los de la E1 son de dominio e implementación).
10. **¿Se elige una entidad o una necesidad?** La UI/UX 17 dice "seleccionar la entidad beneficiaria final"; la E2 dice que el ranking propone "necesidades" y que la administradora "confirme el destino final". Una entidad puede tener varias necesidades de la misma subcategoría en el Top 10. Ver la Observación 8 de Donaciones.
11. **Filtro de la UI/UX 5.** ¿"Bienes entregados" son los que el donante llevó al depósito, o solo los de donaciones en estado "Entregada"? ¿Los filtros se combinan, y la subcategoría admite varias ("subcategoría/s")?

---

**FIN — Requerimientos del TPA — Front**
