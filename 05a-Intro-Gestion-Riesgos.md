# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## 1. Introducción a la gestión de riesgos

La gestión de riesgos del proyecto PetAdopt tiene como propósito identificar, analizar y establecer estrategias de respuesta frente a los eventos inciertos que puedan afectar el cumplimiento de los objetivos del proyecto, considerando aspectos relacionados con el alcance, cronograma, presupuesto, seguridad, calidad y funcionamiento de la plataforma.

Dado que PetAdopt es una plataforma web orientada a facilitar los procesos de adopción de mascotas, se prestará especial atención a los riesgos asociados con la protección de datos personales, la confiabilidad de la información publicada por los refugios, la disponibilidad de los servicios y la correcta ejecución de los procesos de adopción.

Para desarrollar esta gestión se realizará un ejercicio de adaptación normativa (tailoring), tomando como referencia el proceso de gestión de riesgos de ISO/IEC/IEEE 12207:2017 y las prácticas pertinentes del CMMI. La aplicación de estos referentes se ajustará al alcance del proyecto (seis meses, modelo incremental de tres incrementos) y a los recursos disponibles del equipo.

Los riesgos identificados serán documentados en un registro centralizado mediante GitHub Issues. Cada riesgo tendrá un responsable, una valoración cualitativa de probabilidad e impacto, una estrategia de respuesta y un plan de acción. El registro permitirá establecer una línea base para apoyar las decisiones de planificación y servir como referencia durante la ejecución del proyecto.

**Criterio de las decisiones.** El *tailoring* decide qué hará el proyecto PetAdopt durante sus seis meses de ejecución, no qué alcanza a hacerse en esta entrega. Una tarea se marca como parcial o no aplicable solo cuando el proyecto la adapta o la omite por una razón propia de su contexto.

## 2. Tailoring de ISO/IEC/IEEE 12207:2017

### 2.1 Proceso seleccionado: 6.3.4 Risk Management process

Se selecciona el proceso **6.3.4 Risk Management process**, del grupo de procesos de gestión técnica. Es el mismo proceso de apoyo que el mapa de procesos del Paso 3 ([[03a-Mapa-Procesos-Caracterizacion]]) ya había incluido, y en el modelo de ciclo de vida ([[04c-Modelo-Ciclo-Vida]]) se ejecuta de forma continua y se reevalúa en cada punto de control entre incrementos.

| Cláusula | Cita textual de la norma | Pertinencia para PetAdopt |
|---|---|---|
| 6.3.4.1 Purpose | "The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually." | Un proyecto de seis meses que maneja datos personales de adoptantes, depende de cuatro servicios externos y tiene umbrales de calidad no negociables necesita gestionar sus riesgos de forma continua, no solo al inicio. |
| 6.3.4.2 a) | "Risks are identified." | Se obtiene con el Registro de Riesgos inicial (línea base). |
| 6.3.4.2 b) | "Risks are analyzed." | Cada riesgo recibe probabilidad, impacto y nivel. |
| 6.3.4.2 c) | "Risk treatment options are identified, prioritized, and selected." | Cada riesgo de nivel medio o alto tiene una estrategia de respuesta. |
| 6.3.4.2 d) | "Appropriate treatment is implemented." | Los planes de acción se ejecutan dentro de los incrementos. |
| 6.3.4.2 e) | "Risks are evaluated to assess changes in status and progress in treatment." | El registro se reevalúa en cada punto de control (6.3.2). |

### 2.2 Actividades y tareas seleccionadas

La cláusula 6.3.4.3 establece: *"The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Risk Management process."* Se citan textualmente las cinco actividades y sus dieciséis tareas, con la decisión del equipo para cada una.

#### a) "Plan risk management."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| a.1 | "Define the risk management strategy." | **Se aplica (adaptada)** | La estrategia se define en la sección 3 de esta página. La nota de la tarea pide incluir el proceso de riesgos de los proveedores de la cadena de suministro. PetAdopt no subcontrata desarrollo, pero depende de cuatro servicios externos (INT-01 a INT-04, [[02e-Requisitos-Interfaz]]) que no comparten su gestión de riesgos con el proyecto. Por eso sus fallas se registran como riesgos propios del proyecto, en la categoría *Dependencias externas*. |
| a.2 | "Define and record the context of the Risk Management process." | **Se aplica (adaptada)** | El contexto lo forman los interesados ([[02b-Actores]]), los objetivos y restricciones ([[04b-Declaracion-Alcance]]) y las categorías de la sección 3.1. La nota 2 de la norma trata las oportunidades como un tipo de riesgo; en esta edición del plan el equipo gestiona solo amenazas, porque el alcance y el plazo están fijados por contrato. |

#### b) "Manage the risk profile."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| b.1 | "Define and record the risk thresholds and conditions under which a level of risk may be accepted." | **Se aplica** | Los umbrales y las condiciones de aceptación están en la sección 3.3: solo los riesgos de nivel bajo se aceptan sin plan de mitigación. |
| b.2 | "Establish and maintain a risk profile." | **Se aplica** | El perfil de riesgos es el conjunto de Issues con label `riesgo`, visto en la vista "Registro de Riesgos" del Project. Cada issue conserva su historial, que registra los cambios de estado que pide la nota de la tarea. |
| b.3 | "Periodically provide the relevant risk profile to stakeholders based upon their needs." | **Se aplica** | El perfil se presenta al cliente en cada punto de control entre incrementos y se resume en el acta de aceptación de cada incremento. |

#### c) "Analyze risks."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| c.1 | "Identify risks in the categories described in the risk management context." | **Se aplica** | La identificación recorre las categorías de la sección 3.1 sobre el modelo verbal, los requisitos, la EDT y el modelo incremental. |
| c.2 | "Estimate the likelihood of occurrence and consequences of each identified risk." | **Se aplica** | Con las escalas cualitativas de tres niveles del formulario *Riesgo* (sección 3.2). Como permite la rúbrica, no se hace análisis cuantitativo. |
| c.3 | "Evaluate each risk against its risk thresholds." | **Se aplica** | El nivel de cada riesgo (probabilidad × impacto) se compara con los umbrales de la sección 3.3. |
| c.4 | "For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures." | **Se aplica** | Todo riesgo de nivel medio o alto registra en su issue una estrategia (evitar, transferir, mitigar o aceptar) y un plan de acción. |

#### d) "Treat risks."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| d.1 | "Identify recommended alternatives for risk treatment." | **Se aplica** | Las alternativas quedan en el campo *Plan de acción* de cada issue. |
| d.2 | "Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable." | **Se aplica** | Las acciones preventivas se incorporan a los paquetes de trabajo del incremento correspondiente (EDT 1.3 a 1.5). Las que cambian alcance o plazo las decide el cliente en el punto de control. |
| d.3 | "When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed." | **Se aplica** | Un riesgo medio o alto que el cliente decida aceptar se marca como de prioridad alta en su issue y se revisa en todos los puntos de control siguientes. |
| d.4 | "Once a risk treatment is selected, coordinate management action." | **Se aplica** | La norma señala que puede aplicarse el proceso de Evaluación y control del proyecto; en PetAdopt la coordinación se hace en los puntos de control de 6.3.2 definidos en [[04c-Modelo-Ciclo-Vida]]. |

#### e) "Monitor risks."

| Tarea | Cita textual | Decisión | Adaptación y justificación |
|---|---|---|---|
| e.1 | "Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed." | **Se aplica** | Revisión obligatoria en cada punto de control y revisión extraordinaria ante un cambio de alcance, requisitos o cronograma. |
| e.2 | "Implement and monitor measures to evaluate the effectiveness of risk treatments." | **Se aplica parcialmente** | La efectividad se evalúa de forma cualitativa: se verifica si el disparador del riesgo se presentó y si su nivel bajó tras la acción. No se define un programa formal de métricas de riesgo, porque el proyecto no exige análisis cuantitativo y la medición del producto ya la cubre 6.3.7. |
| e.3 | "Continually monitor for the emergence of new risks and sources throughout the life cycle." | **Se aplica** | Cualquier integrante puede abrir un nuevo issue de riesgo en cualquier momento; su análisis se completa a más tardar en el siguiente punto de control. |

### 2.3 Resumen del tailoring de ISO/IEC/IEEE 12207

| Decisión | Tareas | Cantidad |
|---|---|---:|
| Se aplica | a.1 (adaptada), a.2 (adaptada), b.1, b.2, b.3, c.1, c.2, c.3, c.4, d.1, d.2, d.3, d.4, e.1, e.3 | 15 |
| Se aplica parcialmente | e.2 | 1 |
| No se aplica | — | 0 |

El proceso se conserva casi completo porque PetAdopt es un proyecto pequeño, pero con riesgos reales sobre datos personales, servicios de terceros y un plazo fijo. Las adaptaciones no eliminan tareas: ajustan su forma al contexto (proveedores como servicios externos, solo amenazas, evaluación cualitativa de la efectividad).

**Referencia:** ISO/IEC/IEEE 12207:2017, *Systems and software engineering — Software life cycle processes*, cláusula 6.3.4, pp. 44–46.

## 3. Estrategia de gestión de riesgos (tareas a.1, a.2 y b.1)

### 3.1 Categorías de riesgo

| Categoría | Qué cubre en PetAdopt |
|---|---|
| Seguridad y privacidad | Datos personales de adoptantes y refugios, formulario de idoneidad, cumplimiento de la Ley 1581 de 2012 |
| Rendimiento y disponibilidad | Umbrales de 3 s, 2 s, 99 % y 1.000 usuarios simultáneos |
| Usabilidad y accesibilidad | SUS ≥ 80 y WCAG 2.1 |
| Dominio de la adopción | Refugios o publicaciones fraudulentas, adopciones irresponsables, baja participación de los refugios |
| Dependencias externas | Correo, geocodificación, almacenamiento de imágenes y monitoreo (INT-01 a INT-04) |
| Gestión del proyecto | Plazo de seis meses, cambios de alcance, disponibilidad del equipo, dependencias entre incrementos |

### 3.2 Escalas de probabilidad e impacto

Las escalas coinciden con las opciones del formulario *Riesgo* del repositorio.

| Nivel | Probabilidad | Impacto |
|---|---|---|
| Baja / Bajo (1) | Poco probable durante los seis meses del proyecto | Retraso menor a una semana o efecto sobre una funcionalidad no crítica |
| Media / Medio (2) | Puede ocurrir en alguno de los tres incrementos | Retraso de una a tres semanas, o incumplimiento de un RNF que se corrige en el incremento siguiente |
| Alta / Alto (3) | Es probable que ocurra si no se actúa | Retraso mayor a tres semanas, exposición de datos personales o incumplimiento de un umbral de calidad en la entrega final |

### 3.3 Umbrales y condiciones de aceptación

El nivel del riesgo es el producto probabilidad × impacto.

| Nivel | Valor | Condición |
|---|---|---|
| Bajo | 1–2 | Se acepta. Se registra y se revisa en los puntos de control. |
| Medio | 3–4 | No se acepta sin plan. Requiere estrategia, plan de acción y responsable. |
| Alto | 6–9 | Requiere plan preventivo y de contingencia, revisión en cada punto de control y comunicación al cliente. |

## 4. Tailoring de CMMI

### 4.1 Área de proceso seleccionada: Gestión del Riesgo (RSKM)

Se selecciona el área de proceso **Gestión del Riesgo (RSKM)**, del nivel de madurez 3. Según el material del curso, *"Esta área es una evolución de las prácticas básicas de manejo de riesgo incluidas en Planificación del Proyecto (PP) y Monitoreo y Control del Proyecto (PMC) pertenecientes al nivel 2"*. Complementa al proceso 6.3.4 porque traduce sus actividades en prácticas verificables.

**Nota sobre la versión.** Las citas se toman del documento del curso *Una Introducción a CMMI*, igual que en el ejemplo [[02a-Tailoring-Normativo-Requisitos]]. Ese documento usa la nomenclatura anterior a CMMI-DEV v1.3; los objetivos y prácticas de RSKM son los mismos en v1.3, y la única diferencia relevante es el nombre de GP 2.6 (en v1.3, *Control Work Products*).

### 4.2 Objetivos y prácticas específicas

| Objetivo / práctica | Cita textual | Decisión | Justificación |
|---|---|---|---|
| **SG 1 Preparar la Gestión del Riesgo** | "Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos." | **Se aplica** | Es la base de la sección 3 de esta página. |
| SP 1.1 | "Determinar Fuentes y Categorías de Riesgo" | **Se aplica** | Categorías de la sección 3.1, propias del dominio de adopción. Corresponde a 6.3.4.3 a.2 y c.1. |
| SP 1.2 | "Definir Parámetros de Riesgo" | **Se aplica** | Escalas y umbrales de las secciones 3.2 y 3.3. Corresponde a 6.3.4.3 b.1. |
| SP 1.3 | "Establecer una Estrategia para la Gestión del Riesgo" | **Se aplica** | Estrategia de la sección 3 y narrativa de la sección 5. Corresponde a 6.3.4.3 a.1. |
| **SG 2 Identificar y Analizar Riesgos** | "Los riesgos son identificados y analizados para determinar su importancia relativa." | **Se aplica** | Produce la línea base del Registro de Riesgos. |
| SP 2.1 | "Identificar Riesgos" | **Se aplica** | Un issue `[RSG-XX]` por riesgo. Corresponde a 6.3.4.3 c.1 y e.3. |
| SP 2.2 | "Evaluar, Categorizar y Priorizar Riesgos" | **Se aplica** | Probabilidad × impacto y nivel según la sección 3.3. Corresponde a 6.3.4.3 c.2 y c.3. |
| **SG 3 Mitigar Riesgos** | "Los riesgos son manejados y mitigados para reducir su impacto negativo en los objetivos." | **Se aplica** | Asegura que el registro no quede como un documento sin seguimiento. |
| SP 3.1 | "Desarrollar Planes de Mitigación de Riesgo" | **Se aplica** | Estrategia y plan de acción en cada issue de nivel medio o alto. Corresponde a 6.3.4.3 c.4 y d.1. |
| SP 3.2 | "Implementar Planes de Mitigación de Riesgo" | **Se aplica** | Las acciones se ejecutan dentro de los incrementos y se revisan en los puntos de control. Corresponde a 6.3.4.3 d.2 a d.4 y e.1. |

### 4.3 Objetivo y prácticas genéricas

Se selecciona el objetivo genérico **GG 2 "Institucionalizar un proceso administrado"**.

| Práctica | Cita textual | Decisión | Justificación |
|---|---|---|---|
| GP 2.1 | "Establecer políticas organizacionales" | **Se aplica parcialmente** | El equipo no es una organización permanente; la política se reduce a los acuerdos internos de esta página. |
| GP 2.2 | "Planificar el proceso" | **Se aplica** | La estrategia de la sección 3 forma parte del PMP. |
| GP 2.3 | "Proveer Recursos" | **Se aplica** | Integrantes del equipo, formulario *Riesgo*, Issues y vista "Registro de Riesgos" del Project. |
| GP 2.4 | "Asignar responsabilidades" | **Se aplica** | Cada riesgo tiene un responsable (Assignee del issue) y un integrante coordina el registro. |
| GP 2.5 | "Entrenar al personal" | **Se aplica parcialmente** | Una revisión conjunta de las escalas y del formulario reemplaza un programa formal de entrenamiento. |
| GP 2.6 | "Administrar la configuración" | **Se aplica** | El historial de los Issues y de la wiki conserva cada versión del registro y de esta página. |
| GP 2.7 | "Identificar e involucrar a los interesados" | **Se aplica** | El cliente participa en la decisión sobre riesgos medios y altos en cada punto de control. |
| GP 2.8 | "Monitorear y controlar los procesos" | **Se aplica** | El proceso se revisa en cada punto de control entre incrementos (6.3.2). |
| GP 2.9 | "Evaluar adhesión objetivamente" | **Se aplica parcialmente** | Un integrante distinto del responsable revisa que cada riesgo tenga todos los campos completos; no hay un área de aseguramiento independiente. |
| GP 2.10 | "Revisar el estado con la alta gerencia" | **Se aplica parcialmente** | No existe una alta gerencia distinta del equipo; los riesgos prioritarios se presentan al cliente en los puntos de control. |

**Referencia:** Axentia. *Una Introducción a CMMI*. Material del curso: GG 2 y prácticas genéricas, p. 12; Gestión del Riesgo (RSKM), p. 33.

## 5. Narrativa integrada de implementación de la gestión de riesgos

La gestión de riesgos de PetAdopt se desarrollará mediante un procedimiento sistemático que integra las actividades del proceso 6.3.4 de ISO/IEC/IEEE 12207:2017 con los objetivos y prácticas del área Gestión del Riesgo (RSKM) del CMMI. Este procedimiento está alineado con el modelo de ciclo de vida incremental del proyecto: establece una línea base de riesgos durante la planificación inicial y define cómo se tratarán y seguirán durante los tres incrementos.

### 5.1 Preparación y planificación

Antes de buscar riesgos, el equipo acordó cómo los gestionaría, institucionalizando el proceso según el objetivo genérico **GG 2**. Dejó sus acuerdos internos en esta página (**GP 2.1**), incorporó la estrategia al PMP (**GP 2.2**), declaró como recursos el formulario *Riesgo*, los Issues y la vista "Registro de Riesgos" (**GP 2.3**) y repasó en conjunto las escalas y el formulario (**GP 2.5**).

Luego definió la estrategia (**6.3.4.3 a.1**, **SP 1.3**) y su contexto (**a.2**): los interesados, los objetivos y restricciones del alcance y las seis categorías de la sección 3.1 (**SP 1.1**). Como PetAdopt depende de cuatro servicios externos que no comparten su gestión de riesgos, el equipo decidió tratar sus fallas como riesgos propios. Finalmente fijó las escalas de tres niveles y los umbrales de aceptación (**b.1**, **SP 1.2**): solo los riesgos de nivel bajo se aceptan sin plan.

### 5.2 Identificación y registro de riesgos

Con los criterios definidos, el equipo recorrió cada categoría sobre el modelo verbal, los requisitos, la EDT y el modelo incremental (**6.3.4.3 c.1**, **SP 2.1**). Por ejemplo, en la categoría *Dominio de la adopción* identificó que un refugio no verificado podría publicar mascotas con información falsa. En *Seguridad y privacidad* identificó la posible exposición de los datos del formulario de idoneidad.

Cada riesgo se registró como un issue `[RSG-XX]` con el formulario *Riesgo* y el label `riesgo`, con su causa, efecto y responsable (**GP 2.4**). El conjunto de issues, en la vista "Registro de Riesgos", constituye el perfil de riesgos del proyecto (**b.2**).

### 5.3 Análisis y priorización

Para cada riesgo, el responsable estimó la probabilidad y el impacto con las escalas del formulario (**6.3.4.3 c.2**) y calculó su nivel, que comparó con los umbrales (**c.3**, **SP 2.2**). Un riesgo de exposición de datos personales, con probabilidad media e impacto alto, obtiene nivel 6 (alto). Requiere entonces plan preventivo, plan de contingencia y comunicación al cliente.

### 5.4 Definición de estrategias y planes de tratamiento

Para todo riesgo de nivel medio o alto, el equipo registró una estrategia de respuesta (**c.4**) y las alternativas de tratamiento en su plan de acción (**d.1**, **SP 3.1**). Ante la exposición de datos, la estrategia es mitigar: cifrado de datos personales (RNF-09), pruebas de vulnerabilidad (RNF-10) y, como contingencia, el reporte del incidente de seguridad ante la Superintendencia de Industria y Comercio que exige la Ley 1581 de 2012. Ante un retraso que comprometa el plazo, la alternativa es renegociar el alcance del incremento 3 sin recortar las pruebas finales, como establece [[04c-Modelo-Ciclo-Vida]].

### 5.5 Tratamiento y seguimiento durante los incrementos

Durante la ejecución, las acciones preventivas se incorporan a los paquetes de trabajo del incremento correspondiente (**d.2**, **SP 3.2**). En cada punto de control entre incrementos, el proceso de Evaluación y control del proyecto coordina las decisiones (**d.4**). El equipo revisa cada riesgo, actualiza su probabilidad e impacto si su estado cambió (**e.1**) y verifica si las acciones redujeron su nivel (**e.2**, evaluación cualitativa). También registra los riesgos nuevos que hayan surgido (**e.3**).

En esa misma reunión, el equipo presenta al cliente el perfil de riesgos (**b.3**, **GP 2.7**, **GP 2.10**). Si el cliente decide aceptar un riesgo medio o alto sin tratarlo, el riesgo se marca como de prioridad alta y se revisa en todos los puntos de control siguientes (**d.3**).

### 5.6 Control del proceso

El historial de los Issues y de la wiki conserva cada versión del registro (**GP 2.6**). La revisión del proceso en cada punto de control (**GP 2.8**) verifica que el registro siga vigente. Antes de cerrar la línea base, un integrante distinto del responsable revisa que cada riesgo tenga todos los campos completos (**GP 2.9**).

### 5.7 Resultado

Como resultado de la planificación inicial se obtienen la estrategia de gestión, las escalas y umbrales, y el Registro de Riesgos como línea base. Durante los incrementos, estos elementos permiten tratar, seguir y actualizar los riesgos que podrían afectar la calidad del software, el plazo, la seguridad de los usuarios y la confiabilidad del proceso de adopción, con la trazabilidad que ofrece GitHub.

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
