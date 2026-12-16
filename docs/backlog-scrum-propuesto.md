# Backlog Scrum propuesto: OpenSpec → Jira (proyecto GST)

**Fuente:** `openspec/changes/gestion-tickets-soporte` (proposal.md, design.md, tasks.md y 8 archivos spec.md)
**Estado:** PROPUESTO, pendiente de aprobación. Todavía no se ha creado nada en Jira.
**Fecha:** 15/12/2026

## 1. Cómo se derivaron las historias de usuario

- **Las especificaciones no contienen historias de usuario escritas.** Contienen requisitos normativos (SHALL) con escenarios WHEN/THEN. Las historias se **derivaron** así:
  - El rol y el beneficio salen de `proposal.md`.
  - La funcionalidad sale de cada `### Requirement`.
  - Los criterios de aceptación salen de los `#### Scenario`, traducidos a la forma Dado/Cuando/Entonces.
- **Comprobación de criterios:** los 29 requisitos del cambio tienen al menos un escenario. Lo confirma `openspec validate gestion-tickets-soporte --strict`, que exige un escenario por requisito. Por tanto, cada historia derivada hereda criterios de aceptación verificables.
- **Las tareas técnicas** salen de `tasks.md` y conservan su número (4.1, 4.2…) como clave de trazabilidad.
- **Los requisitos no funcionales** (seguridad, disponibilidad) no se convierten en historias. Se tratan como tareas técnicas habilitadoras, o como criterios transversales de la Definición de Hecho (DoD).

## 2. Selección de las 5 historias

Se eligió el flujo mínimo de punta a punta que ataca los síntomas del problema: pérdida, priorización y seguimiento.

**Quedan fuera de estas 5 y permanecen en el backlog general:**
- Búsqueda avanzada (RF-05, tareas 8.3–8.5).
- Confirmación del solicitante y cierre automático (tarea 7.4).
- Panel de indicadores (RF-06), pendiente además del hallazgo H1 de `docs/evaluacion-metodologica.md`.
- Auditoría (tareas 3.x).
- Disponibilidad y operación (tareas 10.x y 11.x).

## 3. Resumen del backlog

| Orden | ID propuesto | Historia | Origen OpenSpec | Prioridad Jira | Puntos |
|---|---|---|---|---|---|
| 1 | HU-01 | Registrar una solicitud de soporte | RF-01 · `registro-tickets` | Highest | 8 |
| 2 | HU-02 | Priorizar un ticket con tiempos objetivo | RF-02 · `priorizacion-tickets` | High | 8 |
| 3 | HU-03 | Asignar y reasignar un técnico | RF-03 · `asignacion-tecnicos` | High | 5 |
| 4 | HU-04 | Actualizar el estado de un ticket | RF-04 · `ciclo-vida-tickets` | High | 5 |
| 5 | HU-05 | Consultar el historial de un ticket | RF-05 · `historial-tickets` | Medium | 3 |
| | | | | **Total** | **29** |

**Tareas técnicas habilitadoras** (tipo *Tarea*, enlazadas como "bloquea" a las 5 historias; sin puntos, porque son trabajo técnico, no valor de usuario):

| ID propuesto | Tarea técnica | Origen |
|---|---|---|
| TT-01 | Base del proyecto: estructura modular, PostgreSQL, cola de tareas, contenedores e integración continua | tasks 1.1–1.4 · D2, D3, D8, D10 |
| TT-02 | Autenticación OIDC y control de acceso por roles | tasks 2.1, 2.3 · RNF-SEG-01, RNF-SEG-02 · D4 |

**Definición de Hecho (DoD), común a todas las historias:**
- Pruebas automatizadas de cada escenario en verde.
- Permisos verificados en el servidor (RNF-SEG-02).
- Salida escapada (RNF-SEG-04).
- Sin hallazgos altos en el análisis estático.
- `openspec validate --strict` en verde.
- Casilla de la tarea marcada en `tasks.md`.

---

## 4. Detalle de las historias

### HU-01 · Registrar una solicitud de soporte · 8 puntos · Highest

**Como** empleado de TecnoSoporte, **quiero** registrar mi solicitud de soporte en un formulario y recibir un número de ticket, **para** tener constancia de que mi solicitud no se perderá.

**Criterios de aceptación** (de `specs/registro-tickets/spec.md`):
1. **Dado** que estoy autenticado, **cuando** envío título, descripción y categoría válidos, **entonces** se crea el ticket en estado "Nuevo" y veo su identificador en menos de 3 segundos.
2. **Dado** el formulario, **cuando** falta el título, la descripción o la categoría, **entonces** no se crea el ticket, se indica el campo inválido y se conservan los datos ingresados.
3. **Dado** un adjunto de más de 5 MB, más de 3 archivos o un tipo no permitido, **cuando** envío el formulario, **entonces** se rechaza el adjunto con su motivo.
4. **Dado** que varios empleados registran tickets a la vez, **cuando** se crean, **entonces** cada uno recibe un identificador `TS-AAAA-NNNNN` distinto.
5. **Dado** un ticket registrado, **cuando** pasan como máximo 5 minutos, **entonces** recibo un correo con el identificador, el título y el enlace. Si el servicio de correo falla, el ticket se crea igual y el envío se reintenta durante 24 horas.

**Tareas técnicas (subtareas):** 4.1 modelo de ticket · 4.2 identificador con secuencia anual · 4.3 formulario con validación · 4.4 adjuntos cifrados con antivirus · 4.5 acuse por correo con reintentos.

**Justificación de la estimación (8):**
- **Complejidad:** media-alta. Combina formulario, validación, concurrencia del identificador, almacenamiento de adjuntos y envío asíncrono con reintentos.
- **Dependencias:** necesita TT-01 (cola de tareas, base de datos) y TT-02 (empleado autenticado).
- **Incertidumbre:** media. La herramienta antivirus está sin decidir (pregunta abierta de `design.md`).

Es la historia de referencia más grande. Si el equipo la ve demasiado grande para un sprint, el corte natural es separar los adjuntos (4.4) como historia aparte de 3 puntos.

---

### HU-02 · Priorizar un ticket con tiempos objetivo · 8 puntos · High

**Como** coordinador de soporte, **quiero** asignar la prioridad de cada ticket y que el sistema calcule sus fechas límite, **para** atender primero lo crítico y detectar los tickets que van a vencer.

**Criterios de aceptación** (de `specs/priorizacion-tickets/spec.md`):
1. **Dado** un ticket nuevo, **cuando** se registra, **entonces** su prioridad es "Media".
2. **Dado** un ticket, **cuando** el coordinador cambia su prioridad, **entonces** las fechas límite se recalculan. Si la nueva prioridad es "Crítica", exige una justificación.
3. **Dado** un solicitante, **cuando** intenta cambiar la prioridad, **entonces** la operación se rechaza.
4. **Dado** un ticket "Alta" creado un lunes a las 10:00, **cuando** se calculan sus fechas límite, **entonces** la de respuesta es el lunes a las 14:00 y la de resolución el martes a las 10:00.
5. **Dado** un ticket abierto, **cuando** le queda el 20 % o menos del tiempo objetivo, **entonces** se marca "Por vencer". **Cuando** lo supera, **entonces** se marca "Vencido" y se notifica al coordinador.
6. **Dado** una bandeja con tickets de distintas prioridades, **cuando** se abre, **entonces** se ordenan de Crítica a Baja y luego por fecha límite.

**Tareas técnicas (subtareas):** 5.1 calendario hábil con feriados · 5.2 regla de prioridad por rol · 5.3 cálculo de fechas límite · 5.4 tarea periódica de vencimientos · 5.5 orden de las bandejas.

**Justificación de la estimación (8):**
- **Complejidad:** alta. El cálculo en horas hábiles con feriados tiene muchos casos límite: fines de semana, cruces de día y recálculo al cambiar la prioridad.
- **Dependencias:** necesita HU-01 (el ticket existe), TT-01 (tareas periódicas) y TT-02 (roles).
- **Incertidumbre:** media. La lista de feriados es una pregunta abierta, y los tiempos objetivo pueden ajustarse tras el piloto.

---

### HU-03 · Asignar y reasignar un técnico · 5 puntos · High

**Como** coordinador de soporte, **quiero** asignar cada ticket a un técnico viendo su carga de trabajo, **para** que toda solicitud tenga un responsable y la carga quede equilibrada.

**Criterios de aceptación** (de `specs/asignacion-tecnicos/spec.md`):
1. **Dado** un ticket "Nuevo", **cuando** lo asigno a un técnico activo, **entonces** el técnico queda como responsable y el ticket pasa a "Asignado".
2. **Dado** un usuario sin rol Técnico o inactivo, **cuando** intento asignarle un ticket, **entonces** la asignación se rechaza.
3. **Dado** un ticket no cerrado, **cuando** lo reasigno, **entonces** debo indicar un motivo, y el historial registra el técnico anterior, el nuevo y el motivo.
4. **Dado** el selector de técnico, **cuando** lo abro, **entonces** veo los tickets abiertos de cada técnico por prioridad.
5. **Dado** una asignación, **cuando** se confirma, **entonces** el técnico recibe una notificación en 5 minutos como máximo.

**Tareas técnicas (subtareas):** 6.1 asignación restringida · 6.2 reasignación con motivo · 6.3 carga por técnico · 6.4 notificación al técnico.

**Justificación de la estimación (5):**
- **Complejidad:** media. Son operaciones CRUD con reglas de rol y un conteo agregado.
- **Dependencias:** necesita HU-01, TT-02 y la cola de notificaciones de TT-01. Reutiliza el mecanismo de correo de HU-01.
- **Incertidumbre:** baja. Las reglas están completamente especificadas.

---

### HU-04 · Actualizar el estado de un ticket · 5 puntos · High

**Como** técnico de soporte, **quiero** actualizar el estado de los tickets que tengo asignados, **para** que el solicitante y el coordinador conozcan el avance real.

**Criterios de aceptación** (de `specs/ciclo-vida-tickets/spec.md`):
1. **Dado** un ticket "Asignado" del que soy responsable, **cuando** lo paso a "En progreso", **entonces** el cambio se guarda con su fecha y hora.
2. **Dado** un ticket "Nuevo", **cuando** intento pasarlo directamente a "Resuelto", **entonces** se rechaza y se informan las transiciones válidas.
3. **Dado** un ticket del que no soy responsable, **cuando** intento cambiar su estado, **entonces** se rechaza, salvo que sea el coordinador.
4. **Dado** un cambio a "En espera" sin comentario o a "Resuelto" sin descripción de la solución, **cuando** lo guardo, **entonces** se rechaza.
5. **Dado** un cambio de estado, **cuando** se guarda, **entonces** el solicitante recibe un correo en 5 minutos como máximo.

**Tareas técnicas (subtareas):** 7.1 máquina de estados declarativa · 7.2 restricción al responsable · 7.3 datos obligatorios por estado · 7.5 notificación al solicitante.

**Justificación de la estimación (5):**
- **Complejidad:** media. La máquina de estados es declarativa (D5) y se prueba con pruebas parametrizadas.
- **Dependencias:** necesita HU-03 (sin responsable no hay técnico que actualice) y la notificación ya construida en HU-01 y HU-03.
- **Incertidumbre:** baja. Las 8 transiciones están enumeradas en la spec.

Se excluye la confirmación del solicitante y el cierre automático (7.4), que pasa a una historia posterior.

---

### HU-05 · Consultar el historial de un ticket · 3 puntos · Medium

**Como** solicitante o técnico, **quiero** ver el historial cronológico de un ticket y la lista de mis tickets, **para** saber en todo momento qué ha pasado con cada solicitud.

**Criterios de aceptación** (de `specs/historial-tickets/spec.md`):
1. **Dado** un ticket creado, asignado, priorizado y resuelto, **cuando** abro su detalle, **entonces** veo los 4 eventos en orden, cada uno con fecha y hora, autor, valor anterior y valor nuevo.
2. **Dado** que soy solicitante, **cuando** abro "Mis tickets", **entonces** veo todos mis tickets, abiertos y cerrados, y ninguno de otro empleado.

**Tareas técnicas (subtareas):** 8.1 registro transaccional de eventos · 8.2 vista "Mis tickets".

**Justificación de la estimación (3):**
- **Complejidad:** baja. Es la lectura y presentación de eventos que generan HU-01 a HU-04.
- **Dependencias:** alta. Solo tiene sentido cuando existen los eventos de las historias anteriores.
- **Incertidumbre:** baja.

---

## 5. Trazabilidad prevista OpenSpec ↔ Jira

En Jira, cada elemento llevará:
- **Etiquetas:** `openspec`, `gestion-tickets-soporte`, el identificador del requisito (`RF-01`…) y la capacidad (`spec-registro-tickets`…).
- **En la descripción:** la ruta del `spec.md` de origen y el número de tarea de `tasks.md`.

Tras la sincronización, se crea `docs/trazabilidad-jira.md` con la correspondencia requisito → historia → clave de Jira (por ejemplo, RF-01 → HU-01 → GST-1).

| Elemento OpenSpec | Historia / tarea | Clave Jira |
|---|---|---|
| RF-01 `registro-tickets` · tasks 4.1–4.5 | HU-01 | *(se asigna al crear)* |
| RF-02 `priorizacion-tickets` · tasks 5.1–5.5 | HU-02 | *(se asigna al crear)* |
| RF-03 `asignacion-tecnicos` · tasks 6.1–6.4 | HU-03 | *(se asigna al crear)* |
| RF-04 `ciclo-vida-tickets` · tasks 7.1–7.3, 7.5 | HU-04 | *(se asigna al crear)* |
| RF-05 `historial-tickets` · tasks 8.1–8.2 | HU-05 | *(se asigna al crear)* |
| tasks 1.1–1.4 | TT-01 | *(se asigna al crear)* |
| RNF-SEG-01/02 · tasks 2.1, 2.3 | TT-02 | *(se asigna al crear)* |

**Volumen que se creará en Jira:** 5 historias, 2 tareas técnicas y 20 subtareas, es decir, 27 elementos.

> Las estimaciones son una **propuesta** del analista. En Scrum, la estimación definitiva corresponde al equipo de desarrollo, por ejemplo en una sesión de Planning Poker.
