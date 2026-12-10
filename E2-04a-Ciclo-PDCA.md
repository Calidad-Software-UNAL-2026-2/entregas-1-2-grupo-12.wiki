# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.
>
> Las fechas, el esfuerzo, las personas y las desviaciones estándar son las del cronograma del Paso 6 de la Entrega 1. Las horas estimadas por función salen del FPA: UFP de la función × 7,73 h/UFP, que resulta de dividir las 371 h de ACT-07 entre los 48 UFP de MOD-04 (hojas `FPA_Transacciones` y `Crono_Esfuerzo` del libro de estimación de [[06a-Intro-Estimacion]]). Los valores observados de los KPI y las horas reales son simulados.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** 6.4.7 Implementación ([[07d-Proceso-Implementacion]]; KPI en [[E2-03c-KPI-Implementacion]]). Es el proceso que origina más actividades de la ruta crítica (6 de 17) y el único en el que un retraso pasa completo a la fecha de entrega, porque sus actividades críticas no tienen holgura. Dentro de él está ACT-07, la actividad más incierta de toda la ruta (σ = 2,5 días).
- **Momento del cronograma en que ocurre:** tercera semana de [ACT-07] #91, *Desarrollar MOD-04 Gestión de mascotas* (4 de marzo a 1 de abril de 2027; 371 h; 3 personas), en la reunión semanal del viernes 19 de marzo de 2027. Hito 1.3, incremento 1.
- **KPI que cruzó su umbral de alerta:** KPI-1. Retraso proyectado de la actividad crítica en curso.
- **Qué pasó:** de los cinco RF de MOD-04, RF-13 #24 (publicar mascota) y RF-17 #28 (consultar ficha) estaban terminados. RF-16 #27 (gestionar fotografías) seguía abierto: llevaba 85 % más horas de las estimadas, porque la carga de varias fotos exigía usar la cola de tareas asíncronas y el almacenamiento de objetos definidos en la arquitectura ([[07c-Proceso-Definicion-Arquitectura]]), que ninguno de los tres desarrolladores había usado. Además, las pruebas fallaban por el simulador del almacenamiento, no por el código. RF-14 #25 (editar publicación) y RF-15 #26 (actualizar estado, con el ciclo de estados de la mascota) no habían empezado. Con el trabajo pendiente, el responsable de ACT-07 proyectó terminar 3,5 días hábiles después del fin esperado.
- **Valor observado del KPI (línea base del ciclo):** X = 3,5 días hábiles.
- **Umbral de alerta del KPI:** > 2,5 días hábiles (σ de ACT-07).
- **Por qué es una señal real de desviación y no una variación normal:**
  1. **Supera la variación que el PERT ya prevé.** El retraso es 1,4 veces la desviación estándar de la actividad, que es la más alta de la ruta.
  2. **Tiene tendencia, no es un dato aislado.** El KPI valía 0 días el 5 de marzo y 1,0 el 12 de marzo, dentro del umbral. El 19 de marzo saltó a 3,5. Son dos semanas seguidas de crecimiento.
  3. **Tiene una causa identificable.** El retraso se concentra en una sola función (RF-16), no se reparte al azar entre las tareas.
  4. **No hay amortiguador.** ACT-07 no tiene holgura y [ACT-08] #92 depende de ella. Además, la semana siguiente tiene tres festivos (San José y Semana Santa), que reducen la capacidad justo cuando hay que recuperar.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

```mermaid
flowchart LR
    subgraph PER["Personas"]
        direction TB
        C1["C1. Conocimiento de la cola de tareas y del almacenamiento concentrado en el líder técnico"]
        C2["C2. Líder técnico repartido entre ACT-07 y el soporte a otros módulos"]
    end
    subgraph PRO["Proceso"]
        direction TB
        C3["C3. Ninguna prueba técnica previa de los componentes nuevos"]
        C4["C4. Seguimiento por horas del módulo completo, no por función"]
    end
    subgraph HER["Herramientas"]
        direction TB
        C5["C5. Simulador del almacenamiento sin soporte para varios archivos"]
        C6["C6. Cola de tareas sin configurar en el entorno de pruebas"]
    end
    subgraph EST["Estimación"]
        direction TB
        C7["C7. FPA con productividad uniforme: no refleja la dificultad técnica"]
    end
    PER --> EF
    PRO --> EF
    HER --> EF
    EST --> EF
    EF(["Efecto: retraso proyectado de ACT-07 = 3,5 días hábiles (umbral 2,5)"])
```

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | C1. Conocimiento concentrado | La cola de tareas y el almacenamiento de objetos se eligieron en la arquitectura (ADR-01 y ADR-02 de 07c), pero solo el líder técnico los había usado. Los tres desarrolladores de ACT-07 aprendieron a usarlos mientras construían RF-16. |
| Personas | C2. Líder técnico repartido | El líder técnico atendía las dudas de ACT-07 y, a la vez, contrastaba los módulos de ACT-06 con la arquitectura. Las consultas sobre RF-16 esperaban hasta medio día. |
| Proceso | C3. Sin prueba técnica previa | La estrategia de implementación ([[07d-Proceso-Implementacion]], tarea a.1) define estándares, pruebas y revisión, pero no exige probar un componente que el equipo no conoce antes de comprometer la fecha de una actividad crítica. |
| Proceso | C4. Seguimiento agregado | Cada viernes se comparaban las horas consumidas por todo MOD-04 con su PERT. Así, el sobrecosto de RF-16 quedó escondido durante dos semanas detrás de RF-13 y RF-17, que avanzaban bien. |
| Herramientas | C5. Simulador limitado | El simulador del almacenamiento de imágenes montado en [ACT-03] #87 aceptaba un archivo por petición. Las pruebas de la carga de varias fotos fallaban por el simulador, y el equipo tardó en distinguir ese fallo de un error de su código. |
| Herramientas | C6. Cola sin configurar | En el entorno de pruebas el redimensionamiento corría de forma síncrona. Al activar la cola de tareas hubo que rehacer las pruebas de RF-16. |
| Estimación | C7. Productividad uniforme | El FPA mide el tamaño funcional, no la dificultad técnica. RF-16 se contó como dos entradas externas de complejidad media y baja (7 UFP), y RF-15 como una entrada de complejidad baja (3 UFP), descrita como "actualiza un atributo de Mascota" ([[06a-Intro-Estimacion]]). La complejidad del FPA depende de los datos que toca la función: ni la cola de tareas ni las notificaciones del cambio de estado pesan en el conteo, y a todas las funciones se les aplica la misma productividad. |

**Causas descartadas con los datos de los otros KPI de [[E2-03c-KPI-Implementacion]]:**
- **La revisión de pares no frenó la actividad.** El KPI-2 (espera por revisión) tuvo una mediana de 9 h, por encima de la meta de 8 h pero por debajo del umbral de 12 h.
- **Los criterios de calidad no generaron un retrabajo anormal.** El KPI-3 (rechazo en integración continua) fue del 25 %, por debajo del umbral del 35 %.
- **Los requisitos no cambiaron.** Los cinco RF de MOD-04 tenían sus criterios validados antes de empezar (KPI-1 de [[E2-03d-KPI-Definicion-Requisitos]] = 100 %).

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa: **C3, C4, C7 y C1**. Son las que explican por qué el sobrecosto de RF-16 no se previó ni se detectó a tiempo. C5 y C6 se analizan dentro de la cadena, porque una prueba técnica previa las habría revelado.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué el retraso proyectado de ACT-07 llegó a 3,5 días hábiles? | Porque RF-16 (gestionar fotografías) consumió 85 % más horas de las estimadas y retrasó el inicio de RF-14 y RF-15. |
| 2 | ¿Por qué RF-16 consumió 85 % más horas? | Porque usaba la cola de tareas y el almacenamiento de objetos, que los tres desarrolladores no conocían (C1), y porque el simulador y el entorno de pruebas no estaban preparados para varias fotos (C5 y C6). Todo se resolvió por ensayo y error durante la construcción. |
| 3 | ¿Por qué esos problemas aparecieron durante la construcción y no antes? | Porque nadie probó esos componentes antes de empezar la actividad. La arquitectura definió qué usar, pero no se comprobó cómo usarlo en el código ni con las herramientas del entorno (C3). |
| 4 | ¿Por qué no se probaron antes? | Porque la actividad se estimó y se planificó por módulo completo, con productividad uniforme, y nada indicaba que RF-16 tuviera más riesgo técnico que un formulario simple (C7). El seguimiento por horas totales tampoco lo mostró a tiempo (C4). |
| 5 | ¿Por qué nada lo indicaba? | Porque la estrategia de implementación no exige identificar los componentes técnicos nuevos de una actividad crítica, ni hacerles una prueba técnica, ni estimarlos por separado antes de comprometer su fecha. **Es una regla del proceso que el equipo puede cambiar.** |

### 1.3 Hipótesis de causa raíz

**El proceso de implementación permite iniciar y estimar una actividad crítica sin haber probado antes los componentes técnicos que el equipo no conoce.** Por eso la dificultad técnica no entra en la estimación, aparece durante la construcción y se detecta tarde, porque el seguimiento no separa las funciones.

La hipótesis agrupa C1, C3, C4 y C7 porque son caras de un mismo vacío: con una prueba técnica previa, el conocimiento se habría transferido (C1), la estimación se habría corregido (C7), los problemas del simulador y de la cola habrían aparecido antes (C5 y C6) y la función de riesgo se habría seguido por separado (C4). C2 se considera secundaria: explica demoras de horas, no de días.

Si la hipótesis es correcta, las funciones construidas después de una prueba técnica deben tener un error de estimación mucho menor que RF-16.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| **Contención (no ataca la causa raíz).** Reasignar un desarrollador de [ACT-06] #90, que va adelantada y tiene 6 días de holgura, a ACT-07 durante 5 días hábiles, según la regla de [[08a-PMP]] §6.3. | Líder del proyecto | Del 23 al 31 de marzo de 2027 |
| **A1.** Hacer una prueba técnica de máximo un día del ciclo de estados de la mascota (RF-15), la función pendiente con más riesgo técnico. Con ella se resuelven las dudas de diseño antes de construirla. | Líder técnico, con un desarrollador de ACT-07 | 23 de marzo de 2027 |
| **A2.** Reestimar por función, con tres valores (optimista, más probable y pesimista), el trabajo pendiente de ACT-07 (RF-14 y RF-15), usando lo aprendido en la prueba técnica. | Responsable de ACT-07 | 23 de marzo de 2027 |
| **A3.** Corregir el simulador del almacenamiento para que acepte varios archivos y configurar la cola de tareas en el entorno de pruebas. | Desarrollador responsable de [ACT-03] | 24 de marzo de 2027 |
| **A4.** Hacer una sesión de 2 h en la que el líder técnico enseñe a los tres desarrolladores de ACT-07 a usar la cola de tareas y el almacenamiento de objetos. | Líder técnico | 24 de marzo de 2027 |
| **A5.** Reportar el KPI-1 por función abierta, además del total del módulo. | Responsable de ACT-07 | Desde la medición del 24 de marzo de 2027 |

- **Valor del KPI que se espera alcanzar:** retraso proyectado ≤ 0 días hábiles al cierre de ACT-07 (1 de abril de 2027), es decir, la meta del KPI-1. Como valor intermedio, en la medición siguiente el KPI debe volver por debajo del umbral (≤ 2,5 días). Para comprobar la hipótesis, el error de estimación de RF-15 debe quedar por debajo del 20 %.

## 2. Hacer

El plan se ejecutó como piloto sobre las funciones pendientes de ACT-07, sin cambiar todavía la estrategia de implementación de los demás módulos.

El martes 23 de marzo, primer día hábil después del festivo de San José, el líder del proyecto movió a un desarrollador de MOD-03 a MOD-04. Ese mismo día, el líder técnico y un desarrollador de ACT-07 hicieron la prueba técnica del ciclo de estados (A1). Construyeron un prototipo desechable con las transiciones *disponible → en proceso de adopción → adoptada* y la regla que impide editar una mascota en proceso. Encontraron que el cambio de estado debía notificar a los adoptantes con solicitudes abiertas, lo que requería una tarea en la cola. Con esa información, el responsable de ACT-07 reestimó RF-15 en 40 h, frente a las 23 h que le correspondían por el FPA (3 UFP × 7,73 h/UFP) (A2).

El 24 de marzo se corrigió el simulador y se configuró la cola en el entorno de pruebas (A3). Esa tarde se hizo la sesión de transferencia (A4).

**Desviaciones:**
- La prueba técnica tomó un día y medio, no uno, porque la corrección del simulador (A3) se necesitaba antes de poder probar la notificación con fotos.
- A la sesión de transferencia solo asistieron dos de los tres desarrolladores. El tercero estaba terminando RF-16 y recibió la grabación.
- Los festivos de Semana Santa (25 y 26 de marzo) obligaron a adelantar la medición semanal del KPI al miércoles 24 de marzo.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 3,5 días hábiles (19 de marzo de 2027) | ≤ 0 días hábiles | 1,0 día hábil el 24 de marzo y **0 días hábiles** al cierre de ACT-07, el 1 de abril de 2027 |

- **Comparación con la línea base y con la meta:** el KPI bajó de 3,5 a 1,0 día hábil en la primera medición, por debajo del umbral de 2,5. Al cierre, ACT-07 terminó en su fecha esperada (X = 0), lo que cumple la meta, y ACT-08 empezó a tiempo. Datos de apoyo:

  | Función | ¿Tuvo prueba técnica previa? | Horas estimadas | Horas reales | Error de estimación |
  |---|---|---:|---:|---:|
  | RF-16 Gestionar fotografías (7 UFP) | No | 54 | 100 | +85 % |
  | RF-15 Actualizar estado (3 UFP), contra la estimación del FPA | Sí | 23 | 43 | +87 % |
  | RF-15 Actualizar estado, contra la reestimación de A2 | Sí | 40 | 43 | **+8 %** |

- **¿Se confirma la hipótesis?** **Sí, con una salvedad.** El KPI no basta por sí solo para confirmarla, porque parte de la recuperación se debe a la persona reasignada, que es una acción de contención. La prueba de la hipótesis está en la tabla de apoyo:
  - Con la estimación del FPA, RF-15 habría tenido un error tan alto como RF-16 (+87 % frente a +85 %). Su dificultad técnica no estaba en el FPA.
  - Tras la prueba técnica y la reestimación, el error bajó al 8 %, por debajo del 20 % esperado.

  Es decir, la prueba técnica previa sí lleva la dificultad técnica a la estimación. La salvedad es que el dato viene de una sola función. Por eso se recomienda seguir midiendo el error por función en el incremento 2.

## 4. Actuar

**Si la mejora es suficiente**, indique qué se **estandariza**:

La mejora es suficiente: se alcanzó la meta y se confirmó la hipótesis. Se estandariza lo siguiente:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| [[07d-Proceso-Implementacion]], tarea a.1 (estrategia de implementación) | Se agrega un criterio de entrada para las actividades críticas: antes de empezar, el equipo identifica los componentes técnicos que no ha usado en el proyecto. Si hay alguno, hace una prueba técnica de máximo un día y estima por separado las funciones que lo usan. |
| [[08a-PMP]] §5.1.1 (plan de estimación) | Para las funciones con componentes técnicos nuevos, la estimación del FPA se complementa con una estimación de tres valores hecha después de la prueba técnica. |
| [[08a-PMP]] §6.3 (plan de control del cronograma) | El KPI-1 de Implementación se reporta por función abierta, además del total de la actividad. |
| [[08a-PMP]] §4.2 (plan de mejora de procesos) | Se registra el ciclo PDCA como el mecanismo formal de mejora del proyecto, que se activa cuando un KPI del Paso 3 cruza su umbral. Así se cubre en parte la brecha que el plan reconocía. |
| Plantilla de las actividades del cronograma (issues `[ACT-XX]`) | Se agrega una casilla: "Componentes técnicos nuevos identificados y prueba técnica realizada (o "no aplica")". |
| Prácticas del equipo | La prueba técnica previa se adopta como práctica de mejora continua ([[E2-05a-Practicas-Mejora-Continua]]). La regla se aplica primero a [ACT-13] #97 (MOD-07 Comunicación), la siguiente actividad crítica con componentes nuevos: mensajería y notificaciones por correo. |

**Si no lo es**, registre la lección aprendida y describa el siguiente ciclo propuesto (no es necesario simularlo):

- **Lección aprendida:** no aplica, porque la mejora fue suficiente. Queda una lección complementaria: el FPA mide bien el tamaño, pero no la dificultad técnica. Cuando una función usa algo que el equipo no conoce, una prueba técnica corta vale más que cualquier factor de ajuste.
- **Siguiente ciclo propuesto:** no se requiere. Si en el incremento 2 el error de estimación de las funciones con prueba técnica superara el 20 %, se abriría un nuevo ciclo sobre la calidad de las propias pruebas técnicas.
