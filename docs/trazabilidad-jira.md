# Trazabilidad OpenSpec ↔ Jira (proyecto GST)

**Sincronización realizada:** 15/12/2026 mediante el MCP de Atlassian.
**Sitio:** `mauri201111.atlassian.net` · **Proyecto:** `GST` (Gestión de Soporte Técnico) · **Tablero:** GST board (id 3)
**Cambio OpenSpec:** `openspec/changes/gestion-tickets-soporte`

Todos los datos de este documento se **observaron** en Jira después de crearlos: claves, padres, puntos de historia, sprint y enlaces.

## 1. Requisito → historia → clave Jira

| Requisito OpenSpec | Spec | Historia / tarea | Clave Jira | Tipo | Prioridad | Puntos | Sprint |
|---|---|---|---|---|---|---|---|
| tasks 1.1–1.4 · D2, D3, D8, D10 | — | TT-01 Base del proyecto | [GST-1](https://mauri201111.atlassian.net/browse/GST-1) | Tarea | Highest | — | Sprint 1 |
| RNF-SEG-01, RNF-SEG-02 · tasks 2.1, 2.3 · D4 | `seguridad-acceso` | TT-02 Autenticación OIDC y roles | [GST-2](https://mauri201111.atlassian.net/browse/GST-2) | Tarea | Highest | — | Sprint 1 |
| RF-01 | `registro-tickets` | HU-01 Registrar una solicitud | [GST-3](https://mauri201111.atlassian.net/browse/GST-3) | Historia | Highest | 8 | Sprint 1 |
| RF-02 | `priorizacion-tickets` | HU-02 Priorizar con tiempos objetivo | [GST-4](https://mauri201111.atlassian.net/browse/GST-4) | Historia | High | 8 | Backlog |
| RF-03 | `asignacion-tecnicos` | HU-03 Asignar y reasignar técnico | [GST-5](https://mauri201111.atlassian.net/browse/GST-5) | Historia | High | 5 | Sprint 1 |
| RF-04 | `ciclo-vida-tickets` | HU-04 Actualizar el estado | [GST-6](https://mauri201111.atlassian.net/browse/GST-6) | Historia | High | 5 | Backlog |
| RF-05 | `historial-tickets` | HU-05 Consultar el historial | [GST-7](https://mauri201111.atlassian.net/browse/GST-7) | Historia | Medium | 3 | Backlog |

## 2. Tarea de `tasks.md` → subtarea Jira

| Tarea OpenSpec | Clave | Historia padre | Tarea OpenSpec | Clave | Historia padre |
|---|---|---|---|---|---|
| 4.1 | GST-8 | GST-3 | 6.1 | GST-18 | GST-5 |
| 4.2 | GST-9 | GST-3 | 6.2 | GST-19 | GST-5 |
| 4.3 | GST-10 | GST-3 | 6.3 | GST-20 | GST-5 |
| 4.4 | GST-11 | GST-3 | 6.4 | GST-21 | GST-5 |
| 4.5 | GST-12 | GST-3 | 7.1 | GST-22 | GST-6 |
| 5.1 | GST-13 | GST-4 | 7.2 | GST-23 | GST-6 |
| 5.2 | GST-14 | GST-4 | 7.3 | GST-24 | GST-6 |
| 5.3 | GST-15 | GST-4 | 7.5 | GST-25 | GST-6 |
| 5.4 | GST-16 | GST-4 | 8.1 | GST-26 | GST-7 |
| 5.5 | GST-17 | GST-4 | 8.2 | GST-27 | GST-7 |

Cada subtarea lleva la etiqueta `task-X.Y` con el número de `tasks.md`, para buscarla con JQL (por ejemplo `labels = task-4.2`).

**Tareas de `tasks.md` sin elemento en Jira** (fuera del alcance de las 5 historias): 2.2, 2.4–2.6, 3.1–3.4, 7.4, 8.3–8.5, 9.1–9.3, 10.1–10.5 y 11.1–11.5.

## 3. Convenciones de trazabilidad aplicadas

- **Etiquetas en historias y tareas técnicas:** `openspec`, `gestion-tickets-soporte`, el identificador del requisito (`RF-0X`, `RNF-SEG-0X`) y la capacidad (`spec-<capacidad>`).
- **Descripción:** cada historia incluye la ruta del `spec.md`, las tareas y decisiones de origen, los criterios de aceptación (de los escenarios) y la justificación de la estimación.
- **Dependencias:** GST-1 y GST-2 *bloquean* a GST-3, GST-4, GST-5, GST-6 y GST-7, mediante 10 enlaces de tipo "Blocks".
- **Consultas útiles (JQL):**
  - Todo el cambio: `project = GST AND labels = openspec`
  - Un requisito: `project = GST AND labels = RF-03`
  - Sprint 1: `project = GST AND sprint = "GST Sprint 1"`

## 4. Sprint 1 en Jira

| Campo | Valor |
|---|---|
| Sprint | GST Sprint 1 (id 1). Ya existía en el tablero; se reutilizó y no se creó otro |
| Estado | Futuro. **No iniciado**, sin fechas: se definen en el Sprint Planning |
| Objetivo | "Ninguna solicitud de soporte se pierde: un empleado autenticado registra su solicitud y recibe un número de ticket, y el coordinador la asigna a un técnico responsable." |
| Elementos | GST-1, GST-2, GST-3 y GST-5, más sus 9 subtareas (GST-8 a GST-12 y GST-18 a GST-21) |
| Puntos comprometidos | **13** (GST-3: 8 + GST-5: 5). Las tareas técnicas no tienen puntos |
| Velocidad histórica | No disponible (primer sprint) |
