# Spec Delta: priorizacion-tickets

## Purpose

Clasifica cada ticket según su urgencia e impacto y le asocia tiempos objetivo de respuesta y resolución, para que el equipo de soporte atienda primero lo más crítico.

## ADDED Requirements

### Requirement: RF-02 Asignación de prioridad
El sistema SHALL permitir que el coordinador de soporte o un técnico asigne o cambie la prioridad de un ticket entre Crítica, Alta, Media y Baja. Todo ticket nuevo recibe la prioridad Media por defecto. Los solicitantes no pueden modificar la prioridad.

#### Scenario: Prioridad por defecto
- **WHEN** se registra un ticket nuevo
- **THEN** el sistema le asigna la prioridad "Media"

#### Scenario: Cambio de prioridad por el coordinador
- **WHEN** el coordinador de soporte cambia la prioridad de un ticket de "Media" a "Crítica"
- **THEN** el ticket queda con prioridad "Crítica"
- **AND** sus tiempos objetivo se recalculan según la nueva prioridad

#### Scenario: Solicitante intenta cambiar la prioridad
- **WHEN** un usuario con rol Solicitante intenta modificar la prioridad de un ticket
- **THEN** el sistema rechaza la operación y la prioridad no cambia

#### Scenario: Cambio de prioridad a Crítica exige justificación
- **WHEN** un técnico o el coordinador cambia la prioridad a "Crítica" sin escribir una justificación
- **THEN** el sistema rechaza el cambio e indica que la justificación es obligatoria

### Requirement: Tiempos objetivo por prioridad
El sistema SHALL calcular para cada ticket una fecha límite de primera respuesta y otra de resolución según su prioridad. Los objetivos son: Crítica 1 h y 4 h; Alta 4 h y 1 día hábil; Media 1 día hábil y 3 días hábiles; Baja 2 días hábiles y 5 días hábiles. Se cuentan en horario hábil (lunes a viernes, 08:00 a 18:00).

#### Scenario: Cálculo de fechas límite
- **WHEN** un ticket con prioridad "Alta" se registra un lunes a las 10:00
- **THEN** su fecha límite de primera respuesta es ese lunes a las 14:00
- **AND** su fecha límite de resolución es el martes a las 10:00

#### Scenario: Ticket próximo a vencer
- **WHEN** a un ticket abierto le queda el 20 % o menos del tiempo objetivo de resolución
- **THEN** el sistema lo marca visualmente como "Por vencer" en las bandejas de trabajo

#### Scenario: Ticket vencido
- **WHEN** un ticket supera su fecha límite de resolución sin estar en estado "Resuelto" o "Cerrado"
- **THEN** el sistema lo marca como "Vencido" y notifica al coordinador de soporte por correo

### Requirement: Ordenamiento por prioridad
El sistema SHALL presentar las bandejas de trabajo de técnicos y coordinador ordenadas por prioridad, de Crítica a Baja, y dentro de cada prioridad por la fecha límite de resolución más próxima.

#### Scenario: Orden de la bandeja
- **WHEN** un técnico abre su bandeja con tickets de prioridad Baja, Crítica y Media
- **THEN** los tickets aparecen en el orden Crítica, Media, Baja
