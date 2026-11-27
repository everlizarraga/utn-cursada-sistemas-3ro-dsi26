# Índice — Requerimientos del TPA por módulo (DonaTrack, TP Anual 2026)

**Qué es.** Un relevamiento de **todo lo que pide el enunciado del TPA**, ordenado **por módulo** en lugar de por entrega, para que un chat que trabaje el TP no tenga que recorrer las seis entregas cada vez. Es material de referencia para la IA: dice qué pide el enunciado de cada módulo y de dónde sale cada cosa.

**De dónde sale.**
- **Única fuente:** el enunciado oficial, en los 8 archivos `fuente-tpa-ddsi-2026-*` del proyecto (general, entrega1 a entrega6, anexo-links).
- Esos archivos se verificaron el 2026-11-20 contra el PDF final del enunciado ("Cátedra Diseño de Sistemas de Información - TP Anual 2026 (L, M, M)", 25 páginas, descargado ese día): el texto coincide. Ese mismo día se corrigió la descripción de la Fig. 2 en `fuente-tpa-ddsi-2026-entrega2.md`.
- **No incluye** lo que la cátedra dijo en clase sobre el TP. Eso está en `claude/update-2026-11-20-relevamiento-tpa-parte2.md` y `…-parte3.md`, y en `claude/minuta-revision-tpa-e5.md`.

**Cómo se armó (2026-11-20).** Un archivo por módulo. Cada uno pasó por una segunda pasada con un agente que no lo escribió, contra el enunciado completo; los hallazgos se aplicaron antes de pasar al siguiente. Después, una tercera pasada con otro agente sobre los siete juntos: cobertura del enunciado oración por oración (con código), referencias cruzadas, coherencia entre archivos y fidelidad. No quedó nada del enunciado sin cubrir ni referencias rotas.

## Archivos

| Archivo | Prefijo | Filas | Qué cubre |
|---|---|---:|---|
| `requerimientos-tpa-donaciones.md` | DON | 84 | Donantes, CSV, donaciones y segmentación, entidades y necesidades, estados (Fig. 2), matchmaking y fórmulas, API, eventos, persistencia |
| `requerimientos-tpa-logistica.md` | LOG | 44 | Flota, planificador externo y callback, trazabilidad de entregas, monitoreo en tiempo real, API, eventos de la Parte II, persistencia documental |
| `requerimientos-tpa-incentivos.md` | INC | 37 | Analítica, categorías, misiones, insignias, difusión low-code (n8n), ranking mensual, API |
| `requerimientos-tpa-notificaciones.md` | NOT | 24 | Notificador y medios, eventos de la Parte I y la Parte II, cola de mensajes, Outbox |
| `requerimientos-tpa-autenticacion.md` | AUT | 21 | El servicio y sus tokens, SSO bonus; registro, login y accesos públicos (como referencia) |
| `requerimientos-tpa-front.md` | FRO | 57 | Cliente liviano, los 20 requerimientos de UI/UX, vistas de otras entregas, bocetos y maquetado |
| `requerimientos-tpa-transversal.md` | TRA | 50 | Contexto y marco de cada entrega, arquitectura (Fig. 1), integración, persistencia, E6 (despliegue, observabilidad, rate limiting, gRPC/GraphQL, microservicios, Outbox), entregables textuales, preguntas de discusión, enlaces |

## Cómo leerlos

- Cada fila tiene un **ID** (`DON-07`), **qué pide el enunciado** (lo más textual posible, respetando "deberá", "podrá", "se puede") y su **origen** (`Gral` = parte general; `E1`…`E6` = entrega; `Anexo`; después del `·`, la sección).
- Lo que deduce el relevamiento y el enunciado no dice está marcado **"(Inferencia del relevamiento)"**.
- Lo que toca a varios módulos está en cada uno, con referencias cruzadas por ID ("Ver LOG-36").
- Cada archivo cierra con **"Observaciones del relevamiento"**: ambigüedades reales del enunciado, escritas como preguntas para consultar con los ayudantes.
- Algunos IDs agregados en la revisión no siguen el orden (DON-84, LOG-44, INC-37, FRO-57, TRA-41 a TRA-50); cada archivo lo aclara.

## Reglas de uso

1. **Manda el enunciado.** Si un requerimiento de acá no coincide con un `fuente-tpa-ddsi-2026-*`, vale la fuente, y este relevamiento se corrige.
2. **Lo dicho en clase va aparte.** Al trabajar un módulo, se consulta también el relevamiento de clases (partes 2 y 3) y la minuta, sin mezclarlos con estos archivos.
3. **Si el enunciado cambia**, estos archivos se regeneran desde las fuentes nuevas.

**FIN — Índice de requerimientos del TPA**
