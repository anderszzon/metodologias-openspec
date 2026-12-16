# Tareas de implementación: gestion-tickets-soporte

> Cada tarea indica entre paréntesis el requerimiento o la decisión que la origina y, después del guion, cómo se verifica. Las tareas **no** se ejecutan en esta fase.

## 1. Base del proyecto e infraestructura

- [ ] 1.1 Crear el proyecto Django con la estructura de módulos registro, priorizacion, asignacion, ciclo_vida, historial, indicadores y seguridad (D2, D3). Verificar que el servidor arranca y que la comprobación de configuración de Django no reporta errores.
- [ ] 1.2 Configurar PostgreSQL, la cola de tareas en segundo plano y las variables de entorno sin secretos en el repositorio (D3, D8). Verificar que las migraciones iniciales se aplican y que una tarea de prueba se ejecuta en el procesador.
- [ ] 1.3 Crear las imágenes de contenedor de la aplicación y del procesador de tareas, y un archivo de composición para el entorno local (D10). Verificar que el entorno completo se levanta con un solo comando.
- [ ] 1.4 Configurar integración continua con pruebas, análisis estático y análisis de dependencias vulnerables. Verificar que el pipeline se ejecuta en verde sobre el proyecto vacío.

## 2. Seguridad y control de acceso

- [ ] 2.1 Integrar el inicio de sesión por OpenID Connect con el directorio corporativo y bloquear toda ruta sin sesión (RNF-SEG-01, D4). Verificar con pruebas que una ruta sin sesión redirige al inicio de sesión y no devuelve datos.
- [ ] 2.2 Configurar en el proveedor de identidad la política de segundo factor para los grupos Técnico, Coordinador y Administrador (RNF-SEG-01). Verificar manualmente con una cuenta de prueba de cada rol y documentar la evidencia.
- [ ] 2.3 Implementar los roles Solicitante, Técnico, Coordinador y Administrador con verificación de permisos en el servidor (RNF-SEG-02). Verificar con pruebas que un solicitante recibe acceso denegado al pedir un ticket ajeno por su dirección.
- [ ] 2.4 Configurar la expiración de la sesión por inactividad de 30 minutos y verificar el bloqueo tras 5 intentos fallidos (RNF-SEG-03). Verificar con pruebas de expiración y con la política del proveedor de identidad.
- [ ] 2.5 Forzar HTTPS con HSTS y cabeceras de seguridad (CSP, X-Frame-Options), y asegurar el escapado de toda salida (RNF-SEG-04). Verificar con pruebas que `<script>alert(1)</script>` se muestra como texto literal y que una petición HTTP redirige a HTTPS.
- [ ] 2.6 Documentar la matriz de permisos por rol en `docs/seguridad.md`. Verificar que cada fila de la matriz tiene al menos una prueba automatizada asociada.

## 3. Trazabilidad: bitácora de auditoría

- [ ] 3.1 Crear la tabla de auditoría de solo inserción con encadenamiento de hashes y un usuario de base de datos sin permisos `UPDATE` ni `DELETE` sobre ella (Bitácora de auditoría inalterable, D6). Verificar con una prueba que un `UPDATE` directo sobre la tabla es rechazado por la base de datos.
- [ ] 3.2 Implementar el registro automático de acciones de escritura, inicios de sesión y accesos denegados, con usuario, fecha y hora UTC, acción, entidad, valores anterior y nuevo, e IP. Verificar con pruebas que un cambio de prioridad genera el registro con todos los campos.
- [ ] 3.3 Implementar la tarea diaria de verificación de la cadena de hashes con alerta al administrador. Verificar con una prueba que una alteración simulada de un registro es detectada.
- [ ] 3.4 Implementar la consulta de auditoría por usuario y rango de fechas con exportación CSV, solo para el Administrador. Verificar con pruebas de filtro, de exportación y de acceso denegado a otros roles.

## 4. Registro de tickets (RF-01)

- [ ] 4.1 Crear el modelo de ticket con solicitante, título, descripción, categoría, estado, prioridad, técnico, fechas límite y marcas de tiempo. Verificar que la migración se aplica y que el modelo valida longitudes y categorías.
- [ ] 4.2 Implementar la generación del identificador `TS-AAAA-NNNNN` con una secuencia anual de base de datos (Identificador único de ticket). Verificar con una prueba de registros concurrentes que no hay duplicados y que el correlativo se reinicia con el año.
- [ ] 4.3 Implementar el formulario de registro con validación por campo y conservación de los datos ingresados ante un error. Verificar con pruebas los escenarios de registro exitoso y de datos faltantes.
- [ ] 4.4 Implementar los adjuntos (máximo 3, 5 MB cada uno, tipos permitidos) en un almacenamiento cifrado con análisis antivirus (R7). Verificar con pruebas el rechazo por tamaño, cantidad y tipo.
- [ ] 4.5 Implementar el acuse de recibo por correo con reintentos durante 24 horas (Acuse de recibo al solicitante, D8). Verificar con una prueba que el ticket se crea aunque el servidor de correo falle y que el envío se reintenta.

## 5. Priorización y tiempos objetivo (RF-02)

- [ ] 5.1 Implementar el calendario hábil configurable con horario y tabla de feriados (D7). Verificar con pruebas unitarias del cálculo de horas hábiles, incluidos fines de semana y feriados.
- [ ] 5.2 Implementar la prioridad por defecto Media, el cambio de prioridad restringido por rol y la justificación obligatoria para Crítica. Verificar con pruebas de los escenarios de la especificación.
- [ ] 5.3 Calcular y recalcular las fechas límite de respuesta y resolución por prioridad. Verificar con una prueba que un ticket Alta creado un lunes a las 10:00 vence la respuesta a las 14:00 y la resolución el martes a las 10:00.
- [ ] 5.4 Implementar la tarea periódica de marcas "Por vencer" y "Vencido" con notificación al coordinador. Verificar con pruebas que usen tiempo simulado.
- [ ] 5.5 Ordenar las bandejas de trabajo por prioridad y fecha límite. Verificar con una prueba que el orden resultante es Crítica, Media, Baja.

## 6. Asignación de técnicos (RF-03)

- [ ] 6.1 Implementar la asignación por el coordinador solo a técnicos activos, con paso automático de Nuevo a Asignado. Verificar con pruebas de asignación exitosa, de asignación a un no técnico y de usuario sin permiso.
- [ ] 6.2 Implementar la reasignación con motivo obligatorio y su registro en el historial. Verificar con pruebas de reasignación con motivo y sin motivo.
- [ ] 6.3 Mostrar la carga de tickets abiertos por técnico y prioridad en el selector de asignación. Verificar con una prueba que compare los conteos con los datos de prueba.
- [ ] 6.4 Enviar notificaciones por correo y dentro de la aplicación al técnico asignado. Verificar con una prueba que la notificación se encola con identificador, título y prioridad.

## 7. Ciclo de vida de estados (RF-04)

- [ ] 7.1 Implementar la máquina de estados declarativa con el servicio único de cambio de estado (D5). Verificar con pruebas parametrizadas que toda transición permitida se acepta y toda transición no permitida se rechaza.
- [ ] 7.2 Restringir el cambio de estado al técnico responsable y al coordinador. Verificar con pruebas que un técnico no responsable es rechazado.
- [ ] 7.3 Exigir un comentario para "En espera" y una descripción de la solución para "Resuelto". Verificar con pruebas de los escenarios de datos obligatorios.
- [ ] 7.4 Implementar la confirmación y el rechazo por parte del solicitante, y el cierre automático a los 3 días hábiles. Verificar con pruebas que usen tiempo simulado que el cierre automático queda registrado como tal.
- [ ] 7.5 Notificar al solicitante cada cambio de estado, con enlace para confirmar o rechazar la solución. Verificar con una prueba del contenido del correo al pasar a "Resuelto".

## 8. Historial y búsqueda (RF-05)

- [ ] 8.1 Registrar los eventos de historial (creación, estado, prioridad, técnico, comentarios, adjuntos) en la misma transacción que el cambio. Verificar con una prueba que un ticket creado, asignado, priorizado y resuelto muestra 4 eventos ordenados con autor y valores.
- [ ] 8.2 Implementar la vista "Mis tickets" del solicitante. Verificar con una prueba que no aparecen tickets de otros solicitantes.
- [ ] 8.3 Implementar la búsqueda por identificador y texto completo con filtros combinados y paginación de 25 resultados. Verificar con pruebas de los escenarios de búsqueda y filtro.
- [ ] 8.4 Crear los índices de búsqueda y medir el rendimiento con 50 000 tickets sintéticos. Verificar que la primera página responde en menos de 2 segundos.
- [ ] 8.5 Impedir la eliminación de tickets desde la aplicación y documentar la política de conservación de 5 años. Verificar con una prueba que no existe ninguna ruta de borrado.

## 9. Indicadores (RF-06)

- [ ] 9.1 Crear las vistas materializadas de indicadores y la tarea de refresco cada 10 minutos (D9). Verificar con una prueba que un ticket cerrado aparece en los indicadores tras el refresco.
- [ ] 9.2 Implementar el panel con selector de período, accesible solo para el Coordinador y el Administrador. Verificar con una prueba que, con 40 tickets Alta y 34 a tiempo, el cumplimiento mostrado es del 85 %, y que el acceso se deniega a otros roles.
- [ ] 9.3 Implementar la exportación CSV de indicadores y tickets del período con encabezados en español. Verificar con una prueba del contenido del archivo generado.

## 10. Disponibilidad y operación

- [ ] 10.1 Configurar los respaldos diarios cifrados de la base de datos y los adjuntos en otra ubicación, con conservación de 30 días (RNF-DIS-03). Verificar que existe el respaldo del día y su comprobación de integridad.
- [ ] 10.2 Ejecutar y documentar una prueba de restauración completa en `docs/operacion.md`. Verificar que el sistema queda operativo en menos de 4 horas.
- [ ] 10.3 Configurar el monitoreo externo cada minuto con alerta tras 3 fallos consecutivos (RNF-DIS-02). Verificar con una caída simulada que la alerta llega en menos de 5 minutos.
- [ ] 10.4 Implementar el aviso de mantenimiento programado en la aplicación (RNF-DIS-01). Verificar que el aviso se muestra a los usuarios al publicarlo con 48 horas de antelación.
- [ ] 10.5 Documentar en `docs/operacion.md` el procedimiento de despliegue, reversión, reconstrucción del servidor y uso de la cuenta de emergencia (R3, R4). Verificar el procedimiento ejecutándolo en el entorno de pruebas.

## 11. Verificación integral y puesta en marcha

- [ ] 11.1 Ejecutar una prueba de carga con 80 usuarios concurrentes durante 30 minutos (RNF-DIS-04). Verificar que el percentil 95 es menor de 2 segundos y que no hay errores del servidor.
- [ ] 11.2 Ejecutar un análisis de seguridad según OWASP Top 10 sobre el entorno de pruebas (RNF-SEG-04). Verificar que no quedan hallazgos altos ni críticos abiertos.
- [ ] 11.3 Ejecutar una prueba de punta a punta del flujo completo: registro, priorización, asignación, resolución, confirmación, historial e indicadores. Verificar que todos los escenarios de `specs/` quedan cubiertos según una matriz de trazabilidad entre escenarios y pruebas.
- [ ] 11.4 Ejecutar el piloto de 2 semanas con un área de unos 15 empleados según el plan de migración. Verificar con un informe del piloto que incluya incidencias y ajustes.
- [ ] 11.5 Realizar el despliegue general y activar la respuesta automática del buzón de soporte. Verificar que las solicitudes nuevas entran exclusivamente por el sistema durante la primera semana.

## Workflow follow-up

- Validar el cambio con `openspec validate gestion-tickets-soporte --strict` tras cualquier revisión de los artefactos.
- Archivar el cambio con el flujo de archivo de OpenSpec cuando la implementación esté completa y revisada, para incorporar las especificaciones a `openspec/specs/`.
