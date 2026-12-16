# Spec Delta: indicadores-soporte

## Purpose

Da al coordinador de soporte y a la dirección indicadores objetivos sobre el volumen, la velocidad y el cumplimiento del servicio de soporte, para que tomen decisiones basadas en datos.

## ADDED Requirements

### Requirement: RF-06 Panel de indicadores operativos
El sistema SHALL ofrecer al coordinador y al administrador un panel con estos indicadores para un período seleccionable: tickets creados, cerrados y abiertos; tiempo promedio de primera respuesta y de resolución; porcentaje de cumplimiento de tiempos objetivo por prioridad; distribución por categoría; y tickets abiertos por técnico.

#### Scenario: Consulta del panel por período
- **WHEN** el coordinador selecciona el período del 1 al 31 de marzo de 2026
- **THEN** el panel muestra todos los indicadores calculados solo con los tickets de ese período

#### Scenario: Cálculo del cumplimiento
- **WHEN** en el período hubo 40 tickets de prioridad Alta cerrados, de los cuales 34 se resolvieron dentro de su tiempo objetivo
- **THEN** el panel muestra un cumplimiento del 85 % para la prioridad Alta

#### Scenario: Acceso denegado a otros roles
- **WHEN** un usuario con rol Solicitante o Técnico intenta abrir el panel de indicadores
- **THEN** el sistema deniega el acceso

### Requirement: Actualización de los indicadores
El sistema SHALL reflejar en el panel los cambios de los tickets con un retraso máximo de 15 minutos.

#### Scenario: Indicador actualizado
- **WHEN** se cierra un ticket
- **THEN** el indicador de tickets cerrados lo incluye en un plazo máximo de 15 minutos

### Requirement: Exportación de indicadores
El sistema SHALL permitir exportar los indicadores del período seleccionado y el listado de tickets que los componen en formato CSV.

#### Scenario: Exportación a CSV
- **WHEN** el coordinador pulsa "Exportar" en el panel con un período seleccionado
- **THEN** el sistema descarga un archivo CSV con los indicadores y los tickets del período, con encabezados en español
