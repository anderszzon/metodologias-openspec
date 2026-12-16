# Diseño: Sistema web de gestión de tickets de soporte

## Context

- Proyecto nuevo (greenfield): no hay código, sistema ni especificaciones previas. La motivación está en `proposal.md` (sección *Why*).
- La escala es pequeña y estable: 80 empleados, del orden de 5 a 10 técnicos y algunos miles de tickets al año. El límite de capacidad especificado es de 50 000 tickets y 80 usuarios concurrentes (`disponibilidad-servicio`, `historial-tickets`).
- Supuesto declarado en la propuesta: existe un directorio corporativo con soporte de OpenID Connect (por ejemplo, Microsoft Entra ID) y un servidor de correo saliente (SMTP).
- Equipo de desarrollo reducido. Se valora la simplicidad operativa sobre la escalabilidad horizontal.
- Los requerimientos funcionales y no funcionales verificables están en `specs/`. Este documento solo explica *cómo* se cumplirán.

## Goals / Non-Goals

**Goals:**

- Definir una arquitectura que una sola persona de operaciones pueda mantener y que cumpla el 99,5 % de disponibilidad en horario hábil.
- Hacer cumplir las reglas de negocio (transiciones de estado, permisos por rol, tiempos objetivo) en el servidor, en un único lugar del código.
- Garantizar una trazabilidad inalterable sin depender de la buena fe del administrador.
- Delegar la gestión de identidades y del segundo factor en el directorio corporativo.

**Non-Goals:**

- Alta disponibilidad activa-activa, multirregión o escalado automático: no lo justifican ni el volumen ni el objetivo del 99,5 %.
- API pública para terceros o integraciones con herramientas de monitoreo de infraestructura.
- Motor de reglas configurable por el usuario para tiempos objetivo o flujos de estados. Los valores quedan parametrizados en configuración, no editables desde la interfaz.
- Inteligencia artificial para clasificar o priorizar automáticamente.

## Decisions

### D1. Desarrollar a medida en lugar de adoptar una herramienta existente

**Decisión:** construir una aplicación propia, acotada a las capacidades especificadas.

**Alternativas consideradas:**
- *Herramienta open source (GLPI, osTicket, Zammad):* sin costo de licencia y funcionalidad amplia. Exige adaptar el proceso a la herramienta, personalizar con un esfuerzo similar el flujo de estados y la confirmación del solicitante, y asumir una superficie de mantenimiento mayor de la necesaria.
- *SaaS comercial (Jira Service Management, Freshservice, Zendesk):* despliegue inmediato y alta disponibilidad incluida. El costo recurrente por agente y los datos alojados fuera de la empresa pueden ser aceptables, pero impiden demostrar el ciclo SDD de punta a punta, que es el objetivo académico.

**Justificación:** dentro del contexto académico, el objetivo es demostrar la trazabilidad completa de necesidad → especificación → diseño → tareas. En un caso real, esta decisión debería reevaluarse con un análisis de costo total. Se deja registrado como riesgo (R1).

### D2. Monolito modular con interfaz renderizada en servidor

**Decisión:** una sola aplicación web desplegable, organizada en módulos internos que se corresponden con las capacidades especificadas (registro, priorización, asignación, ciclo de vida, historial y auditoría, indicadores, seguridad). Las páginas se generan en el servidor, con interactividad ligera en el navegador.

**Alternativas consideradas:**
- *Microservicios:* separación por capacidad y despliegue independiente. Para 80 usuarios agrega red, observabilidad distribuida y consistencia eventual sin beneficio real.
- *SPA (React o Angular) más API REST:* mejor experiencia interactiva, pero duplica la validación, aumenta la superficie de seguridad (tokens en el navegador, CORS) y requiere dos artefactos de despliegue.

**Justificación:** es la opción de menor complejidad que cumple los requisitos. La organización por módulos permite extraer servicios más adelante si cambia la escala.

### D3. Pila tecnológica: Python con Django y PostgreSQL

**Decisión:** Django como framework web y PostgreSQL como base de datos relacional.

**Alternativas consideradas:**
- *ASP.NET Core con SQL Server:* integración natural con Entra ID, pero con costo de licencias de base de datos y una curva de aprendizaje mayor para el equipo supuesto.
- *Node.js (NestJS) con PostgreSQL:* ecosistema amplio, pero autenticación, panel de administración, migraciones y protección contra CSRF y XSS requieren ensamblar más librerías.
- *Base de datos NoSQL (MongoDB):* el dominio es relacional (tickets, usuarios, asignaciones, historial) y requiere transacciones e integridad referencial.

**Justificación:** Django trae ORM, migraciones, protección contra CSRF y XSS, y escapado de plantillas por defecto (RNF-SEG-04), además de un panel de administración útil para gestionar roles. PostgreSQL ofrece transacciones, secuencias para identificadores sin colisión, búsqueda de texto completo (búsqueda en `historial-tickets`) y vistas materializadas para indicadores.

### D4. Autenticación delegada mediante OpenID Connect

**Decisión:** el inicio de sesión se delega en el directorio corporativo por OIDC. El segundo factor para los roles privilegiados se exige mediante una política de acceso condicional del proveedor de identidad. Los roles de la aplicación se gestionan en el propio sistema y se asocian al identificador del usuario del directorio.

**Alternativas consideradas:**
- *Usuarios y contraseñas propios:* obliga a almacenar credenciales y a implementar el segundo factor, la recuperación de contraseñas y la baja de usuarios. Duplica la gestión de identidades.
- *LDAP directo:* la aplicación recibiría las contraseñas y no sería compatible con un segundo factor moderno.

**Justificación:** cumple RNF-SEG-01 (las bajas en el directorio impiden el acceso de inmediato) sin manejar contraseñas. El bloqueo por intentos fallidos (RNF-SEG-03) lo aplica principalmente el proveedor de identidad. La aplicación registra en auditoría los eventos de inicio de sesión que recibe.

### D5. Ciclo de vida como máquina de estados explícita

**Decisión:** las transiciones permitidas (`ciclo-vida-tickets`) se definen en una tabla declarativa del módulo de ciclo de vida. Toda modificación de estado pasa por un único servicio de dominio que valida la transición, el rol, el responsable y los datos obligatorios, y emite el evento de historial y auditoría en la misma transacción.

**Alternativas consideradas:**
- *Validaciones dispersas en vistas o formularios:* es fácil que una ruta se salte la regla.
- *Motor de flujos de trabajo (BPMN):* sobredimensionado para siete estados fijos.

### D6. Historial y auditoría en almacenamiento de solo inserción con encadenamiento de hashes

**Decisión:** dos estructuras separadas.
- *Historial de ticket:* eventos de negocio visibles para los usuarios (RF-05).
- *Bitácora de auditoría:* todas las acciones, incluidos los inicios de sesión y los accesos denegados.

La bitácora se guarda en una tabla sobre la que el usuario de base de datos de la aplicación solo tiene permiso `INSERT` y `SELECT` (sin `UPDATE` ni `DELETE`). Cada registro guarda el hash del registro anterior, de modo que cualquier alteración hecha fuera de la aplicación sea detectable. Un proceso diario verifica la cadena.

**Alternativas consideradas:**
- *Auditoría con disparadores (triggers) genéricos de base de datos:* capturan cambios de filas, pero no la IP, el usuario de la aplicación ni los accesos denegados.
- *Servicio externo de registros (SIEM):* recomendable a futuro. Hoy agrega una dependencia y un costo no justificados para el alcance.
- *Event sourcing completo:* reconstruir el estado a partir de eventos agrega complejidad sin un requerimiento que lo pida.

### D7. Cálculo de tiempos objetivo con calendario hábil

**Decisión:** las fechas límite se calculan al crear el ticket y al cambiar su prioridad, sobre un calendario hábil configurable (lunes a viernes de 08:00 a 18:00; 1 día hábil equivale a 10 horas hábiles; incluye una tabla de feriados). Se guardan como fechas absolutas en el ticket. Un proceso periódico, cada 5 minutos, marca los tickets "Por vencer" y "Vencido" y genera las notificaciones.

**Alternativas consideradas:**
- *Calcular el vencimiento al vuelo en cada consulta:* impide indexar, ordenar y filtrar eficientemente (ordenamiento por fecha límite en `priorizacion-tickets`).
- *Horas corridas (24x7):* no refleja el horario real del área de soporte y penalizaría injustamente los indicadores.

### D8. Notificaciones y tareas programadas asíncronas

**Decisión:** el correo se envía mediante una cola de tareas en segundo plano con reintentos exponenciales durante 24 horas. La misma infraestructura ejecuta las tareas programadas: vencimientos, cierre automático a los 3 días hábiles, refresco de indicadores y verificación de la cadena de auditoría.

**Alternativas consideradas:**
- *Envío síncrono durante la petición:* si el servidor de correo falla, el registro fallaría o se volvería lento, lo que contradice el escenario de falla temporal en `registro-tickets`.
- *Cron del sistema operativo:* más simple, pero sin reintentos ni visibilidad de errores.

### D9. Indicadores mediante vistas materializadas

**Decisión:** los indicadores de RF-06 se calculan con vistas materializadas de PostgreSQL que se refrescan cada 10 minutos, dentro del límite de 15 minutos especificado. La exportación a CSV se genera desde esas mismas vistas.

**Alternativas consideradas:**
- *Herramienta de inteligencia de negocios externa (Power BI, Metabase):* más potente para análisis libres, pero agrega licencias, otro control de acceso y un segundo lugar donde definir las métricas.
- *Cálculo en tiempo real en cada consulta:* aceptable con el volumen actual, pero degradaría el rendimiento a medida que crece el histórico.

### D10. Despliegue en contenedores con base de datos gestionada

**Decisión:** la aplicación y el procesador de tareas se ejecutan como contenedores en un servidor (en la nube o en las instalaciones), detrás de un proxy inverso con HTTPS obligatorio y HSTS. La base de datos es un servicio PostgreSQL gestionado, con cifrado en reposo y respaldos diarios replicados en otra ubicación. Los adjuntos van a un almacenamiento de objetos cifrado. Un servicio externo de monitoreo verifica el estado cada minuto.

**Alternativas consideradas:**
- *Servidor único sin contenedores:* actualizaciones y reversiones más frágiles.
- *Kubernetes:* excesivo para una sola aplicación con carga baja.

**Justificación:** con un tiempo de recuperación de 4 horas, un servidor de aplicación reconstruible a partir de la imagen del contenedor y una base de datos gestionada cumplen RNF-DIS-01 y RNF-DIS-03 al menor costo.

## Risks / Trade-offs

- **R1** [Desarrollar a medida cuesta más que adoptar una herramienta existente] → Mantener el alcance estrictamente acotado a las especificaciones. Revisar la decisión D1 con un análisis de costo total antes de una implantación real.
- **R2** [Resistencia de los empleados a abandonar el correo] → Plan de transición con comunicación previa y respuesta automática en el buzón de soporte que redirija al sistema. Formulario de registro breve, con solo 3 campos obligatorios.
- **R3** [Un servidor de aplicación único es un punto único de falla] → Imagen de contenedor reproducible y procedimiento documentado de reconstrucción. Probar la restauración cada trimestre (RNF-DIS-03).
- **R4** [Dependencia del proveedor de identidad: si cae, nadie inicia sesión] → Se acepta, porque el resto de servicios corporativos dependen del mismo proveedor. Se documenta una cuenta de emergencia del administrador, custodiada y auditada.
- **R5** [Los técnicos podrían no actualizar estados, lo que distorsiona los indicadores] → Marcas "Por vencer" y "Vencido" visibles. Cierre automático y confirmación del solicitante. El coordinador revisa semanalmente los tickets vencidos.
- **R6** [El crecimiento de la bitácora de auditoría a 5 años] → Particionar la tabla por año. Con el volumen estimado, se calcula menos de 5 GB en 5 años.
- **R7** [Los adjuntos pueden contener malware] → Lista blanca de tipos, límite de tamaño, descarga con `Content-Disposition: attachment` y análisis antivirus al subir.

## Migration Plan

1. **Preparación:** cargar usuarios desde el directorio corporativo, asignar roles a técnicos, coordinador y administrador, y configurar el calendario hábil y los feriados.
2. **Piloto (2 semanas):** un área de unos 15 empleados usa el sistema mientras el resto sigue con el correo. Se ajustan categorías y textos.
3. **Despliegue general:** comunicación a los 80 empleados. El buzón de soporte responde automáticamente con el enlace al sistema. Los técnicos registran en el sistema cualquier solicitud que aún llegue por correo.
4. **Solicitudes pendientes:** las solicitudes abiertas en el correo al momento del corte se registran manualmente como tickets. No se migra el histórico de correos.
5. **Reversión:** si una falla bloqueante impide operar durante más de 4 horas hábiles, se reactiva temporalmente el buzón de soporte como canal y se registran después los tickets en el sistema. Los datos del sistema no se pierden con la reversión.

## Open Questions

- Lista definitiva de feriados nacionales y locales que se cargará en el calendario hábil.
- Proveedor de nube o servidor propio para el despliegue. No altera la arquitectura, solo la configuración de la infraestructura.
- Herramienta concreta de antivirus para los adjuntos.
