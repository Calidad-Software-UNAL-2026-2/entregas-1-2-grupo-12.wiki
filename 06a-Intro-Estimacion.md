# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

### 1. Introducción

PetAdopt tiene un plazo fijo de seis meses, un alcance de 40 requisitos funcionales y 17 no funcionales, y un modelo de ciclo de vida incremental con tres incrementos ([[04c-Modelo-Ciclo-Vida]]). Con esas condiciones, la planificación debe responder una pregunta concreta: ¿cabe el trabajo en el plazo con el equipo disponible y, si cabe, con cuánto margen?

Para responderla, el equipo estima el tamaño y el esfuerzo con dos técnicas independientes. El Análisis de Puntos de Función (FPA) mide el tamaño funcional a partir de los requisitos. El Planning Poker estima por juicio colectivo de los cinco desarrolladores. Con el esfuerzo estimado se construye el cronograma: los elementos 1.2 a 1.6 de la EDT ([[04b-Declaracion-Alcance]]) son los hitos, y sus paquetes de trabajo dan origen a las actividades, que se analizan con PERT y ruta crítica y se visualizan como diagrama de Gantt en la vista "Roadmap" del Project. Finalmente, el presupuesto suma el costo laboral, la infraestructura y las reservas de contingencia y de gestión, y se presenta como curva S ([[06b-Presupuesto-Curva-S]]).

El ejercicio aplica el proceso 6.3.1 de ISO/IEC/IEEE 12207:2017 y el área de proceso Planificación del Proyecto (PP) del CMMI. Las citas textuales se toman de la norma (pp. 38–40) y del documento del curso *Una Introducción a CMMI* (p. 17). Igual que en [[05a-Intro-Gestion-Riesgos]], el *tailoring* decide qué hará el proyecto durante sus seis meses, no qué alcanza a hacerse en esta entrega.

### 2. Tailoring de ISO/IEC/IEEE 12207:2017

#### 2.1 Proceso seleccionado: 6.3.1 Project Planning process

| Cláusula | Cita textual de la norma | Pertinencia para PetAdopt |
|---|---|---|
| 6.3.1.1 Purpose | "The purpose of the Project Planning process is to produce and coordinate effective and workable plans." | Con un plazo fijo y un esfuerzo estimado muy cercano a la capacidad del equipo, un plan que no sea realizable compromete el contrato desde el inicio. |
| 6.3.1.2 a) | "Objectives and plans are defined." | Cronograma por hitos y presupuesto con reservas. |
| 6.3.1.2 b) | "Roles, responsibilities, accountabilities, and authorities are defined." | Roles del equipo de seis integrantes y responsables de cada actividad. |
| 6.3.1.2 c) | "Resources and services necessary to achieve the objectives are formally requested and committed." | Equipo, hosting y servicios externos (INT-01 a INT-04). |
| 6.3.1.2 d) | "Plans for the execution of the project are activated." | El plan se activa con la firma del contrato y se ejecuta por incrementos. |

La cláusula 6.3.1.3 establece: *"The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Project Planning process."*

#### 2.2 Actividad a) "Define the project."

Esta actividad ya se aplicó en los Pasos 3 y 4, siguiendo el ejemplo de referencia [[04a-Tailoring-Normativo-Planificacion-Proyecto]]. Sus resultados son las entradas de este ejercicio:

| Tarea | Cita textual | Dónde quedó aplicada |
|---|---|---|
| a.1 | "Identify the project objectives and constraints." | [[04b-Declaracion-Alcance]], secciones 1 y 2 |
| a.2 | "Define the project scope as established in the agreement." | [[04b-Declaracion-Alcance]], secciones 3 y 4 |
| a.3 | "Define and maintain a life cycle model that is comprised of stages using the defined life cycle models of the organization." | [[04c-Modelo-Ciclo-Vida]] |
| a.4 | "Establish a work breakdown structure (WBS) based on the deliverable products or the evolving architecture of the software system." | [[04b-Declaracion-Alcance]], sección 6 (EDT orientada a entregables) |
| a.5 | "Define and maintain the processes that will be applied on the project." | [[03a-Mapa-Procesos-Caracterizacion]] (selección y *tailoring* de los 19 procesos) y páginas de *tailoring* 05a, 06a y 07a a 07e |

#### 2.3 Actividad b) "Plan project and technical management."

Es la actividad central de este paso.

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| b.1 | "Define and maintain a project schedule based on management and technical objectives and work estimates." | **Se aplica** | El cronograma se construye a partir del esfuerzo estimado (FPA y Planning Poker). La nota de la tarea pide incluir duración, dependencias, hitos y reservas de cronograma: cada actividad `[ACT-XX]` registra sus predecesoras y su PERT; los hitos son los elementos 1.2 a 1.6 de la EDT; la ruta crítica se marca con el label `ruta-critica`. |
| b.2 | "Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs." | **Se aplica** | Los criterios de las compuertas son los seis criterios de paso entre incrementos de [[04c-Modelo-Ciclo-Vida]]. Cada hito tiene fecha de entrega en su Milestone. Las dependencias externas principales son los servicios INT-01 a INT-04 y la participación de los refugios piloto (RSG-08). |
| b.3 | "Define the costs and plan a budget." | **Se aplica** | Costo laboral = esfuerzo × tarifa, más infraestructura y servicios externos, más reservas de contingencia y de gestión. La nota de la tarea menciona reservas para la gestión de riesgos: la reserva de contingencia se dimensiona con los riesgos de nivel alto del Registro de Riesgos. |
| b.4 | "Define roles, responsibilities, accountabilities, and authorities." | **Se aplica parcialmente** | Se definen los roles del equipo de seis personas (cinco desarrolladores y un analista de pruebas) y el responsable de cada actividad. La adquisición de personal se limita a vincular al analista de pruebas desde el inicio, como resultado del ajuste de SP 3.2. No se planifica desarrollo de habilidades (parte de la nota de la tarea), porque el equipo ya domina la tecnología del enunciado (Django y SQL). |
| b.5 | "Define the infrastructure and services required." | **Se aplica** | Entornos de desarrollo, pruebas y producción (EDT 1.2.3), hosting con acuerdo de nivel de servicio (RSG-15) y servicios externos INT-01 a INT-04, con su costo en el presupuesto. |
| b.6 | "Plan the acquisition of materials and enabling systems and services supplied from outside the project." | **Se aplica parcialmente** | Solo se adquieren servicios en la nube por suscripción (hosting, correo, geocodificación, almacenamiento de imágenes, monitoreo). No se planifica un proceso formal de solicitud y selección de proveedores, porque son servicios comerciales con condiciones estándar. |
| b.7 | "Generate and communicate a plan for project and technical management and execution, including reviews." | **Se aplica** | El plan se consolida en el PMP (Paso 8, [[08a-PMP]]), que sigue la ISO/IEC/IEEE 16326 como indica la nota de la tarea. Las revisiones son los puntos de control entre incrementos. |

#### 2.4 Actividad c) "Activate the project."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| c.1 | "Obtain approval to start the project." | **Se aplica (adaptada)** | La nota de la tarea remite al proceso de Gestión del Portafolio, que no se seleccionó en el Paso 3. En PetAdopt la aprobación para iniciar es la firma del contrato (6.1.2, [[08b-Contrato]]). |
| c.2 | "Submit requests and obtain commitments for necessary resources to perform the project." | **Se aplica** | Al inicio se confirman la dedicación de los seis integrantes y la contratación del hosting y de los servicios externos. |
| c.3 | "Implement project plans." | **Se aplica** | El plan se ejecuta por incrementos; su avance se controla en los puntos de control (6.3.2). |

#### 2.5 Resumen del tailoring de ISO/IEC/IEEE 12207

| Decisión | Tareas | Cantidad |
|---|---|---:|
| Aplicada en los Pasos 3 y 4 | a.1, a.2, a.3, a.4, a.5 | 5 |
| Se aplica | b.1, b.2, b.3, b.5, b.7, c.1 (adaptada), c.2, c.3 | 8 |
| Se aplica parcialmente | b.4, b.6 | 2 |
| No se aplica | — | 0 |

**Referencia:** ISO/IEC/IEEE 12207:2017, *Systems and software engineering — Software life cycle processes*, cláusula 6.3.1, pp. 38–40.

### 3. Tailoring de CMMI

#### 3.1 Área de proceso seleccionada: Planificación del Proyecto (PP)

Se selecciona el área **Planificación del Proyecto (PP)**, del nivel de madurez 2. Según el material del curso, *"Esta área de proceso tiene como propósito establecer y mantener el plan que será empleado para ejecutar y monitorear el proyecto"*. Varias de sus prácticas ya se aplicaron en el Paso 4 (04a las trató como preliminares); aquí se completan las de estimación, cronograma y presupuesto.

#### 3.2 Objetivos y prácticas específicas

| Objetivo / práctica | Cita textual | Decisión | Justificación |
|---|---|---|---|
| **SG 1 Establecer estimaciones** | "Se realizan y mantienen estimaciones de las magnitudes del proyecto." | **Se aplica** | Base del cronograma y del presupuesto. |
| SP 1.1 | "Estimar el alcance del proyecto" | **Aplicada en el Paso 4** | La EDT de [[04b-Declaracion-Alcance]] es la entrada de la estimación. |
| SP 1.2 | "Estimar atributos de las tareas y de los productos del proyecto" | **Se aplica** | El tamaño del producto se mide con FPA (350 PF ajustados), por requisito y por incremento. |
| SP 1.3 | "Definir el ciclo de vida del proyecto" | **Aplicada en el Paso 4** | Modelo incremental de [[04c-Modelo-Ciclo-Vida]]. |
| SP 1.4 | "Estimar esfuerzo y costo del proyecto" | **Se aplica** | Esfuerzo con FPA y factor de productividad; contraste con Planning Poker; costo con la tarifa del equipo. |
| **SG 2 Desarrollar el plan de proyecto** | "Se establece y mantiene un plan de proyecto que es empleado para administrar el proyecto." | **Se aplica** | Cronograma, presupuesto y su consolidación en el PMP. |
| SP 2.1 | "Establecer el cronograma y el presupuesto del proyecto" | **Se aplica** | Milestones, actividades con PERT y ruta crítica, vista Roadmap y presupuesto con curva S. |
| SP 2.2 | "Identificar los riesgos del proyecto" | **Aplicada en el Paso 5** | El Registro de Riesgos dimensiona la reserva de contingencia. |
| SP 2.3 | "Planificar la administración de datos del proyecto" | **No se aplica** | Los datos del proyecto ya se administran en la wiki, los Issues y el Project bajo la gestión de la configuración (6.3.5); no se justifica un plan separado. |
| SP 2.4 | "Planificar recursos necesarios para el proyecto" | **Se aplica** | Seis integrantes con roles definidos (cinco desarrolladores y un analista de pruebas), entornos, hosting y servicios externos. |
| SP 2.5 | "Planificar la adquisición de conocimiento y habilidades" | **No se aplica** | El equipo ya domina las tecnologías del enunciado; no se prevén brechas que requieran un plan de capacitación. |
| SP 2.6 | "Planificar la participación de los interesados en el proyecto" | **Se aplica parcialmente** | Se limita a la participación del cliente en los puntos de control y de los refugios piloto en la validación. |
| SP 2.7 | "Establecer el plan del proyecto" | **Se aplica en el Paso 8** | El PMP consolida todos los planes. |
| **SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto** | "Los compromisos con el plan están formalmente establecidos y son mantenidos a lo largo del proyecto." | **Se aplica parcialmente** | El compromiso formal se obtiene con el contrato. |
| SP 3.1 | "Revisar todos los planes que puedan afectar al proyecto" | **Se aplica** | El cronograma se revisa contra el Registro de Riesgos y los criterios de paso de 04c. |
| SP 3.2 | "Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles" | **Se aplica** | Es crítica en PetAdopt: con cinco personas el cronograma no cabía en el plazo, y el plan se ajustó a seis personas con jornada de 42 horas semanales (sección 4). |
| SP 3.3 | "Obtener compromisos respecto al plan" | **Se aplica parcialmente** | Se obtiene con la firma del contrato y con el acta de cada incremento; no hay otros interesados internos que deban comprometerse. |

#### 3.3 Objetivo y prácticas genéricas

Se selecciona el objetivo genérico **GG 2 "Institucionalizar un proceso administrado"**.

| Práctica | Cita textual | Decisión | Justificación |
|---|---|---|---|
| GP 2.1 | "Establecer políticas organizacionales" | **Se aplica parcialmente** | La política se reduce a las reglas de esta página: dos técnicas de estimación, PERT para cada actividad y reservas explícitas. |
| GP 2.2 | "Planificar el proceso" | **Se aplica** | Secuencia definida: estimar, construir el cronograma, presupuestar y ajustar. |
| GP 2.3 | "Proveer Recursos" | **Se aplica** | Hoja de cálculo de estimación, Milestones, formulario *Actividad de cronograma* y vista Roadmap. |
| GP 2.4 | "Asignar responsabilidades" | **Se aplica** | Un líder mantiene el cronograma; cada actividad tiene un responsable (Assignee). |
| GP 2.5 | "Entrenar al personal" | **Se aplica parcialmente** | Lectura previa del material de clase de FPA y Planning Poker antes de la sesión de estimación. |
| GP 2.6 | "Administrar la configuración" | **Se aplica** | La hoja de estimación se versiona en la wiki; los Issues y los Milestones conservan su historial. |
| GP 2.7 | "Identificar e involucrar a los interesados" | **Se aplica** | El cliente aprueba los hitos y su fecha. |
| GP 2.8 | "Monitorear y controlar los procesos" | **Se aplica** | El avance real se compara con la vista Roadmap en cada punto de control (6.3.2). |
| GP 2.9 | "Evaluar adhesión objetivamente" | **Se aplica parcialmente** | Un integrante distinto del que estimó revisa los cálculos de PERT y de la ruta crítica. |
| GP 2.10 | "Revisar el estado con la alta gerencia" | **Se aplica parcialmente** | Sin alta gerencia distinta del equipo; el estado se presenta al cliente en los puntos de control. |

**Referencia:** Axentia. *Una Introducción a CMMI*. Material del curso: GG 2, p. 12; Planificación del Proyecto (PP), p. 17. Igual que en 05a, la nomenclatura es la del documento del curso.

### 4. Narrativa integrada de implementación

El equipo institucionalizó la planificación como un proceso administrado (**GG 2**). Fijó como reglas internas usar dos técnicas de estimación, aplicar PERT a cada actividad y declarar reservas explícitas (**GP 2.1**). Definió la secuencia del trabajo: estimar, construir el cronograma, presupuestar y ajustar (**GP 2.2**). Declaró como recursos la hoja de cálculo de estimación, los Milestones, el formulario *Actividad de cronograma* y la vista Roadmap (**GP 2.3**), y antes de estimar repasó el material de clase sobre FPA y Planning Poker (**GP 2.5**).

**Estimación del tamaño y del esfuerzo.** Con el alcance y la EDT del Paso 4 como entrada (**a.1** a **a.5**, **SP 1.1**, **SP 1.3**), el equipo midió el tamaño del producto con FPA (**SP 1.2**). De los 40 RF identificó 49 procesos elementales y 14 archivos lógicos, que suman 307 puntos de función sin ajustar. Con 14 características generales del sistema, que reflejan los umbrales exigentes de rendimiento, usabilidad y operación, el factor de ajuste fue 1,14, y el tamaño, 350 puntos de función. Con un factor de productividad de 12 horas por punto, el esfuerzo técnico estimado es de 4.200 horas; sumando un 10 % de gestión del proyecto, el total es de 4.620 horas, unos 25,4 meses-persona a 42 horas semanales (**SP 1.4**). En paralelo, los cinco desarrolladores estimarán las 40 historias con Planning Poker en una sesión del equipo. Las dos técnicas se contrastan por duración y no por horas, porque los puntos de historia no se convierten en tiempo con una tasa fija.

**Ajuste del plan a los recursos.** El equipo comparó el esfuerzo con su capacidad. Con el supuesto inicial de cinco personas a 160 horas mensuales, el esfuerzo ocupaba el 96 % de la capacidad, y al construir el cronograma con PERT y ruta crítica la duración esperada resultó de unos 136 días hábiles, frente a los 121 que deja el plazo una vez descontados los festivos (**SP 3.2**). En lugar de bajar el factor de productividad para ganar holgura, el equipo mantuvo la estimación y ajustó los recursos: amplió el equipo del proyecto a seis personas, cinco desarrolladores y un analista de pruebas, con la jornada máxima legal de 42 horas semanales (Ley 2101 de 2021). Con ese ajuste, la capacidad es de 6.098 horas, el esfuerzo ocupa el 76 % y la ruta crítica esperada es de 114,5 días hábiles, con una probabilidad cercana al 93 % de terminar dentro del plazo. Como la jornada ya está en el máximo legal, las horas extra no son una salida ante un retraso. Por eso el equipo revisó el cronograma contra el Registro de Riesgos y los criterios de paso de 04c (**SP 3.1**), mantuvo como riesgo alto el retraso del incremento 1, que concentra el 46 % del esfuerzo (RSG-07), y conservó la regla de renegociar el alcance del incremento 3 antes que recortar las pruebas finales.

**Cronograma.** Con los elementos 1.2 a 1.6 de la EDT como hitos, el equipo creó un Milestone por hito, y los criterios de las compuertas son los criterios de paso de 04c (**b.2**). Cada paquete de trabajo dio origen a una actividad, de `[ACT-01]` a `[ACT-24]`, con sus predecesoras, su esfuerzo asignado y su estimación PERT de tres valores en días hábiles (**b.1**, **SP 2.1**). El valor más probable sale del esfuerzo y de las personas asignadas; el optimista es el 80 % de ese valor, y el pesimista, el 150 % o el 175 % en las actividades expuestas a riesgos altos. Con esos datos se calculó la ruta crítica, cuyas 17 actividades llevan el label `ruta-critica`, y el resultado se organizó en semanas a partir del 1 de febrero de 2027: el fin esperado es el 22 de julio, en la semana 25, con una reserva de 6,5 días hábiles frente al plazo. Cada actividad tendrá un responsable, que el equipo asigna al repartir el trabajo (**b.4**, **GP 2.4**), y tiene fechas de inicio y fin, con las que la vista Roadmap la dibuja como una barra del diagrama de Gantt.

**Presupuesto.** El costo laboral resultará de multiplicar el esfuerzo por la tarifa de COP 70.000 por hora (**b.3**). A él se sumarán el hosting y los servicios externos (**b.5**, **b.6**, **SP 2.4**) y dos reservas: una de contingencia, dimensionada con los riesgos de nivel alto del Registro de Riesgos (**SP 2.2**), y una de gestión para imprevistos no identificados. El presupuesto se distribuirá en el tiempo según el cronograma y se presentará como curva S en [[06b-Presupuesto-Curva-S]].

**Compromiso, activación y control.** El plan se consolida en el PMP (**b.7**, **SP 2.7**) y se compromete con la firma del contrato, que es la aprobación para iniciar el proyecto (**c.1**, **SG 3**, **SP 3.3**). Al iniciar, el equipo confirma la dedicación de sus integrantes y contrata los servicios externos (**c.2**), y el cliente aprueba los hitos (**SP 2.6**, **GP 2.7**). Durante la ejecución (**c.3**), el avance real se compara con la vista Roadmap en cada punto de control (**GP 2.8**, **GP 2.10**). Un integrante distinto del que estimó revisa los cálculos de PERT y de la ruta crítica (**GP 2.9**), y los Issues, los Milestones y la hoja de estimación conservan el historial de cada cambio (**GP 2.6**).

---

## Estimación de esfuerzos (FPA + Planning Poker)

El detalle completo está en la hoja de cálculo adjunta, que calcula todos los resultados con fórmulas a partir de sus supuestos:

[PetAdopt-Estimacion-Esfuerzos.xlsx](https://github.com/user-attachments/files/36345953/PetAdopt-Estimacion-Esfuerzos.xlsx)


### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 350 PF ajustados (UFP 307 × VAF 1,14) → 4.200 h técnicas + 420 h de gestión = **4.620 h** (25,4 meses-persona) | 49 procesos elementales (31 EI, 5 EO, 13 EQ) y 14 archivos lógicos (12 ILF, 2 EIF). Productividad de 12 h/PF (sesión 6: sistema empresarial mediano, 10–15 h/PF). Reparto: incremento 1, 46 %; incremento 2, 38 %; incremento 3, 16 %. Utiliza el 76 % de la capacidad del equipo: 6.098 h, con seis personas, 121 días hábiles y 42 h por semana. |
| Cronograma (PERT + CPM) | 114,5 días hábiles esperados (σ = 4,3) → fin esperado el 22 de julio de 2027 | 24 actividades, 17 en la ruta crítica. Reserva de 6,5 días hábiles frente a los 121 disponibles; probabilidad de cumplir el plazo ≈ 93 %. Detalle en las pestañas `Crono_*` de la hoja y en la vista Roadmap. |
| Planning Poker | 169 puntos de historia (incremento 1: 79; incremento 2: 62; incremento 3: 28), que reparten el tamaño casi igual que el FPA: la diferencia por incremento es de 3 puntos porcentuales o menos. Los puntos cubren solo las 40 historias, es decir, el trabajo de los incrementos, que en el cronograma ocupa 82,7 días hábiles (16,5 semanas, de ACT-05 a ACT-20). Con sprints de 2 semanas caben 8,3 sprints, así que el cronograma exige una **velocidad de unos 20 puntos por sprint** (4 por desarrollador; 21,9 en el incremento 1, 18,3 en el 2 y 21,8 en el 3) | **Sesión parcialmente simulada:** la Ronda 1 del integrante 1 es la registrada en la hoja y la del integrante 2 (JLopezSep) es su estimación individual del 14 de diciembre, que suma 168 puntos frente a los 169 del consenso; las cartas de los integrantes 3 a 5, la Ronda 2 (en 16 historias; en otras 3 queda pendiente) y los consensos son simulados.y los consensos son simulados. Historias de referencia: RF-07 = 2 puntos y RF-18 = 5 puntos. La estimación vigente del proyecto es la del FPA. Los puntos no se convierten en horas: la velocidad real se mide en los dos primeros sprints del incremento 1 y se compara con los 20 puntos requeridos; si es menor, se reestima el cronograma, como alerta temprana de RSG-07 y del KPI-1 de [[E2-03c-KPI-Implementacion]]. Detalle en las pestañas `PP_Sesion` y `PP_Resultado`. |

### Cómo leer el resultado del Planning Poker

El Planning Poker y el FPA miden el tamaño de forma independiente (puntos de historia relativos y puntos de función), y llegan a un reparto casi igual entre incrementos:

| Incremento | Puntos de historia | % de los puntos | UFP (FPA) | % de los UFP | Diferencia |
|---|---|---|---|---|---|
| 1 · Publicar y buscar | 79 | 46,7 % | 134 | 44,7 % | +2,1 pp |
| 2 · Adoptar | 62 | 36,7 % | 118 | 39,3 % | −2,6 pp |
| 3 · Comunidad | 28 | 16,6 % | 48 | 16,0 % | +0,6 pp |
| **Total** | **169** | | **300** | | |

Los UFP por incremento suman 300 porque los 7 de MOD-00 se construyen en la base técnica, igual que en la hoja `Crono_Esfuerzo`.

Los puntos de historia no se convierten en horas (material de clase de Planning Poker). La relación con el tiempo se da por la **velocidad**, que solo se conoce cuando el equipo termina sus primeros sprints. Por eso, en lugar de suponer una velocidad, la hoja `PP_Resultado` calcula la que exige el cronograma:

- Los 169 puntos cubren las 40 historias, es decir, solo los incrementos, de ACT-05 a ACT-20: 82,7 días hábiles, o 16,5 semanas.
- Con sprints de 2 semanas caben 8,3 sprints, así que la **velocidad requerida es de 20,4 puntos por sprint** (unos 4 por desarrollador). Por incremento es de 21,9, 18,3 y 21,8.

**Cómo se usa en el proyecto:** al cerrar los dos primeros sprints del incremento 1 se compara la velocidad observada con 20 puntos por sprint. Si es menor, se reestima el cronograma antes de que el retraso llegue a la ruta crítica. Es una alerta temprana de RSG-07 y del KPI-1 de [[E2-03c-KPI-Implementacion]].

*Sesión parcialmente simulada:* la Ronda 1 tiene las cartas reales de los integrantes 1 y 2; las de los integrantes 3 a 5, la Ronda 2 y los consensos son simulados (ver la observación de la tabla). La estimación vigente es la del FPA.

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
