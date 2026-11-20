# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Las tres tablas recorren los 19 procesos del mapa de [[03a-Mapa-Procesos-Caracterizacion]] y registran en cuáles de los 17 requisitos no funcionales (RNF-01 a RNF-17), de los 16 riesgos del Registro (RSG-01 a RSG-16) y de las 17 actividades de la ruta crítica del cronograma ([[06b-Presupuesto-Curva-S]]) interviene cada uno. Se omiten los procesos que no intervienen en ningún elemento de la tabla correspondiente. En cada fila, los elementos en **negrita** son aquellos en los que el proceso es la **causa raíz probable** de un fallo, es decir, el proceso donde se originaría el defecto si ocurre; los demás son elementos en los que el proceso participa sin ser el origen. Cada elemento tiene una sola causa raíz, y esa asignación es la base del análisis de Pareto de la sección 2.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| 6.1.2 Suministro | Sí: RNF-01, RNF-02, RNF-03, RNF-04, RNF-06, RNF-07 | Lleva al contrato los umbrales del enunciado como criterios de aceptación no negociables. |
| 6.2.2 Gestión de la infraestructura | Sí: RNF-03, RNF-04, RNF-05, **RNF-15** | Provee los entornos y la capacidad de cómputo. Las copias de seguridad y la recuperación dependen de su configuración. |
| 6.2.5 Gestión de la calidad | Sí: RNF-07, RNF-10, RNF-13 | Fija los objetivos de calidad como política del proyecto y revisa su cumplimiento en cada punto de control. |
| 6.3.2 Evaluación y control del proyecto | Sí: RNF-01, RNF-02, RNF-04, RNF-06, RNF-07 | Exige, como criterio de paso entre incrementos (04c), que los RNF medibles cumplan su umbral o tengan acción correctiva. |
| 6.3.4 Gestión de riesgos | Sí: RNF-01, RNF-03, RNF-04, RNF-06, RNF-07, RNF-11 | Vigila los riesgos que amenazan esos umbrales (RSG-03 a RSG-06, RSG-11 y RSG-15). |
| 6.3.5 Gestión de la configuración | Sí: RNF-13 | Mantiene el código versionado y revisado por *pull request*. |
| 6.3.7 Medición | Sí: RNF-01, RNF-02, RNF-03, RNF-04, RNF-07, RNF-08 | Recolecta las métricas (p95, porcentaje de disponibilidad, SUS, tasa de tareas completadas) que demuestran el cumplimiento. |
| 6.3.8 Aseguramiento de la calidad | Sí: RNF-10, RNF-11, RNF-13 | Audita de forma independiente las revisiones de código, las pruebas de vulnerabilidad y el cumplimiento de la Ley 1581. |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Sí: RNF-06, RNF-07, RNF-08 | Origina las necesidades de usabilidad y accesibilidad (N-5) de adoptantes y refugios. |
| 6.4.3 Definición de requisitos del sistema/software | Sí: RNF-01 a RNF-10, **RNF-11**, RNF-12 a RNF-17 | Convierte las necesidades en los 17 RNF con métrica, umbral y criterio de aceptación. Una exigencia legal mal especificada (RNF-11) se origina aquí. |
| 6.4.4 Definición de la arquitectura | Sí: **RNF-01, RNF-02, RNF-03, RNF-04, RNF-05, RNF-09**, RNF-12, RNF-14, RNF-15, **RNF-16, RNF-17** | Las decisiones de arquitectura (caché, índices, escalado horizontal, cifrado, almacenamiento de imágenes) determinan si se alcanzan los umbrales de rendimiento, disponibilidad y seguridad. Corregirlas tarde es costoso. |
| 6.4.5 Definición del diseño | Sí: **RNF-06, RNF-07, RNF-08, RNF-12**, RNF-13, RNF-14 | El diseño de las interfaces y de los roles define la accesibilidad, la usabilidad y el control de acceso. |
| 6.4.7 Implementación | Sí: RNF-06, RNF-09, RNF-11, RNF-12, **RNF-13, RNF-14**, RNF-16, RNF-17 | Construye el código. La estructura y la documentación del código y su compatibilidad con navegadores dependen directamente de él. |
| 6.4.8 Integración | Sí: RNF-02, RNF-04, RNF-17 | Integra la geocodificación, el monitoreo y el almacenamiento de imágenes de los que dependen esos RNF. |
| 6.4.9 Verificación | Sí: RNF-01 a RNF-09, **RNF-10**, RNF-11 a RNF-17 | Prueba cada RNF contra su umbral (carga, seguridad, accesibilidad). Las pruebas regulares de vulnerabilidad (RNF-10) son en sí mismas una actividad de verificación. |
| 6.4.10 Transición | Sí: RNF-04, RNF-05, RNF-15 | Despliega cada versión en producción con monitoreo y copias de seguridad activos. |
| 6.4.11 Validación | Sí: RNF-06, RNF-07, RNF-08, RNF-14 | Mide con usuarios reales el SUS, la facilidad de aprendizaje y el uso en dispositivos móviles. |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| 6.1.2 Suministro | Sí: RSG-08, RSG-13, RSG-15 | El contrato fija el control de cambios (RSG-13), el acuerdo de nivel de servicio del hosting (RSG-15) y el compromiso de los refugios piloto (RSG-08). |
| 6.2.2 Gestión de la infraestructura | Sí: RSG-04, RSG-09, **RSG-15** | Provee la infraestructura cuya caída o insuficiencia materializa estos riesgos. |
| 6.3.1 Planificación del proyecto | Sí: **RSG-07, RSG-14** | Una estimación optimista de la base técnica o la falta de un reemplazo para un integrante se originan en el plan. |
| 6.3.2 Evaluación y control del proyecto | Sí: RSG-07, RSG-13, RSG-14 | Detecta los retrasos en los puntos de control y decide la renegociación del incremento 3. |
| 6.3.4 Gestión de riesgos | Sí: RSG-01 a RSG-16 | Identifica, analiza, trata y monitorea todos los riesgos (Paso 5). Es el mecanismo de gestión, no la causa raíz de ninguno. |
| 6.3.5 Gestión de la configuración | Sí: RSG-13 | Registra cada solicitud de cambio en los Issues y protege la línea base de cada incremento. |
| 6.3.7 Medición | Sí: RSG-11 | Mide el SUS en cada incremento como alerta temprana. |
| 6.3.8 Aseguramiento de la calidad | Sí: RSG-03 | Audita el cumplimiento de la Ley 1581 en los formularios y en la autorización de datos. |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Sí: **RSG-08**, RSG-12, RSG-13 | No entender las necesidades de los refugios lleva a un catálogo vacío. Las necesidades de los interesados originan las solicitudes de cambio. |
| 6.4.3 Definición de requisitos del sistema/software | Sí: **RSG-02, RSG-03, RSG-12, RSG-13** | Requisitos insuficientes de verificación de refugios, de autorización de datos o del formulario de idoneidad, o requisitos ambiguos que generan cambios, son el origen de estos riesgos. |
| 6.4.4 Definición de la arquitectura | Sí: **RSG-01, RSG-04, RSG-05**, RSG-07 | Una arquitectura sin cifrado, sin estrategia de rendimiento o sin procesamiento de imágenes es la causa de fondo. |
| 6.4.5 Definición del diseño | Sí: RSG-02, RSG-05, **RSG-06, RSG-11**, RSG-16 | El diseño de las interfaces define la accesibilidad del contenido que cargan los refugios y la usabilidad general. |
| 6.4.7 Implementación | Sí: RSG-01, RSG-03, RSG-05 | Materializa los controles de seguridad, de autorización y de compresión de imágenes. |
| 6.4.8 Integración | Sí: RSG-05, **RSG-09, RSG-10** | La dependencia de los servicios de geocodificación y de correo se gestiona al integrarlos (reintentos, coordenadas guardadas). |
| 6.4.9 Verificación | Sí: RSG-01, RSG-04, **RSG-16** | Las pruebas de vulnerabilidad, de carga y de compatibilidad detectan estos riesgos antes de producción. Una cobertura insuficiente de navegadores (RSG-16) se origina aquí. |
| 6.4.10 Transición | Sí: RSG-08, RSG-10, RSG-15 | Despliega temprano la versión 1 para que los refugios carguen mascotas y configura el correo y el hosting en producción. |
| 6.4.11 Validación | Sí: RSG-06, RSG-08, RSG-11 | Valida con refugios y adoptantes reales la usabilidad, la accesibilidad y la participación. |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| 6.1.2 Suministro | Sí: **ACT-24** | La firma del acta final y el cierre del contrato son la última actividad de la ruta. |
| 6.2.2 Gestión de la infraestructura | Sí: **ACT-03** | La configuración de los entornos, a cargo de una sola persona, es crítica: el incremento 1 no puede empezar sin ella. |
| 6.3.2 Evaluación y control del proyecto | Sí: ACT-10, ACT-16, ACT-20 | Cada acta de aceptación es un punto de control que decide el paso al siguiente incremento. |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Sí: ACT-01 | Valida con el cliente las necesidades que respaldan la especificación. |
| 6.4.3 Definición de requisitos del sistema/software | Sí: **ACT-01**, ACT-05, ACT-07, ACT-08, ACT-11, ACT-13, ACT-17 | Consolida la línea base al inicio y refina los requisitos de cada módulo. |
| 6.4.5 Definición del diseño | Sí: ACT-05, ACT-07, ACT-08, ACT-11, ACT-13, ACT-17 | Cada paquete de módulo incluye su diseño detallado. |
| 6.4.7 Implementación | Sí: **ACT-05, ACT-07, ACT-08, ACT-11, ACT-13, ACT-17** | Es la mayor parte del esfuerzo de las seis actividades de desarrollo críticas, incluida ACT-07 (MOD-04), la de mayor desviación de la ruta (σ = 2,5 días). |
| 6.4.8 Integración | Sí: ACT-09, ACT-15, ACT-19 | La integración de los módulos con la versión anterior y con los servicios externos ocurre dentro de cada verificación. |
| 6.4.9 Verificación | Sí: **ACT-09, ACT-15, ACT-19, ACT-21** | Las tres verificaciones de incremento y las pruebas finales están en la ruta. Un defecto encontrado tarde retrasa el resto. |
| 6.4.10 Transición | Sí: ACT-10, ACT-16, ACT-20, **ACT-22** | Despliega cada versión y la versión final en producción. |
| 6.4.11 Validación | Sí: **ACT-10, ACT-16, ACT-20**, ACT-21 | La validación con usuarios y el acta de aceptación cierran cada incremento. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

### 2.1 Análisis de Pareto por causa raíz

Para aplicar el principio de Pareto se cuenta, por proceso, cuántos elementos tienen en él su causa raíz probable (los elementos en negrita de las tablas anteriores). En total son 50 elementos: 17 RNF, 16 riesgos y 17 actividades críticas. La gestión de riesgos (6.3.4) interviene en todos los riesgos, pero no es la causa raíz de ninguno: es el mecanismo que los gestiona y ya se caracterizó en [[05a-Intro-Gestion-Riesgos]].

| Proceso | RNF | Riesgos | Actividades críticas | Total | % | % acumulado |
|---|---:|---:|---:|---:|---:|---:|
| 6.4.4 Definición de la arquitectura | 8 | 3 | 0 | 11 | 22 % | 22 % |
| 6.4.7 Implementación | 2 | 0 | 6 | 8 | 16 % | 38 % |
| 6.4.3 Definición de requisitos del sistema/software | 1 | 4 | 1 | 6 | 12 % | 50 % |
| 6.4.9 Verificación | 1 | 1 | 4 | 6 | 12 % | 62 % |
| 6.4.5 Definición del diseño | 4 | 2 | 0 | 6 | 12 % | 74 % |
| 6.4.11 Validación | 0 | 0 | 3 | 3 | 6 % | 80 % |
| 6.2.2 Gestión de la infraestructura | 1 | 1 | 1 | 3 | 6 % | 86 % |
| 6.3.1 Planificación del proyecto | 0 | 2 | 0 | 2 | 4 % | 90 % |
| 6.4.8 Integración | 0 | 2 | 0 | 2 | 4 % | 94 % |
| 6.4.2 Definición de necesidades y requisitos de los interesados | 0 | 1 | 0 | 1 | 2 % | 96 % |
| 6.4.10 Transición | 0 | 0 | 1 | 1 | 2 % | 98 % |
| 6.1.2 Suministro | 0 | 0 | 1 | 1 | 2 % | 100 % |
| **Total** | **17** | **16** | **17** | **50** | **100 %** | |

Seis de los 19 procesos (32 %) concentran el 80 % de las causas raíz. Los tres primeros, 6.4.4, 6.4.7 y 6.4.3, concentran la mitad. Además, cada uno es la principal causa raíz de una de las tres dimensiones que pide el paso:

- **Calidad:** 6.4.4 Arquitectura origina 8 de los 17 RNF (47 %).
- **Ruta crítica:** 6.4.7 Implementación origina 6 de las 17 actividades críticas (35 %).
- **Riesgos:** 6.4.3 Requisitos origina 4 de los 16 riesgos (25 %), más que cualquier otro proceso.

6.4.9 Verificación y 6.4.5 Diseño empatan con 6.4.3 en el total, pero ninguno es el principal origen de una dimensión. Su efecto queda acotado por los procesos seleccionados: los umbrales y criterios que verifica 6.4.9 se fijan en 6.4.3, y el diseño de 6.4.5 parte de las decisiones de 6.4.4.

### 2.2 Procesos seleccionados

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [[07c-Proceso-Definicion-Arquitectura]] — 6.4.4 Definición de la arquitectura | Calidad (principal), riesgos | Es la causa raíz probable de 8 de los 17 RNF (rendimiento, capacidad, disponibilidad, escalabilidad, cifrado, confidencialidad e imágenes) y de 3 riesgos altos (RSG-01, RSG-04, RSG-05). Un error de arquitectura se descubre tarde, en las pruebas de carga o de seguridad, y su corrección afecta a todos los incrementos. |
| [[07d-Proceso-Implementacion]] — 6.4.7 Implementación | Ruta crítica (principal), calidad | Es el origen de 6 de las 17 actividades críticas, incluida ACT-07 (MOD-04), la de mayor incertidumbre de la ruta. Concentra la mayor parte del esfuerzo del FPA y no tiene holgura. También origina la estructura y la documentación del código (RNF-13) y la compatibilidad (RNF-14). |
| [[07e-Proceso-Definicion-Requisitos]] — 6.4.3 Definición de requisitos del sistema/software | Riesgos (principal), calidad, ruta crítica | Es la causa raíz de 4 riesgos (RSG-02, RSG-03, RSG-12, RSG-13), de la protección de datos personales (RNF-11) y de la primera actividad crítica (ACT-01). Todos los criterios de aceptación que se verifican y validan después nacen aquí, de modo que un requisito ambiguo se propaga a todos los procesos siguientes. |

> Por cada proceso de esta tabla se crea una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] (`07c-Proceso-Definicion-Arquitectura`, `07d-Proceso-Implementacion` y `07e-Proceso-Definicion-Requisitos`), enlazada desde esta tabla y desde `_Sidebar.md`.
