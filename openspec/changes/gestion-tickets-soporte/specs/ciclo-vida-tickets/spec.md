# Spec Delta: ciclo-vida-tickets

## Purpose

Establece los estados por los que pasa un ticket y las transiciones permitidas entre ellos, para que el avance de cada solicitud sea controlado, coherente y visible para el solicitante.

## ADDED Requirements

### Requirement: RF-04 Actualización de estados con transiciones controladas
El sistema SHALL gestionar los estados Nuevo, Asignado, En progreso, En espera, Resuelto, Cerrado y Reabierto, y SHALL rechazar cualquier transición no permitida. Permitidas: Nuevo→Asignado; Asignado→En progreso; En progreso→En espera; En espera→En progreso; En progreso→Resuelto; Resuelto→Cerrado; Resuelto→Reabierto; Reabierto→En progreso.

#### Scenario: Transición permitida
- **WHEN** el técnico responsable cambia un ticket de "Asignado" a "En progreso"
- **THEN** el ticket queda en estado "En progreso" con la fecha y hora del cambio

#### Scenario: Transición no permitida
- **WHEN** un técnico intenta cambiar un ticket de "Nuevo" directamente a "Resuelto"
- **THEN** el sistema rechaza el cambio, informa las transiciones válidas y el estado no varía

#### Scenario: Solo el responsable actualiza el estado
- **WHEN** un técnico que no es el responsable del ticket intenta cambiar su estado
- **THEN** el sistema rechaza el cambio, salvo que el usuario sea el coordinador de soporte

### Requirement: Datos obligatorios en cambios de estado
El sistema SHALL exigir un comentario al pasar a "En espera", que indique qué se espera; y una descripción de la solución al pasar a "Resuelto".

#### Scenario: Resolución sin descripción
- **WHEN** el técnico intenta pasar un ticket a "Resuelto" sin descripción de la solución
- **THEN** el sistema rechaza el cambio e indica que la descripción es obligatoria

#### Scenario: Pausa con motivo
- **WHEN** el técnico pasa un ticket a "En espera" con el comentario "Esperando repuesto de disco"
- **THEN** el ticket queda "En espera" y el comentario es visible para el solicitante

### Requirement: Confirmación del solicitante y cierre automático
El sistema SHALL permitir que el solicitante confirme la solución (pasa a "Cerrado") o la rechace con un motivo (pasa a "Reabierto"). Un ticket "Resuelto" sin respuesta del solicitante durante 3 días hábiles SHALL cerrarse automáticamente.

#### Scenario: Solicitante confirma la solución
- **WHEN** el solicitante confirma la solución de un ticket "Resuelto"
- **THEN** el ticket pasa a "Cerrado" y no admite más cambios de estado

#### Scenario: Solicitante reabre el ticket
- **WHEN** el solicitante rechaza la solución indicando el motivo "El problema persiste"
- **THEN** el ticket pasa a "Reabierto" y se notifica al técnico responsable

#### Scenario: Cierre automático
- **WHEN** transcurren 3 días hábiles desde que el ticket pasó a "Resuelto" sin respuesta del solicitante
- **THEN** el sistema cambia el ticket a "Cerrado" y registra que el cierre fue automático

### Requirement: Notificación de cambios de estado al solicitante
El sistema SHALL notificar al solicitante por correo cada cambio de estado de su ticket, como máximo 5 minutos después del cambio.

#### Scenario: Solicitante informado
- **WHEN** un ticket del solicitante pasa a "Resuelto"
- **THEN** el solicitante recibe un correo con el nuevo estado, la descripción de la solución y el enlace para confirmarla o rechazarla
