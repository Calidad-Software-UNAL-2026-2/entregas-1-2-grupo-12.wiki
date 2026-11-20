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

## Desarrollo del tailoring

### 1. Introducción a la gestión de riesgos

La gestión de riesgos del proyecto PetAdopt tiene como propósito identificar, analizar y establecer estrategias de respuesta frente a los eventos inciertos que puedan afectar el cumplimiento de los objetivos del proyecto, considerando aspectos relacionados con el alcance, cronograma, presupuesto, seguridad, calidad y funcionamiento de la plataforma.

Dado que PetAdopt es una plataforma web orientada a facilitar los procesos de adopción de mascotas, se prestará especial atención a los riesgos asociados con la protección de datos personales, la confiabilidad de la información publicada por los refugios, la disponibilidad de los servicios y la correcta ejecución de los procesos de adopción.

Para desarrollar esta gestión se realizará un ejercicio de adaptación normativa (tailoring), tomando como referencia el proceso de gestión de riesgos de ISO/IEC/IEEE 12207:2017 y las prácticas pertinentes del CMMI. La aplicación de estos referentes se ajustará al alcance académico del proyecto y a los recursos disponibles del equipo.

Los riesgos identificados serán documentados en un registro centralizado mediante GitHub Issues. Cada riesgo tendrá un responsable, una valoración cualitativa de probabilidad e impacto, una estrategia de respuesta y un plan de acción. El registro permitirá establecer una línea base para apoyar las decisiones de planificación y servir como referencia durante la ejecución del proyecto.

## 2. Tailoring de ISO/IEC/IEEE 12207:2017

### 2.1. Selección del proceso normativo

Para la gestión de riesgos de PetAdopt se selecciona el proceso **6.3.4 — Risk Management Process**, perteneciente al grupo de procesos de gestión técnica de ISO/IEC/IEEE 12207:2017.

Según la cláusula 6.3.4.1, el propósito del proceso es identificar, analizar, tratar y monitorear continuamente los riesgos relacionados con el ciclo de vida del sistema.

Este proceso resulta pertinente para PetAdopt debido a la necesidad de prevenir situaciones que puedan comprometer la seguridad de los datos personales, la confiabilidad de la información de los refugios, el funcionamiento de las solicitudes de adopción y el cumplimiento del cronograma y presupuesto del proyecto.

### 2.2. Selección y adaptación de actividades

**Actividad 6.3.4.3.a — Planificar la gestión de riesgos**

Decisión: Se aplica.

Se establecerá una estrategia de gestión de riesgos que defina las categorías, responsables y criterios de evaluación. El contexto estará determinado por el alcance funcional de PetAdopt, sus requisitos de calidad y las restricciones del equipo.

**Actividad 6.3.4.3.b — Gestionar el perfil de riesgos**

Decisión: Se aplica.

Se definirán criterios de aceptación y niveles de prioridad mediante una matriz de probabilidad e impacto. El registro de riesgos se administrará mediante GitHub Issues, donde se conservarán las evaluaciones, responsables y respuestas propuestas.

**Actividad 6.3.4.3.c — Analizar los riesgos**

Decisión: Se aplica.

Se identificarán riesgos relacionados con seguridad, rendimiento, disponibilidad, integridad de los procesos de adopción, cumplimiento del cronograma y recursos del proyecto.

Cada riesgo será evaluado cualitativamente mediante su probabilidad de ocurrencia y sus posibles consecuencias, para establecer su prioridad y seleccionar una respuesta.

**Actividad 6.3.4.3.d — Tratar los riesgos**

Decisión: Se aplica parcialmente.

Se identificarán alternativas de tratamiento y se establecerán estrategias de mitigación, prevención, transferencia o aceptación, según corresponda.

La adaptación consiste en documentar las acciones previstas y sus responsables durante la planificación inicial, mientras que la implementación de las medidas operativas quedará prevista para las etapas de ejecución del proyecto.

**Actividad 6.3.4.3.e — Monitorear los riesgos**

Decisión: Se aplica parcialmente.

Se definirá un mecanismo de revisión periódica del registro de riesgos utilizando las herramientas de seguimiento de GitHub.

Durante cada incremento del desarrollo se evaluarán los cambios de probabilidad e impacto, la efectividad de las acciones ejecutadas y la aparición de nuevos riesgos.

Dado que la presente entrega corresponde a la planificación inicial, se documentará el procedimiento de seguimiento sin afirmar que este ya se ha ejecutado durante todo el ciclo de vida.

### 2.3. Justificación general del tailoring

La adaptación del proceso 6.3.4 responde al alcance académico de la primera entrega y al modelo de ciclo de vida incremental seleccionado para PetAdopt.

Se conservan las actividades de planificación, identificación, evaluación y preparación de respuestas, puesto que son necesarias para establecer una línea base de riesgos defendible.

Las actividades de tratamiento y monitoreo se adaptan en cuanto a su ejecución: sus procedimientos, criterios y responsabilidades quedan definidos en el PMP, mientras que sus resultados operativos se obtendrían durante el desarrollo del sistema.

Esta decisión permite mantener la coherencia entre la gestión de riesgos, el cronograma, los requisitos de calidad y los incrementos previamente establecidos.


## 3. Tareas tailoring de ISO/IEC/IEEE 12207:2017

### 3.1. Selección y adaptación de actividades y tareas

#### Actividad 6.3.4.3.a — Planificar la gestión de riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| 6.3.4.3.a.1 | Definir la estrategia de gestión de riesgos. | Se aplica | Se establecerá el procedimiento de identificación, evaluación, priorización, respuesta y seguimiento de riesgos utilizando GitHub. |
| 6.3.4.3.a.2 | Definir y documentar el contexto de gestión de riesgos. | Se aplica | Se considerarán los actores, los requisitos de calidad, el alcance, la duración estimada de seis meses y las restricciones del proyecto. |

#### Actividad 6.3.4.3.b — Gestionar el perfil de riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| 6.3.4.3.b.1 | Definir umbrales de riesgo y condiciones de aceptación. | Se aplica | Se utilizará una matriz de probabilidad × impacto de cinco niveles, clasificando los riesgos como bajos (1–5), medios (6–14) y altos (15–25). |
| 6.3.4.3.b.2 | Establecer y mantener un perfil de riesgos. | Se aplica | Se creará un registro mediante GitHub Issues que incluirá causas, consecuencias, responsables, valoraciones y estrategias de respuesta. |
| 6.3.4.3.b.3 | Comunicar periódicamente el perfil de riesgos a los interesados. | Se aplica parcialmente | Se establecerá una revisión al finalizar cada incremento. La comunicación periódica quedará planificada para la ejecución del proyecto. |

#### Actividad 6.3.4.3.c — Analizar los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| 6.3.4.3.c.1 | Identificar riesgos según las categorías definidas. | Se aplica | Se identificarán riesgos de seguridad, funcionamiento, rendimiento, disponibilidad, gestión y adopción responsable. |
| 6.3.4.3.c.2 | Estimar la probabilidad y las consecuencias de cada riesgo. | Se aplica | Cada riesgo recibirá una valoración cualitativa de probabilidad e impacto de 1 a 5. |
| 6.3.4.3.c.3 | Evaluar los riesgos frente a los umbrales definidos. | Se aplica | Se calculará probabilidad × impacto para establecer la prioridad de cada riesgo. |
| 6.3.4.3.c.4 | Documentar estrategias de tratamiento para los riesgos que superen sus umbrales. | Se aplica | Los riesgos prioritarios tendrán estrategias de respuesta y acciones concretas documentadas en GitHub Issues. |

#### Actividad 6.3.4.3.d — Tratar los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| 6.3.4.3.d.1 | Identificar alternativas recomendadas para tratar los riesgos. | Se aplica | Se determinarán estrategias de evitar, transferir, mitigar o aceptar los riesgos, incluyendo planes de contingencia. |
| 6.3.4.3.d.2 | Implementar las alternativas de tratamiento aprobadas por los interesados. | Se aplica parcialmente | Se definirán medidas y responsables, pero su implementación operativa se realizará durante el desarrollo de PetAdopt. |
| 6.3.4.3.d.3 | Vigilar especialmente los riesgos aceptados que superen los umbrales establecidos. | Se aplica parcialmente | Se documentará un procedimiento de seguimiento prioritario para estos riesgos, que se ejecutará durante los incrementos del proyecto. |
| 6.3.4.3.d.4 | Coordinar las acciones de gestión una vez seleccionado el tratamiento. | Se aplica parcialmente | Se asignarán responsables y actividades. La coordinación y verificación de su ejecución quedarán previstas para el desarrollo. |

#### Actividad 6.3.4.3.e — Monitorear los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| 6.3.4.3.e.1 | Supervisar los riesgos y evaluar los cambios en su estado. | Se aplica parcialmente | Se establecerá una revisión periódica de probabilidad, impacto y estado de los riesgos durante cada incremento. |
| 6.3.4.3.e.2 | Implementar y supervisar medidas para evaluar la efectividad de los tratamientos. | Se aplica parcialmente | Se propondrán indicadores de seguimiento. Su medición efectiva corresponderá a la ejecución del proyecto. |
| 6.3.4.3.e.3 | Identificar continuamente nuevos riesgos durante el ciclo de vida. | Se aplica parcialmente | Se definirá un mecanismo para incorporar nuevos riesgos a GitHub Issues cuando aparezcan durante el desarrollo. |

### 3.2. Resumen del tailoring

| Tipo de aplicación | Cantidad de tareas |
|---|---:|
| Se aplica | 9 |
| Se aplica parcialmente | 7 |
| No se aplica | 0 |
| **Total** | **16** |

### 3.3. Justificación general de la adaptación normativa

Para el proyecto PetAdopt se seleccionaron las 16 tareas correspondientes a las cinco actividades del proceso de gestión de riesgos establecido en la cláusula 6.3.4.3 de ISO/IEC/IEEE 12207:2017.

De estas tareas, nueve se aplicarán completamente durante la planificación inicial y siete se aplicarán parcialmente, debido a que requieren actividades continuas de ejecución, coordinación o seguimiento que se desarrollarían durante el ciclo de vida del proyecto.

La adaptación conserva los elementos esenciales de la gestión de riesgos: planificación, identificación, análisis, priorización, tratamiento y monitoreo. Las actividades se implementarán mediante un registro centralizado en GitHub Issues, una matriz cualitativa de probabilidad e impacto y la asignación de responsables y estrategias de respuesta.

La gestión de riesgos estará integrada con el modelo de ciclo de vida incremental definido para PetAdopt. Durante cada incremento se prevé revisar el estado de los riesgos, verificar las respuestas implementadas e identificar nuevas situaciones que puedan afectar los objetivos del proyecto.

De esta manera, el tailoring permite adaptar las prácticas normativas a las restricciones y necesidades del contexto académico sin descartar actividades relevantes para la gestión del proyecto.

**Referencia normativa:** ISO/IEC/IEEE 12207:2017, sección 6.3.4, *Risk Management Process*, páginas 44–46.


## 4. Tailoring de CMMI-DEV v1.3

### 4.1. Selección del área de proceso

Para complementar el proceso 6.3.4 de ISO/IEC/IEEE 12207:2017, se selecciona el área de proceso **Risk Management (RSKM)** de CMMI-DEV v1.3, perteneciente a la categoría de Gestión de Proyectos y asociada al nivel de madurez 3.

Esta área permite establecer prácticas para anticipar problemas, identificar y evaluar riesgos y planificar acciones para reducir sus efectos sobre los objetivos del proyecto.

Su aplicación en PetAdopt se orientará especialmente a los riesgos relacionados con la seguridad de los datos personales, la confiabilidad de los refugios, la integridad de las solicitudes de adopción, la disponibilidad del sistema y el cumplimiento del alcance, cronograma y presupuesto.

### 4.2. Objetivos y prácticas específicas

#### SG 1 — Prepare for Risk Management

Objetivo: Establecer las condiciones necesarias para desarrollar una gestión de riesgos sistemática.

| Práctica | Descripción (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| SP 1.1 | Determinar las fuentes y categorías de riesgos. | Se aplica | Se clasificarán los riesgos en categorías de seguridad, funcionalidad, rendimiento, infraestructura, organización y negocio, considerando las particularidades de la adopción de mascotas. |
| SP 1.2 | Definir los parámetros para analizar y categorizar riesgos. | Se aplica | Se utilizarán escalas de probabilidad e impacto de 1 a 5, umbrales de prioridad y criterios para determinar las respuestas requeridas. |
| SP 1.3 | Establecer y mantener una estrategia de gestión de riesgos. | Se aplica | Se definirá un procedimiento para identificar, analizar, priorizar, tratar y monitorear los riesgos mediante GitHub Issues. |

#### SG 2 — Identify and Analyze Risks

Objetivo: Identificar y evaluar los riesgos que puedan comprometer los resultados del proyecto.

| Práctica | Descripción (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| SP 2.1 | Identificar y documentar los riesgos. | Se aplica | Se registrarán riesgos específicos de PetAdopt, incluyendo sus causas, consecuencias y responsables. |
| SP 2.2 | Evaluar, categorizar y priorizar los riesgos identificados. | Se aplica | Se calculará la prioridad mediante probabilidad × impacto y se clasificará cada riesgo como bajo, medio o alto. |

#### SG 3 — Mitigate Risks

Objetivo: Desarrollar y ejecutar medidas para reducir los efectos de los riesgos identificados.

| Práctica | Descripción (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| SP 3.1 | Desarrollar planes de mitigación de riesgos. | Se aplica | Se definirán estrategias de respuesta, responsables, medidas preventivas y planes de contingencia para los riesgos registrados. |
| SP 3.2 | Implementar los planes de mitigación de riesgos. | Se aplica parcialmente | Durante la entrega inicial se documentarán las acciones propuestas. Su implementación y evaluación efectiva se realizarían durante los incrementos de desarrollo. |

### 4.3. Objetivo y prácticas genéricas

Se selecciona el objetivo genérico **GG 2 — Institutionalize a Managed Process**, con las siguientes prácticas pertinentes para establecer y controlar la gestión de riesgos.

| Práctica | Descripción (paráfrasis) | Aplicación | Justificación |
|---|---|---|---|
| GP 2.1 | Establecer una política organizacional. | Se aplica parcialmente | Se definirán acuerdos internos para registrar y gestionar riesgos. No se pretende establecer una política corporativa permanente. |
| GP 2.2 | Planificar el proceso. | Se aplica | Se documentarán las actividades, criterios y mecanismos de seguimiento de riesgos dentro del PMP. |
| GP 2.3 | Proporcionar recursos. | Se aplica | Se identificarán los recursos humanos y herramientas necesarios, principalmente los integrantes del equipo y GitHub. |
| GP 2.4 | Asignar responsabilidades. | Se aplica | Se establecerá un responsable para cada riesgo y un integrante encargado de coordinar el registro. |
| GP 2.5 | Capacitar a las personas. | Se aplica parcialmente | Se prevé una revisión conjunta de los criterios de evaluación y del uso del formulario de riesgos, sin implementar un programa formal de capacitación. |
| GP 2.6 | Controlar los productos de trabajo. | Se aplica | Se utilizará el historial de GitHub para conservar la trazabilidad de cambios en los registros y documentación. |
| GP 2.7 | Identificar e involucrar a los interesados. | Se aplica | Se considerarán los actores relevantes de PetAdopt y se definirán mecanismos de consulta para los riesgos que afecten sus necesidades. |
| GP 2.8 | Monitorear y controlar el proceso. | Se aplica parcialmente | Se planificarán revisiones periódicas del registro y seguimiento de las medidas durante cada incremento. |
| GP 2.9 | Evaluar objetivamente el cumplimiento. | Se aplica parcialmente | Se propone una revisión cruzada entre integrantes para verificar que los riesgos estén completos y cumplan los criterios definidos. |
| GP 2.10 | Revisar el estado con la dirección. | Se aplica parcialmente | Se propone que el responsable de la gestión presente los riesgos prioritarios al equipo y al responsable general del proyecto. |

### 4.4. Justificación general del tailoring de CMMI

La selección del área de proceso RSKM permite complementar la estructura de gestión de riesgos de ISO/IEC/IEEE 12207:2017 con prácticas concretas para su implementación en PetAdopt.

Se aplicarán las prácticas específicas orientadas a la preparación, identificación, análisis y planificación de respuestas. La implementación operativa de los planes de mitigación se considera parcial durante esta primera entrega, debido a que corresponde a la fase de planificación del proyecto.

En cuanto a las prácticas genéricas, se selecciona GG 2 con adaptaciones proporcionales a un equipo académico de cinco integrantes. Se priorizan la definición de responsabilidades, la planificación, el control documental, la participación de interesados y el seguimiento del proceso mediante GitHub.

Las actividades de institucionalización organizacional, capacitación formal y supervisión continua se adaptan para evitar estructuras administrativas innecesarias, conservando los mecanismos básicos de control y trazabilidad.

Este tailoring permitirá que el registro de riesgos de PetAdopt sea consistente con el PMP, los requisitos de calidad, el alcance y el modelo de ciclo de vida incremental seleccionado.

**Referencia normativa:** CMMI Product Team. (2010). *CMMI for Development, Version 1.3 (CMMI-DEV, V1.3)*. Software Engineering Institute, Carnegie Mellon University. Área Risk Management (RSKM), objetivos SG 1, SG 2, SG 3 y prácticas genéricas de GG 2.


## 5. Narrativa integrada de implementación de la gestión de riesgos

La gestión de riesgos de PetAdopt se desarrollará mediante un procedimiento sistemático que integra las actividades del proceso 6.3.4 de ISO/IEC/IEEE 12207:2017 con los objetivos y prácticas del área Risk Management (RSKM) de CMMI-DEV v1.3. Este procedimiento estará alineado con el modelo de ciclo de vida incremental seleccionado para el proyecto y permitirá establecer una línea base de riesgos durante la planificación inicial, así como definir los mecanismos para su tratamiento y seguimiento durante los incrementos de desarrollo.

### 5.1. Preparación y planificación

Inicialmente, el equipo establecerá la estrategia de gestión de riesgos, definiendo su alcance, las categorías de riesgo, los criterios de evaluación, los umbrales de aceptación y las responsabilidades correspondientes. Se considerarán las características de PetAdopt, sus requisitos funcionales y no funcionales, las necesidades de los interesados y las restricciones de tiempo y recursos.

Esta etapa corresponde a las actividades **6.3.4.3.a y 6.3.4.3.b de ISO 12207**, complementadas por las prácticas **SP 1.1, SP 1.2 y SP 1.3 de CMMI**.

Se utilizará una matriz cualitativa con escalas de probabilidad e impacto de 1 a 5. El producto de ambos valores determinará el nivel de prioridad de cada riesgo: bajo (1–5), medio (6–14) o alto (15–25). Los criterios de aceptación y escalamiento se documentarán en el PMP, estableciendo las condiciones para aprobar o revisar cada tratamiento.

Como resultado, se obtendrá una estrategia de gestión de riesgos documentada y un conjunto de criterios comunes que servirán para evaluar los riesgos del proyecto.

### 5.2. Identificación y registro de riesgos

Una vez definidos los criterios, el equipo identificará los posibles eventos que puedan afectar los objetivos de PetAdopt. Para ello, se revisarán el modelo verbal, los requisitos del sistema, la estructura de desglose del trabajo (EDT), el cronograma y las características del dominio de adopción de mascotas.

Se considerarán especialmente los riesgos relacionados con la exposición de información personal, la publicación de información fraudulenta por parte de refugios, la disponibilidad de la plataforma, la integridad de los procesos de adopción y los posibles retrasos en el desarrollo.

Esta etapa corresponde a la actividad **6.3.4.3.c de ISO 12207** y a la práctica **SP 2.1 de CMMI**.

Cada riesgo identificado se documentará mediante un Issue de GitHub, utilizando el formulario correspondiente y la etiqueta `riesgo`. El registro incluirá un identificador, descripción, causa, efecto, responsable y categoría. Estos Issues conformarán el Registro de Riesgos del proyecto y permitirán mantener la información centralizada y trazable.

### 5.3. Análisis y priorización

Posteriormente, los riesgos identificados serán evaluados mediante un análisis cualitativo de probabilidad e impacto. El equipo asignará valores de 1 a 5 a cada dimensión, justificando la evaluación según las condiciones particulares de PetAdopt.

La prioridad se calculará mediante el producto de probabilidad e impacto. Los resultados se contrastarán con los umbrales definidos para establecer cuáles riesgos requieren acciones prioritarias y cuáles podrían aceptarse bajo condiciones controladas.

Esta actividad se fundamenta en **6.3.4.3.c de ISO 12207** y en la práctica **SP 2.2 de CMMI**.

Los resultados se registrarán en los Issues correspondientes y se consolidarán en la vista "Registro de Riesgos" de GitHub Projects, facilitando su consulta y seguimiento. La evaluación permitirá identificar los riesgos que podrían comprometer especialmente los requisitos de seguridad, rendimiento, disponibilidad y confiabilidad de la plataforma.

### 5.4. Definición de estrategias y planes de tratamiento

Con base en la priorización, el equipo definirá las respuestas más apropiadas para cada riesgo, considerando las estrategias de **evitar, transferir, mitigar o aceptar**, según su naturaleza y gravedad.

Se establecerán medidas preventivas y planes de contingencia, indicando las acciones necesarias, sus responsables y las condiciones que activarían su ejecución. Por ejemplo, ante el riesgo de exposición de datos personales, se podrán proponer controles de acceso, protección de información sensible y pruebas de seguridad. Ante posibles retrasos, se considerará la reorganización de actividades y la priorización de funcionalidades críticas.

Esta etapa corresponde a la actividad **6.3.4.3.d de ISO 12207**, complementada por las prácticas **SP 3.1 y SP 3.2 de CMMI**.

Durante la presente entrega se documentarán las estrategias y los planes de acción. La implementación efectiva de las medidas se realizará durante los incrementos de desarrollo, según las decisiones y recursos aprobados por el equipo y los interesados correspondientes.

### 5.5. Seguimiento, actualización y comunicación

Durante la ejecución de PetAdopt se realizará seguimiento a los riesgos registrados, evaluando cambios en su probabilidad, impacto, prioridad y estado de tratamiento.

Se prevé realizar una revisión al finalizar cada incremento del proyecto y revisiones adicionales cuando se presenten cambios significativos en el alcance, los requisitos o el cronograma. Estas revisiones permitirán identificar nuevos riesgos, verificar las acciones ejecutadas y evaluar la efectividad de los tratamientos adoptados.

Esta etapa corresponde a las actividades **6.3.4.3.b y 6.3.4.3.e de ISO 12207**, y se relaciona con las prácticas **SP 1.3, SP 2.1, SP 2.2 y SP 3.2 de CMMI**.

El seguimiento se realizará mediante GitHub Issues y la vista "Registro de Riesgos" del GitHub Project. Los responsables actualizarán la información de sus riesgos, mientras que el encargado de coordinar la gestión consolidará los cambios relevantes y los comunicará al equipo y a los interesados pertinentes.

Los riesgos que superen los umbrales de aceptación serán revisados prioritariamente y se evaluará la necesidad de modificar su tratamiento o escalar las decisiones.

### 5.6. Organización y control del proceso

Para asegurar que la gestión de riesgos se desarrolle de manera organizada, el equipo aplicará las prácticas genéricas seleccionadas del objetivo **GG 2 — Institutionalize a Managed Process de CMMI**.

Se establecerán acuerdos internos para la gestión de riesgos (GP 2.1), se incorporarán las actividades al PMP (GP 2.2), se identificarán los recursos necesarios (GP 2.3) y se asignarán responsabilidades (GP 2.4). También se realizará una revisión conjunta de los criterios y herramientas de registro (GP 2.5).

El control de los documentos y registros se apoyará en el historial de GitHub (GP 2.6). Se considerará la participación de los interesados pertinentes (GP 2.7) y se establecerán mecanismos para monitorear el proceso (GP 2.8).

Adicionalmente, se realizarán revisiones cruzadas entre integrantes para verificar la completitud y coherencia del registro (GP 2.9), y se prevé la presentación de los riesgos prioritarios al responsable general del proyecto para apoyar la toma de decisiones (GP 2.10).

De esta manera, las prácticas genéricas se adaptan a la estructura y los recursos del equipo académico, manteniendo mecanismos básicos de planificación, responsabilidad, revisión y trazabilidad.

### 5.7. Resultado de la implementación

La integración de ISO/IEC/IEEE 12207:2017 y CMMI-DEV v1.3 permitirá establecer un procedimiento de gestión de riesgos consistente con los objetivos y características de PetAdopt.

Como resultado de la planificación inicial, se obtendrán la estrategia de gestión, los criterios de evaluación, el Registro de Riesgos y los planes de respuesta correspondientes. Durante el desarrollo del proyecto se prevé utilizar estos elementos como base para realizar el tratamiento, seguimiento y actualización de los riesgos.

La gestión de riesgos contribuirá a anticipar problemas que puedan afectar la calidad del software, el cumplimiento del cronograma, la seguridad de los usuarios y la confiabilidad del proceso de adopción, manteniendo la trazabilidad de las decisiones mediante las herramientas de GitHub.


---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
