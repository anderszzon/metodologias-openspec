# Evaluación metodológica del experimento OpenSpec: sistema de tickets de TecnoSoporte

**Asignatura:** Metodologías para el Desarrollo de Software (maestría)
**Cambio evaluado:** `openspec/changes/gestion-tickets-soporte` (OpenSpec 2.4.1, esquema `spec-driven`)
**Fecha de la evaluación:** 15 de diciembre de 2026
**Alcance:** evaluación de la fase de especificación y planificación. No se implementó código.

> **Convención de este documento.** Todo dato aparece con una de tres etiquetas:
> - **[OBSERVADO]**: se obtuvo ejecutando un comando sobre el repositorio el 15/12/2026 y puede reproducirse (sección 7).
> - **[PROPUESTO]**: es una definición, un umbral o una meta de diseño. Todavía no hay medición que lo respalde.
> - **[NO DISPONIBLE]**: no existe dato. No se estima ni se supone.
>
> Ninguna cifra sobre tiempos de atención, tickets reabiertos, productividad o satisfacción procede de una medición real. TecnoSoporte es una empresa ficticia y el sistema no está implementado.

---

## 1. Análisis del contexto y criterio dominante

### 1.1 Contexto

| Dimensión | Situación de TecnoSoporte | Implicación metodológica |
|---|---|---|
| Tamaño de la organización | 80 empleados, un área de soporte pequeña | Equipo de desarrollo reducido y poca capacidad para coordinar mucho proceso |
| Problema | Solicitudes por correo y mensajería: se pierden solicitudes, no hay priorización, no hay seguimiento ni indicadores | Son síntomas de negocio que hay que convertir en comportamientos verificables |
| Madurez del dominio | Gestión de tickets: dominio conocido, con referentes como ITIL y herramientas de mercado | El riesgo principal no es técnico; es especificar mal *qué* resuelve cada síntoma |
| Estabilidad de requisitos | Núcleo estable (registrar, priorizar, asignar, estados, historial). Hay parámetros inciertos: tiempos objetivo, categorías, cierre automático | Conviene fijar pronto el núcleo y dejar los parámetros abiertos a validación |
| Requisitos no funcionales | Seguridad, trazabilidad y disponibilidad son explícitos | Deben especificarse con umbrales medibles, no como adjetivos |
| Objetivo académico | Demostrar el paso necesidad → requisitos verificables → decisiones → tareas | La trazabilidad es un entregable en sí mismo |
| Línea base | No hay registro de las solicitudes actuales | **[NO DISPONIBLE]**: no hay datos históricos de volumen ni de tiempos |

### 1.2 Criterio dominante

**Criterio dominante: verificabilidad temprana de la alineación entre la necesidad de negocio y la solución.** Es decir, que cada síntoma del problema se pueda rastrear hasta un requisito con criterios de aceptación comprobables, y estos hasta decisiones y tareas, *antes* de invertir en construir.

Justificación:
1. Cada síntoma (pérdida, priorización, seguimiento, indicadores) puede "resolverse" de muchas formas. El fallo más costoso sería construir un sistema que registra tickets pero no elimina el síntoma.
2. El equipo es pequeño, así que el retrabajo pesa proporcionalmente mucho.
3. El propio objetivo académico exige mostrar la trazabilidad.

**Criterios secundarios**, que acotan al dominante:
- Simplicidad y bajo costo de operación.
- Cumplimiento de requisitos no funcionales con umbrales explícitos.

---

## 2. Comparación: desarrollo secuencial tradicional frente a SDD con validación incremental

- **Desarrollo secuencial tradicional (modelo en cascada).** Fases consecutivas: requisitos → diseño → implementación → pruebas → despliegue. Cada fase se cierra antes de abrir la siguiente y la validación con el usuario se concentra al final (Royce, 1970; Sommerville, 2016).
- **SDD con validación incremental.** La especificación es el artefacto principal y vive en el repositorio. Se expresa como requisitos normativos con escenarios WHEN/THEN, y cada cambio se propone, valida, implementa y archiva como un delta (Fission AI, 2025). La validación ocurre en varios momentos:
  - validación estructural automática de la especificación;
  - revisión de la propuesta;
  - verificación de cada tarea contra escenarios;
  - incorporación de los deltas a la especificación principal al archivar.

  Se apoya en ideas de especificación mediante ejemplos (Adzic, 2011) y de desarrollo iterativo e incremental (Larman y Basili, 2003).

| Dimensión | Secuencial tradicional | SDD con validación incremental (OpenSpec) |
|---|---|---|
| Unidad de trabajo | El proyecto completo por fases | El cambio (`change`) con su delta de especificación |
| Forma del requisito | Documento de requisitos en prosa, a menudo fuera del repositorio | Requisitos con palabra normativa (SHALL) y escenarios WHEN/THEN, versionados junto al código |
| Momento de validación | Al final de cada fase; la validación del usuario, en las pruebas de aceptación | Continua: validador automático, revisión de la propuesta, escenarios como criterios de aceptación de cada tarea |
| Verificación de la especificación | Revisión manual | Automática en lo estructural (`openspec validate --strict`) y manual en lo semántico |
| Trazabilidad | Se construye aparte (matriz en hoja de cálculo) y tiende a desactualizarse | Implícita en la estructura: propuesta → capacidad → requisito → escenario → tarea |
| Costo de cambiar un requisito | Alto si el cambio llega tarde, porque arrastra a las fases cerradas | Bajo a moderado: un nuevo delta o la actualización del cambio en curso |
| Documentación al terminar | Suele divergir del sistema real | Al archivar, los deltas se fusionan en `openspec/specs/`, la fuente de verdad vigente |
| Rol de la IA | No previsto | Previsto: el asistente genera artefactos guiado por instrucciones y plantillas del esquema |
| Gobernanza | Hitos de fase con aprobación formal | Puertas por cambio (validación, revisión, tareas completas, archivo) |

---

## 3. Ventajas, limitaciones y trade-offs

### 3.1 Desarrollo secuencial tradicional

**Ventajas**
- Es fácil de planificar, presupuestar y contratar con alcance cerrado.
- Ofrece hitos claros y documentación formal por fase, útil cuando un contrato o una auditoría lo exigen.
- Funciona bien con requisitos muy estables y bien conocidos.

**Limitaciones**
- La retroalimentación del usuario llega tarde. Los errores de requisitos se descubren en las pruebas, cuando corregirlos es más caro (Boehm, 1988).
- La trazabilidad y la documentación se mantienen a mano y tienden a desactualizarse (Gotel y Finkelstein, 1994).
- Supone que los requisitos se pueden fijar por completo al inicio. Aquí no se cumple para los parámetros: tiempos objetivo, categorías y cierre automático.

**Trade-off principal:** gana predictibilidad de plan a cambio de capacidad de adaptación y de detección temprana de errores de especificación.

### 3.2 SDD con validación incremental (OpenSpec)

**Ventajas**
- Los criterios de aceptación existen antes del código: cada escenario WHEN/THEN es un caso de prueba potencial.
- La verificación estructural se automatiza. Una especificación mal formada se rechaza en segundos **[OBSERVADO: 1,10 s, sección 7]**.
- La trazabilidad es estructural, no un documento aparte.
- La especificación evoluciona por deltas, de modo que el sistema documentado y el construido convergen al archivar.
- Encaja con el trabajo asistido por IA: el asistente sigue plantillas e instrucciones del esquema en lugar de improvisar.

**Limitaciones**
- **El validador solo comprueba la forma, no el contenido.** Confirma que hay SHALL, escenarios y estructura, pero no que el requisito sea correcto, completo o deseable. La validación semántica sigue siendo humana.
- **Riesgo de especificación excesiva.** En este experimento, 6 requerimientos funcionales "principales" se refinaron en 29 bloques de requisitos y 61 escenarios **[OBSERVADO]**. Es más detalle del que muchos interesados revisarán con cuidado.
- **La rapidez de generación puede dar una falsa sensación de calidad.** Que todos los artefactos estén "completos" no significa que estén validados por los interesados.
- **Dependencia de la herramienta y de su sintaxis.** Por ejemplo, las palabras clave WHEN/THEN/SHALL quedan en inglés dentro de documentos en español.
- **No sustituye a la medición del resultado de negocio.** Eso exige implementar y operar el sistema.

**Trade-off principal:** gana detección temprana y trazabilidad automática a cambio de más volumen de especificación que revisar, y del riesgo de confundir "válido" con "correcto".

### 3.3 Síntesis

| Criterio (peso cualitativo) | Secuencial | SDD incremental |
|---|---|---|
| Verificabilidad temprana de la alineación (**dominante**) | Baja: se verifica al final | Alta: escenarios antes del código y validación automática |
| Trazabilidad necesidad → tareas | Manual | Estructural |
| Simplicidad para un equipo pequeño | Media: mucho documento por fase | Media-alta: artefactos acotados por cambio |
| Predictibilidad del plan | Alta | Media |
| Riesgo de especificación excesiva | Medio | Medio-alto (observado en este experimento) |

> Esta valoración es cualitativa y argumentada **[PROPUESTO]**. No proviene de una medición comparativa: no se ejecutó el mismo proyecto con ambos enfoques.

---

## 4. Justificación del enfoque seleccionado

Se selecciona **SDD con validación incremental mediante OpenSpec**, con tres salvaguardas para sus limitaciones.

1. **Ajuste al criterio dominante.** El problema de TecnoSoporte es de alineación: cada síntoma debe tener un comportamiento verificable que lo elimine. SDD produce esos comportamientos como escenarios antes de construir, y el modelo secuencial los verificaría al final.
2. **Ajuste al contexto.** Con un dominio conocido y requisitos de núcleo estables, el beneficio de la adaptabilidad no está en cambiar el alcance, sino en corregir pronto los parámetros. Los deltas de OpenSpec permiten hacerlo sin reabrir un documento monolítico.
3. **Ajuste al objetivo académico.** La trazabilidad necesidad → requisito → decisión → tarea queda materializada en el repositorio y se puede auditar (secciones 7 y 9).

**Salvaguardas adoptadas:**
- **S1. Validación semántica humana.** Una puerta de calidad (sección 8) exige revisión de los interesados además de `validate --strict`.
- **S2. Control del volumen.** Los requisitos se priorizan con MoSCoW durante la revisión. Los bloques "Could" pueden diferirse a otro cambio.
- **S3. Medición del resultado.** Las métricas de las secciones 5 y 6 se incorporan como requisitos del sistema, de forma que el valor de negocio también sea verificable (hallazgo H1).

---

## 5. Métrica de flujo: tiempo de ciclo de atención de tickets

| Elemento | Definición **[PROPUESTO]** |
|---|---|
| Nombre | Tiempo de ciclo de atención (TCA) |
| Pregunta que responde | ¿Cuánto tarda el área de soporte en resolver una solicitud desde que se registra? |
| Inicio | Fecha y hora de creación del ticket (estado "Nuevo"), según el historial de RF-05 |
| Fin | Fecha y hora de la **primera** transición a "Resuelto", según el historial de RF-04 y RF-05 |
| Unidad | Horas hábiles (lunes a viernes, 08:00–18:00, menos feriados), con el mismo calendario de D7 |
| Fórmula | TCA(ticket) = horas_hábiles(t_primer_Resuelto − t_creación) |
| Agregación | **Mediana** y **percentil 85** por período y por prioridad. No se usa la media, porque los tiempos de ciclo suelen tener colas largas (Vacanti, 2015) |
| Población | Tickets con al menos una transición a "Resuelto" dentro del período |
| Fuente de datos | Eventos del historial (`historial-tickets`), que tienen fecha y hora, autor, valor anterior y valor nuevo |
| Frecuencia | Semanal para operación y mensual para la dirección |
| Visualización sugerida | Diagrama de dispersión del tiempo de ciclo con líneas de percentil, y tendencia de la mediana |
| Métricas complementarias | Tiempo total hasta "Cerrado" (incluye la espera de la confirmación del solicitante). Trabajo en curso: tickets abiertos. Rendimiento: tickets resueltos por semana. Por la ley de Little, el tiempo medio en el sistema equivale al trabajo en curso medio dividido entre el rendimiento (Little, 1961) |

**Meta orientativa [PROPUESTO, a validar]:** que el percentil 85 del TCA por prioridad no supere el tiempo objetivo de resolución especificado en `priorizacion-tickets`: Crítica 4 h, Alta 10 h (1 día hábil), Media 30 h (3 días hábiles) y Baja 50 h (5 días hábiles).

| Estado de la medición | Valor |
|---|---|
| Línea base (proceso actual por correo) | **[NO DISPONIBLE]**: hoy no se registran las solicitudes, así que no hay datos de partida |
| Resultado con el sistema | **[NO DISPONIBLE]**: el sistema no está implementado |
| Primera medición posible | Final de la segunda semana del piloto (tarea 11.4), con la advertencia de una muestra pequeña |

**Consideraciones de interpretación:**
- Un TCA bajo junto con muchos tickets reabiertos indica que se cierra deprisa sin resolver de verdad. Por eso esta métrica se lee junto con la de la sección 6.
- La ausencia de línea base impide afirmar que "el sistema mejoró los tiempos". Solo podrá afirmarse una evolución entre períodos posteriores a la implantación.

---

## 6. Métrica de calidad: porcentaje de tickets reabiertos

| Elemento | Definición **[PROPUESTO]** |
|---|---|
| Nombre | Tasa de reapertura (TR) |
| Pregunta que responde | ¿Qué proporción de las soluciones entregadas no resolvió realmente el problema? |
| Fórmula | TR = (tickets resueltos en el período con al menos una transición "Resuelto → Reabierto") ÷ (tickets resueltos en el período) × 100 |
| Regla de conteo | Un ticket cuenta una sola vez aunque se reabra varias veces. Se atribuye al período de su **primera** resolución, para no contarlo dos veces |
| Fuente de datos | Historial de estados (RF-04: transición Resuelto→Reabierto, que solo puede disparar el solicitante) |
| Desagregación | Por técnico, categoría y prioridad. Por técnico solo para la mejora, no como evaluación individual |
| Frecuencia | Mensual |
| Analogía | Equivale en operación a la tasa de fallos de cambios de Forsgren et al. (2018): la proporción de entregas que requieren corrección |

**Meta orientativa [PROPUESTO, a validar]:** TR ≤ 10 % mensual. El umbral es una hipótesis de partida y debe recalibrarse con los datos del piloto.

**Sesgo conocido:**
- El cierre automático a los 3 días hábiles (RF-04) puede *ocultar* reaperturas: un solicitante que no responde no reabre.
- Por eso se propone una métrica de control: el porcentaje de tickets cerrados automáticamente. Si es alto, la TR baja pierde valor como señal de calidad.

| Estado de la medición | Valor |
|---|---|
| Línea base | **[NO DISPONIBLE]**: en el proceso actual no existe el concepto de reapertura |
| Resultado con el sistema | **[NO DISPONIBLE]**: el sistema no está implementado |

### Hallazgo H1 [OBSERVADO]: brecha entre las métricas y la especificación

Al trazar ambas métricas contra las especificaciones generadas:
- **TR no figura entre los indicadores de RF-06** (`indicadores-soporte`).
- **RF-06 pide el "tiempo promedio de resolución"**, mientras que la sección 5 propone mediana y percentil 85.

Los datos necesarios sí existen en el historial (RF-05), así que las métricas se pueden *calcular*. Pero hoy no son un *requisito verificable* del sistema.

Es una demostración práctica del valor del enfoque: la brecha se detectó en la fase de especificación, sin coste de retrabajo de código. **Acción recomendada:** actualizar el cambio con el flujo de actualización de OpenSpec para añadir a `indicadores-soporte` un requisito con la TR, el porcentaje de cierre automático y los percentiles del TCA, y volver a ejecutar `openspec validate --strict`.

---

## 7. Evidencias mínimas verificables en 10–15 minutos

Ejecutar desde la raíz del proyecto en PowerShell. La columna "Resultado observado" recoge lo obtenido por el autor el 15/12/2026 **[OBSERVADO]**. El evaluador debe obtener lo mismo.

| # | Evidencia | Comando o acción | Resultado esperado | Resultado observado (15/12/2026) | Tiempo |
|---|---|---|---|---|---|
| E1 | OpenSpec instalado e inicializado | `openspec --version` y `openspec list --json` | Versión mostrada y `root` no nulo | 2.4.1; `root.source = "nearest"` | 1 min |
| E2 | El cambio existe y tiene sus 4 artefactos | `openspec status --change gestion-tickets-soporte` | `4/4 artifacts complete` | `Progress: 4/4 artifacts complete` | 1 min |
| E3 | La especificación cumple el formato estricto | `openspec validate gestion-tickets-soporte --strict` | `is valid`, sin advertencias | `Change 'gestion-tickets-soporte' is valid` (1,10 s) | 1 min |
| E4 | Volumen de requisitos (deltas) | `openspec show gestion-tickets-soporte --json --deltas-only` | Campo `deltaCount` | `"deltaCount": 29` | 1 min |
| E5 | Requisitos con escenarios verificables | `(Select-String -Path openspec\changes\gestion-tickets-soporte\specs\*\spec.md -Pattern '^#### Scenario:').Count` | Número ≥ número de requisitos | 61 escenarios para 29 requisitos, en 8 capacidades | 1 min |
| E6 | Entre 5 y 7 RF identificados | `Select-String -Path openspec\changes\gestion-tickets-soporte\specs\*\spec.md -Pattern '^### Requirement: RF-'` | Entre 5 y 7 coincidencias | 6 (RF-01 a RF-06) | 1 min |
| E7 | Decisiones con alternativas | `Select-String -Path openspec\changes\gestion-tickets-soporte\design.md -Pattern '^### D\d+\.', '^\*\*Alternativas consideradas'` | Cada decisión tiene su bloque de alternativas | 10 decisiones (D1–D10), cada una con alternativas | 2 min |
| E8 | Tareas generadas y no ejecutadas | `openspec list` | `0/N tasks` | `0/51 tasks` | 1 min |
| E9 | No se implementó código | `Get-ChildItem -Recurse -File \| Where-Object { $_.FullName -notmatch '\\(openspec\|docs)\\' }` | Sin archivos de código fuente | Ningún archivo fuera de `openspec/` y `docs/` | 1 min |
| E10 | Trazabilidad semántica (muestreo) | Elegir 3 filas al azar de la matriz (sección 9) y localizar en los archivos el requisito, la decisión y la tarea citados | Las 3 filas se encuentran y son coherentes | Lo realiza el evaluador | 4–5 min |

**Total estimado:** 13–14 minutos.

**Qué NO demuestran estas evidencias:** que los requisitos sean los correctos para la empresa, que el sistema funcione o que las métricas mejoren. Demuestran la *calidad estructural y la trazabilidad* de la especificación y la ausencia de implementación.

---

## 8. Puerta de calidad (gate)

### G1: "Especificación lista para implementar"

**Momento:** entre la planificación (artefactos completos) y el inicio de la implementación (`apply`). Es una puerta de *entrada*: si no se supera, no se ejecuta ninguna tarea. Sigue la idea de las puertas automatizadas de las tuberías de entrega continua (Humble y Farley, 2010), aplicada a la especificación.

| # | Criterio | Tipo | Cómo se verifica | Estado al 15/12/2026 |
|---|---|---|---|---|
| G1.1 | La especificación pasa la validación estricta sin errores ni advertencias | Automático, bloqueante | E3 | ✅ Cumple **[OBSERVADO]** |
| G1.2 | Los 4 artefactos del esquema están completos | Automático, bloqueante | E2 | ✅ Cumple **[OBSERVADO]** |
| G1.3 | Hay entre 5 y 7 requerimientos funcionales y cada requisito tiene al menos un escenario WHEN/THEN | Automático, bloqueante | E5, E6 | ✅ Cumple **[OBSERVADO]** |
| G1.4 | Seguridad, trazabilidad y disponibilidad tienen requisitos con umbral numérico | Revisión, bloqueante | Lectura de `seguridad-acceso`, `historial-tickets` y `disponibilidad-servicio` | ✅ Cumple **[OBSERVADO]** |
| G1.5 | Cada requisito tiene al menos una decisión de diseño y al menos una tarea que lo implementa y verifica | Revisión, bloqueante | Matriz de la sección 9 sin celdas vacías | ✅ Cumple **[OBSERVADO]** |
| G1.6 | Las métricas de éxito del negocio son requisitos verificables del sistema | Revisión, bloqueante | Hallazgo H1 | ❌ **No cumple**: la TR y los percentiles del TCA no están en `indicadores-soporte` |
| G1.7 | Las preguntas abiertas de `design.md` no alteran el alcance ni las tareas | Revisión, bloqueante | Lectura de *Open Questions* | ✅ Cumple: feriados, proveedor y antivirus son parámetros |
| G1.8 | Los interesados (coordinador de soporte y un representante de los solicitantes) aprueban la propuesta y priorizan con MoSCoW | Humano, bloqueante | Acta de revisión firmada | ⏳ **Pendiente**: la empresa es ficticia y no hay interesados reales. En el experimento, el rol lo puede asumir el docente o un compañero |

**Resultado actual de G1: NO SUPERADA** (G1.6 incumple y G1.8 está pendiente).
- **Para superarla:** corregir H1 con una actualización del cambio, volver a ejecutar E3 y obtener la aprobación de G1.8.
- **Regla de decisión:** todos los criterios bloqueantes deben estar en ✅. No se admiten excepciones sin un ADR que las justifique.

---

## 9. Matriz de trazabilidad: requisitos, decisiones y evidencias

Origen de la necesidad (síntoma): **P** = pérdida de solicitudes, **Pr** = falta de priorización, **S** = dificultad de seguimiento, **I** = ausencia de indicadores.

Columnas de evidencia:
- **Evidencia actual [OBSERVADO]:** existe hoy en el repositorio.
- **Evidencia futura [PROPUESTO]:** se producirá al ejecutar las tareas; todavía no existe.

| Requisito | Síntoma | Capacidad (spec) | Decisiones | Tareas | Evidencia actual [OBSERVADO] | Evidencia futura [PROPUESTO] |
|---|---|---|---|---|---|---|
| RF-01 Registro de solicitudes | P | `registro-tickets` (3 req / 7 esc) | D3, D8 | 4.1–4.5 | Escenarios "Registro exitoso", "Identificadores sin duplicados", "Falla temporal del servicio de correo"; validación E3 | Prueba de concurrencia de identificadores (4.2); prueba de registro con el correo caído (4.5) |
| RF-02 Asignación de prioridad | Pr | `priorizacion-tickets` (3 req / 8 esc) | D7 | 5.1–5.5 | Escenario "Cálculo de fechas límite" con valores concretos (lunes 10:00 → 14:00 y martes 10:00) | Prueba unitaria del calendario hábil (5.1, 5.3); prueba de orden de la bandeja (5.5) |
| RF-03 Asignación de técnicos | S | `asignacion-tecnicos` (4 req / 7 esc) | D2, D5, D8 | 6.1–6.4 | Escenarios de asignación, reasignación con motivo y carga de trabajo | Pruebas de permisos y de reasignación (6.1, 6.2) |
| RF-04 Actualización de estados | S | `ciclo-vida-tickets` (4 req / 9 esc) | D5, D8 | 7.1–7.5 | 8 transiciones permitidas enumeradas; escenario "Transición no permitida" | Pruebas parametrizadas de la máquina de estados (7.1); cierre automático con tiempo simulado (7.4) |
| RF-05 Consulta del historial | S, P | `historial-tickets` (RF-05, búsqueda, conservación) | D3, D6 | 8.1–8.5 | Escenario "Historial completo"; umbral de búsqueda < 2 s con 50 000 tickets | Prueba de 4 eventos ordenados (8.1); medición de rendimiento (8.4) |
| RF-06 Panel de indicadores | I | `indicadores-soporte` (3 req / 5 esc) | D9 | 9.1–9.3 | Escenario "Cálculo del cumplimiento" (34/40 = 85 %); **brecha H1** | Prueba del cálculo y del acceso por rol (9.2) |
| RNF-SEG Seguridad (01–04) | — | `seguridad-acceso` (4 req / 10 esc) | D4, D10 | 2.1–2.6, 11.2 | Escenarios de acceso sin sesión, segundo factor, ticket ajeno, inyección y HTTP→HTTPS | Pruebas de control de acceso (2.3); análisis OWASP Top 10 sin hallazgos altos ni críticos (11.2) |
| RNF-TRZ Trazabilidad | S | `historial-tickets` → "Bitácora de auditoría inalterable" | D6 | 3.1–3.4 | Escenarios "Registro de una acción" e "Intento de alterar la bitácora" | Prueba de rechazo de `UPDATE` (3.1); detección de alteración en la cadena de hashes (3.3) |
| RNF-DIS Disponibilidad (01–04) | P | `disponibilidad-servicio` (4 req / 6 esc) | D10 | 10.1–10.5, 11.1 | Umbrales 99,5 %, RPO 24 h, RTO 4 h, percentil 95 < 2 s con 80 usuarios | Informe de restauración (10.2); prueba de carga (11.1); disponibilidad mensual medida |
| Métrica TCA (sección 5) | S, I | Datos: `historial-tickets`; indicador: **no especificado** | D7, D9 | — (pendiente por H1) | Definición en este documento | Requisito nuevo en `indicadores-soporte` y su prueba |
| Métrica TR (sección 6) | S, I | Datos: `ciclo-vida-tickets`; indicador: **no especificado** | D9 | — (pendiente por H1) | Definición en este documento | Requisito nuevo en `indicadores-soporte` y su prueba |
| Proceso SDD (método) | — | — | ADR-001 (sección 10) | — | E1–E9 | Archivo del cambio y fusión en `openspec/specs/` |

**Cobertura [OBSERVADO]:**
- Los 6 RF y las 3 familias de RNF tienen especificación, decisiones y tareas.
- Las 2 métricas tienen datos de origen, pero no tienen requisito ni tarea (H1).

---

## 10. Registro de decisión arquitectónica (ADR)

Formato de Nygard (2011), complementado con las alternativas que recomiendan Tyree y Akerman (2005).

### ADR-001: Monolito modular con módulos alineados a las capacidades especificadas

- **Estado:** Propuesto. Pasará a *Aceptado* cuando se supere la puerta G1.
- **Fecha:** 15/12/2026
- **Decisores:** equipo del experimento (rol de arquitecto). Pendiente la validación del coordinador de soporte.
- **Relacionado con:** `design.md` D2 (y D3, D10); capacidades de `specs/`; RNF-DIS-01 y RNF-DIS-04.

**Contexto.**
- TecnoSoporte necesita un sistema web para 80 usuarios, con un máximo de 80 usuarios concurrentes y 50 000 tickets.
- Lo desarrollará y operará un equipo pequeño.
- Debe alcanzar una disponibilidad del 99,5 % en horario hábil y un RTO de 4 horas.
- La especificación se organiza en 8 capacidades con fronteras claras. Las reglas de negocio críticas (transiciones de estado, permisos y auditoría) deben aplicarse de forma consistente y transaccional.

**Decisión.**
- Se construirá **una única aplicación desplegable** (monolito) con módulos internos que se corresponden con las capacidades de OpenSpec: registro, priorización, asignación, ciclo de vida, historial y auditoría, indicadores y seguridad.
- Los módulos se comunican mediante servicios de dominio, sin acceso directo a las tablas de otro módulo.
- La interfaz se renderiza en el servidor.
- Un procesador de tareas en segundo plano, que comparte el código base, ejecuta las notificaciones y los procesos programados.

**Alternativas consideradas.**

| Alternativa | Motivo de descarte |
|---|---|
| Microservicios por capacidad | Costes de red, observabilidad distribuida y consistencia eventual desproporcionados para 80 usuarios. Complica la transacción única cambio + historial + auditoría (D5, D6) |
| SPA más API REST | Duplica la validación en cliente y servidor, aumenta la superficie de seguridad (tokens en el navegador, CORS) y necesita dos artefactos de despliegue |
| Monolito sin modularizar | Más rápido al principio, pero rompe la correspondencia capacidad ↔ código que sostiene la trazabilidad de SDD |

**Consecuencias.**
- (+) Una sola unidad de despliegue y de reversión, adecuada para un equipo pequeño y un RTO de 4 h.
- (+) Las transacciones locales garantizan que cambio, historial y auditoría se registren juntos o no se registre ninguno.
- (+) La trazabilidad spec → módulo → prueba es directa.
- (−) Escalado solo vertical. Es aceptable con la carga especificada y debe revisarse si la carga supera el doble de lo especificado en RNF-DIS-04.
- (−) El servidor de aplicación es un punto único de falla (riesgo R3 de `design.md`), mitigado con una imagen reproducible y pruebas de restauración.
- (−) Las fronteras modulares dependen de la disciplina del equipo. Se recomienda una prueba automática de dependencias entre módulos.

**Criterios de revisión de la decisión [PROPUESTO]:**
- Reabrir este ADR si la prueba de carga (11.1) no cumple RNF-DIS-04.
- Reabrir este ADR si la organización supera los 300 usuarios.

---

## 11. Amenazas a la validez y conclusiones

**Amenazas a la validez:**
- **Validez externa.** Es un caso único con una empresa ficticia, sin interesados reales que validen los requisitos.
- **Validez de constructo.** Las evidencias (E1–E10) miden la calidad estructural de la especificación, no la calidad del sistema ni el valor de negocio.
- **Sesgo del autor.** El mismo agente (asistido por IA) generó y evaluó los artefactos. La revisión independiente (E10, G1.8) es necesaria.
- **Sin comparación empírica.** No se ejecutó el enfoque secuencial sobre el mismo caso. La comparación de la sección 2 es analítica.

**Conclusiones:**
1. OpenSpec transformó la necesidad de TecnoSoporte en 29 requisitos con 61 escenarios verificables, 10 decisiones con alternativas y 51 tareas con verificación, todos estructuralmente válidos **[OBSERVADO]**.
2. El valor diferencial frente al enfoque secuencial se manifestó en el propio experimento: la trazabilidad de las métricas reveló una brecha de especificación (H1) antes de escribir código, y la puerta G1 impide avanzar hasta corregirla.
3. Las métricas de flujo (TCA) y de calidad (TR) quedan **definidas, pero no medidas**. Toda afirmación sobre mejora de tiempos o calidad requiere implementar el sistema, operar el piloto y, en el caso del TCA, aceptar que no habrá línea base previa.

---

## Referencias

Adzic, G. (2011). *Specification by example: How successful teams deliver the right software*. Manning.

Anderson, D. J. (2010). *Kanban: Successful evolutionary change for your technology business*. Blue Hole Press.

AXELOS. (2019). *ITIL Foundation: ITIL 4 edition*. TSO.

Boehm, B. W. (1988). A spiral model of software development and enhancement. *Computer, 21*(5), 61–72. https://doi.org/10.1109/2.59

Boehm, B., & Turner, R. (2004). *Balancing agility and discipline: A guide for the perplexed*. Addison-Wesley.

Fission AI. (2025). *OpenSpec: Spec-driven development for AI coding assistants* [Software]. GitHub. https://github.com/Fission-AI/OpenSpec

Forsgren, N., Humble, J., & Kim, G. (2018). *Accelerate: The science of lean software and DevOps: Building and scaling high performing technology organizations*. IT Revolution Press.

Gotel, O. C. Z., & Finkelstein, A. C. W. (1994). An analysis of the requirements traceability problem. In *Proceedings of the IEEE International Conference on Requirements Engineering* (pp. 94–101). IEEE. https://doi.org/10.1109/ICRE.1994.292398

Humble, J., & Farley, D. (2010). *Continuous delivery: Reliable software releases through build, test, and deployment automation*. Addison-Wesley.

International Organization for Standardization. (2018). *Systems and software engineering — Life cycle processes — Requirements engineering* (ISO/IEC/IEEE Standard No. 29148:2018).

International Organization for Standardization. (2023). *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model* (ISO/IEC Standard No. 25010:2023).

Larman, C., & Basili, V. R. (2003). Iterative and incremental development: A brief history. *Computer, 36*(6), 47–56. https://doi.org/10.1109/MC.2003.1204375

Little, J. D. C. (1961). A proof for the queuing formula: L = λW. *Operations Research, 9*(3), 383–387. https://doi.org/10.1287/opre.9.3.383

Nygard, M. (2011, 15 de noviembre). *Documenting architecture decisions*. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

Royce, W. W. (1970). Managing the development of large software systems. In *Proceedings of IEEE WESCON* (pp. 1–9). IEEE.

Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.

Tyree, J., & Akerman, A. (2005). Architecture decisions: Demystifying architecture. *IEEE Software, 22*(2), 19–27. https://doi.org/10.1109/MS.2005.27

Vacanti, D. S. (2015). *Actionable agile metrics for predictability: An introduction*. ActionableAgile Press.

> **Nota de verificación bibliográfica:** las referencias corresponden a obras existentes y ampliamente citadas. Aun así, antes de la entrega conviene comprobar los DOI, las ediciones y, en el caso de OpenSpec, el año y el título del repositorio, según la versión consultada.
