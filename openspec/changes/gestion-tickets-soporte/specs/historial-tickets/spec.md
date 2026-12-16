# Spec Delta: historial-tickets

## Purpose

Permite consultar la evolución completa de cada ticket y buscar tickets anteriores. Además, garantiza la trazabilidad mediante una bitácora de auditoría inalterable de todas las acciones realizadas en el sistema.

## ADDED Requirements

### Requirement: RF-05 Consulta del historial de un ticket
El sistema SHALL mostrar para cada ticket su historial cronológico: creación, cambios de estado, prioridad y técnico, comentarios y adjuntos. Cada evento indica la fecha y hora, el usuario que lo realizó, el valor anterior y el valor nuevo.

#### Scenario: Historial completo
- **WHEN** un usuario autorizado abre el detalle de un ticket que fue creado, asignado, priorizado y resuelto
- **THEN** el historial muestra los cuatro eventos en orden cronológico, cada uno con fecha y hora, autor, valor anterior y valor nuevo

#### Scenario: Solicitante consulta sus tickets
- **WHEN** un solicitante abre la lista "Mis tickets"
- **THEN** ve todos los tickets que registró, abiertos y cerrados, con su estado actual, y no ve tickets de otros solicitantes

### Requirement: Búsqueda y filtrado de tickets
El sistema SHALL permitir que técnicos y coordinador busquen tickets por identificador o texto en título y descripción, y que los filtren por estado, prioridad, categoría, técnico, solicitante y rango de fechas. Los resultados se paginan de 25 en 25.

#### Scenario: Búsqueda por identificador
- **WHEN** un técnico busca "TS-2026-00012"
- **THEN** el sistema muestra únicamente ese ticket

#### Scenario: Filtro combinado
- **WHEN** el coordinador filtra por estado "En progreso", prioridad "Alta" y el mes de marzo de 2026
- **THEN** el sistema muestra solo los tickets que cumplen las tres condiciones

#### Scenario: Tiempo de respuesta de la búsqueda
- **WHEN** se ejecuta una búsqueda sobre una base de hasta 50 000 tickets
- **THEN** el sistema devuelve la primera página de resultados en menos de 2 segundos

### Requirement: Bitácora de auditoría inalterable
El sistema SHALL registrar en una bitácora de auditoría toda acción que cree o modifique datos, y todo inicio de sesión exitoso o fallido. Para cada registro guarda el usuario, la fecha y hora en UTC, la acción, la entidad afectada, los valores anterior y nuevo, y la dirección IP de origen. Ningún usuario, ni siquiera el administrador, puede editar ni borrar esos registros desde la aplicación.

#### Scenario: Registro de una acción
- **WHEN** un técnico cambia la prioridad de un ticket
- **THEN** la bitácora contiene un registro con el técnico, la fecha y hora en UTC, la acción "cambio de prioridad", el ticket, el valor anterior, el valor nuevo y la IP de origen

#### Scenario: Intento de alterar la bitácora
- **WHEN** un administrador intenta editar o eliminar un registro de auditoría
- **THEN** el sistema no ofrece esa operación y cualquier intento directo es rechazado y queda registrado

#### Scenario: Consulta de auditoría
- **WHEN** el administrador consulta la bitácora filtrando por usuario y rango de fechas
- **THEN** el sistema muestra los registros que coinciden y permite exportarlos a CSV

### Requirement: Conservación de tickets e historial
El sistema SHALL conservar los tickets, su historial y la bitácora de auditoría durante al menos 5 años, y no permitirá eliminar tickets desde la aplicación.

#### Scenario: Ticket antiguo disponible
- **WHEN** se consulta un ticket cerrado hace 4 años
- **THEN** el sistema muestra el ticket con su historial completo
