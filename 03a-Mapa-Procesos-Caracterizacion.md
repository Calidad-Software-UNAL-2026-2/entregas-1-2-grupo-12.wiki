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
| 6.2.4 Gestión de los recursos humanos | El equipo es fijo y está definido desde el inicio; no hay contratación ni rotación de personal. |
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

_(pegue aquí un bloque del molde por cada proceso estratégico seleccionado)_

### 3.2 Procesos de apoyo

_(pegue aquí un bloque del molde por cada proceso de apoyo seleccionado)_

### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

_(pegue aquí un bloque del molde por cada proceso clave seleccionado)_

## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de procesos -->
