# Spec Delta: seguridad-acceso

## Purpose

Garantiza que solo empleados autenticados accedan al sistema y que cada uno pueda ver y hacer únicamente lo que su rol permite. También protege la confidencialidad e integridad de la información de los tickets.

## ADDED Requirements

### Requirement: RNF-SEG-01 Autenticación corporativa
El sistema SHALL exigir autenticación con las credenciales del directorio corporativo para cualquier funcionalidad. Las cuentas con rol Técnico, Coordinador o Administrador además SHALL usar un segundo factor de autenticación.

#### Scenario: Acceso sin sesión
- **WHEN** un usuario sin sesión iniciada intenta abrir cualquier página del sistema
- **THEN** el sistema lo redirige al inicio de sesión corporativo y no muestra ningún dato de tickets

#### Scenario: Segundo factor para roles privilegiados
- **WHEN** un usuario con rol Técnico inicia sesión con usuario y contraseña correctos
- **THEN** el sistema le exige el segundo factor antes de conceder el acceso

#### Scenario: Usuario dado de baja
- **WHEN** un empleado es desactivado en el directorio corporativo
- **THEN** no puede iniciar sesión en el sistema desde ese momento

### Requirement: RNF-SEG-02 Control de acceso basado en roles
El sistema SHALL aplicar en el servidor los permisos de los roles Solicitante, Técnico, Coordinador y Administrador. El Solicitante solo accede a sus propios tickets. El Técnico accede a todos los tickets pero solo modifica los que tiene asignados. El Coordinador gestiona todos los tickets y los indicadores. El Administrador gestiona usuarios, roles y la auditoría.

#### Scenario: Solicitante intenta ver un ticket ajeno
- **WHEN** un solicitante accede directamente a la dirección de un ticket de otro empleado
- **THEN** el sistema responde con acceso denegado y registra el intento en la bitácora de auditoría

#### Scenario: Cambio de rol
- **WHEN** el administrador asigna el rol Técnico a un empleado
- **THEN** el empleado obtiene los permisos de Técnico como máximo 5 minutos después del cambio, y el cambio queda en la bitácora de auditoría

### Requirement: RNF-SEG-03 Gestión de sesiones
El sistema SHALL cerrar automáticamente toda sesión inactiva durante 30 minutos y SHALL bloquear temporalmente durante 15 minutos el acceso de una cuenta tras 5 intentos fallidos consecutivos de inicio de sesión.

#### Scenario: Sesión inactiva
- **WHEN** un usuario no realiza ninguna acción durante 30 minutos
- **THEN** su sesión expira y la siguiente acción le solicita volver a autenticarse

#### Scenario: Intentos fallidos
- **WHEN** se producen 5 intentos fallidos consecutivos de inicio de sesión para la misma cuenta
- **THEN** la cuenta queda bloqueada en el sistema durante 15 minutos y el evento queda en la bitácora de auditoría

### Requirement: RNF-SEG-04 Protección de la información
El sistema SHALL cifrar toda comunicación con TLS 1.2 o superior, SHALL cifrar en reposo la base de datos, los respaldos y los adjuntos, y SHALL rechazar entradas que contengan código ejecutable inyectado.

#### Scenario: Conexión no cifrada
- **WHEN** un navegador intenta acceder al sistema por HTTP sin cifrar
- **THEN** el sistema redirige a HTTPS y no transmite datos por el canal sin cifrar

#### Scenario: Intento de inyección
- **WHEN** un usuario introduce `<script>alert(1)</script>` en la descripción de un ticket
- **THEN** el texto se almacena y se muestra como texto literal, sin ejecutarse en el navegador de ningún usuario

#### Scenario: Revisión de vulnerabilidades
- **WHEN** se realiza el análisis de seguridad previo a la puesta en producción según OWASP Top 10
- **THEN** no existen hallazgos de severidad alta o crítica abiertos
