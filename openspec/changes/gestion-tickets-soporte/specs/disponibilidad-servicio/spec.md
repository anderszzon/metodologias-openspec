# Spec Delta: disponibilidad-servicio

## Purpose

Garantiza que el sistema de tickets esté disponible cuando los empleados lo necesitan y que la información pueda recuperarse ante fallos. Es la condición para que el sistema sustituya al correo como canal oficial de soporte.

## ADDED Requirements

### Requirement: RNF-DIS-01 Disponibilidad del servicio
El sistema SHALL tener una disponibilidad mensual de al menos el 99,5 % en horario hábil (lunes a viernes, 08:00 a 18:00). Las ventanas de mantenimiento programado SHALL realizarse fuera de ese horario y anunciarse con 48 horas de antelación.

#### Scenario: Medición mensual
- **WHEN** al cierre de un mes se calcula la disponibilidad a partir de las verificaciones automáticas realizadas cada minuto en horario hábil
- **THEN** el porcentaje de verificaciones exitosas es igual o superior al 99,5 %

#### Scenario: Mantenimiento programado
- **WHEN** se planifica una ventana de mantenimiento
- **THEN** se ejecuta fuera del horario hábil y los usuarios reciben un aviso en la aplicación al menos 48 horas antes

### Requirement: RNF-DIS-02 Monitoreo y alertas
El sistema SHALL verificar su estado cada minuto y SHALL alertar al administrador por correo y mensaje cuando el servicio no responda durante 3 verificaciones consecutivas.

#### Scenario: Caída detectada
- **WHEN** el sistema no responde durante 3 verificaciones consecutivas
- **THEN** el administrador recibe una alerta en un plazo máximo de 5 minutos desde el inicio de la caída

### Requirement: RNF-DIS-03 Respaldos y recuperación
El sistema SHALL realizar un respaldo completo diario de la base de datos y los adjuntos, conservarlo 30 días en una ubicación distinta del servidor principal y SHALL poder restaurarse con una pérdida máxima de datos de 24 horas (RPO) y en un tiempo máximo de 4 horas hábiles (RTO).

#### Scenario: Respaldo diario
- **WHEN** finaliza cada día
- **THEN** existe un respaldo completo de ese día verificado como íntegro y almacenado fuera del servidor principal

#### Scenario: Prueba de restauración
- **WHEN** se ejecuta la prueba trimestral de restauración a partir del último respaldo
- **THEN** el sistema queda operativo con los datos del respaldo en un máximo de 4 horas

### Requirement: RNF-DIS-04 Capacidad y rendimiento
El sistema SHALL soportar 80 usuarios concurrentes manteniendo un tiempo de respuesta inferior a 2 segundos en el percentil 95 de las operaciones de consulta y registro.

#### Scenario: Prueba de carga
- **WHEN** se ejecuta una prueba de carga con 80 usuarios concurrentes registrando y consultando tickets durante 30 minutos
- **THEN** el percentil 95 del tiempo de respuesta es inferior a 2 segundos y no se producen errores del servidor
