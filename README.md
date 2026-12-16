# metodologias-openspec

Experimento académico de la asignatura **Metodologías para el Desarrollo de Software** (maestría). Aplica *Spec-Driven Development* (SDD) con [OpenSpec](https://github.com/Fission-AI/OpenSpec) y Scrum en Jira al caso de **TecnoSoporte**, una empresa ficticia de 80 empleados que necesita un sistema web de gestión de tickets de soporte.

> Este repositorio contiene **solo especificación, planificación y evaluación**. No se ha implementado código de la aplicación.

## Contenido

| Ruta | Contenido |
|---|---|
| `openspec/changes/gestion-tickets-soporte/proposal.md` | Propuesta: problema, alcance y capacidades |
| `openspec/changes/gestion-tickets-soporte/specs/*/spec.md` | 8 especificaciones con requisitos (SHALL) y escenarios WHEN/THEN |
| `openspec/changes/gestion-tickets-soporte/design.md` | Decisiones técnicas D1–D10 con las alternativas consideradas, riesgos y plan de migración |
| `openspec/changes/gestion-tickets-soporte/tasks.md` | 51 tareas de implementación (no ejecutadas) |
| `docs/evaluacion-metodologica.md` | Comparación secuencial vs. SDD, métricas, puerta de calidad, matriz de trazabilidad, ADR y referencias APA 7 |
| `docs/backlog-scrum-propuesto.md` | Historias de usuario derivadas de las specs, con estimación Fibonacci |
| `docs/sprint-1-propuesto.md` | Propuesta del Sprint 1: objetivo, selección por dependencias y capacidad |
| `docs/trazabilidad-jira.md` | Correspondencia requisito OpenSpec → incidencia Jira (proyecto GST) |
| `docs/experimento-jira-mcp.md` | Registro del experimento OpenSpec → Claude → MCP → Jira |

## Verificación rápida

Con OpenSpec instalado, desde la raíz del repositorio:

```bash
openspec validate gestion-tickets-soporte --strict
openspec status --change gestion-tickets-soporte
```
