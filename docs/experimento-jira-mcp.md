# Experimento: de OpenSpec a un backlog Scrum en Jira mediante Claude y MCP

**Asignatura:** Metodologías para el Desarrollo de Software (maestría)
**Fecha de ejecución:** 15 de diciembre de 2026
**Caso:** sistema de gestión de tickets de soporte de TecnoSoporte (empresa ficticia, 80 empleados)

> **Criterio de este documento.** Solo se registran operaciones que se ejecutaron realmente y resultados que se observaron en las respuestas de las herramientas. Las propuestas y supuestos se marcan como tales. No se implementó código.

---

## 1. Objetivo del experimento

Comprobar si los artefactos de una especificación SDD generada con OpenSpec pueden convertirse en un backlog de Scrum operativo en Jira **sin perder la trazabilidad**, usando un asistente de IA (Claude) conectado a Jira mediante el *Model Context Protocol* (MCP).

**Preguntas de trabajo:**
1. ¿Se pueden derivar historias de usuario con criterios de aceptación verificables a partir de los requisitos y escenarios de OpenSpec?
2. ¿Puede el asistente crear y organizar el backlog y el sprint en Jira a través de MCP, con aprobación humana previa?
3. ¿Qué limitaciones aparecen, en particular en las estimaciones generadas por IA?

---

## 2. Herramientas utilizadas

| Herramienta | Versión / identificación | Uso en el experimento |
|---|---|---|
| OpenSpec | CLI 2.4.1, esquema `spec-driven` | Especificación: `proposal.md`, 8 `spec.md`, `design.md` y `tasks.md` del cambio `gestion-tickets-soporte` |
| Claude (Claude Code, app de escritorio) | Modelo Claude Opus 5.5 | Lectura de artefactos, derivación del backlog, estimación propuesta y operaciones en Jira |
| Conector Atlassian (MCP) | Servidor remoto `https://mcp.atlassian.com/v2/mcp` | Consulta y escritura en Jira Cloud |
| Jira Cloud | Sitio `mauri201111.atlassian.net`, proyecto `GST` (gestionado por el equipo, tablero con sprints) | Backlog, subtareas, dependencias y sprint |

**Incidencia de configuración [OBSERVADO]:**
- Se intentó primero registrar el servidor MCP con `claude mcp add` desde PowerShell. Falló porque el CLI de Claude Code no estaba instalado ("The term 'claude' is not recognized").
- Al final, la conexión se hizo con el conector de Atlassian habilitado en la sesión de Claude.

---

## 3. Flujo OpenSpec → Claude → MCP → Jira

```
┌────────────┐   lee    ┌──────────┐  propone   ┌──────────┐  aprueba  ┌──────────┐  MCP   ┌──────┐
│  OpenSpec  │ ───────► │  Claude  │ ─────────► │ Backlog  │ ────────► │  Claude  │ ─────► │ Jira │
│ specs/tasks│          │(derivar) │            │ propuesto│  (humano) │(sincroniza)│       │ GST  │
└────────────┘          └──────────┘            └──────────┘           └──────────┘        └──────┘
      ▲                                                                                       │
      └──────────────── docs/trazabilidad-jira.md (claves GST reales) ◄─────────────────────┘
```

**Secuencia real de pasos:**

| # | Paso | Resultado observado |
|---|---|---|
| 1 | Lectura de `proposal.md`, `design.md`, `tasks.md` y los 8 `spec.md` | 29 requisitos y 61 escenarios. `openspec validate --strict` en verde |
| 2 | Derivación del backlog (`docs/backlog-scrum-propuesto.md`) | 5 historias, 2 tareas técnicas y 20 subtareas propuestas, **pendientes de aprobación** |
| 3 | Primera consulta a Jira por MCP | El proyecto `GST` **no existía** (error JQL: "El valor 'GST' no existe para el campo 'project'"). El tablero del proyecto `KAN` respondió "El tablero no admite sprints" |
| 4 | Comprobación de capacidades del MCP | El conector permite crear incidencias, enlaces y sprints, pero **no proyectos de Jira**. El proyecto lo creó el usuario manualmente |
| 5 | Propuesta del Sprint 1 (`docs/sprint-1-propuesto.md`) | Objetivo, selección por dependencias y 13 puntos; presentada para aprobación |
| 6 | **Aprobación explícita del usuario** ("Aprobado, creo GST") | — |
| 7 | Verificación del proyecto `GST` | Existe (id 10002). Tablero "GST board" (id 3). Ya había un sprint futuro "GST Sprint 1" (id 1), no creado por Claude |
| 8 | Creación de 2 tareas técnicas y 5 historias | GST-1 … GST-7 |
| 9 | Verificación del campo de puntos | `Story point estimate` (`customfield_10016`) = 8 en GST-3 |
| 10 | Creación de 20 subtareas | GST-8 … GST-27, cada una con su historia padre |
| 11 | Configuración del sprint existente | Objetivo actualizado. GST-1, GST-2, GST-3 y GST-5 añadidos al sprint |
| 12 | Creación de 10 enlaces de dependencia ("Blocks") | GST-1 y GST-2 bloquean a GST-3 … GST-7. Dirección verificada en GST-3 |
| 13 | Verificación final por JQL | Claves, tipos, padres, puntos y pertenencia al sprint coinciden con lo aprobado |
| 14 | Registro de la trazabilidad | `docs/trazabilidad-jira.md` |

**Operaciones MCP ejecutadas** (todas sobre el sitio `mauri201111.atlassian.net`):

| Operación | Llamadas | Tipo |
|---|---|---|
| `getAccessibleAtlassianResources` | 1 | Lectura |
| `searchJiraIssuesUsingJql` | 5 | Lectura |
| `listJiraProjects` | 3 | Lectura |
| `listJiraBoards` | 2 | Lectura |
| `listJiraBoardSprints` | 2 | Lectura |
| `listJiraIssueLinkTypes` | 1 | Lectura |
| `getJiraIssue` | 2 | Lectura |
| `createJiraIssue` | 27 | Escritura |
| `manageJiraSprint` (`update` y `addIssues`) | 2 | Escritura |
| `createJiraIssueLink` | 10 | Escritura |

No se borró, cerró ni inició ningún elemento. No se ejecutó ninguna transición de estado.

---

## 4. Historias creadas y sus identificadores reales

| Clave Jira | Historia | Requisito OpenSpec | Spec de origen | Prioridad | Puntos | Sprint |
|---|---|---|---|---|---|---|
| [GST-3](https://mauri201111.atlassian.net/browse/GST-3) | HU-01 Registrar una solicitud de soporte | RF-01 | `registro-tickets` | Highest | 8 | Sprint 1 |
| [GST-4](https://mauri201111.atlassian.net/browse/GST-4) | HU-02 Priorizar un ticket con tiempos objetivo | RF-02 | `priorizacion-tickets` | High | 8 | Backlog |
| [GST-5](https://mauri201111.atlassian.net/browse/GST-5) | HU-03 Asignar y reasignar un técnico | RF-03 | `asignacion-tecnicos` | High | 5 | Sprint 1 |
| [GST-6](https://mauri201111.atlassian.net/browse/GST-6) | HU-04 Actualizar el estado de un ticket | RF-04 | `ciclo-vida-tickets` | High | 5 | Backlog |
| [GST-7](https://mauri201111.atlassian.net/browse/GST-7) | HU-05 Consultar el historial de un ticket | RF-05 | `historial-tickets` | Medium | 3 | Backlog |

**Tareas técnicas habilitadoras** (tipo *Tarea*, sin puntos):

| Clave Jira | Tarea | Origen OpenSpec | Sprint |
|---|---|---|---|
| [GST-1](https://mauri201111.atlassian.net/browse/GST-1) | TT-01 Base del proyecto | tasks 1.1–1.4 · D2, D3, D8, D10 | Sprint 1 |
| [GST-2](https://mauri201111.atlassian.net/browse/GST-2) | TT-02 Autenticación OIDC y roles | RNF-SEG-01, RNF-SEG-02 · tasks 2.1, 2.3 · D4 | Sprint 1 |

**Subtareas:** GST-8 a GST-27, una por tarea de `tasks.md`. La correspondencia completa está en `docs/trazabilidad-jira.md`, sección 2.

---

## 5. Criterios de aceptación

Las especificaciones de OpenSpec no contenían historias de usuario, sino requisitos normativos (SHALL) con escenarios WHEN/THEN. Los criterios de aceptación **se derivaron de esos escenarios** y se registraron en la descripción de cada historia en Jira con la forma Dado/Cuando/Entonces.

| Historia | Criterios | Escenarios de origen |
|---|---|---|
| GST-3 (HU-01) | 5 | `registro-tickets`: registro exitoso, datos faltantes, adjunto no permitido, identificadores sin duplicados, envío del acuse / falla temporal del correo |
| GST-4 (HU-02) | 6 | `priorizacion-tickets`: prioridad por defecto, cambio por el coordinador, justificación para Crítica, solicitante sin permiso, cálculo de fechas límite, Por vencer / Vencido, orden de la bandeja |
| GST-5 (HU-03) | 5 | `asignacion-tecnicos`: asignación exitosa, usuario no técnico, reasignación con y sin motivo, carga de trabajo, notificación |
| GST-6 (HU-04) | 5 | `ciclo-vida-tickets`: transición permitida, transición no permitida, solo el responsable, datos obligatorios, notificación al solicitante |
| GST-7 (HU-05) | 2 | `historial-tickets`: historial completo, el solicitante consulta sus tickets |

**Ejemplo** (GST-3, criterio 4): *Dado que varios empleados registran tickets a la vez, cuando se crean, entonces cada uno recibe un identificador `TS-AAAA-NNNNN` distinto.*

**Comprobación de que todas tienen criterios:** `openspec validate gestion-tickets-soporte --strict` exige al menos un escenario por requisito y terminó en verde. Por tanto, todas las historias derivadas tienen al menos un criterio de aceptación verificable.

---

## 6. Estimaciones y sus justificaciones

**Escala:** Fibonacci (1, 2, 3, 5, 8, 13), con estimación relativa por complejidad, dependencias e incertidumbre. **Autor de la estimación:** Claude (propuesta de IA), aprobada por el usuario sin cambios.

| Historia | Puntos | Complejidad | Dependencias | Incertidumbre |
|---|---|---|---|---|
| GST-3 HU-01 | 8 | Media-alta: formulario, concurrencia del identificador, adjuntos, envío asíncrono con reintentos | GST-1, GST-2 | Media: la herramienta antivirus está sin decidir |
| GST-4 HU-02 | 8 | Alta: cálculo en horas hábiles con feriados, recálculo y casos límite | GST-3, GST-1, GST-2 | Media: la lista de feriados está pendiente |
| GST-5 HU-03 | 5 | Media: reglas de rol y conteo agregado | GST-3, GST-2 | Baja |
| GST-6 HU-04 | 5 | Media: máquina de estados declarativa | GST-5 | Baja: las 8 transiciones están enumeradas |
| GST-7 HU-05 | 3 | Baja: lectura y presentación de eventos | GST-3 … GST-6 (fuerte) | Baja |
| **Total** | **29** | | | |

Las justificaciones completas están en la descripción de cada historia en Jira.

---

## 7. Organización del backlog

**Orden del Product Backlog** (por valor y dependencias): GST-1 y GST-2 (habilitadores) → GST-3 → GST-5 → GST-6 → GST-4 → GST-7.

**Sprint 1** ("GST Sprint 1", id 1, estado *futuro*, sin fechas):

| Campo | Valor |
|---|---|
| Objetivo (registrado en Jira) | "Ninguna solicitud de soporte se pierde: un empleado autenticado registra su solicitud y recibe un número de ticket, y el coordinador la asigna a un técnico responsable." |
| Elementos | GST-1, GST-2, GST-3 y GST-5, más sus 9 subtareas |
| Puntos comprometidos | 13 (8 + 5) |
| Velocidad histórica | No disponible: no se usó ni se supuso ninguna |
| Permanecen en el backlog | GST-4 (8), GST-6 (5) y GST-7 (3), es decir, 16 puntos |

**Etiquetas de trazabilidad:**
- Historias y tareas técnicas: `openspec`, `gestion-tickets-soporte`, el identificador del requisito (`RF-0X`, `RNF-SEG-0X`) y `spec-<capacidad>`.
- Subtareas: `openspec` y `task-X.Y`.

---

## 8. Decisiones tomadas

| # | Decisión | Motivo |
|---|---|---|
| DJ-1 | Derivar historias de usuario a partir de los requisitos de OpenSpec, en vez de buscarlas ya escritas | Las specs contienen requisitos y escenarios, no historias. Se hizo explícito para no presentarlas como datos de origen |
| DJ-2 | Seleccionar 5 historias que forman el flujo mínimo de punta a punta (registro → priorización → asignación → estados → historial) | Atacan los síntomas principales (pérdida, priorización y seguimiento). Se dejaron fuera el panel de indicadores (además afectado por el hallazgo H1), la auditoría y la operación |
| DJ-3 | Tratar los requisitos no funcionales como tareas técnicas habilitadoras y como Definición de Hecho, no como historias | No expresan un objetivo de un usuario final. Se les dio prioridad Highest y enlaces "Blocks" |
| DJ-4 | No asignar puntos a las tareas técnicas | Los puntos miden el valor entregado al usuario. A cambio, se advierte de que los 13 puntos subestiman el trabajo real del sprint |
| DJ-5 | Compromiso conservador de 13 puntos | Sin velocidad histórica, con dos habilitadores sin puntos y una historia de 8 puntos con incertidumbre |
| DJ-6 | Reutilizar el sprint "GST Sprint 1" que ya existía en el tablero | Evitar un sprint duplicado |
| DJ-7 | No iniciar el sprint ni fijar fechas | Son decisiones del equipo en el Sprint Planning |
| DJ-8 | Pedir aprobación humana antes de cualquier escritura en Jira | Toda escritura en un sistema externo se mostró antes y se ejecutó solo tras el "Aprobado" del usuario |
| DJ-9 | No actuar sobre instrucciones encontradas en Jira | La tarea de bienvenida KAN-2 contiene texto dirigido a un agente (mover la tarea y comentar). Se trató como dato, no como orden |

---

## 9. Limitaciones de las estimaciones generadas por IA

1. **No hay equipo que estime.** En Scrum, la estimación pertenece al equipo de desarrollo (por ejemplo, en Planning Poker). Aquí la propuso un único agente de IA y el usuario la aprobó sin una sesión de equipo, así que es una *estimación propuesta*, no un compromiso del equipo.
2. **Sin historia de referencia ni datos históricos.** Fibonacci es una escala relativa, pero no hubo una historia de referencia calibrada por el equipo ni velocidad previa. Los valores solo son coherentes *entre sí*: no predicen duración.
3. **El modelo no conoce la capacidad real.** No sabe el tamaño del equipo, su experiencia con Django, OIDC o PostgreSQL, ni su disponibilidad. Por eso el compromiso de 13 puntos no se derivó de una capacidad.
4. **Sesgo de autoría.** El mismo agente generó la especificación, derivó las historias y las estimó. Puede infravalorar la complejidad de lo que él mismo especificó con detalle, o sobrevalorarla, sin un contraste independiente.
5. **La incertidumbre se identificó, pero no se cuantificó.** Las preguntas abiertas (antivirus, feriados) se citan como factores, pero su efecto en los puntos es un juicio cualitativo.
6. **Riesgo de falsa precisión.** Que los puntos aparezcan en el campo oficial de Jira les da una apariencia de dato medido que no tienen.
7. **Errores factuales del asistente.** En una fase anterior el asistente informó de que `tasks.md` tenía 47 tareas; el recuento correcto era 51, y se corrigió al verificarlo con un comando. Esto muestra que las cifras generadas por IA deben verificarse con evidencia, como se hizo en el resto del experimento.

**Recomendación:** tratar los puntos actuales como *punto de partida* para una sesión de Planning Poker. Registrar en Jira las estimaciones que el equipo cambie, y comparar al final del Sprint 1 los puntos completados con los comprometidos.

---

## 10. Evidencias verificables mediante enlaces a Jira

> Los enlaces apuntan a un sitio de Jira privado: requieren una cuenta con acceso al proyecto `GST`.

| Evidencia | Enlace |
|---|---|
| Todas las incidencias del cambio | [project = GST AND labels = openspec](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20AND%20labels%20%3D%20openspec%20ORDER%20BY%20key%20ASC) |
| Todo el proyecto (27 elementos) | [project = GST](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20ORDER%20BY%20key%20ASC) |
| Contenido del Sprint 1 | [sprint = "GST Sprint 1"](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20AND%20sprint%20%3D%20%22GST%20Sprint%201%22) |
| Historias | [issuetype = Historia](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20AND%20issuetype%20%3D%20Historia%20ORDER%20BY%20key%20ASC) |
| Trazabilidad de un requisito (ejemplo RF-01) | [labels = RF-01](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20AND%20labels%20%3D%20RF-01) |
| Subtarea de una tarea de `tasks.md` (ejemplo 4.2) | [labels = task-4.2](https://mauri201111.atlassian.net/issues?jql=project%20%3D%20GST%20AND%20labels%20%3D%20task-4.2) |
| Tareas técnicas habilitadoras | [GST-1](https://mauri201111.atlassian.net/browse/GST-1) · [GST-2](https://mauri201111.atlassian.net/browse/GST-2) |
| Historias individuales | [GST-3](https://mauri201111.atlassian.net/browse/GST-3) · [GST-4](https://mauri201111.atlassian.net/browse/GST-4) · [GST-5](https://mauri201111.atlassian.net/browse/GST-5) · [GST-6](https://mauri201111.atlassian.net/browse/GST-6) · [GST-7](https://mauri201111.atlassian.net/browse/GST-7) |

**Comprobaciones sugeridas para el evaluador:**
- **Puntos y padres:** abrir GST-3 y confirmar que tiene 8 puntos, 5 subtareas (GST-8 a GST-12) y 2 enlaces "is blocked by" (GST-1 y GST-2).
- **Sprint:** abrir el tablero GST y confirmar que el sprint muestra el objetivo y que sus historias suman 13 puntos (GST-3 y GST-5). Durante el experimento, esto se verificó por JQL, no en la interfaz del tablero.

**Evidencias en el repositorio:**
- `docs/backlog-scrum-propuesto.md`: backlog propuesto antes de la aprobación.
- `docs/sprint-1-propuesto.md`: propuesta del sprint, incluido el estado de Jira antes de crear `GST`.
- `docs/trazabilidad-jira.md`: correspondencia requisito → clave GST, verificada después de crearla.

---

## 11. Conclusiones

1. **La cadena OpenSpec → Jira es viable y conserva la trazabilidad.** Los 5 requisitos funcionales seleccionados (RF-01 a RF-05) y 2 requisitos de seguridad se materializaron en 27 incidencias. Cada incidencia remite a su `spec.md`, a su número de tarea y a su decisión de diseño, y se puede consultar con JQL.
2. **Los escenarios WHEN/THEN se convierten casi directamente en criterios de aceptación.** Es el punto de mayor valor del enfoque SDD para Scrum: los criterios existían y estaban validados antes de que existiera el backlog.
3. **MCP permitió automatizar la sincronización, pero no toda la configuración.** Crear incidencias, subtareas, enlaces y configurar el sprint fue posible. Crear el proyecto no: requirió una acción manual. Además, el primer intento de configurar MCP por CLI falló porque la herramienta no estaba instalada.
4. **La aprobación humana fue un control efectivo.** Ninguna escritura en Jira se ejecutó sin una propuesta previa revisable. La primera consulta reveló que el proyecto supuesto (`GST`) no existía, y eso evitó crear el backlog en un proyecto equivocado.
5. **Las estimaciones son el eslabón más débil.** Son coherentes y están justificadas, pero las generó la IA sin equipo, sin referencia y sin velocidad. Deben recalibrarse en el Sprint Planning.
6. **Queda pendiente** iniciar el Sprint 1 con fechas y capacidad reales. También queda pendiente medir los puntos completados para tener el primer dato de velocidad. Este documento no contiene ningún resultado de ejecución del sprint, porque no ha ocurrido.
