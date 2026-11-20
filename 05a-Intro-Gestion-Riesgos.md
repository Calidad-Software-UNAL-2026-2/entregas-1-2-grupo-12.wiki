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

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación para PetAdopt |
|---|---|---|---|
| 6.3.4.3.a.1 | Definir la estrategia de gestión de riesgos. | Se aplica | Se establecerá el procedimiento de identificación, evaluación, priorización, respuesta y seguimiento de riesgos utilizando GitHub. |
| 6.3.4.3.a.2 | Definir y documentar el contexto de gestión de riesgos. | Se aplica | Se considerarán los actores, los requisitos de calidad, el alcance, la duración estimada de seis meses y las restricciones del proyecto. |

#### Actividad 6.3.4.3.b — Gestionar el perfil de riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación para PetAdopt |
|---|---|---|---|
| 6.3.4.3.b.1 | Definir umbrales de riesgo y condiciones de aceptación. | Se aplica | Se utilizará una matriz de probabilidad × impacto de cinco niveles, clasificando los riesgos como bajos (1–5), medios (6–14) y altos (15–25). |
| 6.3.4.3.b.2 | Establecer y mantener un perfil de riesgos. | Se aplica | Se creará un registro mediante GitHub Issues que incluirá causas, consecuencias, responsables, valoraciones y estrategias de respuesta. |
| 6.3.4.3.b.3 | Comunicar periódicamente el perfil de riesgos a los interesados. | Se aplica parcialmente | Se establecerá una revisión al finalizar cada incremento. La comunicación periódica quedará planificada para la ejecución del proyecto. |

#### Actividad 6.3.4.3.c — Analizar los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación para PetAdopt |
|---|---|---|---|
| 6.3.4.3.c.1 | Identificar riesgos según las categorías definidas. | Se aplica | Se identificarán riesgos de seguridad, funcionamiento, rendimiento, disponibilidad, gestión y adopción responsable. |
| 6.3.4.3.c.2 | Estimar la probabilidad y las consecuencias de cada riesgo. | Se aplica | Cada riesgo recibirá una valoración cualitativa de probabilidad e impacto de 1 a 5. |
| 6.3.4.3.c.3 | Evaluar los riesgos frente a los umbrales definidos. | Se aplica | Se calculará probabilidad × impacto para establecer la prioridad de cada riesgo. |
| 6.3.4.3.c.4 | Documentar estrategias de tratamiento para los riesgos que superen sus umbrales. | Se aplica | Los riesgos prioritarios tendrán estrategias de respuesta y acciones concretas documentadas en GitHub Issues. |

#### Actividad 6.3.4.3.d — Tratar los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación para PetAdopt |
|---|---|---|---|
| 6.3.4.3.d.1 | Identificar alternativas recomendadas para tratar los riesgos. | Se aplica | Se determinarán estrategias de evitar, transferir, mitigar o aceptar los riesgos, incluyendo planes de contingencia. |
| 6.3.4.3.d.2 | Implementar las alternativas de tratamiento aprobadas por los interesados. | Se aplica parcialmente | Se definirán medidas y responsables, pero su implementación operativa se realizará durante el desarrollo de PetAdopt. |
| 6.3.4.3.d.3 | Vigilar especialmente los riesgos aceptados que superen los umbrales establecidos. | Se aplica parcialmente | Se documentará un procedimiento de seguimiento prioritario para estos riesgos, que se ejecutará durante los incrementos del proyecto. |
| 6.3.4.3.d.4 | Coordinar las acciones de gestión una vez seleccionado el tratamiento. | Se aplica parcialmente | Se asignarán responsables y actividades. La coordinación y verificación de su ejecución quedarán previstas para el desarrollo. |

#### Actividad 6.3.4.3.e — Monitorear los riesgos

| Cláusula | Tarea de la norma (paráfrasis) | Aplicación | Justificación para PetAdopt |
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


---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
