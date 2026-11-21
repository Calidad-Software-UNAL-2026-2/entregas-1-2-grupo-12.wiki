# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

La ISO/IEC/IEEE 12207:2017 organiza sus 30 procesos en cuatro grupos: acuerdo (6.1), habilitación organizacional del proyecto (6.2), gestión técnica (6.3) y técnicos (6.4). El mapa de procesos los reorganiza según el papel que cumplen en PetAdopt:

- **Estratégicos:** fijan el rumbo del proyecto, es decir, el acuerdo con el cliente, el modelo de ciclo de vida, el plan y los objetivos de calidad.
- **De apoyo:** proveen control, información e infraestructura a los demás procesos.
- **Clave:** transforman las necesidades de los adoptantes y refugios en una plataforma operativa.

El proyecto sigue un **modelo de ciclo de vida incremental** (se justifica en [[04c-Modelo-Ciclo-Vida]]). Los procesos clave se repiten en cada incremento, mientras que los estratégicos y de apoyo acompañan todo el proyecto.

### 2.1 Procesos seleccionados

| Tipo | Proceso ISO/IEC/IEEE 12207:2017 | Justificación en PetAdopt |
|---|---|---|
| Estratégico | 6.1.2 Suministro | El equipo actúa como proveedor de la plataforma para el cliente. El acuerdo se formaliza en el contrato (Paso 8) y fija el alcance, el plazo de seis meses y los criterios de aceptación. |
| Estratégico | 6.2.1 Gestión del modelo de ciclo de vida | Se debe establecer el modelo incremental y definir qué módulos componen cada incremento. De esa decisión dependen el EDT, el cronograma y el orden de los procesos clave. |
| Estratégico | 6.2.5 Gestión de la calidad | El enunciado impone objetivos de calidad exigentes (carga < 3 s, disponibilidad del 99 %, WCAG 2.1, SUS ≥ 80, protección de datos), y alguien debe fijarlos como política del proyecto y verificar que se cumplan. |
| Estratégico | 6.3.1 Planificación del proyecto | Produce el PMP, el EDT, la estimación y el cronograma (Pasos 4, 6 y 8). Es el proceso que da dirección a todos los demás. |
| Apoyo | 6.2.2 Gestión de la infraestructura | El proyecto depende de GitHub (repositorio, wiki, Issues, Actions), de los entornos de desarrollo, pruebas y producción, y de los servicios externos INT-01 a INT-04. |
| Apoyo | 6.3.2 Evaluación y control del proyecto | Al cierre de cada incremento se compara el avance con el plan y se decide si se pasa al siguiente. Sin este control, un retraso en el primer incremento comprometería el plazo de seis meses. |
| Apoyo | 6.3.4 Gestión de riesgos | El dominio tiene riesgos propios: fraude en adopciones, exposición de datos personales, baja adopción de la plataforma por parte de los refugios y carga superior a la prevista. Se desarrolla en el Paso 5. |
| Apoyo | 6.3.5 Gestión de la configuración | Hay líneas base de requisitos (Issues), de documentación (wiki) y de código (ramas y etiquetas de Git) que cambian en cada incremento y deben quedar controladas. |
| Apoyo | 6.3.7 Medición | Los 17 RNF tienen métricas y umbrales (p95, % de disponibilidad, SUS, cobertura). Hace falta un proceso que recolecte esos datos para demostrar que se cumplen. |
| Apoyo | 6.3.8 Aseguramiento de la calidad | Verifica de forma independiente que los procesos y productos de cada incremento cumplen lo planificado, por ejemplo con revisiones de código y auditorías de accesibilidad y seguridad (RNF-06, RNF-10). |
| Clave | 6.4.2 Definición de necesidades y requisitos de los interesados | Identifica a los actores y sus necesidades (Paso 2: ROL, N y NI) y se refina al inicio de cada incremento. |
| Clave | 6.4.3 Definición de requisitos del sistema/software | Transforma las necesidades en los 40 RF y 17 RNF verificables, organizados en módulos. |
| Clave | 6.4.4 Definición de la arquitectura | RNF-03 (1.000 usuarios) y RNF-05 (escalabilidad) exigen definir la arquitectura Django y la integración con los servicios externos desde el primer incremento. |
| Clave | 6.4.5 Definición del diseño | En cada incremento se diseñan el modelo de datos, las vistas y las interfaces de los módulos que se construirán. |
| Clave | 6.4.7 Implementación | Construye en Django, HTML, CSS y JavaScript los módulos de cada incremento. |
| Clave | 6.4.8 Integración | Une los módulos nuevos con los ya entregados y con los servicios externos (correo, geocodificación, almacenamiento y monitoreo). |
| Clave | 6.4.9 Verificación | Comprueba cada RF contra sus criterios de aceptación y cada RNF contra su umbral, mediante pruebas funcionales, de carga, de seguridad y de accesibilidad. |
| Clave | 6.4.10 Transición | Despliega cada incremento en producción con su documentación de uso. |
| Clave | 6.4.11 Validación | Confirma con usuarios reales (adoptantes y refugios) que el incremento resuelve su necesidad. Incluye la medición del SUS (RNF-07) y de la facilidad de aprendizaje (RNF-08). |

### 2.2 Procesos no seleccionados

| Proceso | Motivo de exclusión |
|---|---|
| 6.1.1 Adquisición | El equipo no adquiere productos ni servicios bajo un acuerdo propio. Los servicios externos (INT-01 a INT-04) se contratan con condiciones estándar del proveedor y su gestión queda dentro de 6.2.2. |
| 6.2.3 Gestión del portafolio | Se gestiona un único proyecto; no hay un portafolio que priorizar. |
| 6.2.4 Gestión de los recursos humanos | El equipo es fijo, de seis personas con roles definidos desde el inicio ([[08a-PMP]]); no hay contratación ni rotación de personal prevista. |
| 6.2.6 Gestión del conocimiento | El conocimiento del proyecto queda en la wiki y en los Issues, que ya controla 6.3.5. No se justifica un proceso organizacional aparte. |
| 6.3.3 Gestión de decisiones | Las decisiones del proyecto (paso entre incrementos, cambios de alcance) se toman dentro de 6.3.2 y se registran en los Issues. Un proceso independiente sería una carga excesiva para un equipo pequeño. |
| 6.3.6 Gestión de la información | La información se publica y versiona en la wiki y el repositorio, lo que ya cubren 6.3.5 y 6.2.2. |
| 6.4.1 Análisis del negocio o de la misión | El cliente ya definió el problema y la solución esperada en el enunciado, y lo que falta lo cubre el Paso 1. No hay alternativas de solución que evaluar. |
| 6.4.6 Análisis del sistema | El análisis de capacidad y rendimiento que exigen RNF-03 y RNF-05 se realiza dentro de 6.4.4 y se comprueba en 6.4.9. |
| 6.4.12 Operación | La operación continua de la plataforma corresponde al cliente una vez entregada. Queda fuera del alcance (Paso 4). |
| 6.4.13 Mantenimiento | El mantenimiento posterior a la entrega queda fuera del alcance. Durante el proyecto, los defectos de incrementos ya entregados se corrigen dentro de 6.4.7 y 6.4.9 del incremento siguiente. |
| 6.4.14 Disposición | No se retira ningún sistema existente y el retiro de PetAdopt no forma parte del proyecto. |

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

### 3.1 Procesos estratégicos

### Proceso: 6.1.2 Suministro

- **Tipo:** Estratégico
- **Justificación de la selección:** El equipo es el proveedor de PetAdopt. Este proceso formaliza el acuerdo con el cliente y fija lo que se entrega, en qué plazo y con qué criterios de aceptación.
- **Entradas:** Enunciado del proyecto (modelo verbal), extensión del Paso 1, solicitud del cliente.
- **Actividades:** Analizar la solicitud del cliente; preparar la propuesta de alcance, plazo y costo; negociar y firmar el contrato; entregar cada incremento y obtener su aceptación; cerrar el acuerdo al final del proyecto.
- **Salidas:** Contrato firmado ([[08b-Contrato]]), actas de aceptación de cada incremento, acta de cierre.
- **Recursos:** Equipo del proyecto, representante del cliente, estimación y presupuesto del Paso 6.

### Proceso: 6.2.1 Gestión del modelo de ciclo de vida

- **Tipo:** Estratégico
- **Justificación de la selección:** El proyecto necesita un modelo de ciclo de vida explícito. El modelo incremental determina cómo se agrupan los módulos en entregas y en qué orden se ejecutan los procesos clave.
- **Entradas:** Mapa de procesos (esta página), módulos MOD-01 a MOD-10, restricción de seis meses, objetivos de calidad del enunciado.
- **Actividades:** Seleccionar el modelo de ciclo de vida; definir los incrementos y los módulos que contiene cada uno; establecer los criterios para pasar de un incremento al siguiente; revisar el modelo al cierre de cada incremento y ajustarlo si es necesario.
- **Salidas:** Modelo de ciclo de vida documentado ([[04c-Modelo-Ciclo-Vida]]), plan de incrementos, criterios de paso entre incrementos.
- **Recursos:** ISO/IEC/IEEE 12207:2017, material de clase sobre ciclos de vida, líder del proyecto.

### Proceso: 6.2.5 Gestión de la calidad

- **Tipo:** Estratégico
- **Justificación de la selección:** El enunciado impone objetivos de calidad medibles y exigentes. Este proceso los convierte en una política del proyecto y define cómo se actúa cuando no se cumplen.
- **Entradas:** RNF-01 a RNF-17, necesidad del negocio N-5, ISO/IEC 25010:2011, resultados de 6.3.7 Medición y 6.3.8 Aseguramiento de la calidad.
- **Actividades:** Definir la política y los objetivos de calidad del proyecto; asignar a cada objetivo una característica de ISO/IEC 25010 y una métrica; revisar al cierre de cada incremento si los objetivos se cumplen; ordenar acciones correctivas cuando no se cumplen.
- **Salidas:** Plan de gestión de la calidad (política y objetivos), informes de evaluación de la calidad por incremento, solicitudes de acción correctiva.
- **Recursos:** ISO/IEC 25010, 25022 y 25023; responsable de calidad del equipo.

### Proceso: 6.3.1 Planificación del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Sin un plan no hay forma de coordinar al equipo durante seis meses ni de demostrarle al cliente cómo se cumplirá el plazo. Este proceso produce el PMP, que consolida la Entrega 1.
- **Entradas:** Contrato y alcance, requisitos del Paso 2, modelo de ciclo de vida, registro de riesgos.
- **Actividades:** Definir el alcance y el EDT; estimar el esfuerzo (FPA y Planning Poker); construir el cronograma con PERT y ruta crítica; asignar responsables y recursos; elaborar el presupuesto y la curva S; consolidar el PMP.
- **Salidas:** Declaración de alcance y EDT ([[04b-Declaracion-Alcance]]), estimación y cronograma ([[06a-Intro-Estimacion]], Milestones y vista Roadmap), presupuesto ([[06b-Presupuesto-Curva-S]]), PMP ([[08a-PMP]]).
- **Recursos:** ISO/IEC/IEEE 16326:2009, GitHub Projects (Roadmap), hojas de cálculo, equipo del proyecto.

### 3.2 Procesos de apoyo

### Proceso: 6.2.2 Gestión de la infraestructura

- **Tipo:** De apoyo
- **Justificación de la selección:** Todos los procesos clave dependen de que existan los entornos de trabajo, el repositorio y los servicios externos de los que depende PetAdopt.
- **Entradas:** Requisitos de interfaz INT-01 a INT-04, RNF-04 (disponibilidad), RNF-15 (copias de seguridad), necesidades de herramientas del equipo.
- **Actividades:** Configurar el repositorio, la wiki, los Issues y Actions en GitHub; preparar los entornos de desarrollo, pruebas y producción para Django y la base de datos SQL; contratar y configurar los servicios de correo, geocodificación, almacenamiento de imágenes y monitoreo; mantener la infraestructura operativa durante el proyecto.
- **Salidas:** Entornos operativos (desarrollo, pruebas y producción), servicios externos configurados, inventario de la infraestructura.
- **Recursos:** GitHub, proveedor de alojamiento en la nube, proveedores de los servicios INT-01 a INT-04, responsable de infraestructura.

### Proceso: 6.3.2 Evaluación y control del proyecto

- **Tipo:** De apoyo
- **Justificación de la selección:** En un modelo incremental, cada cierre de incremento es un punto de control. Allí se decide si el proyecto sigue según el plan o si hay que corregir.
- **Entradas:** PMP y cronograma, avance real en los Issues y Milestones, resultados de 6.3.7 Medición, registro de riesgos.
- **Actividades:** Comparar el avance real con el planificado en alcance, tiempo y costo; revisar el estado de los riesgos; decidir si se pasa al siguiente incremento; definir y hacer seguimiento a las acciones correctivas; registrar las decisiones en los Issues.
- **Salidas:** Informe de evaluación del proyecto por incremento, actas de revisión, autorización para pasar al siguiente incremento, solicitudes de cambio.
- **Recursos:** GitHub Projects (vistas Roadmap y de requisitos), Milestones, reuniones del equipo, líder del proyecto.

### Proceso: 6.3.4 Gestión de riesgos

- **Tipo:** De apoyo
- **Justificación de la selección:** El dominio tiene riesgos propios: fraude en las adopciones, exposición de datos personales, baja adopción de la plataforma por parte de los refugios y carga superior a la prevista. Si no se gestionan, pueden impedir el cumplimiento de los RNF o de la meta de 500 adopciones.
- **Entradas:** Requisitos y supuestos de los Pasos 1 y 2, PMP, ambigüedades A1 a A10.
- **Actividades:** Planificar la gestión de riesgos; identificar los riesgos y clasificarlos; analizarlos según su probabilidad e impacto; definir el tratamiento de cada uno (evitar, mitigar, transferir o aceptar); monitorearlos en cada incremento.
- **Salidas:** Plan de gestión de riesgos ([[05a-Intro-Gestion-Riesgos]]), registro de riesgos (issues RSG y vista Registro de Riesgos), solicitudes de acción sobre riesgos.
- **Recursos:** Formulario de issue Riesgo, matriz de probabilidad e impacto, material de clase sobre gestión de riesgos.

### Proceso: 6.3.5 Gestión de la configuración

- **Tipo:** De apoyo
- **Justificación de la selección:** Los requisitos, la documentación y el código cambian en cada incremento. Sin líneas base controladas no se puede saber qué versión aprobó el cliente ni reconstruir una entrega.
- **Entradas:** Elementos de configuración (requisitos en Issues, páginas de la wiki, código fuente, configuración de los entornos), solicitudes de cambio.
- **Actividades:** Identificar los elementos de configuración; definir la estrategia de ramas y etiquetas en Git; establecer una línea base al cierre de cada incremento; evaluar y controlar los cambios; informar el estado de la configuración.
- **Salidas:** Plan de gestión de la configuración, líneas base etiquetadas por incremento, registro de cambios, notas de versión.
- **Recursos:** Git y GitHub (ramas, etiquetas, historial de la wiki y de los Issues), material de clase sobre gestión de la configuración.

### Proceso: 6.3.7 Medición

- **Tipo:** De apoyo
- **Justificación de la selección:** Los 17 RNF definen métricas con umbrales de aceptación. Hace falta un proceso que obtenga esos datos de forma sistemática para que los procesos de calidad y de control tomen decisiones basadas en evidencia.
- **Entradas:** Métricas y umbrales de RNF-01 a RNF-17, necesidades de información de 6.2.5 y 6.3.2.
- **Actividades:** Definir qué se mide, cómo y con qué frecuencia; recolectar los datos (tiempos de respuesta, disponibilidad, cobertura de pruebas, complejidad, SUS); analizarlos frente a los umbrales; reportar los resultados.
- **Salidas:** Procedimientos de medición, registros de medición, informe de medición por incremento.
- **Recursos:** Herramientas de prueba de carga, servicio de monitoreo (INT-04), herramientas de cobertura y análisis estático, cuestionario SUS.

### Proceso: 6.3.8 Aseguramiento de la calidad

- **Tipo:** De apoyo
- **Justificación de la selección:** Da evidencia objetiva de que los procesos y productos de cada incremento cumplen lo planificado. Así los problemas se detectan antes de llegar al cliente.
- **Entradas:** Plan de gestión de la calidad, criterios de aceptación de los RF, productos de cada incremento (código, documentación, resultados de pruebas).
- **Actividades:** Planificar las evaluaciones de aseguramiento; revisar el código y la documentación; auditar el cumplimiento de WCAG 2.1 y de las prácticas de seguridad; registrar las no conformidades y hacer seguimiento a su cierre.
- **Salidas:** Informes de evaluación de aseguramiento de la calidad, registro de no conformidades e incidentes.
- **Recursos:** Listas de verificación, revisiones por pares en pull requests, herramientas de auditoría de accesibilidad y seguridad.

### 3.3 Procesos clave / misionales

> Estos procesos se ejecutan en el orden en que aparecen y se repiten en cada incremento del modelo de ciclo de vida. También quedan representados en `docs/mapa-procesos.md` mediante el workflow de flujo único de GitHub Actions.

### Proceso: 6.4.2 Definición de necesidades y requisitos de los interesados

- **Tipo:** Clave
- **Justificación de la selección:** Es el punto de partida de cada incremento. PetAdopt atiende a interesados con intereses distintos (adoptantes, refugios, administración) y sus necesidades deben quedar explícitas antes de especificar el software.
- **Entradas:** Enunciado del proyecto y extensión del Paso 1, actores ([[02b-Actores]]), necesidades del negocio ([[02c-Necesidades-Negocio]]), retroalimentación de la validación del incremento anterior.
- **Actividades:** Identificar a los interesados y sus roles; obtener y analizar sus necesidades; resolver las ambigüedades del enunciado; acordar con el cliente las necesidades que cubre el incremento.
- **Salidas:** Necesidades de los interesados ([[02d-Necesidades-Interesados]]), registro de ambigüedades y supuestos.
- **Recursos:** BABOK v3, representante del cliente, wiki del proyecto.

### Proceso: 6.4.3 Definición de requisitos del sistema/software

- **Tipo:** Clave
- **Justificación de la selección:** Las necesidades no son verificables por sí mismas. Este proceso las convierte en requisitos funcionales y no funcionales con criterios de aceptación y umbrales medibles, que después guían el diseño y las pruebas.
- **Entradas:** Necesidades de los interesados (NI-01 a NI-15), requisitos de calidad del enunciado, requisitos de interfaz ([[02e-Requisitos-Interfaz]]).
- **Actividades:** Redactar los RF como historias de usuario con criterios de aceptación; definir los RNF con su característica de calidad, métrica y umbral; agrupar los requisitos por módulo; establecer la línea base de requisitos del incremento.
- **Salidas:** Requisitos funcionales y no funcionales (issues RF y RNF agrupados por módulo, vista Registro de Requisitos), línea base de requisitos.
- **Recursos:** Formularios de issues de GitHub, ISO/IEC 25010:2011, equipo del proyecto.

### Proceso: 6.4.4 Definición de la arquitectura

- **Tipo:** Clave
- **Justificación de la selección:** Los requisitos de capacidad (RNF-03), escalabilidad (RNF-05), disponibilidad (RNF-04) y seguridad (RNF-09 y RNF-12) condicionan la estructura del sistema. Si no se resuelven al inicio, el costo de corregirlos crece con cada incremento.
- **Entradas:** Línea base de requisitos, RNF de rendimiento, disponibilidad y seguridad, requisitos de interfaz INT-01 a INT-04, tecnologías definidas (Python con Django, base de datos SQL).
- **Actividades:** Definir los componentes principales del sistema (aplicación Django, base de datos, almacenamiento de imágenes, servicios externos); definir cómo escala la aplicación para atender 1.000 usuarios simultáneos; definir las interfaces con los servicios externos; registrar las decisiones de arquitectura.
- **Salidas:** Descripción de la arquitectura, registro de decisiones de arquitectura, definición de las interfaces externas.
- **Recursos:** Documentación de Django, herramientas de diagramación, arquitecto o líder técnico del equipo.

### Proceso: 6.4.5 Definición del diseño

- **Tipo:** Clave
- **Justificación de la selección:** Cada incremento agrega módulos nuevos. Antes de construirlos hay que definir sus modelos de datos, vistas y pantallas, para que encajen en la arquitectura y cumplan los criterios de accesibilidad.
- **Entradas:** Descripción de la arquitectura, requisitos de los módulos del incremento, RNF-06 (WCAG 2.1 AA) y RNF-14 (navegadores y pantallas).
- **Actividades:** Diseñar el modelo de datos de los módulos del incremento; diseñar las vistas, formularios y URL de Django; diseñar las pantallas con criterios de accesibilidad y adaptación a móviles; revisar el diseño con el equipo.
- **Salidas:** Modelo de datos del incremento, diseño de las pantallas, especificación de los componentes que se construirán.
- **Recursos:** Herramientas de diagramación y prototipado, guía WCAG 2.1, equipo de desarrollo.

### Proceso: 6.4.7 Implementación

- **Tipo:** Clave
- **Justificación de la selección:** Es el proceso que produce el software. En cada incremento construye los módulos diseñados respetando los estándares de código exigidos por RNF-13.
- **Entradas:** Diseño del incremento, requisitos con sus criterios de aceptación, estándares de codificación.
- **Actividades:** Codificar los modelos, vistas y plantillas en Django, HTML, CSS y JavaScript; escribir las pruebas unitarias; documentar el código; integrar los cambios en el repositorio mediante pull requests revisados.
- **Salidas:** Código fuente de los módulos del incremento, pruebas unitarias, documentación técnica del código.
- **Recursos:** Python y Django, base de datos SQL, entorno de desarrollo, repositorio Git, equipo de desarrollo.

### Proceso: 6.4.8 Integración

- **Tipo:** Clave
- **Justificación de la selección:** Los módulos de un incremento dependen de los ya entregados (por ejemplo, las solicitudes de adopción dependen de los perfiles y de las mascotas publicadas) y de los servicios externos. Hay que unirlos y comprobar que funcionan juntos.
- **Entradas:** Código del incremento, versión integrada del incremento anterior, servicios externos configurados (INT-01 a INT-04).
- **Actividades:** Integrar los módulos nuevos con la versión existente; conectar los servicios externos de correo, geocodificación, almacenamiento y monitoreo; desplegar la versión integrada en el entorno de pruebas; corregir los defectos de integración.
- **Salidas:** Versión integrada del sistema en el entorno de pruebas, registro de defectos de integración.
- **Recursos:** Entorno de pruebas, repositorio Git, cuentas de prueba de los servicios externos.

### Proceso: 6.4.9 Verificación

- **Tipo:** Clave
- **Justificación de la selección:** Comprueba con evidencia que el incremento cumple lo especificado: cada RF frente a sus criterios de aceptación y cada RNF frente a su umbral. Sin esta comprobación no hay base para entregar al cliente.
- **Entradas:** Versión integrada, criterios de aceptación de los RF, métricas y umbrales de los RNF.
- **Actividades:** Diseñar los casos de prueba a partir de los criterios de aceptación; ejecutar las pruebas funcionales y de regresión; ejecutar las pruebas de carga (RNF-01 a RNF-03), seguridad (RNF-09, RNF-10 y RNF-16) y accesibilidad (RNF-06); registrar y dar seguimiento a los defectos.
- **Salidas:** Casos de prueba, informe de verificación del incremento, registro de defectos.
- **Recursos:** Herramientas de pruebas automatizadas, de carga, de seguridad y de accesibilidad; entorno de pruebas; equipo de pruebas.

### Proceso: 6.4.10 Transición

- **Tipo:** Clave
- **Justificación de la selección:** Cada incremento debe llegar a producción para que adoptantes y refugios lo usen y la plataforma empiece a contribuir a la meta de 500 adopciones.
- **Entradas:** Versión verificada, informe de verificación, entorno de producción.
- **Actividades:** Planificar el despliegue; migrar la base de datos de producción; desplegar el incremento; verificar el funcionamiento en producción; entregar la documentación de uso a refugios y administradores.
- **Salidas:** Incremento desplegado en producción, notas de versión, documentación de uso.
- **Recursos:** Entorno de producción, procedimiento de despliegue, servicio de monitoreo (INT-04).

### Proceso: 6.4.11 Validación

- **Tipo:** Clave
- **Justificación de la selección:** Verificar que el sistema cumple los requisitos no basta: hay que confirmar con usuarios reales que la plataforma resuelve su necesidad y que es fácil de usar, como exigen RNF-07 (SUS ≥ 80) y RNF-08.
- **Entradas:** Incremento en producción, necesidades de los interesados, criterios de aceptación del cliente.
- **Actividades:** Planificar las sesiones de validación con adoptantes y refugios; observar la ejecución de tareas reales; aplicar el cuestionario SUS; analizar los resultados y registrar los ajustes para el siguiente incremento; obtener la aceptación del cliente.
- **Salidas:** Informe de validación (puntaje SUS y tasa de tareas completadas), acta de aceptación del incremento, solicitudes de mejora para el siguiente incremento.
- **Recursos:** Cuestionario SUS, usuarios representativos (al menos 8), representante del cliente.

## 4. Diagrama del mapa de procesos

El diagrama sigue la estructura de bandas vista en clase: los procesos estratégicos arriba, los clave en el centro y los de apoyo abajo. Las flechas entre bandas indican qué información fluye entre los grupos de procesos; el detalle de cada relación se explica debajo del diagrama.

```mermaid
flowchart TB
    CLI(["Cliente: necesidades de adopción y requisitos de calidad"])

    subgraph EST["PROCESOS ESTRATÉGICOS"]
        direction LR
        E1["6.1.2 Suministro"] ~~~ E2["6.2.1 Gestión del modelo<br/>de ciclo de vida"] ~~~ E3["6.3.1 Planificación<br/>del proyecto"] ~~~ E4["6.2.5 Gestión<br/>de la calidad"]
    end

    subgraph CLA["PROCESOS CLAVE · se ejecutan en secuencia y se repiten en cada incremento"]
        direction LR
        K1["6.4.2 Necesidades y<br/>requisitos de los<br/>interesados"] --> K2["6.4.3 Requisitos<br/>del sistema/<br/>software"] --> K3["6.4.4<br/>Arquitectura"] --> K4["6.4.5<br/>Diseño"] --> K5["6.4.7<br/>Implementación"] --> K6["6.4.8<br/>Integración"] --> K7["6.4.9<br/>Verificación"] --> K8["6.4.10<br/>Transición"] --> K9["6.4.11<br/>Validación"]
        K9 -. "siguiente incremento" .-> K1
    end

    subgraph APO["PROCESOS DE APOYO"]
        direction LR
        A1["6.2.2 Gestión de la<br/>infraestructura"] ~~~ A2["6.3.2 Evaluación y<br/>control del proyecto"] ~~~ A3["6.3.4 Gestión<br/>de riesgos"] ~~~ A4["6.3.5 Gestión de la<br/>configuración"] ~~~ A5["6.3.7 Medición"] ~~~ A6["6.3.8 Aseguramiento<br/>de la calidad"]
    end

    PROD(["Plataforma PetAdopt operativa y aceptada por el cliente"])

    CLI --> EST
    EST -- "contrato y alcance · plan de incrementos · PMP y cronograma · objetivos de calidad" --> CLA
    CLA <-- "entornos, líneas base y evaluaciones de calidad ⇄ mediciones, desviaciones y riesgos" --> APO
    CLA --> PROD

    classDef est fill:#cfe2f3,stroke:#3d85c6,color:#000
    classDef cla fill:#d9ead3,stroke:#6aa84f,color:#000
    classDef apo fill:#fff2cc,stroke:#bf9000,color:#000
    class E1,E2,E3,E4 est
    class K1,K2,K3,K4,K5,K6,K7,K8,K9 cla
    class A1,A2,A3,A4,A5,A6 apo
```

**Lectura del diagrama:**

- **Procesos estratégicos:** dan la dirección. El contrato (6.1.2) abre el ciclo con el alcance acordado; el modelo de ciclo de vida, el plan del proyecto y los objetivos de calidad gobiernan la ejecución de los procesos clave.
- **Procesos clave:** se ejecutan en secuencia dentro de cada incremento. La flecha punteada de 6.4.11 Validación a 6.4.2 representa el modelo incremental: cada incremento vuelve a empezar con la retroalimentación del anterior.
- **Procesos de apoyo:** proveen a los procesos clave los entornos, las líneas base y las evaluaciones de calidad, y devuelven información a los estratégicos: mediciones a la gestión de la calidad, y desviaciones y riesgos a la planificación.
- **Relaciones específicas:** 6.1.2 entrega el contrato y el alcance a 6.4.2; 6.2.1 y 6.3.1 entregan el plan de incrementos y el cronograma a toda la cadena clave; 6.2.5 fija los objetivos de calidad que comprueba 6.4.9. En sentido inverso, 6.3.7 entrega las mediciones a 6.2.5, y 6.3.2 y 6.3.4 entregan desviaciones y riesgos a 6.3.1.
- El mapa empieza con las necesidades del cliente y termina con la plataforma operativa aceptada por él. Los colores siguen la convención de clase: azul para los estratégicos, verde para los clave y amarillo para los de apoyo.
