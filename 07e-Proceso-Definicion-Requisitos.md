# Paso 7e — Proceso: 6.4.3 Definición de requisitos del sistema/software

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Las citas de la norma se transcriben en su idioma original, igual que en [[05a-Intro-Gestion-Riesgos]].

---

## 1. Identificación del proceso

- **Nombre del proceso:** 6.4.3 Definición de requisitos del sistema/software (*System/Software Requirements Definition process*), proceso técnico de ISO/IEC/IEEE 12207:2017.
- **Relacionado con (de la tabla de selección de 07a):** Riesgos (principal), calidad y ruta crítica.
- **Justificación de la selección:** Es la causa raíz de 4 riesgos (RSG-02, RSG-03, RSG-12, RSG-13), de la protección de datos personales (RNF-11) y de la primera actividad crítica (ACT-01). Todos los criterios de aceptación que se verifican y validan después nacen aquí, de modo que un requisito ambiguo se propaga a todos los procesos siguientes.

**Dónde ocurre en el proyecto.** La línea base de requisitos se construyó en el Paso 2 (40 RF, 17 RNF y 4 requisitos de interfaz) y se consolida con el cliente en [ACT-01] *Consolidar y validar la especificación de requisitos* (EDT 1.2.1; semanas 1 y 2, del 1 al 12 de febrero de 2027; 420 h; 6 personas). ACT-01 es la primera actividad de la ruta crítica y no tiene holgura: un día de retraso en ella retrasa la fecha de entrega. Después, en el paso 2 de cada incremento ([[04c-Modelo-Ciclo-Vida]]), el proceso refina los requisitos de los módulos del incremento y tramita las solicitudes de cambio.

**Riesgos y requisitos que este proceso debe resolver:**

| Elemento | Qué exige a la definición de requisitos |
|---|---|
| RSG-02 Refugios falsos | Que la verificación del refugio (RF-10) sea condición para publicar mascotas. |
| RSG-03 Ley 1581 | Que el registro (RF-01 y RF-02) exija la autorización expresa del tratamiento de datos y que RNF-11 la haga verificable. |
| RSG-12 Adopciones impulsivas | Que el formulario de idoneidad (RF-29) y el seguimiento posadopción (RF-32 y RF-33) sean obligatorios. |
| RSG-13 Cambios de alcance | Que las exclusiones estén explícitas y que los cambios entren solo por un canal controlado. |
| RNF-11 | Política de tratamiento publicada, consentimiento registrado y derecho a eliminar los datos (RF-05). |
| ACT-01 | Terminar la consolidación en 9,5 días esperados (σ = 1,17) para no retrasar toda la ruta. |

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

El propósito del proceso (§6.4.3.1) es *"to transform the stakeholder, user‐oriented view of desired capabilities into a technical view of a solution that meets the operational needs of the user."* La cláusula §6.4.3.3 establece que *"The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the System/Software Requirements Definition process."* Se citan las cuatro actividades y sus 16 tareas, con la decisión del equipo para cada una.

**Criterio de adaptación.** El proyecto ya cuenta con una línea base de requisitos del Paso 2, registrada en Issues con formularios. Por eso este proceso no parte de cero: se aplican con todo su alcance las tareas de análisis, acuerdo con el cliente, trazabilidad y control de cambios, que son las que previenen los riesgos de la sección 1. Se adaptan las tareas de definición a lo que ya existe y se omite lo que supone sistemas heredados o migración de datos.

### a) "Prepare for System/Software Requirements Definition."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| a.1 "Define the functional boundary of the software system or element in terms of the behavior and properties provided." | **Se aplica** | La frontera la definen los cinco roles de [[02b-Actores]], que interactúan por la interfaz web, y los cuatro servicios externos de [[02e-Requisitos-Interfaz]]. Lo que queda fuera (pagos y donaciones, entre otros) está en las exclusiones de [[04b-Declaracion-Alcance]]. |
| a.2 "Define the system/software requirements definition strategy." | **Se aplica** | Como sugiere la nota, la estrategia sigue el modelo de ciclo de vida: la línea base completa se consolida en ACT-01, antes del primer incremento, y en cada incremento solo se refinan los requisitos de sus módulos. Los cambios entran únicamente al inicio de un incremento, nunca a mitad de él (RSG-13). |
| a.3 "Identify and plan for the necessary enabling systems or services needed to support system/software requirements definition." | **Se aplica** | GitHub Issues con los formularios `requisito-funcional`, `requisito-no-funcional` y `modulo`, y la vista "Registro de Requisitos" del Project. La nota recomienda herramientas integradas con el desarrollo y las pruebas; Issues lo está con los *pull requests* de 07d. |
| a.4 "Obtain or acquire access to the enabling systems or services to be used." | **Se aplica** | Los formularios y la vista existen desde el Paso 2. Solo se agrega el acceso del cliente al repositorio como lector para la revisión de ACT-01. |

### b) "Define system/software requirements."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| b.1 "Define each function that the software system or element is required to perform." | **Se aplica** | Las 40 funciones están definidas como historias de usuario (RF-01 a RF-40), agrupadas en 10 módulos más el MOD-00 Transversal. La nota 1 reconoce las historias de usuario como forma válida de describir funciones. |
| b.2 "Identify required states or modes of operation of the software system." | **Se aplica parcialmente** | Se identifican los estados de las entidades que condicionan las funciones: la cuenta (pendiente de confirmación, activa), el refugio (pendiente, verificado, suspendido), la mascota y la solicitud de adopción. Se registran en los criterios de aceptación. No se definen modos de operación del sistema, como un modo degradado, porque ningún RNF los exige. |
| b.3 "Define necessary implementation constraints." | **Se aplica** | Las restricciones son las del enunciado (HTML, CSS, JavaScript, Python con Django y base de datos SQL) y, según la nota, las que asigna la arquitectura. Las decisiones de [[07c-Proceso-Definicion-Arquitectura]] se incorporan como restricciones si afectan un requisito. |
| b.4 "Identify requirements that relate to risks, criticality of the software system, or critical quality characteristics." | **Se aplica** | Es la tarea que más protege al proyecto de sus riesgos. Cada requisito que responde a un riesgo queda enlazado con él: RF-10, RF-13 y RF-38 con RSG-02; RF-01, RF-02, RF-29 y RNF-11 con RSG-03; y RF-29, RF-32 y RF-33 con RSG-12. La nota 2 incluye la protección de información sensible y la nota 3, la usabilidad, que en PetAdopt son RNF-09 a RNF-12 y RNF-06 a RNF-08. |
| b.5 "Define system/software requirements and requirements attributes, including the following:" | **Se aplica** | Cada requisito tiene enunciado, criterio verificable y origen. Las seis categorías de la norma se tratan en la tabla siguiente. |

**Categorías de requisitos y atributos (tarea b.5):**

| Categoría de la norma | Decisión | Justificación |
|---|---|---|
| i) "Data elements, data structures and formats, and database or data retention requirements" | **Se aplica parcialmente** | Los datos de cada función están en sus criterios de aceptación, y la retención la definen RF-05 (eliminación de la cuenta y los datos) y RNF-15 (copias de seguridad). El modelo de datos detallado corresponde a 6.4.5 Diseño. |
| ii) "User interfaces and user documentation (information for users) and user training" | **Se aplica parcialmente** | La interfaz está regulada por RNF-06 (WCAG 2.1 AA), RNF-07 (SUS ≥ 80), RNF-08 (aprendizaje) y RNF-14 (navegadores). Los manuales se entregan en [ACT-23]. No hay requisitos de entrenamiento: RNF-08 exige justamente que la plataforma se use sin instrucciones extensas. |
| iii) "Interfaces with other systems and services" | **Se aplica** | INT-01 a INT-04 en [[02e-Requisitos-Interfaz]]. |
| iv) "Functions and non‐functional characteristics, including critical quality characteristics and cost targets" | **Se aplica** | 40 RF y 17 RNF con métrica y umbral. El objetivo de costo no es un requisito del producto: está en el presupuesto de [[06b-Presupuesto-Curva-S]] y en el contrato. |
| v) "Transition of operational processes and data from existing automated and manual systems, migration approach and schedule, software installation and acceptance of the product" | **Se aplica parcialmente** | No hay sistemas existentes ni datos que migrar. Sí se definen la instalación (despliegue de cada versión en 6.4.10) y la aceptación (acta de cada incremento, según 04c). |
| vi) "Requirement attributes, such as rationale; priority; traceability to software system elements, test cases, and information items; methods of verification; inclusion in approved baselines; and evaluated risk" | **Se aplica (adaptada)** | La justificación y la trazabilidad van en el campo *Origen / Trazabilidad*; el método de verificación, en los criterios de aceptación o en la métrica; la prioridad, en el incremento al que pertenece el módulo; la inclusión en la línea base, en la versión aprobada de la especificación; y el riesgo, en el enlace al issue `[RSG-XX]`. No se agrega un campo de prioridad individual porque el orden de los incrementos ya la expresa. |

### c) "Analyze system/software requirements."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| c.1 "Analyze the complete set of system/software requirements." | **Se aplica** | En ACT-01 se revisa cada requisito con las características de la nota 1 (necesario, sin ambigüedad, consistente, verificable, factible y trazable), y el conjunto completo frente a las necesidades N-1 a N-6. |
| c.2 "Define critical performance measures that enable the assessment of technical achievement." | **Se aplica** | Son las métricas y umbrales de los RNF (p95 < 3 s, búsqueda < 2 s, 1.000 usuarios, 99 % de disponibilidad, SUS ≥ 80, entre otras). La nota remite a la serie ISO/IEC 25000, que el equipo usará para las métricas de calidad. |
| c.3 "Feed back the analyzed requirements to applicable stakeholders for review." | **Se aplica** | El cliente revisa la especificación en ACT-01, en especial los supuestos que el equipo fijó por su cuenta en el Paso 1 (ambigüedades A7, A8 y A9). |
| c.4 "Identify and resolve issues, deficiencies, conflicts, and weaknesses within the complete set of requirements." | **Se aplica** | Cada problema encontrado se registra como comentario en el issue del requisito y se resuelve antes de la aprobación, o queda como supuesto con responsable y fecha. |

### d) "Manage system/software requirements."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| d.1 "Obtain explicit agreement on the system/software requirements." | **Se aplica** | El cliente aprueba por escrito la especificación al cerrar ACT-01, el 12 de febrero de 2027. |
| d.2 "Maintain traceability of the system/software requirements." | **Se aplica** | La trazabilidad bidireccional que pide la nota se mantiene así: hacia atrás, el campo *Origen / Trazabilidad* liga cada requisito con las necesidades NI y N; hacia adelante, cada requisito es *sub-issue* de su módulo y es referenciado por los *pull requests* (07d) y por los casos de prueba (6.4.9). |
| d.3 "Provide key artifacts and information items that have been selected for baselines." | **Se aplica** | La especificación aprobada queda como línea base del hito 1.2 bajo 6.3.5. Cualquier cambio posterior se registra como solicitud en los Issues, con su evaluación de impacto. |

**Resumen del tailoring de ISO/IEC/IEEE 12207:** de 16 tareas, 15 se aplican y 1 se aplica en parte (b.2). De las 6 categorías de b.5, 2 se aplican, 3 en parte y 1 adaptada.

## 3. Caracterización según CMMI

Las citas se toman del documento del curso *Una Introducción a CMMI* (Axentia), igual que en [[05a-Intro-Gestion-Riesgos]].

### 3.1 Área de proceso: Desarrollo de Requerimientos (RD)

Según el material del curso, esta área es *"la encargada de producir y analizar los requerimientos del cliente, del producto, y de las componentes del producto"*. Corresponde a las actividades b) y c) de 6.4.3.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Desarrollar Requerimientos del Cliente:** "Se relevan las necesidades, expectativas, restricciones e interfaces y se traducen en requerimientos del cliente." | **Se aplica parcialmente** | El relevamiento se hizo en el Paso 2 con 6.4.2. Aquí solo se confirma con el cliente. |
| SP 1.1 "Relevar Necesidades" | **Se aplica parcialmente** | Se confirman con el cliente las necesidades N-1 a N-6 y NI-01 a NI-15 en ACT-01. No se hace un nuevo relevamiento. |
| SP 1.2 "Desarrollar los Requerimientos del Cliente" | **Se aplica** | Las necesidades de los interesados ([[02d-Necesidades-Interesados]]) son los requerimientos del cliente; se ajustan si la revisión lo exige. |
| **SG 2 Desarrollar los Requerimientos del Producto:** "Los requerimientos del cliente son refinados y elaborados para obtener los requerimientos del producto y sus componentes." | **Se aplica** | Equivale a 6.4.3.3 b). |
| SP 2.1 "Establecer Requerimientos del Producto y sus Componentes" | **Se aplica** | 40 RF y 17 RNF. Corresponde a b.1 y b.5. |
| SP 2.2 "Asignar Requerimientos a las Componentes del Producto" | **Se aplica** | Los RF se asignan a los módulos y los RNF a las entidades de la arquitectura (07c, c.3). |
| SP 2.3 "Identificar Requerimientos de Interfaz" | **Se aplica** | INT-01 a INT-04. Corresponde a b.5 iii). |
| **SG 3 Analizar y Validar Requerimientos:** "Los requerimientos son analizados y validados, y se desarrolla una definición de la funcionalidad requerida." | **Se aplica** | Equivale a 6.4.3.3 c). |
| SP 3.1 "Desarrollar Concepto de Operación y Escenarios" | **Se aplica parcialmente** | Los escenarios son los criterios de aceptación en formato *Dado / cuando / entonces*. No se elabora un concepto de operación completo. |
| SP 3.2 "Desarrollar una Definición de la Funcionalidad Requerida" | **Se aplica** | La agrupación de los RF en módulos, con su descripción y alcance (formulario `modulo`). |
| SP 3.3 "Analizar Requerimientos" | **Se aplica** | Corresponde a c.1 y c.4. |
| SP 3.4 "Analizar Requerimientos para Balancear Necesidades y Restricciones" | **Se aplica** | Se contrastan los requisitos con el plazo, el presupuesto y el equipo. Por ejemplo, la carga normal de 300 usuarios de RNF-02 se valida con el cliente para no sobredimensionar la infraestructura. |
| SP 3.5 "Validar Requerimientos" | **Se aplica** | Revisión con el cliente en ACT-01 (c.3) y retroalimentación de la validación de cada incremento. |

### 3.2 Área de proceso: Administración de Requerimientos (REQM)

El material del curso destaca que en REQM *"cualquier cambio realizado a los requerimientos se efectúe de manera controlada"*, que es la respuesta directa a RSG-13. Corresponde a la actividad d) de 6.4.3.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Administrar Requerimientos:** "Los requerimientos son administrados, y se identifican las inconsistencias entre los requerimientos y los planes y otros artefactos del proyecto." | **Se aplica** | Durante todo el proyecto, no solo en ACT-01. |
| SP 1.1 "Comprender el significado de los requerimientos" | **Se aplica** | Cada requisito se revisa con el cliente y con el equipo que lo implementará antes de la línea base. |
| SP 1.2 "Obtener compromiso de los participantes/interesados acerca de los requerimientos" | **Se aplica** | Aprobación del cliente (d.1) y compromiso del equipo con la estimación del Paso 6, que se hizo sobre esta misma línea base. |
| SP 1.3 "Administrar cambios a los requerimientos" | **Se aplica** | Solo el cliente puede solicitar cambios; se registran en un issue con evaluación de impacto en esfuerzo, cronograma y riesgos, y entran únicamente al inicio del incremento siguiente. |
| SP 1.4 "Mantener la trazabilidad bidireccional de los requerimientos" | **Se aplica** | Corresponde a d.2. |
| SP 1.5 "Identificar inconsistencias entre los requerimientos y otros productos del proyecto" | **Se aplica** | Al aprobar un cambio se revisan la EDT, el cronograma, los riesgos y los casos de prueba afectados. |

### 3.3 Objetivo y prácticas genéricas

Se persigue el objetivo genérico **GG 2 "Institucionalizar un proceso administrado"**.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| GP 2.1 "Establecer políticas organizacionales" | **Se aplica parcialmente** | La política se reduce a la regla de cambios de SP 1.3 y a los formularios obligatorios de Issues. |
| GP 2.2 "Planificar el proceso" | **Se aplica** | ACT-01 en el cronograma, más el paso 2 de cada incremento en 04c. |
| GP 2.3 "Proveer Recursos" | **Se aplica** | 420 h de las seis personas en ACT-01, GitHub Issues y la vista "Registro de Requisitos". |
| GP 2.4 "Asignar responsabilidades" | **Se aplica** | Un integrante coordina la especificación y es el único que integra los cambios aprobados; cada módulo tiene un responsable de sus requisitos. |
| GP 2.5 "Entrenar al personal" | **No se aplica** | El equipo ya usa los formularios desde el Paso 2. |
| GP 2.6 "Administrar la configuración" | **Se aplica** | Línea base del hito 1.2 y control de cambios en los Issues (d.3). |
| GP 2.7 "Identificar e involucrar a los interesados" | **Se aplica** | El cliente revisa y aprueba la especificación y es el único que solicita cambios. El analista de pruebas revisa que cada requisito sea verificable. |
| GP 2.8 "Monitorear y controlar los procesos" | **Se aplica** | Avance diario de ACT-01 frente a su PERT y número de solicitudes de cambio por incremento. |
| GP 2.9 "Evaluar adhesión objetivamente" | **Se aplica parcialmente** | Un integrante distinto del autor revisa que cada issue tenga todos los campos completos. No hay un área de aseguramiento independiente. |
| GP 2.10 "Revisar el estado con la alta gerencia" | **Se aplica parcialmente** | No existe una gerencia distinta del equipo; el estado de los requisitos y de los cambios se presenta al cliente en cada punto de control. |

**Referencia:** Axentia. *Una Introducción a CMMI*. Material del curso: GG 2 y prácticas genéricas, p. 12; Administración de Requerimientos (REQM), pp. 15-16; Desarrollo de Requerimientos (RD), pp. 24-25.

## 4. Narrativa de implementación consolidada

> Entre paréntesis se indica la cláusula que respalda cada paso. Las reuniones con el cliente y la solicitud de cambio del incremento 2 son un ejemplo ilustrativo de cómo se ejecuta el proceso; las fechas, el esfuerzo y los requisitos son los del proyecto.

### 4.1 Preparación (1 de febrero de 2027)

ACT-01 abrió el proyecto el 1 de febrero, con las seis personas y 420 horas planificadas (**GP 2.2**, **GP 2.3**). Al ser la primera actividad crítica y no tener holgura, el equipo acordó una regla desde el primer día: una ambigüedad que no se resolviera en la semana 1 no podía detener la actividad, sino que quedaría como supuesto con responsable y fecha. Un integrante asumió la coordinación de la especificación (**GP 2.4**).

El equipo repasó la frontera del sistema: cinco roles que usan la interfaz web, cuatro servicios externos y las exclusiones de la declaración de alcance (**a.1**). Dejó escrita la estrategia: la línea base completa se aprobaría en ACT-01 y, durante los incrementos, solo se refinarían los requisitos del incremento en curso y entrarían cambios al inicio de cada uno (**a.2**). Las herramientas eran los formularios de Issues y la vista "Registro de Requisitos" que ya existían desde el Paso 2; solo hubo que dar acceso de lectura al cliente (**a.3**, **a.4**, **GP 2.5**, no aplicada).

### 4.2 Análisis de la línea base (semana 1)

Cada integrante tomó dos módulos y revisó sus requisitos con las características de la norma: necesario, sin ambigüedad, verificable, factible y trazable (**c.1**, **SP 3.3**). El analista de pruebas revisó que cada criterio de aceptación y cada métrica se pudieran probar (**GP 2.7**). Así se confirmaron las funciones (**b.1**, **SP 2.1**), los estados de cada entidad (**b.2**), las cuatro interfaces externas (**b.5 iii**, **SP 2.3**) y las restricciones tecnológicas del enunciado (**b.3**).

Esta revisión debe detectar problemas como los dos siguientes, que la revisión cruzada del equipo ya encontró en la línea base del Paso 2 y que quedaron corregidos en los issues (**c.4**):

- **RSG-03.** RF-29 pedía en el formulario de idoneidad datos del hogar y de la familia, pero el criterio de aceptación no exigía una autorización específica para ese tratamiento. Se agregó un criterio que la exige y se ligó RF-29 a RNF-11.
- **RSG-02.** RF-13 ya impedía publicar a un refugio no verificado, pero la contingencia del riesgo pide además avisar a los adoptantes con solicitudes abiertas cuando se suspende un refugio falso. RF-38 ocultaba sus publicaciones, pero no avisaba a esos adoptantes. Se agregó ese criterio, de modo que la contingencia quedara en un requisito verificable y no solo en el registro de riesgos.

Con esos ajustes, cada requisito que responde a un riesgo quedó enlazado con su issue `[RSG-XX]`: RF-10, RF-13 y RF-38 con RSG-02; RF-01, RF-02, RF-29 y RNF-11 con RSG-03; RF-29, RF-32 y RF-33 con RSG-12 (**b.4**, **b.5 vi**).

### 4.3 Revisión con el cliente (semana 2)

En dos sesiones, el equipo presentó al cliente la especificación por módulos (**c.3**, **SP 1.1**, **SP 3.5**, **REQM SP 1.1**). Se le pidió decidir sobre los supuestos que el equipo había fijado en el Paso 1:

- **A7:** la conexión lenta de referencia de RNF-01 (1,6 Mbps y 150 ms).
- **A8:** la carga normal de 300 usuarios de RNF-02.
- **A9:** el nivel AA de WCAG 2.1 en RNF-06.

El cliente aceptó los tres. Sobre A8 se analizó además el equilibrio entre necesidad y costo: subir la carga normal habría obligado a más instancias y a un costo de operación mayor (**SP 3.4**). El cliente también confirmó que el formulario de idoneidad sería obligatorio en toda solicitud, que es la respuesta a RSG-12, y que el seguimiento posadopción (RF-32 y RF-33) se mantendría en el alcance (**SP 1.2**).

Las métricas de los RNF quedaron confirmadas como las medidas críticas con las que se juzgaría el cumplimiento técnico del proyecto (**c.2**). El 12 de febrero, el cliente aprobó por escrito la especificación (**d.1**, **REQM SP 1.2**) y la versión aprobada quedó como línea base bajo la gestión de la configuración (**d.3**, **GP 2.6**). ACT-01 cerró en su fecha esperada y ACT-02 y ACT-03 arrancaron según el cronograma (**GP 2.8**).

### 4.4 Durante los incrementos

Al iniciar cada incremento, el responsable de cada módulo tomó sus requisitos de la línea base y los refinó con la retroalimentación de la validación anterior (**SP 2.2**, **SP 3.2**). La trazabilidad se mantuvo en los dos sentidos: cada requisito con su necesidad de origen y con su módulo, y luego con los *pull requests* de 07d y los casos de prueba de 6.4.9 (**d.2**, **REQM SP 1.4**).

Al ver la versión 1 en producción, el cliente pidió agregar donaciones a los refugios. El equipo registró la solicitud en un issue, evaluó su impacto y la comparó con la declaración de alcance, que excluye pagos y donaciones de forma explícita. El cliente decidió dejarla para una fase posterior al contrato (**REQM SP 1.3**, **GP 2.1**). En otra ocasión aceptó un ajuste menor en los criterios de RF-30 que entró al inicio del incremento 2; al aprobarlo se revisaron los casos de prueba y la estimación de MOD-08 afectados (**REQM SP 1.5**). En los puntos de control, el estado de los requisitos y de las solicitudes de cambio se presentó al cliente (**GP 2.10**). Un integrante distinto del autor revisó que cada issue nuevo o modificado tuviera todos sus campos (**GP 2.9**).

### 4.5 Resultado

PetAdopt trabaja sobre una especificación analizada, aprobada por el cliente y protegida como línea base desde el 12 de febrero. Los cuatro riesgos que se originan en este proceso tienen una respuesta en los propios requisitos (RSG-02, RSG-03 y RSG-12) o en la regla de cambios (RSG-13). La primera actividad crítica termina en su fecha porque las ambigüedades no bloquean la aprobación. Todo lo que se verifica y valida después tiene un criterio que nació aquí y una traza hacia la necesidad que lo justifica.
