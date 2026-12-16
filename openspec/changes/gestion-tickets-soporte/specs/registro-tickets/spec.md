# Spec Delta: registro-tickets

## Purpose

Permite que cualquier empleado de TecnoSoporte registre una solicitud de soporte informático como ticket, con datos completos y un identificador único. Ninguna solicitud se pierde ni queda fuera del sistema.

## ADDED Requirements

### Requirement: RF-01 Registro de solicitudes de soporte
El sistema SHALL permitir que todo empleado autenticado registre una solicitud de soporte. Los datos obligatorios son título (5 a 120 caracteres), descripción (10 a 4000 caracteres) y categoría (Hardware, Software, Red, Accesos u Otro). Opcionalmente se pueden adjuntar hasta 3 archivos de 5 MB como máximo cada uno.

#### Scenario: Registro exitoso con datos válidos
- **WHEN** un empleado autenticado envía el formulario con título, descripción y categoría válidos
- **THEN** el sistema crea el ticket en estado "Nuevo" con el empleado como solicitante y la fecha y hora de creación
- **AND** muestra al empleado el identificador del ticket en menos de 3 segundos

#### Scenario: Rechazo por datos obligatorios faltantes
- **WHEN** un empleado envía el formulario sin título, sin descripción o sin categoría
- **THEN** el sistema no crea el ticket
- **AND** indica junto a cada campo cuál falta o es inválido, sin perder los datos ya ingresados

#### Scenario: Rechazo de adjunto no permitido
- **WHEN** un empleado adjunta un archivo de más de 5 MB, más de 3 archivos o un tipo distinto de PDF, PNG, JPG, TXT, LOG o DOCX
- **THEN** el sistema rechaza el adjunto con un mensaje que indica el motivo
- **AND** no crea el ticket hasta que los adjuntos cumplan las restricciones

### Requirement: Identificador único de ticket
El sistema SHALL asignar a cada ticket un identificador único, legible e inmutable con formato `TS-AAAA-NNNNN`, donde AAAA es el año de creación y NNNNN un correlativo anual.

#### Scenario: Identificadores sin duplicados ante registros simultáneos
- **WHEN** dos o más empleados registran tickets en el mismo instante
- **THEN** cada ticket recibe un identificador distinto con el formato `TS-AAAA-NNNNN`

#### Scenario: El identificador no cambia
- **WHEN** un ticket cambia de estado, prioridad o técnico asignado
- **THEN** su identificador permanece igual al asignado en su creación

### Requirement: Acuse de recibo al solicitante
El sistema SHALL enviar al solicitante una notificación por correo electrónico con el identificador, el título y el enlace al ticket como máximo 5 minutos después de registrarlo.

#### Scenario: Envío del acuse
- **WHEN** se registra un ticket correctamente
- **THEN** el solicitante recibe un correo con el identificador, el título y el enlace al ticket en un plazo máximo de 5 minutos

#### Scenario: Falla temporal del servicio de correo
- **WHEN** el servicio de correo no está disponible en el momento del registro
- **THEN** el ticket se registra igualmente
- **AND** el sistema reintenta el envío del acuse al menos durante 24 horas
