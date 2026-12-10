# Paso 7d — Proceso: 6.4.7 Implementación

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Las citas de la norma se transcriben en su idioma original, igual que en [[05a-Intro-Gestion-Riesgos]].

---

## 1. Identificación del proceso

- **Nombre del proceso:** 6.4.7 Implementación (*Implementation process*), proceso técnico de ISO/IEC/IEEE 12207:2017.
- **Relacionado con (de la tabla de selección de 07a):** Ruta crítica (principal) y calidad.
- **Justificación de la selección:** Es el origen de 6 de las 17 actividades críticas, incluida ACT-07 (MOD-04), la de mayor incertidumbre de la ruta. Concentra la mayor parte del esfuerzo del FPA y no tiene holgura. También origina la estructura y la documentación del código (RNF-13) y la compatibilidad (RNF-14).

**Dónde ocurre en el proyecto.** El proceso se ejecuta en los diez paquetes de desarrollo de módulos de la EDT (1.3.1 a 1.5.2), que suman 2.319 h, más de la mitad del esfuerzo del proyecto. Seis de ellos están en la ruta crítica y ocupan unos 63 de los 114,5 días hábiles esperados del cronograma:

| Actividad crítica | Módulo | Fechas (2027) | Esfuerzo | Personas | σ (días) |
|---|---|---|---:|---:|---:|
| [ACT-05] | MOD-01 Cuentas y acceso | 24-feb a 4-mar | 232 h | 6 | 0,67 |
| [ACT-07] | MOD-04 Gestión de mascotas | 4-mar a 1-abr | 371 h | 3 | 2,50 |
| [ACT-08] | MOD-05 Búsqueda y filtrado | 1-abr a 7-abr | 193 h | 6 | 0,67 |
| [ACT-11] | MOD-02 Perfil del adoptante | 20-abr a 5-may | 155 h | 2 | 1,17 |
| [ACT-13] | MOD-07 Comunicación | 5-may a 28-may | 224 h | 2 | 1,67 |
| [ACT-17] | MOD-09 Calificaciones y reseñas | 10-jun a 24-jun | 193 h | 3 | 1,17 |

Los otros cuatro paquetes tienen holgura: [ACT-06] MOD-03 y [ACT-14] MOD-08 tienen 6 días cada uno, [ACT-12] MOD-06 también tiene 6 y [ACT-18] MOD-10 tiene 1,17. Esa holgura es el principal recurso para proteger la ruta, como se explica en la narrativa.

**RNF y riesgos que este proceso debe resolver:**

| Elemento | Qué exige a la implementación |
|---|---|
| RNF-13 | Complejidad ciclomática ≤ 10 por función, cobertura de pruebas unitarias ≥ 70 % y 100 % de módulos y funciones públicas documentados. |
| RNF-14 | Funcionamiento en las dos últimas versiones de Chrome, Firefox, Safari y Edge, y en pantallas desde 360 px. |
| RNF-09, RNF-12, RNF-16 | Contraseñas con hash y sal, control de acceso por rol en cada vista y confidencialidad de las solicitudes. |
| RSG-01, RSG-03, RSG-05 | Los controles de seguridad, de autorización del tratamiento de datos y de compresión de imágenes se materializan en el código. |
| RSG-07 | Retraso del incremento 1 por subestimar la base técnica; recae sobre ACT-07. |

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

El propósito del proceso (§6.4.7.1) es *"to realize a specified system element."* La norma precisa que, para software, la implementación combina *"construction (coding of newly built software elements), acquisition of new software packages (…) or re‐use of existing elements"*. La cláusula §6.4.7.3 establece que *"The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Implementation process."* Se citan las tres actividades y sus 13 tareas, con la decisión del equipo para cada una.

**Criterio de adaptación.** PetAdopt es software puro, construido sobre Django, sin hardware propio ni sistemas heredados que migrar. Por eso se aplican con todo su alcance las tareas de construcción, evaluación de unidades, evidencia y trazabilidad, que son las que determinan la calidad del código y la duración de la ruta crítica. Se omiten las tareas de hardware y de migración, y se adaptan las de elementos de servicio a la configuración de los servicios contratados.

### a) "Prepare for implementation."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| a.1 "Define an implementation strategy, with consideration of the following:" | **Se aplica** | La estrategia se define en la base técnica y se resume en la tabla siguiente, consideración por consideración. La nota de la tarea admite registrarla en el PMP; quedará incluida en [[08a-PMP]]. |
| a.2 "Identify constraints from the implementation strategy and implementation technology on the system/software requirements, architecture characteristics, design characteristics, or implementation techniques." | **Se aplica** | Las restricciones de la tecnología son las de Django y SQL: acceso a datos solo por el ORM, plantillas del servidor (que condicionan cómo se cumple WCAG en RNF-06) y las cuotas de los servicios externos (RSG-09). La nota 2 pide fijar criterios *implement-to*; son los umbrales de RNF-13. |
| a.3 "Identify and plan for the necessary and distinct software environments, including enabling systems or services needed to support development and testing." | **Se aplica** | Tres entornos separados (desarrollo, pruebas y producción), como sugiere la nota, más simuladores de los servicios INT-01 a INT-04 para que las pruebas unitarias no dependan de ellos. |
| a.4 "Obtain or acquire access to the software environments and other enabling systems or services." | **Se aplica** | Los entornos los monta 6.2.2 Gestión de la infraestructura en [ACT-03], que está en la ruta crítica y precede a ACT-05. |

**Consideraciones de la estrategia (tarea a.1):**

| Consideración de la norma | Decisión | Justificación |
|---|---|---|
| i) "development policies and standards, including standards that govern applicable safety, security, privacy and environmental practices; programming or coding standards; unit test policies; and language‐specific standards for implementing security features" | **Se aplica** | Guía de estilo PEP 8 verificada con un *linter*, documentación de funciones públicas (RNF-13), los mecanismos de seguridad propios de Django (protección CSRF, escape de plantillas, hash de contraseñas de RNF-09) y la regla de no registrar datos personales en bitácoras (principio 2 de [[07c-Proceso-Definicion-Arquitectura]]). |
| ii) "For reused or adapted software, methods to determine the level, source, and suitability of the reused system elements and security of the supply chain" | **Se aplica parcialmente** | Solo se usan paquetes de PyPI con mantenimiento activo y licencia compatible, y se revisan sus vulnerabilidades conocidas en cada *pull request*. No se evalúa formalmente la cadena de suministro más allá de eso. |
| iii) "procedures and methods for software development (construction) and development of unit tests; and the use of peer reviews, unit tests, and walkthroughs during implementation" | **Se aplica** | Cada cambio entra por una rama asociada a un issue, con pruebas unitarias, y se integra mediante *pull request* revisado por otro integrante. No se hacen recorridos (*walkthroughs*) formales. |
| iv) "use of CM control during software construction" | **Se aplica** | Git con la rama principal protegida: nadie integra sin revisión ni con pruebas fallidas. Lo gestiona 6.3.5. |
| v) "change management considerations for manual processes" | **No se aplica** | PetAdopt no reemplaza un proceso manual que deba gestionarse en el cambio. |
| vi) "implementation priorities to support data and software migration and transition, along with retirement of legacy systems" | **No se aplica** | No hay sistema heredado ni datos que migrar. La carga inicial de catálogos de ACT-07 se trata como datos semilla del propio código. |
| vii) "creation of manual or automated test procedures to verify that a software unit meets its requirements before creation of the software unit (test‐driven development)" | **Se aplica parcialmente** | Las pruebas se escriben antes del código solo para las reglas críticas: la autorización por rol (RNF-12), el acceso a las solicitudes (RNF-16) y la validación del formulario de idoneidad. Para el resto, las pruebas acompañan al código en el mismo *pull request*. |
| viii) "comprehensive or specialized life cycle development and support environments for realizing and managing requirements, models and prototypes, deliverable system or software elements, and test specifications and test cases" | **Se aplica** | GitHub concentra los requisitos (Issues), el código, la revisión (*pull requests*) y la integración continua que ejecuta las pruebas y mide RNF-13. |

**Criterio de entrada para las actividades críticas (agregado en la Entrega 2).** Como resultado del ciclo PDCA sobre el retraso de ACT-07 ([[E2-04a-Ciclo-PDCA]]), la estrategia de implementación incluye una regla más. Antes de iniciar una actividad crítica, el equipo identifica los componentes técnicos que no ha usado en el proyecto. Si hay alguno, hace una prueba técnica de máximo un día y estima por separado, con tres valores, las funciones que lo usan. La regla se aplica desde ACT-13 (MOD-07) y corresponde a la práctica PR-1 de [[E2-05a-Practicas-Mejora-Continua]].

### b) "Perform implementation."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| b.1 "Realize or adapt software elements, according to the strategy, constraints, and defined implementation procedures." | **Se aplica** | Cada paquete de desarrollo (ACT-05 a ACT-18) construye un módulo como aplicación Django, según la estructura fijada en 07c. La nota 1 incluye la reutilización y la configuración de elementos existentes, como la autenticación de Django. |
| b.2 "Realize or adapt hardware elements of software systems." | **No se aplica** | PetAdopt no tiene hardware propio: se ejecuta en un servicio de hosting que provee 6.2.2. |
| b.3 "Realize or adapt service elements of software systems." | **Se aplica (adaptada)** | No se construyen servicios. Se configuran los contratados en la arquitectura (correo, geocodificación, almacenamiento de imágenes y monitoreo), que la nota reconoce como elementos de servicio. |
| b.4 "Evaluate software unit and affiliated data or other information according to the implementation strategy and criteria." | **Se aplica** | Ningún *pull request* se integra sin cumplir los criterios de RNF-13 (complejidad, cobertura y documentación), sin pasar sus pruebas unitarias y sin la aprobación de un revisor. Coincide con los criterios de la nota 1. |
| b.5 "Package and store the software system element." | **Se aplica** | La copia maestra es la rama principal del repositorio. Al cerrar cada incremento se etiqueta la versión (v1, v2, v3) que reciben 6.4.8 Integración y 6.4.10 Transición. |
| b.6 "Record objective evidence that the software system element meets requirements." | **Se aplica** | Los reportes de la integración continua (pruebas, cobertura y complejidad) y la aprobación de la revisión quedan en cada *pull request*, enlazado a su issue. Son la evidencia que menciona la nota. |

### c) "Manage results of implementation."

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| c.1 "Record implementation results and anomalies encountered." | **Se aplica** | Cada defecto se registra como issue con la etiqueta `defecto`, enlazado al RF o RNF afectado. Como indica la nota, 6.3.2 y 6.3.8 analizan su causa raíz en los puntos de control. |
| c.2 "Maintain traceability of the implemented software system elements." | **Se aplica** | Cada *pull request* referencia su actividad `[ACT-XX]` y los RF que implementa, lo que da trazabilidad en los dos sentidos (nota 2). El archivo de dependencias registra las licencias de los paquetes de terceros (nota 1). |
| c.3 "Provide key artifacts and information items that have been selected for baselines." | **Se aplica** | El código etiquetado y los resultados de las pruebas unitarias de cada incremento se entregan a 6.3.5 como línea base, que son los artefactos típicos según la nota. |

**Resumen del tailoring de ISO/IEC/IEEE 12207:** de 13 tareas, 11 se aplican, 1 se aplica adaptada (b.3) y 1 no se aplica (b.2). De las 8 consideraciones de la estrategia (a.1), 4 se aplican, 2 en parte y 2 no se aplican.

## 3. Caracterización según CMMI

Las citas se toman del documento del curso *Una Introducción a CMMI* (Axentia), igual que en [[05a-Intro-Gestion-Riesgos]].

### 3.1 Área de proceso: Solución Técnica (TS), objetivo SG 3

En [[07c-Proceso-Definicion-Arquitectura]] se aplicaron los objetivos SG 1 y SG 2 de TS. Aquí se aplica el tercero, que cubre la implementación. El material del curso advierte que *"Hay que ser muy cuidadoso para no formalizar la práctica más allá de lo recomendable"*; por eso las prácticas se apoyan en las herramientas que el equipo ya usa (GitHub y la integración continua) y no en documentos adicionales.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 3 Implementar el Diseño del Producto:** "Las componentes del producto y la documentación de soporte son desarrolladas a partir del diseño." | **Se aplica** | Es el objetivo central de este proceso. Corresponde a 6.4.7.3 b). |
| SP 3.1 "Implementar el Diseño" | **Se aplica** | Cada módulo se construye a partir del diseño de 6.4.5 y de la arquitectura de 07c. Corresponde a b.1 y b.3. |
| SP 3.2 "Desarrollar la Documentación de Soporte" | **Se aplica parcialmente** | En este proceso se documentan el código y sus funciones públicas (RNF-13). Los manuales por tipo de usuario se elaboran aparte, en [ACT-23] (EDT 1.6.3). |

### 3.2 Área de proceso: Verificación (VER), objetivo SG 2

La revisión de código es la práctica que más protege RNF-13 y la que más influye en la duración de la ruta, porque un *pull request* que espera revisión detiene una actividad crítica. El material del curso cita como ejemplo de verificación *"Inspeccionar el código fuente de componentes de software clave"*. Se selecciona solo el objetivo de revisiones de pares; los objetivos SG 1 y SG 3 corresponden a 6.4.9 Verificación.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 2 Realizar Revisiones de Pares:** "Se realizan revisiones de pares sobre artefactos seleccionados." | **Se aplica** | Todo *pull request* es revisado por un integrante distinto del autor. Corresponde a a.1 iii) y b.4. |
| SP 2.1 "Preparar la Revisión de Pares" | **Se aplica (adaptada)** | La preparación se reduce a una plantilla de *pull request* con una lista de chequeo (RF cubiertos, pruebas, documentación, autorización por rol, accesibilidad) y al compromiso de revisar en menos de un día hábil. |
| SP 2.2 "Conducir la Revisión de Pares" | **Se aplica** | La revisión se hace en GitHub, con comentarios sobre el código. Para los módulos con datos sensibles (MOD-01, MOD-08) revisan dos integrantes. |
| SP 2.3 "Analizar Datos de la Revisión de Pares" | **Se aplica parcialmente** | En cada punto de control se revisan dos datos: el tiempo de espera de los *pull requests* y los defectos que escaparon a la revisión. No se lleva una estadística formal de inspección. |
| SG 1 "Preparar la Verificación" y SG 3 "Verificar Artefactos Seleccionados" | **No se aplican en este proceso** | Pertenecen a 6.4.9 Verificación. |

### 3.3 Objetivo y prácticas genéricas

Se persigue el objetivo genérico **GG 2 "Institucionalizar un proceso administrado"**.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| GP 2.1 "Establecer políticas organizacionales" | **Se aplica parcialmente** | La política es la estrategia de a.1 y la regla de la rama protegida. |
| GP 2.2 "Planificar el proceso" | **Se aplica** | Cada módulo es una actividad del cronograma con esfuerzo, fechas, personas y predecesoras. |
| GP 2.3 "Proveer Recursos" | **Se aplica** | Cinco desarrolladores y el analista de pruebas, los entornos de ACT-03 y la integración continua. |
| GP 2.4 "Asignar responsabilidades" | **Se aplica** | Cada actividad de desarrollo tiene un responsable (Assignee del issue) y cada *pull request*, un revisor. |
| GP 2.5 "Entrenar al personal" | **Se aplica parcialmente** | Una sesión al inicio del incremento 1 para acordar la estrategia de a.1, la plantilla de *pull request* y el uso de la integración continua. |
| GP 2.6 "Administrar la configuración" | **Se aplica** | Rama protegida, etiquetas de versión y línea base de cada incremento (b.5 y c.3). |
| GP 2.7 "Identificar e involucrar a los interesados" | **Se aplica parcialmente** | El cliente no participa en la implementación; el analista de pruebas sí, como revisor de las pruebas unitarias de los módulos críticos. |
| GP 2.8 "Monitorear y controlar los procesos" | **Se aplica** | Seguimiento semanal de las horas consumidas frente al PERT de cada actividad crítica y del tiempo de espera de las revisiones. |
| GP 2.9 "Evaluar adhesión objetivamente" | **Se aplica** | La integración continua bloquea automáticamente lo que incumple RNF-13; la revisión de pares verifica el resto de la estrategia. |
| GP 2.10 "Revisar el estado con la alta gerencia" | **Se aplica parcialmente** | No existe una gerencia distinta del equipo; el avance de los módulos se presenta al cliente en los puntos de control entre incrementos. |

**Referencia:** Axentia. *Una Introducción a CMMI*. Material del curso: GG 2 y prácticas genéricas, p. 12; Solución Técnica (TS), pp. 25-26; Verificación (VE), pp. 26-28.

## 4. Narrativa de implementación consolidada

> Entre paréntesis se indica la cláusula que respalda cada paso. Los episodios del incremento 1 (el retraso de ACT-07 y la reasignación) son un ejemplo ilustrativo de cómo se ejecuta el proceso; las cifras de esfuerzo, fechas y holguras son las del cronograma del Paso 6.

### 4.1 Preparación en la base técnica (semanas 2 a 4)

Mientras el líder técnico definía la arquitectura, el equipo dejó acordada la estrategia de implementación (**a.1**): PEP 8 verificado con un *linter*, los mecanismos de seguridad de Django activados por defecto, pruebas unitarias en cada *pull request* y revisión por otro integrante antes de integrar a la rama principal, que quedó protegida (**a.1 i, iii, iv**, **VER SG 2**). Para las reglas críticas, como la autorización por rol y el acceso a las solicitudes de adopción, se acordó escribir las pruebas antes que el código (**a.1 vii**). Solo se aceptarían paquetes de PyPI mantenidos y con licencia compatible (**a.1 ii**). Como no había sistemas heredados ni procesos manuales que reemplazar, esas consideraciones se descartaron por escrito (**a.1 v y vi**, no aplicadas).

El equipo listó las restricciones que imponía la tecnología: el acceso a datos solo por el ORM, las plantillas del servidor como base de la accesibilidad y las cuotas del servicio de geocodificación. Fijó como criterios *implement-to* los umbrales de RNF-13: complejidad ≤ 10, cobertura ≥ 70 % y documentación completa (**a.2**). Esos criterios se configuraron en la integración continua para que se midieran solos (**a.1 viii**, **GP 2.9**).

En [ACT-03] se montaron los tres entornos y los simuladores de los cuatro servicios externos, para que ninguna prueba unitaria dependiera del correo o de la geocodificación reales (**a.3**, **a.4**, **GP 2.3**). La estrategia, la plantilla de *pull request* con su lista de chequeo y el compromiso de revisar en menos de un día hábil se explicaron al equipo en una sesión de arranque (**VER SP 2.1**, **GP 2.1**, **GP 2.5**).

### 4.2 Construcción de los módulos del incremento 1 (semanas 4 a 10)

El 24 de febrero de 2027 empezó [ACT-05] MOD-01 Cuentas y acceso, con las seis personas del equipo. Cada integrante tomó un issue, abrió una rama y construyó su parte con sus pruebas (**b.1**, **SP 3.1**, **GP 2.4**). La autenticación no se escribió desde cero: se reutilizó y configuró la de Django (**b.1**, nota 1). Como MOD-01 maneja datos personales, cada *pull request* tuvo dos revisores (**VER SP 2.2**).

El 4 de marzo arrancaron en paralelo [ACT-06] MOD-03, con 6 días de holgura, y [ACT-07] MOD-04, crítica y la de mayor desviación de toda la ruta (σ = 2,5 días). En MOD-04, la carga de fotografías usó el almacenamiento y el redimensionamiento definidos en la arquitectura, en lugar de guardar las imágenes en la base de datos (**b.3**, **a.2**), lo que atiende RSG-05.

### 4.3 Proteger la ruta crítica: el caso de ACT-07

Cada viernes, el responsable de cada actividad crítica comparaba las horas consumidas con el PERT de su actividad, y el equipo revisaba cuánto esperaban los *pull requests* por revisión (**GP 2.8**, **VER SP 2.3**). En la tercera semana de ACT-07, el seguimiento mostró que MOD-04 avanzaba más lento de lo previsto. El formulario de publicación con varias fotos y los estados de la mascota resultaron más complejos que en la estimación, que es justamente el riesgo RSG-07.

La respuesta no fue relajar los criterios de calidad, sino usar la holgura disponible. ACT-06 iba adelantada y tenía 6 días de margen, así que un desarrollador de MOD-03 pasó a MOD-04 durante una semana. ACT-07 terminó dentro de su rango PERT y MOD-03 consumió parte de su holgura sin retrasar a [ACT-08], que depende de ambas. El retraso detectado quedó registrado como anomalía en el issue de ACT-07 para analizar su causa en el punto de control (**c.1**). La misma regla se dejó prevista para el incremento 2: si [ACT-13] MOD-07, crítica y con solo dos personas, se atrasa, recibe apoyo de [ACT-14] MOD-08, que tiene 6 días de holgura.

### 4.4 Evaluación de cada unidad y evidencia

Un *pull request* de MOD-04 que calculaba los estados de la mascota fue rechazado por la integración continua: una función tenía complejidad 14. El autor la dividió en tres funciones más simples, con sus pruebas, y el *pull request* pasó. El revisor también pidió documentar dos funciones públicas que faltaban (**b.4**, **GP 2.9**). Los reportes de pruebas, cobertura y complejidad, junto con la aprobación del revisor, quedaron en el *pull request*, enlazado al issue de ACT-07 y a los RF-13 a RF-17 que implementa (**b.6**, **c.2**).

En paralelo se documentaron el código y sus funciones públicas, que forman la documentación de soporte de este proceso. Los manuales de usuario se dejaron para [ACT-23] (**SP 3.2**). El analista de pruebas revisó las pruebas unitarias de las reglas de autorización antes de que pasaran a [ACT-09] (**GP 2.7**).

### 4.5 Cierre de cada incremento

El 7 de abril, al terminar [ACT-08], la rama principal se etiquetó como v1. Esa etiqueta es la copia maestra que recibieron la integración y la verificación del incremento 1 (**b.5**). El código etiquetado y los resultados de las pruebas unitarias se entregaron a la gestión de la configuración como línea base (**c.3**, **GP 2.6**). En el punto de control, el equipo presentó al cliente los módulos construidos (**GP 2.10**) y analizó con 6.3.2 los defectos registrados y el retraso de ACT-07. La lección quedó anotada: los formularios con varios archivos necesitan más esfuerzo del que asignó el FPA, y la estimación de MOD-08 en el incremento 2 lo tuvo en cuenta (**c.1**).

El mismo ciclo se repitió en los incrementos 2 y 3, con las etiquetas v2 y v3. Cada uno terminó con su código bajo línea base y la evidencia de cada unidad trazada a sus requisitos.

### 4.6 Resultado

Los diez módulos de PetAdopt se construyen con una estrategia común, criterios de calidad que se verifican automáticamente en cada cambio y revisión de pares obligatoria. La ruta crítica no se protege bajando la exigencia de RNF-13, sino con seguimiento semanal frente al PERT y con una regla explícita para usar la holgura de las actividades paralelas. Cada unidad deja evidencia trazable a sus requisitos, que es el insumo de la verificación (6.4.9) y de la línea base de cada incremento.
