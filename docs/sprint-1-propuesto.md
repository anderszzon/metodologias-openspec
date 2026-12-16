# Propuesta de Sprint 1: gestión de tickets de soporte (GST)

**Fecha:** 15/12/2026
**Estado:** PROPUESTO. No se ha creado nada en Jira.
**Fuente de las historias:** `docs/backlog-scrum-propuesto.md`, derivado de `openspec/changes/gestion-tickets-soporte`.

## 1. Situación real de Jira (consultada por MCP el 15/12/2026)

| Comprobación | Resultado observado |
|---|---|
| Proyecto `GST` | **No existe.** La consulta JQL `project = GST` falla con "El valor 'GST' no existe para el campo 'project'" |
| Historias de OpenSpec en Jira | **Ninguna.** No hay elementos con la etiqueta `openspec` ni que mencionen `gestion-tickets-soporte` |
| Proyectos existentes | `KAN` (My Software Team, 3 tareas de bienvenida) y `SAM1` (proyecto de ejemplo de facturación, 10 elementos ajenos al caso) |
| Tableros con sprints | **Ninguno.** El tablero de `KAN` responde "El tablero no admite sprints". El de `SAM1` es el proyecto de ejemplo |
| ¿Puede el MCP crear un proyecto Jira? | **No.** Las operaciones disponibles permiten crear incidencias, sprints y tableros, pero no proyectos de Jira |

**Consecuencia:** esta propuesta se basa en el backlog *propuesto*, no en historias existentes en Jira. Las claves `GST-n` se conocerán cuando se creen las incidencias.

## 2. Dependencias entre elementos del backlog

```
TT-01 Base técnica ─┬─► HU-01 Registrar ─┬─► HU-03 Asignar ──► HU-04 Estados ─┐
TT-02 Auth y roles ─┘                    └─► HU-02 Priorizar ────────────────┼─► HU-05 Historial
                                                                             ┘
```

- HU-01 es la raíz funcional: sin ticket no hay nada que priorizar, asignar ni consultar.
- HU-03 precede a HU-04, porque solo el técnico responsable cambia estados.
- HU-05 lee los eventos que generan HU-01 a HU-04, así que tiene más valor al final.
- HU-02 solo depende de HU-01. Sin embargo, arrastra la incertidumbre de los feriados y es una de las dos historias de 8 puntos.

## 3. Objetivo del Sprint 1 (propuesto)

> **"Ninguna solicitud de soporte se pierde: un empleado autenticado registra su solicitud y recibe un número de ticket, y el coordinador la asigna a un técnico responsable."**

**Por qué este objetivo:**
- Ataca el síntoma principal del problema, la pérdida de solicitudes.
- Garantiza que cada solicitud tiene un dueño.
- Produce un incremento demostrable de punta a punta: registro → acuse → asignación → notificación al técnico.
- Valida pronto la base técnica y la autenticación, que son las de mayor riesgo de integración.

## 4. Selección propuesta

| Elemento | Tipo | Puntos | Motivo de inclusión |
|---|---|---|---|
| TT-01 Base del proyecto (tasks 1.1–1.4) | Tarea técnica | — | Requisito previo de todo |
| TT-02 Autenticación OIDC y roles (tasks 2.1, 2.3) | Tarea técnica | — | Requisito previo de todo; trae riesgo de integración con el directorio |
| HU-01 Registrar una solicitud de soporte | Historia | 8 | Raíz funcional, prioridad Highest |
| HU-03 Asignar y reasignar un técnico | Historia | 5 | Completa el objetivo; depende solo de HU-01 |
| **Total comprometido** | | **13 puntos** | 2 historias y 2 tareas habilitadoras |

**Se quedan en el Product Backlog** (16 puntos): HU-02 Priorizar (8), HU-04 Estados (5) y HU-05 Historial (3).

## 5. Sobre la capacidad (sin velocidad histórica)

- **Velocidad histórica:** [NO DISPONIBLE]. Es el primer sprint de un equipo y un proyecto nuevos, así que no se usa ni se supone ninguna velocidad.
- **Por qué 13 puntos y no más:** sin datos de velocidad, la técnica de usar el resultado del sprint anterior no puede aplicarse. Se opta por un compromiso conservador por tres razones:
  1. Las dos tareas habilitadoras consumen capacidad real y no tienen puntos, así que el total de puntos **subestima** el trabajo del sprint.
  2. HU-01 es de 8 puntos con incertidumbre (antivirus de adjuntos).
  3. El primer sprint incluye también la puesta a punto del equipo (entorno, integración continua y acuerdos).
- **Cómo debe validarse en el Sprint Planning:** el equipo calcula su **capacidad en horas** con datos reales y descompone las subtareas en horas para comprobar que caben:

  capacidad = Σ (días disponibles de cada miembro × horas de foco por día)

  Ninguno de esos valores se conoce aquí, así que no se estima.
- **Ajustes posibles en el Planning:**
  - *Si no cabe:* separar los adjuntos de HU-01 (subtarea 4.4) como historia aparte de 3 puntos y bajar HU-01 a 5 puntos. El compromiso quedaría en 10 puntos.
  - *Si sobra capacidad:* añadir HU-04 (5 puntos), lo que deja 18 puntos. No conviene añadir HU-02 antes de cerrar la lista de feriados.
- **Después del Sprint 1:** los puntos *completados* (no los comprometidos) serán el primer dato real de velocidad. Hacen falta 3 sprints para que la media empiece a ser útil.

## 6. Riesgos del sprint

| Riesgo | Mitigación |
|---|---|
| El acceso al directorio corporativo (OIDC) no está disponible a tiempo | Solicitarlo el día 1. Mientras tanto, desarrollar contra un proveedor de identidad local de pruebas |
| La herramienta antivirus está sin decidir (pregunta abierta de `design.md`) | Implementar 4.4 con una interfaz sustituible. Si no se decide a tiempo, separar los adjuntos como se describe en la sección 5 |
| Las tareas habilitadoras se alargan y bloquean HU-01 | Tomarlas al inicio del sprint y revisar su avance en las primeras Daily |

## 7. Definición de Hecho del sprint

- Todos los escenarios de `specs/registro-tickets` y `specs/asignacion-tecnicos` tienen una prueba automatizada en verde.
- `openspec validate gestion-tickets-soporte --strict` está en verde.
- Las casillas de las tareas 1.1–1.4, 2.1, 2.3, 4.1–4.5 y 6.1–6.4 están marcadas en `tasks.md`.
- Revisión del incremento con el coordinador de soporte en la Sprint Review.
