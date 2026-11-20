# Paso 7c — Proceso: 6.4.4 Definición de la arquitectura

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Las citas de la norma se transcriben en su idioma original, igual que en [[05a-Intro-Gestion-Riesgos]].

---

## 1. Identificación del proceso

- **Nombre del proceso:** 6.4.4 Definición de la arquitectura (*Architecture Definition process*), proceso técnico de ISO/IEC/IEEE 12207:2017.
- **Relacionado con (de la tabla de selección de 07a):** Calidad (principal) y riesgos.
- **Justificación de la selección:** Es la causa raíz probable de 8 de los 17 RNF (rendimiento, capacidad, disponibilidad, escalabilidad, cifrado, confidencialidad e imágenes) y de 3 riesgos altos (RSG-01, RSG-04 y RSG-05). Un error de arquitectura se descubre tarde, en las pruebas de carga o de seguridad, y su corrección afecta a todos los incrementos.

**Dónde ocurre en el proyecto.** La arquitectura se define una sola vez, en la base del proyecto, con la actividad [ACT-02] *Diseñar la arquitectura de la plataforma* (EDT 1.2.2; semanas 2 a 4, del 12 al 22 de febrero de 2027; 210 h). En cada incremento se revisa sin rehacerla (paso 3 de la secuencia de [[04c-Modelo-Ciclo-Vida]]). ACT-02 no está en la ruta crítica, pero su holgura es de apenas 0,83 días, y de ella dependen los componentes transversales del MOD-00 ([ACT-04]) y, a través de ellos, todos los incrementos.

**RNF y riesgos que este proceso debe resolver:**

| Elemento | Qué exige a la arquitectura |
|---|---|
| RNF-01, RNF-17 | Páginas en menos de 3 s en conexión lenta e imágenes servidas en versiones livianas. |
| RNF-02, RNF-03 | Búsqueda en menos de 2 s y 1.000 usuarios simultáneos. |
| RNF-04, RNF-05 | Disponibilidad del 99 % y crecimiento agregando instancias sin modificar el código. |
| RNF-09, RNF-16 | Cifrado de la información personal y confidencialidad de las solicitudes de adopción. |
| RSG-01 | Exposición de los datos del formulario de idoneidad. |
| RSG-04 | Búsqueda lenta o caída con 1.000 usuarios simultáneos. |
| RSG-05 | Fotos pesadas subidas por los refugios que degradan la carga. |

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

El propósito del proceso (§6.4.4.1) es *"to generate system architecture alternatives, to select one or more alternative(s) that frame stakeholder concerns and meet system requirements, and to express this in a set of consistent views."* La cláusula §6.4.4.3 establece que *"The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Architecture Definition process."* Se citan las seis actividades y sus 32 tareas, con la decisión del equipo para cada una.

**Criterio de adaptación.** PetAdopt es una plataforma web única, con tecnologías fijadas por el enunciado (Python con Django y una base de datos SQL), un horizonte de seis meses y un equipo de seis personas. Por eso se aplican todas las tareas que deciden la estructura del sistema y su evaluación frente a los RNF, se aligera el aparato formal (marcos de arquitectura, hojas de ruta de largo plazo, gobierno de arquitectura) y se omite lo que solo tiene sentido en sistemas de larga vida.

### a) "Prepare for architecture definition."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| a.1 "Review pertinent information and identify key drivers of the architecture." | **Se aplica** | Los impulsores clave son los RNF de la tabla de la sección 1, la Ley 1581 (RNF-11), las tecnologías fijadas por el enunciado y las cuatro interfaces externas INT-01 a INT-04 ([[02e-Requisitos-Interfaz]]). La nota 1 de la tarea incluye las restricciones regulatorias y legales entre las fuentes de impulsores, lo que justifica incluir la Ley 1581. |
| a.2 "Identify stakeholder concerns." | **Se aplica** | Las preocupaciones se toman de [[02b-Actores]] y [[02d-Necesidades-Interesados]]: los adoptantes, que sus datos no se expongan y que la búsqueda sea rápida en el celular; los refugios, subir fotos sin restricciones técnicas; el cliente, la disponibilidad y el costo de operación; el equipo, que el código se pueda mantener. La nota 1 menciona explícitamente disponibilidad, seguridad, escalabilidad y riesgos para los datos, que coinciden con los RNF de la sección 1. |
| a.3 "Define the Architecture Definition roadmap, approach, and strategy." | **Se aplica (adaptada)** | Se definen el enfoque y la estrategia: la arquitectura se establece completa en ACT-02 y se revisa en cada incremento (04c). No se elabora una hoja de ruta de largo plazo, porque el estado final previsto es la versión 3 al cierre del contrato. |
| a.4 "Define architecture evaluation criteria based on stakeholder concerns and key requirements." | **Se aplica** | Los criterios y sus pesos se fijan antes de proponer alternativas, para que la elección no se ajuste a una preferencia previa del equipo. Se detallan en la narrativa (sección 4). |
| a.5 "Identify and plan for the necessary enabling systems or services needed to support the Architecture Definition process." | **Se aplica** | Los sistemas habilitantes son la wiki del repositorio (descripción de la arquitectura y registro de decisiones), Mermaid para los diagramas (el mismo recurso del mapa de procesos de 03a) y el entorno de pruebas para la prueba de concepto de carga. |
| a.6 "Obtain or acquire access to the enabling systems or services to be used." | **Se aplica parcialmente** | La wiki y Mermaid ya están disponibles. El entorno de pruebas lo provee 6.2.2 Gestión de la infraestructura en [ACT-03], que corre en paralelo con ACT-02. |

### b) "Develop architecture viewpoints."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| b.1 "Select, adapt, or develop viewpoints and model kinds based on stakeholder concerns." | **Se aplica** | Se eligen tres puntos de vista: contexto (para el cliente: qué hace la plataforma y con qué servicios externos se comunica), contenedores (para el equipo: qué componentes se despliegan y cómo se comunican) y despliegue (para cumplir RNF-03, RNF-04 y RNF-05: cuántas instancias hay y dónde se ejecutan). |
| b.2 "Establish or identify potential architecture framework(s) to be used in developing models and views." | **Se aplica (adaptada)** | En lugar de un marco completo conforme a ISO/IEC/IEEE 42010, que la norma remite como referencia, se usa el modelo C4 en sus niveles de contexto y contenedores, más un diagrama de despliegue. Es suficiente para un único sistema web y lo puede leer todo el equipo. |
| b.3 "Capture rationale for selection of framework(s), viewpoints and model kinds." | **Se aplica** | La justificación de b.1 y b.2 queda escrita al inicio del documento de arquitectura. |
| b.4 "Select or develop supporting modelling techniques and tools." | **Se aplica** | Diagramas en Mermaid dentro de la wiki, versionados con el resto de la documentación. |

### c) "Develop models and views of candidate architectures."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| c.1 "Define the software system context and boundaries in terms of interfaces and interactions with external entities." | **Se aplica** | La frontera del sistema la cruzan los actores de 02b y los cuatro servicios externos INT-01 a INT-04. Es la vista de contexto. |
| c.2 "Identify architectural entities and relationships between entities that address key stakeholder concerns and critical software system requirements." | **Se aplica** | Las entidades responden a los RNF de la sección 1: balanceador de carga, instancias de la aplicación Django, base de datos SQL, caché, cola de tareas asíncronas y almacenamiento de objetos para imágenes. La nota de la tarea aclara que la arquitectura atiende solo los requisitos que la condicionan; los demás quedan para 6.4.5 Diseño. |
| c.3 "Allocate concepts, properties, characteristics, behaviors, functions, or constraints that are significant to architecture decisions of the software system to architectural entities." | **Se aplica** | Cada RNF de la sección 1 se asigna a la entidad que lo garantiza. Por ejemplo, RNF-05 a las instancias sin estado detrás del balanceador, RNF-17 al almacenamiento de objetos con versiones redimensionadas y RNF-16 a la capa de autorización de la aplicación. Es la base de la trazabilidad de f.6. |
| c.4 "Select, adapt, or develop models of the candidate architectures of the software system." | **Se aplica** | Se modelan tres candidatas: (A) aplicación Django modular con instancias horizontales sin estado; (B) servicios separados para búsqueda, notificaciones y núcleo; (C) aplicación en un único servidor que crece en capacidad. |
| c.5 "Compose views from the models in accordance with identified viewpoints to express how the architecture addresses stakeholder concerns and meets stakeholder and system/software requirements." | **Se aplica** | Se elaboran las tres vistas de b.1 para la candidata seleccionada. Para las descartadas basta la vista de contenedores, que es la que permite compararlas. |
| c.6 "Harmonize the architecture models and views with each other." | **Se aplica (adaptada)** | No se definen reglas formales de correspondencia. Un integrante distinto del autor revisa que los nombres de los componentes y de las interfaces coincidan entre las tres vistas. |

### d) "Relate the architecture to design."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| d.1 "Identify software system elements that relate to architectural entities and the nature of these relationships." | **Se aplica** | Cada módulo funcional (MOD-00 a MOD-10) se implementa como una aplicación Django dentro del contenedor de la aplicación. Así, la estructura del código refleja la de los requisitos. |
| d.2 "Define the interfaces and interactions among the software system elements and external entities." | **Se aplica (a nivel arquitectónico)** | Las interfaces INT-01 a INT-04 se definen al nivel de 02e: dirección, datos intercambiados y comportamiento ante fallas. Como indica la nota, el detalle (formatos, operaciones) se refina en 6.4.5 Diseño. |
| d.3 "Partition, align and allocate requirements to architectural entities and system elements." | **Se aplica** | Los RF quedan asignados a través de los módulos (d.1) y los RNF, a través de la asignación de c.3. |
| d.4 "Map software system elements and architectural entities to design characteristics." | **Se aplica parcialmente** | Se registran solo las características de diseño que impone la arquitectura: módulos sin estado en memoria, acceso a la base de datos únicamente a través del ORM de Django y llamadas a servicios externos fuera del ciclo de la petición. El resto queda a cargo de 6.4.5. |
| d.5 "Define principles for the software system design and evolution." | **Se aplica** | Se definen cinco principios: (1) ninguna instancia guarda estado propio; (2) ningún dato personal viaja en la URL ni se registra en bitácoras sin cifrar; (3) toda imagen pasa por el redimensionamiento antes de publicarse; (4) toda llamada a un servicio externo es asíncrona o tiene reintentos y un tiempo máximo de espera; (5) un módulo nuevo se agrega como una aplicación Django sin modificar las existentes. |

### e) "Assess architecture candidates."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| e.1 "Assess each candidate architecture against constraints and requirements." | **Se aplica** | Funciona como filtro previo: se descarta toda candidata que no pueda cumplir un RNF o una restricción del enunciado. |
| e.2 "Assess each candidate architecture against stakeholder concerns using evaluation criteria." | **Se aplica** | Las candidatas que pasan el filtro se comparan con la matriz ponderada de a.4. Como sugiere la nota, se apoya en el Registro de Riesgos (6.3.4). |
| e.3 "Select the preferred architecture(s) and capture key decisions and rationale." | **Se aplica** | Cada decisión queda en un registro de decisiones de arquitectura (ADR) con contexto, alternativas, decisión, consecuencias y los RNF y riesgos relacionados. |
| e.4 "Establish the architecture baseline of the selected architecture." | **Se aplica** | La versión aprobada del documento de arquitectura (entregable 1.2.2 de [[04b-Declaracion-Alcance]]) queda como línea base al cerrar el hito 1.2. |

### f) "Manage the selected architecture."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| f.1 "Formalize the architecture governance approach and specify governance‐related roles and responsibilities, accountabilities, and authorities related to design, quality, security, and safety." | **Se aplica (adaptada)** | No se crea un comité de arquitectura. El desarrollador con rol de líder técnico es el responsable de la arquitectura, y cualquier cambio necesita un ADR revisado por otro integrante. El analista de pruebas tiene voz en las decisiones que afectan los RNF verificables. |
| f.2 "Obtain explicit acceptance of the architecture by stakeholders." | **Se aplica** | El cliente aprueba la arquitectura al cerrar el hito 1.2, después de haber aprobado la especificación de requisitos en ACT-01 ([[07e-Proceso-Definicion-Requisitos]]). Se le presenta la vista de contexto y las consecuencias de cada ADR en costo y disponibilidad, no los detalles técnicos. |
| f.3 "Maintain concordance and completeness of the architectural entities and their architectural characteristics." | **Se aplica** | Se revisa en el paso 3 de cada incremento (04c), cuando los módulos nuevos se contrastan con la arquitectura base. |
| f.4 "Organize, assess and control evolution of the architecture models and views to help ensure that the architectural intent is met and the architectural vision and key concepts are correctly implemented." | **Se aplica** | La arquitectura solo cambia si un requisito del incremento lo exige, con un nuevo ADR, y el cambio se controla como cualquier otro elemento de configuración (6.3.5). |
| f.5 "Maintain the architecture definition and evaluation strategy." | **No se aplica** | La nota la asocia con la obsolescencia tecnológica y la experiencia de operación de largo plazo. En seis meses no se espera ninguna de las dos, y la estrategia definida en a.3 se mantiene hasta el cierre. Si ocurre un cambio de fondo, se trata con f.4. |
| f.6 "Maintain traceability of the architecture." | **Se aplica** | Cada ADR enlaza los issues de los RNF y riesgos que atiende, y la asignación de c.3 se actualiza si cambia una entidad. |
| f.7 "Provide key artifacts and information items that have been selected for baselines." | **Se aplica** | El documento de arquitectura y los ADR se entregan a 6.3.5 Gestión de la configuración como elementos de la línea base. |

**Resumen del tailoring de ISO/IEC/IEEE 12207:** de 32 tareas, 24 se aplican, 7 se aplican adaptadas o en parte y 1 no se aplica (f.5).

## 3. Caracterización según CMMI

Las citas se toman del documento del curso *Una Introducción a CMMI* (Axentia), igual que en [[05a-Intro-Gestion-Riesgos]].

### 3.1 Área de proceso: Solución Técnica (TS)

Se selecciona **Solución Técnica (TS)**, del nivel de madurez 3, porque según el material del curso incluye las actividades necesarias para *"Identificar y seleccionar una solución a los requerimientos"*, que es lo que hace 6.4.4. Sus prácticas de diseño detallado e implementación se reparten con 6.4.5 Diseño y con [[07d-Proceso-Implementacion]].

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Seleccionar Soluciones:** "Soluciones para el producto o para sus componentes son seleccionadas." | **Se aplica** | Es el objetivo central de este proceso. Corresponde a 6.4.4.3 c) y e). |
| SP 1.1 "Desarrollar Soluciones Alternativas y Criterios de Selección" | **Se aplica** | Las tres candidatas y los criterios ponderados. Corresponde a a.4 y c.4. |
| SP 1.2 "Evolucionar Conceptos Operacionales y Escenarios" | **Se aplica parcialmente** | Se evalúan dos escenarios operacionales que condicionan la arquitectura: el pico de 1.000 usuarios buscando mascotas y la caída de una instancia. No se desarrollan escenarios para cada módulo. |
| SP 1.3 "Seleccionar Soluciones" | **Se aplica** | Selección registrada en un ADR. Corresponde a e.3. |
| **SG 2 Desarrollar el Diseño:** "Se diseñan el producto y sus componentes." | **Se aplica parcialmente** | Solo en lo que corresponde a la arquitectura. El diseño detallado de cada módulo pertenece a 6.4.5. |
| SP 2.1 "Diseñar el Producto y las Componentes" | **Se aplica parcialmente** | Al nivel de contenedores y despliegue (c.5 y d.1). |
| SP 2.2 "Desarrollar un Paquete Técnico de Datos" | **Se aplica (adaptada)** | El paquete técnico se reduce al documento de arquitectura, los ADR y la asignación de RNF a entidades. Es el insumo de 6.4.5 y 6.4.7. |
| SP 2.3 "Diseñar Interfaces" | **Se aplica parcialmente** | Las interfaces externas INT-01 a INT-04 a nivel arquitectónico (d.2). Las internas entre módulos se diseñan en 6.4.5. |
| SP 2.4 "Realizar Análisis de Construir, Reusar o Comprar" | **Se aplica** | Es decisivo en PetAdopt: el correo, la geocodificación, el almacenamiento de imágenes y el monitoreo se contratan como servicios, y la autenticación reutiliza la de Django en lugar de construirse. |
| **SG 3 Implementar el Diseño del Producto:** "Las componentes del producto y la documentación de soporte son desarrolladas a partir del diseño." (SP 3.1 y SP 3.2) | **No se aplica en este proceso** | Se caracteriza en [[07d-Proceso-Implementacion]]. |

### 3.2 Área de proceso: Análisis y Toma de Decisiones (DAR)

El material del curso señala que TS requiere *"formalizar la evaluación de las posibles alternativas de solución a los requerimientos"* y remite a DAR, que se aplica también a decisiones técnicas *"(por ejemplo, diseños o arquitecturas alternativas)"*. Se selecciona DAR para que la elección de la arquitectura sea trazable y no dependa de la preferencia de un integrante.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Evaluar Alternativas:** "Las decisiones están basadas en la evaluación de alternativas usando criterios establecidos." | **Se aplica** | Solo para las decisiones que afectan un RNF de la sección 1 o el costo de operación. |
| SP 1.1 "Establecer Lineamientos para el Análisis de Decisiones" | **Se aplica** | Lineamiento: pasa por DAR toda decisión de arquitectura que afecte un RNF de rendimiento, disponibilidad o seguridad, o que implique contratar un servicio. Las demás se registran en un ADR sin matriz. |
| SP 1.2 "Establecer Criterios de Evaluación" | **Se aplica** | Equivale a 6.4.4.3 a.4. |
| SP 1.3 "Identificar Soluciones Alternativas" | **Se aplica** | Equivale a c.4. |
| SP 1.4 "Seleccionar Métodos de Evaluación" | **Se aplica** | Filtro por restricciones (e.1), matriz ponderada (e.2) y, para la candidata ganadora, una prueba de concepto de carga. |
| SP 1.5 "Evaluar Alternativas" | **Se aplica** | Equivale a e.1 y e.2. |
| SP 1.6 "Seleccionar Soluciones" | **Se aplica** | Equivale a e.3. |

### 3.3 Objetivo y prácticas genéricas

Se persigue el objetivo genérico **GG 2 "Institucionalizar un proceso administrado"**.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| GP 2.1 "Establecer políticas organizacionales" | **Se aplica parcialmente** | La política se reduce a los cinco principios de d.5 y al lineamiento de DAR SP 1.1. |
| GP 2.2 "Planificar el proceso" | **Se aplica** | El proceso está planificado como ACT-02 en el cronograma, con su esfuerzo y sus fechas. |
| GP 2.3 "Proveer Recursos" | **Se aplica** | 210 h del equipo, la wiki, Mermaid y el entorno de pruebas de ACT-03. |
| GP 2.4 "Asignar responsabilidades" | **Se aplica** | El líder técnico es el responsable (f.1). |
| GP 2.5 "Entrenar al personal" | **No se aplica** | El equipo ya conoce Django. El modelo C4 se explica en la misma sesión de arranque de ACT-02, sin entrenamiento formal. |
| GP 2.6 "Administrar la configuración" | **Se aplica** | La línea base de la arquitectura y los ADR quedan bajo 6.3.5 (e.4 y f.7). |
| GP 2.7 "Identificar e involucrar a los interesados" | **Se aplica** | El cliente aprueba la arquitectura (f.2) y el analista de pruebas participa en las decisiones sobre RNF verificables. |
| GP 2.8 "Monitorear y controlar los procesos" | **Se aplica** | Revisión de la arquitectura en cada incremento (f.3 y f.4). |
| GP 2.9 "Evaluar adhesión objetivamente" | **Se aplica parcialmente** | Un integrante distinto del autor revisa cada ADR. No hay un área de aseguramiento independiente. |
| GP 2.10 "Revisar el estado con la alta gerencia" | **Se aplica parcialmente** | No existe una gerencia distinta del equipo; el estado se presenta al cliente al cerrar el hito 1.2. |

**Referencia:** Axentia. *Una Introducción a CMMI*. Material del curso: GG 2 y prácticas genéricas, p. 12; Solución Técnica (TS), p. 25; Análisis y Toma de Decisiones (DAR), p. 34.

## 4. Narrativa de implementación consolidada

> Entre paréntesis se indica la cláusula que respalda cada paso. Las cifras de la matriz y la prueba de concepto son una propuesta del equipo para ilustrar cómo se ejecuta el proceso; se confirmarán al ejecutar ACT-02.

### 4.1 Preparación (semana 2)

El 12 de febrero de 2027, con la especificación de requisitos ya revisada con el cliente en ACT-01, arrancó ACT-02. El proceso estaba planificado en el cronograma con 210 horas y una holgura de menos de un día (**GP 2.2**), y el líder técnico asumió la responsabilidad de la arquitectura (**GP 2.4**, **f.1**). Ese mismo día dejó por escrito el enfoque: la arquitectura se definiría completa en estas dos semanas y en cada incremento solo se revisaría (**a.3**).

El equipo repasó la especificación y listó los impulsores de la arquitectura: los RNF de rendimiento, capacidad, disponibilidad y seguridad, la Ley 1581, el uso obligatorio de Django y SQL, y las cuatro interfaces externas (**a.1**). Luego, a partir de los actores y las necesidades del Paso 2, escribió las preocupaciones de cada interesado. La que más pesó fue la de los adoptantes: el formulario de idoneidad contiene datos de su hogar y su familia, y su exposición es el riesgo RSG-01 (**a.2**). Antes de dibujar cualquier alternativa, fijó los criterios y sus pesos, para evitar que la matriz se acomodara después a una preferencia (**a.4**, **DAR SP 1.1**, **DAR SP 1.2**, **TS SP 1.1**):

| Criterio | Peso |
|---|---:|
| Cumplimiento de RNF-02, RNF-03 y RNF-05 (búsqueda, capacidad y escalabilidad) | 30 % |
| Esfuerzo y ajuste al equipo y al plazo | 25 % |
| Protección de los datos personales (RNF-09, RNF-16, RSG-01) | 20 % |
| Costo de operación para el cliente | 15 % |
| Mantenibilidad (RNF-13) | 10 % |

Como recursos, el equipo usó la wiki del repositorio para el documento de arquitectura y los ADR, Mermaid para los diagramas y el entorno de pruebas que otro integrante montaba en paralelo en ACT-03 (**a.5**, **a.6**, **GP 2.3**). La sesión de arranque sirvió también para explicar el modelo C4 al resto del equipo (**GP 2.5**, no aplicada como entrenamiento formal).

### 4.2 Puntos de vista y vista de contexto (semana 2)

El líder técnico eligió tres puntos de vista: contexto, contenedores y despliegue, y dejó escrita la razón: el cliente solo necesita la vista de contexto, el equipo necesita la de contenedores y los RNF de capacidad se demuestran con la de despliegue (**b.1**, **b.2**, **b.3**). Todos los diagramas se harían en Mermaid dentro de la wiki (**b.4**).

La vista de contexto puso a PetAdopt en el centro, con los adoptantes, los refugios y el administrador de la plataforma a un lado y los servicios de correo, geocodificación, almacenamiento de imágenes y monitoreo al otro (**c.1**).

### 4.3 Tres candidatas (semana 3)

El equipo identificó las entidades que respondían a los RNF críticos: un balanceador, instancias de la aplicación, la base de datos SQL, una caché, una cola de tareas y el almacenamiento de objetos (**c.2**). Con ellas armó tres candidatas en vista de contenedores (**c.4**, **c.5**, **TS SP 1.1**, **DAR SP 1.3**):

- **A.** Aplicación Django modular, con varias instancias sin estado detrás de un balanceador.
- **B.** Tres servicios separados: búsqueda, notificaciones y núcleo.
- **C.** Una sola aplicación en un servidor que crece en capacidad cuando aumenta la carga.

Para compararlas, el equipo imaginó dos escenarios: un sábado de jornada de adopción con 1.000 personas buscando mascotas al mismo tiempo, y la caída de una instancia en plena jornada (**TS SP 1.2**).

### 4.4 Evaluación y selección (semana 3)

Primero aplicó el filtro de restricciones (**e.1**, **DAR SP 1.4**, **DAR SP 1.5**). La candidata C quedó descartada: un único servidor no puede crecer agregando instancias, como exige RNF-05, y su caída deja la plataforma fuera de servicio, lo que pone en riesgo el 99 % de RNF-04. Las candidatas A y B pasaron a la matriz (**e.2**):

| Criterio (peso) | A. Django modular | B. Servicios separados |
|---|---:|---:|
| Búsqueda, capacidad y escalabilidad (30 %) | 4 | 5 |
| Esfuerzo y ajuste al equipo y al plazo (25 %) | 5 | 2 |
| Protección de datos personales (20 %) | 4 | 4 |
| Costo de operación (15 %) | 4 | 2 |
| Mantenibilidad (10 %) | 4 | 3 |
| **Puntaje ponderado** | **4,25** | **3,40** |

B escalaba mejor la búsqueda, pero un equipo de seis personas con seis meses no podía sostener tres servicios con su propio despliegue y monitoreo, y el cliente pagaría más por operarlos. El equipo consultó el Registro de Riesgos y comprobó que A permitía tratar RSG-04 con caché e índices sin cambiar de estructura. Seleccionó A y lo registró en el ADR-01, con las alternativas, los puntajes, las consecuencias y los enlaces a los issues de RNF-02, RNF-03, RNF-05 y RSG-04 (**e.3**, **DAR SP 1.6**, **TS SP 1.3**, **f.6**).

Con el mismo método decidió qué construir y qué contratar: el correo, la geocodificación, el almacenamiento de imágenes y el monitoreo serían servicios externos, y la autenticación reutilizaría la de Django (**TS SP 2.4**). Esa decisión quedó en el ADR-02.

### 4.5 De la arquitectura al diseño (semanas 3 y 4)

Con A elegida, el equipo asignó cada RNF a la entidad que lo garantiza (**c.3**):

- **Instancias sin estado y balanceador:** RNF-03, RNF-04 y RNF-05.
- **Caché e índices de la base de datos:** RNF-02.
- **Almacenamiento de objetos con versiones redimensionadas:** RNF-01 y RNF-17.
- **TLS y cifrado en la base de datos:** RNF-09.
- **Capa de autorización de la aplicación:** RNF-12 y RNF-16.

Luego relacionó la arquitectura con el código: cada módulo, de MOD-00 a MOD-10, sería una aplicación Django dentro del contenedor de la aplicación (**d.1**). Así quedaron asignados también los requisitos funcionales (**d.3**). Las interfaces con los cuatro servicios externos se describieron al nivel de 02e, y el detalle de formatos y operaciones se dejó para 6.4.5 (**d.2**, **TS SP 2.3**). También se registraron las características de diseño que impone la arquitectura, como que ninguna vista guarde estado en memoria (**d.4**).

El equipo cerró esta parte con los cinco principios de diseño (**d.5**, **GP 2.1**). Uno de ellos responde directamente a RSG-05: toda foto que suba un refugio pasa por el redimensionamiento antes de publicarse, sin importar su peso original.

Las tres vistas se completaron para A. Un desarrollador que no había participado en su elaboración las revisó y encontró que la cola de tareas tenía nombres distintos en dos vistas; se corrigió antes de continuar (**c.5**, **c.6**). El documento de arquitectura, los ADR y la asignación de RNF formaron el paquete técnico que recibirían el diseño y la implementación (**TS SP 2.1**, **TS SP 2.2**).

### 4.6 Prueba de concepto, aprobación y línea base (semana 4)

En el entorno de pruebas de ACT-03, el analista de pruebas ejecutó una prueba de concepto de carga sobre un esqueleto de la candidata A, con 1.000 usuarios virtuales consultando una búsqueda. El objetivo no era cumplir el RNF con el producto terminado, sino confirmar que la estructura elegida podía cumplirlo (**DAR SP 1.4**, **GP 2.7**).

El 22 de febrero, el líder técnico presentó al cliente la vista de contexto y las consecuencias de los ADR: cuántas instancias se pagarían y qué se ganaba en disponibilidad. El cliente, que ya había aprobado la especificación el 12 de febrero, aprobó la arquitectura (**f.2**, **GP 2.10**). Un integrante distinto del autor verificó que cada ADR tuviera sus campos completos (**GP 2.9**). La versión aprobada del documento quedó como línea base del hito 1.2 y se entregó a la gestión de la configuración (**e.4**, **f.7**, **GP 2.6**).

### 4.7 Durante los incrementos

En el paso 3 de cada incremento, el líder técnico contrasta los módulos nuevos con la arquitectura base (**f.3**, **GP 2.8**). En el incremento 2, por ejemplo, los reportes de seguimiento posadopción incluyen fotos. Se verificó que usaran el mismo almacenamiento y el mismo redimensionamiento, sin crear una ruta paralela. La arquitectura no cambió.

Si un requisito llegara a exigir un cambio, se tramitaría con un nuevo ADR revisado por otro integrante y controlado como un elemento de configuración (**f.4**, **f.6**). La estrategia de arquitectura no se reformula durante el proyecto (**f.5**, no aplicada).

### 4.8 Resultado

PetAdopt cuenta con una arquitectura elegida entre alternativas con criterios fijados de antemano, asignada RNF por RNF a sus componentes, aprobada por el cliente y protegida como línea base. Los tres riesgos altos que se originan en este proceso (RSG-01, RSG-04 y RSG-05) tienen una respuesta estructural desde la semana 4, antes de que se escriba el primer módulo.
