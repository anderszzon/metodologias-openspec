# Spec Delta: asignacion-tecnicos

## Purpose

Define quién es responsable de atender cada ticket. El coordinador asigna y reasigna técnicos según la carga de trabajo, de modo que ninguna solicitud queda sin dueño.

## ADDED Requirements

### Requirement: RF-03 Asignación de técnico responsable
El sistema SHALL permitir que el coordinador de soporte asigne cada ticket a un único técnico activo con rol Técnico. Al asignarlo, el ticket pasa al estado "Asignado" si estaba en "Nuevo".

#### Scenario: Asignación exitosa
- **WHEN** el coordinador asigna el ticket TS-2026-00012, en estado "Nuevo", al técnico Ana Pérez
- **THEN** Ana Pérez queda como técnico responsable del ticket
- **AND** el ticket pasa al estado "Asignado"

#### Scenario: Asignación a un usuario no técnico
- **WHEN** el coordinador intenta asignar un ticket a un usuario sin rol Técnico o inactivo
- **THEN** el sistema rechaza la asignación y el ticket conserva su responsable anterior

#### Scenario: Usuario sin permiso intenta asignar
- **WHEN** un usuario con rol Solicitante intenta asignar un ticket
- **THEN** el sistema rechaza la operación

### Requirement: Reasignación de tickets
El sistema SHALL permitir que el coordinador reasigne un ticket no cerrado a otro técnico. Debe registrar un motivo obligatorio, y el técnico anterior pierde la responsabilidad sobre el ticket.

#### Scenario: Reasignación con motivo
- **WHEN** el coordinador reasigna un ticket "En progreso" de Ana Pérez a Luis Gómez con el motivo "Vacaciones"
- **THEN** Luis Gómez queda como responsable y el ticket mantiene su estado
- **AND** el historial registra el técnico anterior, el nuevo técnico y el motivo

#### Scenario: Reasignación sin motivo
- **WHEN** el coordinador intenta reasignar un ticket sin indicar el motivo
- **THEN** el sistema rechaza la reasignación

### Requirement: Visibilidad de la carga de trabajo
El sistema SHALL mostrar al coordinador, durante la asignación, la cantidad de tickets abiertos de cada técnico desglosada por prioridad.

#### Scenario: Consulta de carga al asignar
- **WHEN** el coordinador abre el selector de técnico para asignar un ticket
- **THEN** cada técnico activo aparece con su número de tickets abiertos por prioridad

### Requirement: Notificación de asignación al técnico
El sistema SHALL notificar por correo y dentro de la aplicación al técnico que recibe un ticket asignado o reasignado, como máximo 5 minutos después de la asignación.

#### Scenario: Técnico notificado
- **WHEN** se asigna un ticket a Luis Gómez
- **THEN** Luis Gómez recibe una notificación con el identificador, el título y la prioridad del ticket en un plazo máximo de 5 minutos
