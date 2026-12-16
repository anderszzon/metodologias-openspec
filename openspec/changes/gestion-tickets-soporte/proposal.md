# Propuesta: Sistema web de gestión de tickets de soporte

## Why

TecnoSoporte (80 empleados) gestiona hoy sus solicitudes de soporte informático por correo y mensajería. Por eso se pierden solicitudes, no hay priorización ni seguimiento y no existen indicadores para gestionar el servicio. Un sistema web de tickets pone un único punto de entrada con reglas explícitas. Así cada solicitud queda registrada, priorizada, asignada, trazable y medible, y el área de soporte puede comprometer tiempos de respuesta.

## What Changes

- Nuevo sistema web interno de gestión de tickets que reemplaza al correo y la mensajería como canal oficial de soporte.
- **RF-01** Registro de solicitudes con datos obligatorios, identificador único y acuse al solicitante.
- **RF-02** Asignación de prioridad (Crítica, Alta, Media, Baja) con tiempos objetivo de respuesta y resolución por prioridad.
- **RF-03** Asignación y reasignación de técnicos responsables por parte del coordinador de soporte.
- **RF-04** Actualización de estados mediante un ciclo de vida controlado (Nuevo → Asignado → En progreso → En espera → Resuelto → Cerrado; también Reabierto).
- **RF-05** Consulta del historial completo de cada ticket y búsqueda de tickets con filtros.
- **RF-06** Panel de indicadores operativos: volumen, tiempos, cumplimiento de objetivos y carga por técnico.
- Requisitos no funcionales de **seguridad** (autenticación, control de acceso por roles, protección de datos), **trazabilidad** (bitácora de auditoría inalterable) y **disponibilidad** (objetivo de servicio, respaldos y recuperación).

## Capabilities

### New Capabilities

- `registro-tickets`: alta de solicitudes de soporte, validación de datos obligatorios, identificador único y acuse de recibo (RF-01).
- `priorizacion-tickets`: clasificación por prioridad y tiempos objetivo de atención asociados (RF-02).
- `asignacion-tecnicos`: asignación y reasignación de técnicos responsables (RF-03).
- `ciclo-vida-tickets`: estados del ticket, transiciones permitidas y notificación de cambios (RF-04).
- `historial-tickets`: historial cronológico por ticket, búsqueda y bitácora de auditoría para la trazabilidad (RF-05 y RNF de trazabilidad).
- `indicadores-soporte`: panel de métricas operativas del servicio de soporte (RF-06).
- `seguridad-acceso`: autenticación, autorización por roles y protección de la información (RNF de seguridad).
- `disponibilidad-servicio`: objetivo de disponibilidad, monitoreo, respaldos y recuperación ante fallos (RNF de disponibilidad).

### Modified Capabilities

Ninguna. Es un sistema nuevo y no hay especificaciones previas en `openspec/specs/`.

## Impact

- **Usuarios**: los 80 empleados actúan como solicitantes. Hay además técnicos de soporte, un coordinador de soporte y un administrador del sistema.
- **Procesos**: el correo y la mensajería dejan de ser canales válidos para solicitar soporte. Hace falta un plan de comunicación y transición.
- **Sistemas**: nueva aplicación web, base de datos relacional, servicio de correo saliente para notificaciones e integración con el directorio corporativo para la autenticación.
- **Alcance excluido**: aplicación móvil nativa, inventario de activos (CMDB), base de conocimiento, chat en vivo y portal para clientes externos.
- **Supuestos**: la empresa dispone de un directorio corporativo de usuarios (por ejemplo, Microsoft Entra ID o LDAP) y de un servidor de correo saliente.
