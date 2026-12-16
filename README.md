# metodologias-openspec

**Autor:** Anderson Mauricio Gordillo Hernández

**Asignatura:** Metodologías para el Desarrollo de Software (maestría)

Experimento académico de la asignatura **Metodologías para el Desarrollo de Software** (maestría). Aplica *Spec-Driven Development* (SDD) con [OpenSpec](https://github.com/Fission-AI/OpenSpec) y Scrum en Jira al caso de **TecnoSoporte**, una empresa ficticia de 80 empleados que hoy gestiona su soporte informático por correo y mensajería. Como consecuencia, se pierden solicitudes, no hay priorización ni seguimiento y faltan indicadores.

> Este repositorio contiene **solo especificación, planificación y evaluación**. No se ha implementado código de la aplicación.

## Flujo del experimento

```mermaid
flowchart LR
    N["Necesidad de negocio<br/>(TecnoSoporte)"] --> P["OpenSpec<br/>proposal · specs · design · tasks"]
    P -->|"openspec validate --strict"| V{"¿Válido?"}
    V -->|sí| C["Claude<br/>deriva historias y criterios"]
    C --> R["Backlog propuesto<br/>(revisión humana)"]
    R -->|aprobado| M["Claude + MCP Atlassian"]
    M --> J["Jira · proyecto GST<br/>historias · subtareas · Sprint 1"]
    J --> T["docs/trazabilidad-jira.md<br/>requisito → clave GST"]
    T -.-> P
```

## Resultados en cifras

| Artefacto | Cantidad | Fuente |
|---|---|---|
| Especificaciones (capacidades) | 8 | `openspec/changes/gestion-tickets-soporte/specs/` |
| Requisitos / escenarios WHEN-THEN | 29 / 61 | `openspec validate --strict` en verde |
| Requerimientos funcionales principales | 6 (RF-01 a RF-06) | specs |
| Decisiones técnicas con alternativas | 10 (D1–D10) | `design.md` |
| Tareas de implementación (no ejecutadas) | 51 | `tasks.md` |
| Incidencias creadas en Jira por MCP | 27 (5 historias, 2 tareas técnicas, 20 subtareas) | proyecto GST |
| Enlaces de dependencia en Jira | 10 ("Blocks") | proyecto GST |
| Puntos de historia comprometidos en el Sprint 1 | 13 (de 29 estimados) | GST Sprint 1 |

## Resultado en Jira

**Resumen del proyecto GST.** Hay 27 actividades creadas, todas en "Por hacer". El desglose por prioridad (3 Highest, 3 High, 21 Medium) y por tipo (subtareas 74 %, historias 19 %, tareas 7 %) corresponde al backlog sincronizado.

![Resumen del proyecto GST en Jira](docs/img/jira-resumen.png)

**Historias de usuario derivadas de las especificaciones (GST-3 a GST-7).**

![Lista de historias en Jira](docs/img/jira-lista-historias.png)

**Detalle de una historia (GST-3, HU-01).** En la captura se ven:
- la historia en formato *Como / quiero / para*;
- el origen en OpenSpec (RF-01, `specs/registro-tickets/spec.md`, tareas 4.1–4.5, decisiones D3 y D8);
- los criterios de aceptación derivados de los escenarios WHEN/THEN;
- el sprint "GST Sprint 1";
- las etiquetas de trazabilidad (`RF-01`, `spec-registro-tickets`, `openspec`, `gestion-tickets-soporte`);
- la estimación de 8 puntos.

![Detalle de la historia GST-3 en Jira](docs/img/jira-gst-3-detalle.png)

## Contenido del repositorio

| Ruta | Contenido |
|---|---|
| `openspec/changes/gestion-tickets-soporte/proposal.md` | Propuesta: problema, alcance y capacidades |
| `openspec/changes/gestion-tickets-soporte/specs/*/spec.md` | 8 especificaciones con requisitos (SHALL) y escenarios WHEN/THEN |
| `openspec/changes/gestion-tickets-soporte/design.md` | Decisiones técnicas D1–D10 con alternativas, riesgos y plan de migración |
| `openspec/changes/gestion-tickets-soporte/tasks.md` | 51 tareas de implementación (no ejecutadas) |
| `docs/evaluacion-metodologica.md` | Comparación secuencial vs. SDD, métricas, puerta de calidad, matriz de trazabilidad, ADR y referencias APA 7 |
| `docs/backlog-scrum-propuesto.md` | Historias de usuario derivadas de las specs, con estimación Fibonacci |
| `docs/sprint-1-propuesto.md` | Propuesta del Sprint 1: objetivo, selección por dependencias y capacidad |
| `docs/trazabilidad-jira.md` | Correspondencia requisito OpenSpec → incidencia Jira |
| `docs/experimento-jira-mcp.md` | Registro del experimento OpenSpec → Claude → MCP → Jira |
| `docs/img/` | Capturas de Jira |

## Cómo reproducir el experimento

1. **Validar la especificación.** Con OpenSpec instalado, desde la raíz del repositorio:

   ```bash
   openspec validate gestion-tickets-soporte --strict
   openspec status --change gestion-tickets-soporte
   ```

2. **Conectar Claude con Jira.** Habilitar el conector de Atlassian (servidor MCP remoto `https://mcp.atlassian.com/v2/mcp`) en Claude e iniciar sesión con una cuenta de Atlassian.
3. **Crear el proyecto en Jira.** Crear manualmente un proyecto con plantilla **Scrum** y clave `GST`. El MCP de Atlassian no puede crear proyectos.
4. **Generar el backlog.** Pedir a Claude que derive el backlog desde las specs y lo muestre para revisarlo antes de crear nada. Tras aprobarlo, Claude crea las incidencias, subtareas, enlaces y el sprint.
5. **Verificar la sincronización.** En Jira, con JQL: `project = GST AND labels = openspec`.

El detalle de cada paso, con las operaciones MCP ejecutadas, está en [`docs/experimento-jira-mcp.md`](docs/experimento-jira-mcp.md).

## Limitaciones

- **Caso de estudio ficticio.** TecnoSoporte no existe y no hubo interesados reales que validaran los requisitos.
- **Estimaciones generadas por IA.** Las estimaciones en puntos de historia las propuso la IA, sin equipo, sin historia de referencia y sin velocidad histórica. Deben recalibrarse en un Sprint Planning.
- **Métricas sin medir.** Las métricas de flujo (tiempo de ciclo) y de calidad (tasa de reapertura) están **definidas pero no medidas**, porque el sistema no está implementado.
- **Brecha pendiente (H1).** La puerta de calidad G1 está *no superada* por el hallazgo H1: las métricas aún no son requisitos de la spec de indicadores. Ver [`docs/evaluacion-metodologica.md`](docs/evaluacion-metodologica.md).
- **Enlaces privados.** Los enlaces a Jira apuntan a un sitio privado y requieren acceso al proyecto.
