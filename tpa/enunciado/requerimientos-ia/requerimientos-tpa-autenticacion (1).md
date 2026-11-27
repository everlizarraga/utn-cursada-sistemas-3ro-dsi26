# Requerimientos del TPA — Servicio de Autenticación

**TP Anual 2026 — DonaTrack** · Relevamiento del enunciado, módulo por módulo · 2026-11-20

| Campo | Valor |
|---|---|
| Módulo | **Servicio de Autenticación** |
| Qué hace (según el enunciado) | Gestiona los tokens de autorización desde el servidor frontend hacia los servicios de aplicación (donde reside la lógica de negocio) |
| Fuente | Solo el enunciado oficial, en su versión final (verificada contra el PDF del 2026-11-20). No incluye lo que la cátedra dijo en clase |
| Entregas que lo tocan | Gral (Fig. 1; UI/UX 1–4, 7, 20), E1 (registro, representantes y credenciales; el enunciado lo pone en Donaciones), E2 (nombre de usuario, perfil y visibilidad pública; inactividad), E3 (chofer e integraciones externas), E4 (persistencia), E5 (el servicio y el bonus SSO), E6 (seguridad, rate limiting y despliegue público; lo transversal) |

**Qué es este archivo.** Relevamiento de referencia para la IA: los requerimientos del enunciado que tocan este módulo, agrupados por tema, con el texto lo más cercano posible al original y de dónde sale cada uno. Sirve para trabajar el TP módulo por módulo y ver qué pide el enunciado. Ante cualquier diferencia, manda el enunciado (`fuente-tpa-ddsi-2026-*`). Índice y procedencia: `claude/tpa/requerimientos/indice-requerimientos-tpa.md`.

**Origen:** `Gral` = parte general (contexto y requerimientos mínimos de UI/UX); `E1`…`E6` = entrega. Después del `·`, la sección del enunciado.

**El enunciado dice poco de este servicio:** solo le asigna los tokens (§1). Lo demás (§2 a §4) son **referencias**: requerimientos que el enunciado ubica en otros módulos pero que tocan usuarios, sesiones o accesos. Cada fila dice dónde está el requerimiento original.

---

## 1. El servicio

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| AUT-01 | La arquitectura distribuida incluye **un servicio de autenticación**. | Gral · Nuestro sistema |
| AUT-02 | Fig. 1 (orientativa): el componente **"Servicio Autenticación"** corre en su propio **"Servidor de Autenticación"**, dentro del agrupamiento **"Autenticación"**, fuera de "Dominio". Del **componente "App Frontend"** sale una **línea punteada con flecha abierta** (dependencia) hacia el componente "Servicio Autenticación": es la única conexión del front sin protocolo rotulado (las otras dicen "HTTP - API REST"). El Servidor de Autenticación **no se conecta** ni a la base de datos ni a los servicios de dominio. | Gral · Fig. 1 |
| AUT-03 | "Se deberá **incorporar un servicio de Autenticación**, encargado de la **gestión de tokens de autorización desde el servidor frontend hacia los servicios de aplicación** (donde reside la lógica de negocio)." | E5 · Servicio de Autenticación |
| AUT-04 | Alcance de la E5: **Servicio de Autenticación** (junto con el cliente liviano desacoplado). | E5 · Alcance |
| AUT-05 | **Bonus E5:** implementación de un **SSO con soporte de Social-Login**. *(Inferencia del relevamiento: el enunciado no dice qué componente implementa el SSO.)* | E5 · Entregable 2 |

## 2. Usuarios, registro e inicio de sesión (referencias)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| AUT-06 | El sistema debe permitir el **registro de personas donantes y entidades beneficiarias**. Ver FRO-14. | Gral · UI/UX 3; E5 · Requerimientos detallados (ver FRO-08) |
| AUT-07 | El sistema debe permitir el **inicio de sesión de personas donantes, entidades beneficiarias y personas administradoras**. La E1 describe "una interfaz web accesible para personas donantes, entidades beneficiarias y personas administradoras de la plataforma". Ver FRO-15. | Gral · UI/UX 4; E1 · Bocetos de interfaz de usuario; E5 · Requerimientos detallados (ver FRO-08) |
| AUT-08 | La landing page incluye enlaces a **registro o inicio de sesión para personas donantes y beneficiarias**. Ver FRO-12. | Gral · UI/UX 1.ii |
| AUT-09 | **Autorregistro:** las personas donantes "**podrán registrarse en la plataforma** previo a llevar una donación al depósito"; las entidades beneficiarias "**se registran para recibir donaciones**". Ver DON-02 y DON-31. | E1 · Donantes; E1 · Entidades beneficiarias |
| AUT-10 | **Registro en el depósito** (el enunciado lo pone en el Servicio de Donaciones): las personas donantes (o, si es jurídica, un representante) se acercan al depósito; si no tienen usuario en la plataforma, una persona administradora **les pedirá los datos de registro** y se les **enviará un correo electrónico de bienvenida para que accedan por primera vez** (o se confirma que ya cuentan con un usuario). La UI/UX 15 dice que la administradora "debe registrar personas donantes". Ver DON-07 y DON-08. | E1 · Registro de personas donantes; Gral · UI/UX 15 |
| AUT-11 | **Importación por CSV** (el enunciado lo pone en el Servicio de Donaciones): si el registro ya existe ("el correo electrónico ya se encuentra registrado en el servicio") se actualiza; si no, **"se lo deberá crear el usuario y enviarle sus credenciales de acceso"**. La UI/UX 20 lo describe como importar donantes "para otorgarles un usuario". Ver DON-15, DON-17 y FRO-35. | E1 · Importación por CSV; Gral · UI/UX 20 |
| AUT-12 | **Representantes:** la persona jurídica tiene "personas representantes habilitadas a operar en su nombre"; en el depósito puede presentarse "un representante"; el perfil con métricas es de "la persona donante, ya sea humana o representante de una persona jurídica"; de la entidad beneficiaria se conocen los "correos de las personas representantes designadas". *(Inferencia del relevamiento: ningún texto dice si el usuario es de la organización o de cada representante; ver la Observación 6.)* Ver DON-06 y DON-32. | E1 · Donantes; Registro de personas donantes; Entidades beneficiarias; E2 · Analítica de donantes |
| AUT-13 | **Nombre de usuario y visibilidad:** la categoría del donante es "visible públicamente junto al nombre de usuario"; las insignias pueden verse en el perfil si el donante "las configura como visibles"; el top 3 del ranking mensual va "en una sección visible de la aplicación". *(Inferencia del relevamiento: el usuario tiene un nombre de usuario visible para otros.)* Ver INC-07, INC-10 e INC-25. | E2 · Recompensas; Difusión de Insignias y ranking mensual |
| AUT-14 | **Permiso por tipo de donante:** "La **persona humana** donante debe poder acceder a una sección de Incentivos". Ver FRO-18 y la Observación 1 de Incentivos. | Gral · UI/UX 7 |
| AUT-15 | **Inactividad:** se notifica a la persona donante "cuando no registre interacción con la plataforma durante más de 20 días". *(Inferencia del relevamiento: si la interacción incluye inicios de sesión, ese dato estaría del lado de la autenticación.)* Ver DON-74 y la Observación 13 de Donaciones. | E2 · Eventos (Parte I) |

## 3. Accesos públicos y seguridad (referencias)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| AUT-16 | **Vistas públicas:** la landing page es "accesible públicamente" y muestra el propósito, ejemplos destacados de donaciones del último mes y el enlace a "Información legal y de privacidad"; la "visualización de fotos de donaciones entregadas" es **"sin login"**. El mapa de donaciones entregadas (UI/UX 2) no dice si es público (ver la Observación 7). Ver FRO-10 a FRO-13. | Gral · UI/UX 1, 2 |
| AUT-17 | El sistema desplegado en la nube tiene que poder ser **"accedido por el público general"**. Ver TRA-20 y FRO-55. | E6 · Req. 1 |
| AUT-18 | **Seguridad en el enunciado:** las entregas se orientan a integrar, entre otras cosas, "seguridad" (parte general); las unidades de la E5 y la E6 incluyen "Unidad 9: Diseño y Seguridad"; la E6 tiene como objetivo "Incorporar herramientas de monitoreo, observabilidad y seguridad", su alcance incluye "seguridad y control", su entregable 2 es la "Implementación de Herramientas de Observabilidad, Monitoreo, Seguridad y Control", y su req. 4 pide **rate limiting**. *(El enunciado no vincula la Unidad 9 ni la seguridad de la E6 con el Servicio de Autenticación.)* Ver TRA-23 y TRA-27. | Gral · Entregas; E5 · Unidades; E6 · Objetivos, Unidades, Alcance, Req. 4, Entregable 2 |
| AUT-19 | En la Fig. 1, la conexión **navegador → App Frontend es HTTPS**; las del front a los servicios de dominio son **"HTTP - API REST"**. Ver TRA-02 y FRO-01. | Gral · Fig. 1 |
| AUT-20 | **Privacidad y datos personales:** la landing enlaza "Información legal y de privacidad", y el anexo enlaza la "Ley de Protección de los Datos Personales". Ver FRO-12 y TRA-40. | Gral · UI/UX 1.iii; Anexo |

## 4. Persistencia (referencia)

| ID | Qué pide el enunciado | Origen |
|---|---|---|
| AUT-21 | La E4 dice que "**cada servicio** debe tener persistencia en un esquema relacional propio, exceptuando el Servicio de Logística", con ORM, y que se persiste "el modelo de objetos previamente generado por Servicio". El servicio de autenticación figura en la arquitectura desde la parte general, pero se pide recién en la E5, y la Fig. 1 no lo conecta a la base. *(Inferencia del relevamiento: la regla de la E4 lo alcanza literalmente, pero el enunciado no dice cómo persiste sus usuarios; ver la Observación 8.)* Ver TRA-16 y TRA-17. | E4 · Alcance; Consideraciones para Persistencia; Gral · Fig. 1 |

---

## Observaciones del relevamiento

No son requerimientos: son puntos del enunciado que conviene mirar con los ayudantes porque se prestan a más de una lectura.

1. **Poco detalle técnico.** El enunciado no dice qué tipo de token usar, cómo se validan en cada servicio, cuánto duran ni si se renuevan. Solo dice "gestión de tokens de autorización desde el servidor frontend hacia los servicios de aplicación".
2. **Roles.**
   - Se nombran tres tipos de usuario que inician sesión: donantes, entidades beneficiarias y administradoras.
   - Los choferes: "las rutas asignadas quedan disponibles para los choferes en su aplicación"; "el chofer deberá indicar en el sistema que dará por inicio su ruta"; la alternativa 2 de monitoreo es una "aplicación móvil utilizada por el conductor". No se dice si el chofer es un usuario del sistema (ver la Observación 3 de Logística).
   - La administración aparece con varios nombres: "personas administradoras encargadas del depósito", "el administrador del sistema" (configura los pesos a1–a3), "personas administradoras de la plataforma" y "del sistema". ¿Es un solo rol o son varios?
3. **Dónde viven los datos del usuario.** Los datos de donantes y entidades están en el Servicio de Donaciones (E1), y el usuario también se crea desde Donaciones (registro en el depósito, CSV). El enunciado no dice cómo se reparten entre Donaciones y Autenticación, ni a qué servicio se refiere "registrado en el servicio" (CSV).
4. **Llamadas que no vienen del front.** Los tokens se piden "desde el servidor frontend hacia los servicios de aplicación". No se dice cómo se autentican:
   - las llamadas entre servicios de dominio;
   - el planificador externo, que notifica por "una URL de callback";
   - el GPS o la app del conductor, cuya información "la plataforma deberá recibir, validar y procesar";
   - la herramienta low-code (n8n).
5. **¿El inicio de sesión es de este servicio?** La E5 solo le asigna "la gestión de tokens de autorización". Ningún texto le atribuye el inicio de sesión (UI/UX 4), el registro (UI/UX 3) ni las credenciales (E1). ¿La validación de credenciales también es responsabilidad del Servicio de Autenticación?
6. **Administradoras y representantes.** La UI/UX 3 permite el registro solo de "personas donantes y entidades beneficiarias", y la landing enlaza registro e inicio de sesión "para personas donantes y beneficiarias"; pero la UI/UX 4 incluye a las administradoras en el inicio de sesión. ¿Cómo se crean sus cuentas? ¿Las personas jurídicas y las entidades tienen un usuario por organización o uno por representante?
7. **Qué es público y qué requiere sesión.** Solo las fotos son explícitamente "sin login" y la landing, "accesible públicamente". No se dice si son públicos el mapa de donaciones entregadas (UI/UX 2), la categoría "visible públicamente junto al nombre de usuario", la "sección visible" del top 3 ni el "enlace al mapa interactivo" de la notificación de inicio de ruta. Ver la Observación 2 de Front y la 11 de Notificaciones.
8. **Persistencia.** La Fig. 1 no conecta el Servicio de Autenticación a la base de datos, y la E4 dice que "cada servicio" tiene su esquema relacional. Ver la Observación 6 de Transversal.
9. **Tres caminos de alta y de primer acceso.** Autorregistro ("podrán registrarse"; UI/UX 3), registro en el depósito (correo de bienvenida "para que accedan por primera vez") e importación CSV ("enviarle sus credenciales de acceso"). No se dice si el correo de bienvenida lleva credenciales o un enlace de activación, ni quién lo envía. Ver la Observación 5 de Donaciones y la 2 de Notificaciones.

---

**FIN — Requerimientos del TPA — Servicio de Autenticación**
