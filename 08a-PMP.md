# Paso 8.2 — Plan de Gestión del Proyecto (PMP) de PetAdopt

> Este plan sigue el formato de la Figura 1 de la ISO/IEC/IEEE 16326:2009 (§5). Cada sección resume con redacción propia lo que el proyecto ya decidió en los Pasos 1 a 7, y enlaza a la página, al Issue o a la vista del Project donde está el detalle. Las secciones que el proyecto no cubre, o cubre solo en parte, se declaran como **brechas** en la propia sección y se consolidan en el Anexo A.

## Historial de revisiones

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 20 de noviembre de 2026 | Documento completo | Primera versión, presentada en la Entrega 1. Consolida los Pasos 1 a 7 con la estructura de la ISO/IEC/IEEE 16326:2009 y declara las brechas. |
| 1.1 | 25 de noviembre de 2026 | 1.1.1 (necesidades N-1 a N-6), 6.2 y Anexo A (label `solicitud-cambio`), 6.3 (cita de la norma) | Revisión cruzada de un integrante distinto del autor: las necesidades se alinearon con [[02c-Necesidades-Negocio]], se registró que el label de cambios ya existe y se corrigió la referencia a la ISO/IEC/IEEE 16326. |
| 2.0 | 9 de diciembre de 2026 | Portada, 4.2, 5.1.1, 6.3, 6.5, 8.7, Anexo A y Anexo B | Entrega 2. El plan incorpora el plan de calidad: medidas de calidad del producto y en uso, KPI de los procesos críticos, el ciclo PDCA y las prácticas de mejora continua. El plan de medición cierra la brecha de 8.7. El PDCA sobre el retraso de ACT-07 cambió el plan de estimación (5.1.1) y el control del cronograma (6.3). |
| 2.1 | 10 de diciembre de 2026 | 1.1.4, 8.1, 8.3, 8.9 y página de firmas | Revisión cruzada de un integrante distinto del redactor sobre las secciones 1 a 9 y los anexos: se aclaró el redondeo de las horas del costo laboral, se alinearon 8.1 y 8.9 con 8.7, se completó la lista de factores de riesgo de 8.3 y se registró la revisión. |
| 2.2 | 13 de diciembre de 2026 | 5.1.1 y Anexo A | Se registra el resultado del Planning Poker, realizado de forma simulada para ilustrar el método, y su comparación con el FPA. La brecha de 5.1.1 pasa de pendiente a parcial, porque falta la sesión real del equipo. |
| 2.3 | 13 de diciembre de 2026 | Página de firmas | El líder del proyecto aprueba el plan y se registra la aprobación del Contratante con la adjudicación del contrato. La firma del líder técnico queda a su nombre, pendiente de su aprobación. |
| 2.4 | 13 de diciembre de 2026 | 5.1.1, 8.7 y Anexo A | Se corrige la comparación del Planning Poker con el cronograma: los 169 puntos cubren solo los incrementos (16,5 semanas), así que se reporta la velocidad que exige el cronograma, unos 20 puntos por sprint, en lugar de una velocidad supuesta. En 8.7 se actualiza el número de medidas de producto a 11: se agrega MED-11 para RNF-01 y se cuentan MED-09 y MED-10, de necesidades implícitas. |
| 2.5 | 14 de diciembre de 2026 | 4.4 y 8.6 | Se agregan a los métodos la medición de calidad (GQM, ISO/IEC 25022 y 25023, SUS), los KPI de proceso y el ciclo PDCA, y el aseguramiento de la calidad incorpora los umbrales de las medidas y el seguimiento de los KPI, producidos en la Entrega 2. |
| 2.6 | 14 de diciembre de 2026 | 8.9, Anexo A y sección de revisión cruzada | Se agregan a 8.9 los casos de prueba de los tres escenarios de calidad en uso y de los RNF críticos, sin cambiar umbrales ni cifras. Revisión cruzada de la Entrega 2 por un integrante distinto del redactor: se verificó la coherencia entre los KPI de E2-03b, E2-03c y E2-03d, el ciclo PDCA de ACT-07 (E2-04a) y las prácticas de E2-05a. |
| 2.7 | 14 de diciembre de 2026 | 5.1.1 y Anexo A | Se registran en la hoja de estimación las cartas de la Ronda 1 del integrante 2 (JLopezSep). El Planning Poker pasa a parcialmente simulado; el consenso de 169 puntos y la velocidad requerida no cambian. |

El contrato ([[08b-Contrato]]) no cambia en la versión 2.0. El detalle de cada cambio, con autor y fecha, está en el historial de la propia wiki (pestaña *History*), que permite comparar esta versión con la de la Entrega 1 (sección 1.2).

---

## Portada

| Campo | Valor |
|---|---|
| Proyecto | PetAdopt — plataforma web de adopción de mascotas |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Identificador | PMP-PETADOPT, versión 2.0 (línea base de la propuesta actualizada con el plan de calidad) |
| Fecha de emisión | Versión 1.0: noviembre de 2026. Versión 2.0: diciembre de 2026 |
| Organización emisora | Grupo 12 Consultores (contratista) |
| Organización adquirente | El Contratante (cliente de PetAdopt) |
| Norma de referencia | ISO/IEC/IEEE 16326:2009 |

## Página de firmas

| Rol | Organización | Responsabilidad sobre el PMP | Firma |
|---|---|---|---|
| Líder del proyecto | Grupo 12 Consultores | Elabora y mantiene el plan | Aprobado por Dagores, 13 de diciembre de 2026 (versión 2.2) |
| Líder técnico | Grupo 12 Consultores | Revisa las secciones técnicas (4, 7, 8.4 y 8.9) | Pendiente de la aprobación de jgomezgr |
| Representante del Contratante | El Contratante | Aprueba el plan junto con el contrato ([[08b-Contrato]]) | Aprobado con la adjudicación del contrato |

**Revisión cruzada del equipo.** La rúbrica exige que ningún artefacto sea de una sola persona. Cada integrante revisa una parte del plan que no redactó y deja su revisión como comentario o commit de verificación en la wiki:

| Integrante (usuario de GitHub) | Secciones que revisa | Fecha |
|---|---|---|
| JLopezSep | 1.1.1 (N-1 a N-6), 6.2, 6.3 y Anexo A | 25 de noviembre de 2026 |
| angomezz | 1 a 9 y anexos A y B (revisión completa) | 10 de diciembre de 2026 |
| angomezz | Entrega 2: E2-03b, E2-03c, E2-03d, E2-04a y E2-05a (KPI, PDCA y prácticas) | 14 de diciembre de 2026 |

El redactor y consolidador del PMP es dagonzr; por eso no figura como revisor.

## Prefacio

**Alcance del plan.** Este PMP describe cómo Grupo 12 Consultores ejecutará, controlará y cerrará el proyecto PetAdopt durante seis meses, del 1 de febrero al 31 de julio de 2027. Cubre la gestión del proyecto y la de sus procesos técnicos y de soporte, no el diseño detallado del producto.

**Contexto.** El enunciado del curso funciona como una solicitud de propuesta (RFP), y el equipo actúa como una consultora que responde a una licitación. El plan y el contrato forman la propuesta que se defiende en la sustentación, donde el docente representa al comité evaluador del Contratante.

**Audiencia.** El Contratante, para aprobar el plan y controlar su ejecución; el equipo del proyecto, como guía de trabajo; y el comité evaluador, para juzgar la propuesta.

**Adaptación de la norma al contexto académico.** Se conservan todas las secciones de la Figura 1 y su orden, como exige §5. Tres adaptaciones afectan a todo el documento:

- **Incorporación por referencia.** §5 permite incluir el contenido directamente o por referencia a otros documentos. Aquí se resume cada sección y se enlaza al detalle en la wiki, los Issues o el Project.
- **Firmas.** Las firmas son simbólicas mientras no exista un cliente real. La aprobación del Contratante se representa con la del comité evaluador en la sustentación.
- **Índice.** §5.10 lo declara opcional; se omite porque la wiki ofrece búsqueda y el menú lateral cumple esa función.

## Tabla de contenido

1. Visión general del proyecto
2. Referencias
3. Definiciones
4. Contexto del proyecto
5. Planificación del proyecto
6. Evaluación y control del proyecto
7. Entrega del producto
8. Planes de los procesos de soporte
9. Planes adicionales
- Anexo A. Cobertura de la norma y brechas
- Anexo B. Correspondencia entre los pasos de la entrega y las secciones del PMP

## Lista de figuras

| Figura | Contenido | Sección |
|---|---|---|
| 1 | Modelo de ciclo de vida incremental | 4.1 |
| 2 | Organización interna del proyecto | 4.6.2 |
| 3 | Estructura de Desglose del Trabajo (EDT) | 5.2.1 |
| 4 | Curva S del presupuesto | 5.2.4 |

## Lista de tablas

Las tablas se identifican por la sección en que aparecen. Las principales son: objetivos (1.1.1), entregables y fechas (1.1.3), calendario de pagos (1.1.4), métodos de aceptación por RNF (4.5), matriz de responsabilidades (4.6.3), plan de personal (5.1.2), hitos (5.2.2), presupuesto (5.2.4), umbrales de control (6.3 y 6.4), categorías de decisión (8.2), plan de documentación (8.5.1), plan de comunicaciones (8.5.2), medidas (8.7) y cobertura de la norma (Anexo A).

---

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

**Necesidad del negocio.** Las personas que quieren adoptar no tienen un lugar único y confiable para encontrar mascotas, y los refugios no tienen un canal para darlas a conocer y gestionar las solicitudes. Esto se traduce en seis necesidades del negocio ([[02c-Necesidades-Negocio]]):

- **N-1:** conectar a adoptantes y refugios mediante un canal digital único, accesible y eficiente.
- **N-2:** aumentar las adopciones, con una meta de 500 en el primer año.
- **N-3:** promover la adopción responsable y la confianza: refugios legítimos, evaluación de los adoptantes y seguimiento del bienestar de las mascotas.
- **N-4:** construir una comunidad activa de adopción responsable.
- **N-5:** ofrecer un servicio rápido, disponible, accesible e inclusivo.
- **N-6:** proteger los datos personales y cumplir la Ley 1581 de 2012.

**Propósito.** Entregar en seis meses una plataforma web operativa, construida en Python con Django y una base de datos SQL, que resuelva esas necesidades y cumpla los umbrales de calidad del enunciado.

**Alcance.** El producto está organizado en once módulos (MOD-00 a MOD-10) con 40 requisitos funcionales, 17 no funcionales y 4 interfaces con servicios externos. Se construye en tres incrementos y se entrega desplegado, documentado y aceptado. El detalle de lo que entra y no entra está en [[04b-Declaracion-Alcance]]; las exclusiones se resumen en 1.1.2.

| ID | Objetivo del proyecto | Cómo se determina su cumplimiento |
|---|---|---|
| OBJ-1 | Plataforma web operativa en seis meses | Acta de aceptación final firmada a más tardar el 31 de julio de 2027 |
| OBJ-2 | Gestión de refugios con verificación por el administrador | Criterios de aceptación de RF-09 a RF-12 |
| OBJ-3 | Búsqueda por atributos, filtros y cercanía | RF-18 a RF-21 y búsqueda en menos de 2 s (RNF-02) |
| OBJ-4 | Comunicación y notificaciones según preferencias | RF-22 a RF-28 |
| OBJ-5 | Proceso de adopción con formulario de idoneidad y seguimiento | RF-29 a RF-33 |
| OBJ-6 | Medios para medir la meta de 500 adopciones | Registro de adopciones (RF-32) y panel de indicadores (RF-39) |
| OBJ-7 | Cumplimiento de los 17 RNF | Informe de pruebas finales ([ACT-21]) |

**Relación con otros proyectos.** PetAdopt es un desarrollo nuevo e independiente. No reemplaza sistemas ni migra datos. Al terminar, pasa al Contratante, que asume su operación.

**Requisitos del producto.** La declaración oficial de requisitos es la línea base de Issues `[MOD-XX]`, `[RF-XX]` y `[RNF-XX]` (vista "Registro de Requisitos" del Project), junto con [[02b-Actores]], [[02d-Necesidades-Interesados]] y [[02e-Requisitos-Interfaz]].

#### 1.1.2 Supuestos y restricciones

| Tipo | Supuesto o restricción | Origen |
|---|---|---|
| Restricción de plazo | Seis meses, del 1 de febrero al 31 de julio de 2027: 121 días hábiles, descontados nueve festivos | Enunciado; [[06a-Intro-Estimacion]] |
| Restricción tecnológica | HTML, CSS y JavaScript; Python con Django; base de datos SQL | Enunciado |
| Restricción de calidad | Umbrales no negociables: carga < 3 s, búsqueda < 2 s, 99 % de disponibilidad, WCAG 2.1, SUS ≥ 80, 1.000 usuarios simultáneos | Enunciado |
| Restricción legal | Tratamiento de datos personales conforme a la Ley 1581 de 2012 | Supuesto del equipo ([[04b-Declaracion-Alcance]]) |
| Restricción de recursos | Equipo fijo de seis personas a 42 h semanales | [[06a-Intro-Estimacion]] |
| Dependencia | Servicios externos de correo, geocodificación, almacenamiento de imágenes y monitoreo (INT-01 a INT-04) | [[02e-Requisitos-Interfaz]] |
| Supuesto | Conexión lenta de referencia de 1,6 Mbps y 150 ms; carga normal de 300 usuarios; nivel AA de WCAG 2.1 (ambigüedades A7, A8 y A9) | [[01-Extension-Modelo-Verbal]]; se confirman con el cliente en [ACT-01] |
| Supuesto | Los refugios piloto y los usuarios de las validaciones participan cuando se les convoca | RSG-08 |
| Exclusión | Operación y mantenimiento posteriores a la entrega, aplicaciones nativas, pagos y donaciones, logística de la adopción, historia clínica, SMS o *push*, mercadeo y migración de datos | [[04b-Declaracion-Alcance]], sección 4 |

No se incorpora software del adquirente. El software reutilizado se limita al *framework* Django y a paquetes de terceros, bajo las reglas de [[07d-Proceso-Implementacion]]. No se exige un nivel de integridad especial, pero los datos personales del formulario de idoneidad reciben el tratamiento más estricto del sistema (RNF-16).

#### 1.1.3 Entregables del proyecto

| Entregable | EDT | Fecha prevista (2027) | Forma de entrega |
|---|---|---|---|
| Contrato y PMP | 1.1 | Antes del 1-feb (firma) | Wiki del repositorio |
| Especificación de requisitos aprobada | 1.2.1 | 12-feb | Issues y vista "Registro de Requisitos" |
| Documento de arquitectura | 1.2.2 | 22-feb | Wiki |
| Incremento 1 — Publicación y búsqueda (versión 1) | 1.3 | 20-abr | Producción, código etiquetado `v1` y acta |
| Incremento 2 — Proceso de adopción (versión 2) | 1.4 | 10-jun | Producción, código etiquetado `v2` y acta |
| Incremento 3 — Comunidad y administración (versión 3) | 1.5 | 29-jun | Producción, código etiquetado `v3` y acta |
| Informes de verificación (uno por incremento) | 1.3.5, 1.4.5, 1.5.3 | Con cada incremento | Wiki |
| Informe de pruebas finales | 1.6.1 | Julio | Wiki |
| Plataforma en producción, documentación técnica y manuales | 1.6.2, 1.6.3 | 22-jul | Producción y repositorio |
| Acta de aceptación final | 1.6.4 | 22-jul (fin esperado) | Documento firmado |

Las fechas son el fin esperado (PERT) del hito correspondiente. Los entregables internos, que pasan de una fase a la siguiente, son la línea base de requisitos, la arquitectura, los informes de verificación de cada incremento y los datos de medición (sección 8.7). La entrega es electrónica; no hay medios físicos ni empaque.

#### 1.1.4 Resumen del cronograma y del presupuesto

**Cronograma.** La duración esperada es de **114,5 días hábiles** (σ = 4,3). El fin esperado es el **22 de julio de 2027**, con 6,5 días de reserva frente a los 121 disponibles y una probabilidad cercana al **93 %** de cumplir el plazo. Los hitos son los elementos 1.2 a 1.6 de la EDT, con vencimiento el 24 de febrero, el 20 de abril, el 10 de junio, el 29 de junio y el 22 de julio.

**Presupuesto.**

| Concepto | Valor (COP) |
|---|---:|
| Costo laboral (4.619,7 h, redondeadas a 4.620 h, × 70.000) | 323.381.520 |
| Costos no laborales (nube, servicios externos, incentivos de validación, asesoría legal) | 18.300.000 |
| **Línea base de costos** | **341.681.520** |
| Reserva de contingencia (VME de los siete riesgos altos) | 42.512.000 |
| **Línea base con contingencia (valor fijo del contrato)** | **384.193.520** |
| Reserva de gestión (10 %, controlada por el Contratante) | 38.419.352 |
| **Presupuesto total** | **422.612.872** |

**Pagos.** §5.1.1.4 pide incluir los detalles y el calendario de pagos. El valor fijo se paga contra hitos aceptados, con porcentajes que siguen de cerca el costo acumulado de la curva S. La reserva de gestión solo se paga si el Contratante autoriza un cambio formal (sección 6.2).

| Pago | Condición | % del valor fijo | Valor (COP) | % acumulado | Costo acumulado en la curva S |
|---|---|---:|---:|---:|---:|
| 1 | Firma del contrato y aprobación del PMP | 10 % | 38.419.352 | 10 % | — |
| 2 | Acta del hito 1.2 (requisitos y arquitectura) | 10 % | 38.419.352 | 20 % | 20,6 % |
| 3 | Acta del incremento 1 | 30 % | 115.258.056 | 50 % | 53,6 % |
| 4 | Acta del incremento 2 | 25 % | 96.048.380 | 75 % | 79,9 % |
| 5 | Acta del incremento 3 | 15 % | 57.629.028 | 90 % | 93,4 % |
| 6 | Acta de aceptación final | 10 % | 38.419.352 | 100 % | 100 % |

El último pago funciona como retención: el Contratante lo libera solo con la aceptación final, cuando las pruebas de sistema demuestran los 17 RNF. Los valores no incluyen impuestos, que se liquidan según la ley.

### 1.2 Evolución del plan

- **Control de configuración.** Este PMP vive en la wiki del repositorio, que es un repositorio Git. La versión 1.0 queda como línea base al firmarse el contrato, y cada cambio posterior queda registrado con autor, fecha y mensaje.
- **Actualizaciones programadas.** El plan se revisa en cada punto de control entre incrementos (cinco en total). Se actualizan el cronograma, la curva S con el valor ganado y el estado de los riesgos.
- **Actualizaciones no programadas.** Se hacen cuando se aprueba un cambio de alcance (sección 6.2), cuando se activa la reserva de contingencia o cuando un supuesto de 1.1.2 resulta falso.
- **Aprobación y difusión.** Cada cambio lo aprueba el líder del proyecto. Si afecta el alcance, el plazo o el valor, también lo aprueba el Contratante. Toda nueva versión se comunica al Contratante en el siguiente punto de control, con el enlace al historial de la página.

---

## 2. Referencias

| Documento | Identificación y ubicación |
|---|---|
| Enunciado del proyecto (RFP) | *Grupo12_plataforma-de-adopcion-de-mascotas-petadopt.pdf*, material del curso |
| ISO/IEC/IEEE 16326:2009 | Systems and software engineering — Life cycle processes — Project management |
| ISO/IEC/IEEE 12207:2017 | Systems and software engineering — Software life cycle processes |
| CMMI | Axentia, *Una Introducción a CMMI* (2006), material del curso |
| ISO/IEC 25010 | Modelo de calidad del producto, usado para clasificar los RNF |
| WCAG 2.1 | W3C, Web Content Accessibility Guidelines, nivel AA |
| Ley 1581 de 2012 | Régimen general de protección de datos personales (Colombia) |
| Ley 2101 de 2021 | Reducción gradual de la jornada laboral (42 h semanales desde julio de 2026) |
| Material de clase | Sesiones 4 (ciclo de vida), 5 (SGC), 6 (proceso del proyecto), 7 (estimación) y presentaciones de gestión de riesgos y de configuración |
| Rúbrica de la Entrega 1 | *RubricaEntrega1.pdf*, material del curso |
| Wiki del proyecto | Páginas [[01-Extension-Modelo-Verbal]] a [[07e-Proceso-Definicion-Requisitos]] y [[08b-Contrato]] |
| Issues del repositorio | `[MOD-XX]`, `[RF-XX]`, `[RNF-XX]`, `[RSG-XX]` y `[ACT-XX]` |
| Project del equipo | Vistas "Registro de Requisitos", "Registro de Riesgos" y "Roadmap" |
| Hoja de estimación | *PetAdopt-Estimacion-Esfuerzos.xlsx*, adjunta en [[06a-Intro-Estimacion]] |

**Desviaciones respecto de las normas referenciadas.** El plan se aparta de la ISO/IEC/IEEE 12207:2017 en los procesos no seleccionados de [[03a-Mapa-Procesos-Caracterizacion]] (sección 2.2), cada uno con su justificación. La nomenclatura CMMI es la del documento del curso, anterior a CMMI-DEV v1.3.

---

## 3. Definiciones

| Término | Definición en este plan |
|---|---|
| Acta de aceptación | Documento con el que el Contratante acepta un incremento o el producto final |
| ADR | Registro de decisión de arquitectura: contexto, alternativas, decisión y consecuencias |
| CCB | Comité de control de cambios (sección 6.2) |
| EDT | Estructura de Desglose del Trabajo (WBS) |
| EVM (PV, EV, AC, SPI, CPI) | Gestión del valor ganado: valor planificado, valor ganado, costo real, índice de desempeño del cronograma (EV/PV) y del costo (EV/AC) |
| FPA, PF | Análisis de Puntos de Función; punto de función |
| Holgura | Días que una actividad puede retrasarse sin mover la fecha de fin del proyecto |
| Incremento | Grupo de módulos que se diseña, construye, verifica, despliega y valida como una versión |
| Línea base | Versión aprobada de un artefacto que solo cambia mediante control de cambios |
| Punto de control | Revisión al cierre de cada hito en la que se decide si el proyecto avanza (6.3.2) |
| p95 | Percentil 95: valor por debajo del cual queda el 95 % de las mediciones |
| PERT, CPM | Estimación de tres valores; método de la ruta crítica |
| RF, RNF, INT | Requisito funcional, no funcional y de interfaz |
| `[MOD-XX]`, `[RSG-XX]`, `[ACT-XX]` | Identificadores de módulos, riesgos y actividades en los Issues |
| SUS | System Usability Scale, cuestionario de usabilidad con puntaje de 0 a 100 |
| *Tailoring* | Selección y adaptación justificada de procesos y prácticas de una norma al proyecto |
| VME | Valor monetario esperado: probabilidad × impacto |
| WCAG | Pautas de accesibilidad para el contenido web |

Las necesidades (N, NI), los roles (ROL) y las ambigüedades (A1 a A10) se definen en las páginas del Paso 1 y del Paso 2.

---

## 4. Contexto del proyecto

### 4.1 Modelo de procesos

El proyecto sigue un **ciclo de vida incremental con una base técnica común** ([[04c-Modelo-Ciclo-Vida]]). Organiza en el tiempo 19 de los 30 procesos de la ISO/IEC/IEEE 12207:2017 ([[03a-Mapa-Procesos-Caracterizacion]]).

![Figura 1. Modelo de ciclo de vida incremental de PetAdopt](https://github.com/user-attachments/assets/72bbb4ca-c7eb-4615-9023-abdbec4e850e)

**Etapas y hitos:**

1. **Inicio:** firma del contrato y aprobación de este plan.
2. **Base del proyecto (hito 1.2):** requisitos, arquitectura, entornos y componentes transversales.
3. **Tres incrementos (hitos 1.3, 1.4 y 1.5):** en cada uno, los procesos técnicos se ejecutan en secuencia, de 6.4.2 Necesidades a 6.4.11 Validación.
4. **Cierre (hito 1.6):** pruebas finales, despliegue, documentación y acta final. Es la actividad de terminación que §5.4.1 exige incluir.

**Procesos que acompañan todo el ciclo.** Los procesos estratégicos (6.1.2, 6.2.1, 6.2.5 y 6.3.1) y de apoyo (6.2.2, 6.3.2, 6.3.4, 6.3.5, 6.3.7 y 6.3.8) se ejecutan de forma continua.

**Líneas base y aprobaciones.** Se establecen cinco líneas base, una por hito, y cada una se aprueba con un acta firmada por el Contratante.

**Paso entre incrementos.** En cada punto de control rigen los seis criterios de [[04c-Modelo-Ciclo-Vida]] (sección 5). Si un incremento se retrasa, se renegocia el alcance del incremento 3 en lugar de recortar las pruebas finales.

**Normas técnicas que gobiernan los productos de trabajo:**

- ISO/IEC 25010 para la calidad del producto.
- WCAG 2.1 AA para la accesibilidad.
- PEP 8 y los criterios de RNF-13 para el código.
- Ley 1581 de 2012 para los datos personales.

El *tailoring* de los procesos de la norma está en 03a (selección), 05a, 06a y 07a a 07e (actividades y tareas).

### 4.2 Plan de mejora de procesos

**Cobertura: cubierta para el proyecto (versión 2.0).** Los Pasos 1 a 7 dejaron tres mecanismos de mejora, y la Entrega 2 agregó dos:

- **Revisión del modelo de ciclo de vida.** 6.2.1 revisa el modelo al cierre de cada incremento ([[04c-Modelo-Ciclo-Vida]]).
- **Análisis de causa raíz.** Las anomalías de implementación se analizan en el punto de control con 6.3.2 y 6.3.8 ([[07d-Proceso-Implementacion]], tarea c.1).
- **Lecciones aprendidas.** Cada lección corrige la estimación del incremento siguiente. Por ejemplo, el mayor esfuerzo de los formularios con varios archivos ajusta la estimación de MOD-08 (07d, sección 4.5).
- **Ciclo PDCA.** Es el mecanismo formal de mejora del proyecto (en CMMI, Análisis y Resolución de Causas). Se activa cuando un KPI de los procesos críticos cruza su umbral de alerta (sección 6.5). Cada ciclo tiene disparo, diagrama de Ishikawa, cinco porqués, hipótesis de causa raíz, plan de acción, verificación contra la línea base y estandarización. El primer ciclo, sobre el retraso de ACT-07, está en [[E2-04a-Ciclo-PDCA]] y cambió las secciones 5.1.1 y 6.3 de este plan.
- **Prácticas de mejora continua.** Seis hábitos técnicos y de gestión, cada uno ligado a los KPI que impacta: prueba técnica previa, revisión de pares con lista de chequeo y plazo, verificación local de los criterios de código, validación de criterios con el cliente en cada incremento, seguimiento semanal con tablero de KPI y retrospectiva de cierre de incremento ([[E2-05a-Practicas-Mejora-Continua]]).

**Brecha.** No existe un plan para llevar las mejoras al nivel de la organización. Es una limitación esperable: la consultora no tiene procesos organizacionales previos, y por eso 6.2.6 Gestión del conocimiento no se seleccionó.

### 4.3 Plan de infraestructura

| Elemento | Plan | Responsable |
|---|---|---|
| Entorno de desarrollo | Equipos personales de los integrantes, con Python, Django y la base de datos SQL en local | Cada integrante |
| Entornos de pruebas y producción | Servicios en la nube separados, montados en [ACT-03] (EDT 1.2.3) del 12 al 24 de febrero; COP 1,5 millones mensuales | Integrante asignado a ACT-03 (6.2.2) |
| Repositorio, gestión y documentación | GitHub: código, wiki, Issues, Project, Actions e integración continua | Líder del proyecto |
| Servicios externos | Correo, geocodificación, almacenamiento de imágenes y monitoreo (INT-01 a INT-04), contratados al montar los entornos | Líder técnico |
| Instalaciones | Trabajo remoto. No se requieren oficinas, seguridad física ni personal administrativo | No aplica |

**Política de acceso.** Las credenciales de producción solo las tienen el líder técnico y el líder del proyecto. Ningún entorno de pruebas usa datos personales reales (RNF-11).

### 4.4 Métodos, herramientas y técnicas

| Actividad | Método o técnica | Herramientas | Dónde se define |
|---|---|---|---|
| Requisitos | Historias de usuario con criterios *Dado / cuando / entonces*; RNF con métrica y umbral | Formularios de Issues | Paso 2; [[07e-Proceso-Definicion-Requisitos]] |
| Arquitectura | Modelo C4 (contexto y contenedores) más vista de despliegue; ADR y matriz de decisión ponderada | Mermaid en la wiki | [[07c-Proceso-Definicion-Arquitectura]] |
| Diseño | Modelo de datos, vistas y prototipos de pantallas | Mermaid y prototipos | [[04c-Modelo-Ciclo-Vida]] (6.4.5) |
| Construcción | Python con Django, HTML, CSS y JavaScript; PEP 8; pruebas unitarias; desarrollo guiado por pruebas en las reglas críticas | Git, *linter* e integración continua | [[07d-Proceso-Implementacion]] |
| Revisión | Revisión de pares en cada *pull request* | GitHub | 07d (VER SG 2) |
| Verificación y validación | Pruebas funcionales, de regresión, de carga, de seguridad y de accesibilidad; validación con usuarios y SUS | Sección 8.9 | 8.9 |
| Gestión | FPA, Planning Poker, PERT, CPM, EVM, matriz de probabilidad e impacto | Hoja de cálculo, Milestones y vista Roadmap | Pasos 5 y 6 |
| Medición de la calidad | GQM con la plantilla de Basili; medidas de la ISO/IEC 25023 (producto) y de la ISO/IEC 25022 (calidad en uso); cuestionario SUS | Issues `[CAR-XX]` y `[MED-XX]`, vista "Plan de Medición", pruebas con usuarios | 8.7; [[E2-01a-Seleccion-Caracteristicas]], [[E2-02a-Calidad-En-Uso]] |
| Control del proceso | KPI con meta y umbral de alerta para cada proceso crítico | Tablero semanal de KPI (PR-5) | 8.7; [[E2-03b-KPI-Definicion-Arquitectura]], [[E2-03c-KPI-Implementacion]], [[E2-03d-KPI-Definicion-Requisitos]] |
| Mejora continua | Ciclo PDCA con diagrama de Ishikawa y 5 porqués; seis prácticas de mejora | Wiki (Ishikawa en Mermaid) | 4.2; [[E2-04a-Ciclo-PDCA]], [[E2-05a-Practicas-Mejora-Continua]] |

La nueva versión de cualquier método o herramienta se registra en este cuadro como cambio del plan (sección 1.2).

### 4.5 Plan de aceptación del producto

**Aceptación por etapas.** Cada incremento se acepta con un acta cuando cumple los seis criterios de paso de [[04c-Modelo-Ciclo-Vida]] (sección 5). El producto final se acepta cuando el informe de pruebas finales ([ACT-21]) demuestra los 17 RNF sobre la versión completa y el Contratante firma el acta final ([ACT-24]). Los criterios de aceptación de cada RF están en su issue, y la métrica y el umbral de cada RNF, en el suyo. Ambas partes los firman al aprobar la especificación ([ACT-01]), como exige §5.4.5.

| Método de aceptación (§5.4.5) | RNF que se aceptan con él |
|---|---|
| Prueba | RNF-01, RNF-02, RNF-03 (carga), RNF-09, RNF-10, RNF-12, RNF-16 (seguridad y autorización), RNF-14 (navegadores y pantallas) |
| Demostración | RNF-05 (agregar una instancia sin cambiar el código), RNF-15 (restaurar una copia de seguridad) |
| Análisis | RNF-04 (historial del monitoreo desde que la versión 1 está en producción), RNF-13 (complejidad, cobertura y documentación), RNF-17 (peso de las imágenes servidas) |
| Inspección | RNF-06 (auditoría WCAG 2.1 AA), RNF-11 (política de tratamiento y registro de autorizaciones) |
| Validación con usuarios | RNF-07 (SUS ≥ 80) y RNF-08 (tasa de tareas completadas sin ayuda) |

**Desviaciones.** Si un criterio no se cumple, el Contratante puede rechazar el incremento o aceptar la desviación por escrito, con una acción correctiva fechada. La decisión queda registrada en los Issues.

### 4.6 Organización del proyecto

#### 4.6.1 Interfaces externas

| Entidad externa | Relación con el proyecto | Punto de contacto |
|---|---|---|
| El Contratante | Adquirente. Aprueba requisitos, hitos, cambios y la aceptación; controla la reserva de gestión | Líder del proyecto |
| Refugios piloto y adoptantes | Usuarios de las validaciones de cada incremento y fuente de las primeras mascotas publicadas | Analista de pruebas |
| Proveedores de nube y de servicios externos | Prestan el hosting y los servicios INT-01 a INT-04 con sus condiciones estándar | Líder técnico |
| Asesor jurídico | Revisa la política de tratamiento y las autorizaciones (mitigación de RSG-03) | Líder del proyecto |
| Superintendencia de Industria y Comercio | Autoridad de protección de datos personales en Colombia; no interviene en el proyecto, pero regula el producto (sección 8.8) | No aplica |
| Comité evaluador (docente) | En el contexto académico, representa al Contratante en la sustentación | Todo el equipo |

#### 4.6.2 Interfaces internas

El equipo tiene seis personas. Los roles son una propuesta del plan; la asignación de cada rol a un integrante del grupo se registra en [[Home]].

```mermaid
flowchart TB
  C["El Contratante"] --- LP["Líder del proyecto<br/>(gestión, 6.3.x)"]
  LP --> LT["Líder técnico<br/>(arquitectura, configuración)"]
  LP --> AP["Analista de pruebas<br/>(verificación, validación, aseguramiento)"]
  LT --> D1["Desarrollador 1"]
  LT --> D2["Desarrollador 2"]
  LT --> D3["Desarrollador 3"]
  AP -. revisa de forma independiente .-> LT
```

*Figura 2. Organización interna del proyecto.* El líder del proyecto también desarrolla, con unas 17 horas semanales dedicadas a gestión: las 420 h de gestión del FPA repartidas en 25 semanas. El analista de pruebas reporta al líder del proyecto y no al líder técnico. Así se separan la construcción, de un lado, y la verificación y el aseguramiento de la calidad, del otro. No hay organizaciones de soporte externas: la gestión de la configuración y el aseguramiento de la calidad los ejerce el propio equipo.

#### 4.6.3 Autoridades y responsabilidades

R = responsable de ejecutar, A = aprueba, C = consultado, I = informado.

| Proceso o actividad | Líder del proyecto | Líder técnico | Desarrolladores | Analista de pruebas | Contratante |
|---|:-:|:-:|:-:|:-:|:-:|
| 6.1.2 Suministro (contrato y actas) | R | C | I | C | A |
| 6.3.1 Planificación y 6.3.2 Evaluación y control | R/A | C | C | C | I |
| 6.3.4 Gestión de riesgos | A | R* | R* | R* | I |
| 6.3.5 Gestión de la configuración | A | R | C | C | I |
| 6.3.7 Medición y 6.3.8 Aseguramiento de la calidad | A | C | I | R | I |
| 6.4.2 y 6.4.3 Necesidades y requisitos | R | C | C | C | A |
| 6.4.4 Arquitectura | C | R | C | C | A |
| 6.4.5 Diseño y 6.4.7 Implementación | I | A | R | C | — |
| 6.4.8 Integración | I | R | R | C | — |
| 6.4.9 Verificación | I | C | C | R/A | I |
| 6.4.10 Transición | C | R | C | C | I |
| 6.4.11 Validación | C | C | I | R | A |

\* Cada riesgo tiene como responsable al integrante asignado en su issue (*Assignee*).

---

## 5. Planificación del proyecto

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

| Elemento (§5.5.1.1) | Cómo lo resuelve el proyecto |
|---|---|
| Método y base de la estimación | FPA sobre los 40 RF: 307 PF sin ajustar × factor de ajuste 1,14 = 350 PF. Con una productividad de 12 h/PF (sistema empresarial mediano, sesión 6), se obtienen 4.200 h técnicas más 10 % de gestión, en total 4.620 h. Segunda técnica: Planning Poker |
| Cronograma y nivel de confianza | PERT por actividad, con O = 0,8·M y P = 1,5·M (1,75·M en actividades expuestas a riesgos altos). Fin esperado en 114,5 días (σ = 4,3); probabilidad de cumplir el plazo ≈ 93 % |
| Costo | Esfuerzo × COP 70.000/h, más costos no laborales y reservas |
| Herramientas | Hoja *PetAdopt-Estimacion-Esfuerzos.xlsx*, con todos los resultados calculados por fórmulas |
| Reestimación | En cada punto de control, con las horas reales consumidas (valor ganado) y con el tamaño de los cambios aprobados medido en PF |
| Ajuste por dificultad técnica (versión 2.0) | El FPA mide el tamaño funcional, no la dificultad técnica. Para las funciones que usan un componente técnico que el equipo no ha usado en el proyecto, la estimación se complementa con una estimación de tres valores hecha después de una prueba técnica de máximo un día. Es el cambio que se estandarizó en el ciclo PDCA ([[E2-04a-Ciclo-PDCA]]) y la práctica PR-1 de [[E2-05a-Practicas-Mejora-Continua]] |

**Brecha parcial (versiones 2.2, 2.4 y 2.7).** La sesión de Planning Poker es parcialmente simulada: la Ronda 1 tiene las cartas reales de dos integrantes (el integrante 1 y JLopezSep), y las de los otros tres, la Ronda 2 y los consensos son simulados para ilustrar el método. Dio 169 puntos de historia, repartidos entre los incrementos casi igual que los puntos de función. Esos puntos cubren solo el trabajo de los incrementos, que el cronograma programa en 16,5 semanas (ACT-05 a ACT-20); por eso no se usa una velocidad supuesta, sino la que exige el cronograma: unos 20 puntos por sprint de 2 semanas ([[06a-Intro-Estimacion]]). Como la sesión no se hizo con todo el equipo, la estimación vigente sigue siendo la del FPA; la sesión se completará con el equipo, y la velocidad observada en los dos primeros sprints se comparará con la requerida.

#### 5.1.2 Plan de personal

| Rol | Cantidad | Perfil | Etapas en que participa | Fuente |
|---|---:|---|---|---|
| Líder del proyecto | 1 | Desarrollador con experiencia en gestión | Todo el proyecto | Consultora |
| Líder técnico | 1 | Desarrollador Django con experiencia en arquitectura web | Todo el proyecto | Consultora |
| Desarrolladores | 3 | Python y Django; HTML, CSS y JavaScript | Todo el proyecto, con mayor carga en los incrementos | Consultora |
| Analista de pruebas | 1 | Pruebas funcionales, de carga, de seguridad y de accesibilidad | Todo el proyecto, con mayor carga en las verificaciones y el cierre | Consultora |

La dedicación es completa, a 42 h semanales, durante las 25 semanas, para una capacidad de 6.098 h frente a 4.620 h estimadas: el 76 % de utilización. El número de personas asignadas a cada actividad (de 1 a 6) está en cada issue `[ACT-XX]` y en la pestaña `Crono_Esfuerzo` de la hoja. Ese reparto funciona como histograma de recursos.

El equipo es fijo y no se prevén contrataciones ni rotación. Por eso 6.2.4 Gestión de recursos humanos no se seleccionó, y la salida de un integrante se trata como el riesgo RSG-14. No se alojan personas del Contratante en el equipo.

#### 5.1.3 Plan de adquisición de recursos

| Recurso | Cuándo se adquiere | Cuándo se libera | Costo (COP) |
|---|---|---|---:|
| Entornos en la nube (desarrollo, pruebas y producción) | En [ACT-03], antes del 24 de febrero | Producción se traspasa al Contratante en el cierre; los demás entornos se dan de baja | 9.000.000 |
| Servicios INT-01 a INT-04 | En [ACT-03] | Se traspasan al Contratante en el cierre | 3.300.000 |
| Asesoría jurídica | En [ACT-01] | Al aprobar la política de tratamiento | 4.000.000 |
| Incentivos para las validaciones con usuarios | En cada validación ([ACT-10], [ACT-16], [ACT-20] y [ACT-21]) | Al terminar cada una | 2.000.000 |

**Decisión del plan.** Las cuentas de los servicios se abren a nombre del Contratante desde el inicio, con acceso delegado al equipo. Así el traspaso del cierre no exige migrar servicios ni credenciales, y el hosting deja de depender de la consultora cuando termina el contrato.

#### 5.1.4 Plan de capacitación del personal

**Cobertura: parcial.** Las páginas de *tailoring* prevén sesiones cortas:

- **Inicio de la arquitectura:** sesión sobre el modelo C4 ([[07c-Proceso-Definicion-Arquitectura]], GP 2.5).
- **Inicio del incremento 1:** sesión sobre la estrategia de implementación y las revisiones de *pull requests* ([[07d-Proceso-Implementacion]], GP 2.5).
- **Riesgos:** revisión de las escalas antes de usarlas ([[05a-Intro-Gestion-Riesgos]], GP 2.5).

**Brecha.** No hay un plan de capacitación con criterios de entrada y salida, como pide §5.5.1.4. El equipo se contrata con las habilidades requeridas (5.1.2), así que la capacitación se limita a acordar las prácticas del proyecto. No se capacita a personal del Contratante; ver la sección 9.

### 5.2 Planes de trabajo del proyecto

#### 5.2.1 Actividades de trabajo

![Figura 3. Estructura de Desglose del Trabajo de PetAdopt](https://github.com/user-attachments/assets/e555b452-5b1f-435b-8152-23d8aeb13eaf)

*Figura 3. EDT orientada a entregables* ([[04b-Declaracion-Alcance]], sección 6).

**Paquetes de trabajo.** Cada paquete del tercer nivel es una actividad `[ACT-01]` a `[ACT-24]`. Su issue registra, como pide §5.5.2.1:

- Descripción, elemento de la EDT y Milestone.
- Predecesoras.
- Esfuerzo, personas y semanas.
- Riesgos asociados.
- PERT (O, M, P, TE y σ) y CPM (ES, EF, LS, LF y holgura).

**Nivel de detalle.** Los módulos son paquetes de trabajo completos, que incluyen diseño, implementación y pruebas unitarias. Este nivel deja visibles los factores de riesgo: por ejemplo, [ACT-07] MOD-04 tiene la mayor desviación (σ = 2,5 días) y concentra RSG-05 y RSG-07.

#### 5.2.2 Asignación del cronograma

| Hito (Milestone) | Actividades | Vencimiento (2027) | Criterio objetivo de cumplimiento |
|---|---|---|---|
| 1.2 Requisitos y arquitectura base | ACT-01 a ACT-04 | 24-feb | Especificación y arquitectura aprobadas; entornos operativos |
| 1.3 Incremento 1 — Publicación y búsqueda | ACT-05 a ACT-10 | 20-abr | Criterios de paso de 04c y acta firmada |
| 1.4 Incremento 2 — Proceso de adopción | ACT-11 a ACT-16 | 10-jun | Criterios de paso de 04c y acta firmada |
| 1.5 Incremento 3 — Comunidad y administración | ACT-17 a ACT-20 | 29-jun | Criterios de paso de 04c y acta firmada |
| 1.6 Cierre y lanzamiento | ACT-21 a ACT-24 | 22-jul | 17 RNF demostrados y acta final firmada |

**Ruta crítica.** Tiene 17 actividades: ACT-01 → 03 → 05 → 07 → 08 → 09 → 10 → 11 → 13 → 15 → 16 → 17 → 19 → 20 → 21 → 22 → 24. Las relaciones de precedencia y las oportunidades de trabajo en paralelo se ven en la vista **Roadmap** del Project, que funciona como diagrama de Gantt, y en la pestaña `Crono_PERT_CPM` de la hoja. Las actividades en paralelo con holgura son ACT-02, ACT-04, ACT-06, ACT-12, ACT-14, ACT-18 y ACT-23.

**Restricciones externas.** Las validaciones dependen de que los refugios y adoptantes estén disponibles (RSG-08). Los nueve festivos del periodo, como los de Semana Santa en la semana 8, ya están descontados en el cronograma.

#### 5.2.3 Asignación de recursos

| Elemento de la EDT | Esfuerzo (h) | Personas por actividad | Otros recursos |
|---|---:|---|---|
| 1.2 Requisitos y arquitectura base | 747 | 1 a 6 | Entornos en la nube y asesoría jurídica |
| 1.3 Incremento 1 | 1.355 | 2 a 6 | Entornos; incentivos de la validación 1 |
| 1.4 Incremento 2 | 1.193 | 2 a 6 | Ídem; incentivos de la validación 2 |
| 1.5 Incremento 3 | 485 | 2 a 6 | Ídem; incentivos de la validación 3 |
| 1.6 Cierre y lanzamiento | 420 | 2 a 4 | Herramientas de pruebas de carga, seguridad y accesibilidad; incentivos de la validación final |
| 1.1 Gestión del proyecto | 420 | Líder del proyecto | GitHub |
| **Total** | **4.620** | | |

El detalle por actividad está en los issues `[ACT-XX]` y en la pestaña `Crono_Esfuerzo` de la hoja.

#### 5.2.4 Asignación del presupuesto

El presupuesto por tipo de recurso y la línea base están en 1.1.4. El costo laboral de cada elemento de la EDT es su esfuerzo de 5.2.3 por la tarifa de COP 70.000 por hora. Los costos no laborales se asignan a los elementos donde ocurren (5.1.3).

![Figura 4. Curva S del presupuesto de PetAdopt](https://github.com/user-attachments/assets/b565d411-32b1-4c51-b144-1cfec4937497)

*Figura 4. Curva S de la línea base de costos* ([[06b-Presupuesto-Curva-S]]). Es el valor planificado (PV) contra el que se mide el valor ganado (sección 6.4).

#### 5.2.5 Plan de adquisiciones

| Bien o servicio | Tipo de contrato | Quién lo adquiere | Plazo |
|---|---|---|---|
| Nube (tres entornos) | Suscripción mensual con condiciones estándar del proveedor, a nombre del Contratante | Líder técnico | Antes del inicio de ACT-05 (24 de febrero) |
| INT-01 a INT-04 | Suscripción mensual o por uso, a nombre del Contratante | Líder técnico | Ídem |
| Asesoría jurídica | Contrato de prestación de servicios por valor fijo | Líder del proyecto | Durante ACT-01 |

Ningún servicio requiere un proceso de compra largo: todos se contratan en línea en uno o dos días. El riesgo de compra está en las condiciones del proveedor, no en el tiempo de adquisición: cuotas de geocodificación (RSG-09), reputación de los correos (RSG-10) y acuerdo de nivel de servicio del hosting (RSG-15). Por eso esas condiciones se revisan antes de contratar.

---

## 6. Evaluación y control del proyecto

### 6.1 Plan de gestión de requisitos

| Mecanismo | Cómo funciona |
|---|---|
| Línea base | Especificación aprobada por el Contratante el 12 de febrero, en [ACT-01] |
| Medición | Estado de cada RF y RNF en su issue y avance de cada módulo con los *sub-issues*. En cada punto de control se reportan los RF terminados y verificados, los RNF medidos y las solicitudes de cambio |
| Control de cambios | Solo el Contratante solicita cambios. Cada cambio se registra en un issue, se evalúa su impacto (sección 6.2) y entra al inicio del incremento siguiente, nunca a mitad de uno |
| Trazabilidad | Bidireccional: necesidad → requisito → módulo → *pull request* → caso de prueba |
| Revisión | El analista de pruebas comprueba que cada requisito sea verificable antes de la línea base |

El detalle normativo está en [[07e-Proceso-Definicion-Requisitos]] (6.4.3, RD y REQM).

### 6.2 Plan de control de cambios de alcance

**Detección.** Una actividad queda fuera del alcance si no se traza a ningún RF, RNF o entregable de la EDT, o si cae en las exclusiones de [[04b-Declaracion-Alcance]]. Se detecta en tres momentos:

- Al revisar cada *pull request*, porque debe referenciar su `[ACT-XX]` y sus RF.
- Al revisar los issues nuevos.
- En los puntos de control, al comparar lo hecho con la EDT.

**Procedimiento ante una solicitud.**

1. Se registra en un issue con el label `solicitud-cambio`, con la descripción del cambio, su justificación y los elementos afectados.
2. El líder del proyecto evalúa el impacto en PF, horas, cronograma (efecto sobre la ruta crítica), presupuesto y riesgos.
3. Decide el comité de control de cambios (CCB): el líder del proyecto, el líder técnico y el representante del Contratante.
4. Las opciones son tres: aprobar con cargo a la reserva de gestión, aprobar sustituyendo requisitos del incremento 3, o rechazar.

**Trabajo fuera de alcance ya iniciado.** Si se detecta, se detiene y se informa en el siguiente punto de control. RSG-13 y la cláusula de cambios de alcance de [[08b-Contrato]] concretan este plan.

### 6.3 Plan de control del cronograma

- **Medición.** Cada semana, el responsable de cada actividad crítica compara las horas consumidas con su PERT. En cada hito se calcula el SPI con el valor ganado. Desde la versión 2.0, el retraso proyectado de cada actividad crítica se reporta también por función abierta (KPI-1 de [[E2-03c-KPI-Implementacion]]). Si supera la desviación estándar de la actividad, se abre un ciclo PDCA (sección 4.2).
- **Criterio objetivo de hito.** Un hito se da por cumplido solo con su acta firmada (5.2.2). Las actividades se marcan como terminadas cuando su *pull request* está integrado y verificado, no por porcentaje declarado.
- **Reserva de cronograma.** Los 6,5 días hábiles de reserva se vigilan como un amortiguador. Si en un punto de control se ha consumido más de la mitad, se activa una acción correctiva.

| Indicador | Umbral | Acción |
|---|---|---|
| SPI ≥ 0,95 | En control | Ninguna |
| 0,90 ≤ SPI < 0,95 | Alerta | Reasignar personas desde actividades con holgura (por ejemplo, de ACT-06 a ACT-07, o de ACT-14 a ACT-13) |
| SPI < 0,90 o reserva agotada | Fuera de control | Informar al Contratante y renegociar el alcance del incremento 3; nunca recortar las pruebas finales |

**Adaptación razonada.** La guía de la norma (§6.3.2, literal n) advierte que agregar personas a un proyecto de software atrasado lo atrasa más. Por eso la reasignación solo mueve a integrantes que ya conocen el código, desde actividades con holgura, y no incorpora personal nuevo.

### 6.4 Plan de control del presupuesto

- **Método.** Valor ganado. La curva S (Figura 4) es el PV; el EV es el costo presupuestado del trabajo aceptado; el AC son las horas reales por la tarifa, más los costos no laborales facturados.
- **Frecuencia.** Reporte mensual de costos al Contratante y cálculo del CPI en cada punto de control.
- **Umbrales.** CPI ≥ 0,95: en control. Entre 0,90 y 0,95: revisar la productividad (h/PF real frente a 12 h/PF) y reestimar. Menor de 0,90: usar la reserva de contingencia o pedir un cambio formal.
- **Reservas.** El líder del proyecto libera la reserva de contingencia cuando se activa el plan de un riesgo alto con VME asignado. La reserva de gestión solo la libera el Contratante.

### 6.5 Plan de aseguramiento de la calidad

Los mecanismos para medir y controlar la calidad de procesos y productos son:

- **Objetivos de calidad.** 6.2.5 fija como política los umbrales de los 17 RNF.
- **Aseguramiento independiente.** 6.3.8 verifica, a cargo del analista de pruebas, que se cumplan la estrategia de implementación, las revisiones de pares y la Ley 1581.
- **Controles en el código.** La integración continua bloquea lo que incumple RNF-13.
- **Revisiones conjuntas.** Se hacen en cada punto de control.
- **Indicadores de los procesos críticos (versión 2.0).** 6.4.4 Definición de la arquitectura, 6.4.7 Implementación y 6.4.3 Definición de requisitos se controlan con 12 KPI, cada uno con meta y umbral de alerta ([[E2-03b-KPI-Definicion-Arquitectura]], [[E2-03c-KPI-Implementacion]] y [[E2-03d-KPI-Definicion-Requisitos]]). Un KPI que cruza su umbral dispara un ciclo PDCA (4.2).
- **Evaluación de proveedores.** §5.6.5 la exige. Antes de contratar, se revisan las condiciones de cada servicio externo (5.2.5). Durante el proyecto, el monitoreo (INT-04) mide la disponibilidad del hosting.

El plan detallado está en 8.6.

### 6.6 Plan de gestión de subcontratistas

**No aplica, con justificación.** El proyecto no subcontrata productos de trabajo: todo el software lo construye el equipo. Los proveedores de nube y de servicios externos venden servicios estándar, no desarrollan nada para el proyecto, así que no requieren un plan de subcontrato adaptado. Su desempeño se controla con los riesgos RSG-09, RSG-10 y RSG-15 y con la evaluación de proveedores de 6.5. Si el Contratante pidiera subcontratar alguna parte, se elaboraría un plan con los elementos que exige §5.6.6.

### 6.7 Plan de cierre del proyecto

**Cobertura: parcial.** El cierre está planificado como el hito 1.6:

- Pruebas finales ([ACT-21]).
- Despliegue final ([ACT-22]).
- Documentación y manuales ([ACT-23]).
- Acta final ([ACT-24]).

A esas actividades el plan agrega:

- **Traspaso.** Se entregan al Contratante el repositorio, las cuentas de los servicios (ya a su nombre, 5.1.3) y las credenciales de producción. El equipo revoca sus accesos.
- **Archivo.** El repositorio y la wiki quedan como archivo del proyecto.
- **Datos personales.** Se eliminan los de los participantes de las validaciones (8.5).
- **Informe final.** Recoge las lecciones aprendidas de los cinco puntos de control y el cumplimiento de OBJ-1 a OBJ-7.

**Brecha.** No hay un plan de reasignación del personal ni una sesión *post-mortem* programada en el cronograma. El esfuerzo del informe final sale de las horas de gestión.

---

## 7. Entrega del producto

| Elemento (§5.7) | Plan |
|---|---|
| Enfoque de entrega | Incremental. Cada versión (v1, v2 y v3) se despliega en producción en 6.4.10 al cierre de su incremento; la versión final, en [ACT-22] |
| Flujo de información | El líder técnico coordina el despliegue. El analista de pruebas confirma que el informe de verificación está aprobado antes de desplegar. El Contratante recibe el aviso de la nueva versión y las notas de cambio |
| Empaque y entrega física | No aplica: el producto se entrega desplegado en producción, con el código etiquetado en el repositorio |
| Documentación para el cliente | Documentación técnica del código y de la arquitectura, y manuales para adoptantes, refugios y administradores ([ACT-23]) |
| Manual de operación y mantenimiento | Incluido en la documentación técnica: despliegue, copias de seguridad y restauración (RNF-15), y monitoreo. El mantenimiento posterior está fuera del alcance |
| Material de capacitación | No se produce. RNF-08 exige que la plataforma se use sin instrucciones extensas, y los manuales cubren las dudas |

---

## 8. Planes de los procesos de soporte

### 8.1 Supervisión del proyecto y ambiente de trabajo

**Dirección del equipo.** El líder del proyecto la ejerce con tres instancias:

- Una coordinación diaria breve, asíncrona en GitHub.
- Una reunión semanal los viernes, en la que se revisan las horas frente al PERT, los *pull requests* pendientes, los riesgos y los KPI de los procesos críticos en ejecución ([[E2-03b-KPI-Definicion-Arquitectura]], [[E2-03c-KPI-Implementacion]] y [[E2-03d-KPI-Definicion-Requisitos]]).
- Los puntos de control con el Contratante.

**Ambiente de trabajo.** Todo el trabajo y su discusión quedan en GitHub (Issues, *pull requests* y wiki). Así la información fluye sin intermediarios y queda trazable.

**Autonomía y metas.** Cada integrante decide dentro de su actividad y de la estrategia acordada (07d). Las metas del equipo son los hitos; las individuales, terminar las actividades asignadas dentro de su rango PERT y responder las revisiones en menos de un día hábil.

**Desacuerdos.** Los técnicos se resuelven con un ADR revisado (07c). Los demás los decide el líder del proyecto. Si un desacuerdo afecta el alcance, el plazo o el valor, se escala al Contratante.

### 8.2 Gestión de decisiones

**Adaptación.** El mapa de procesos no seleccionó 6.3.3 Gestión de decisiones como un proceso independiente ([[03a-Mapa-Procesos-Caracterizacion]], sección 2.2). Las decisiones se toman dentro de los procesos que las originan, con la estrategia que pide §5.8.2:

| Categoría de decisión | Estrategia | Quién decide | Criterio de éxito | Registro |
|---|---|---|---|---|
| Arquitectura y tecnología | Matriz ponderada con criterios fijados de antemano (CMMI DAR) | Líder técnico, con revisión de otro integrante | Los RNF afectados se cumplen en la verificación | ADR en la wiki |
| Construir, reutilizar o comprar | Ídem (TS SP 2.4) | Líder técnico | Costo y plazo dentro del plan | ADR |
| Paso al incremento siguiente | Seis criterios de paso (04c) | Contratante, con propuesta del equipo | Acta firmada | Issues y acta |
| Cambio de alcance | Evaluación de impacto y CCB (6.2) | CCB | Cambio absorbido sin afectar la fecha de entrega | Issue `solicitud-cambio` |
| Tratamiento de riesgos | Umbrales de 05a (bajo, medio, alto) | Responsable del riesgo; el líder del proyecto si es alto | El nivel del riesgo baja en la reevaluación | Issue `[RSG-XX]` |
| Uso de reservas | Contingencia: líder del proyecto. Gestión: Contratante | Según la reserva | Costo dentro del presupuesto total | Issues y reporte mensual |

### 8.3 Gestión de riesgos

El plan completo está en [[05a-Intro-Gestion-Riesgos]] y en el Registro de Riesgos (vista del Project).

- **Identificación y análisis.** Seis categorías propias del dominio, escalas de tres niveles y nivel = probabilidad × impacto.
- **Línea base.** 16 riesgos: 7 altos (RSG-01 a RSG-07), 8 medios (RSG-08 a RSG-15) y 1 bajo (RSG-16).
- **Tratamiento.** 13 se mitigan, 1 se evita (RSG-02), 1 se transfiere (RSG-15, al proveedor de hosting mediante su acuerdo de nivel de servicio) y 1 se acepta (RSG-16).
- **Contingencia.** Cada riesgo alto tiene un plan preventivo y uno de contingencia. Su VME suma la reserva de contingencia de COP 42,5 millones (6.4).
- **Seguimiento.** Se reevalúan en cada punto de control y los riesgos altos se comunican al Contratante. Cada riesgo tiene un responsable (*Assignee*). Los riesgos nuevos se registran con el mismo formulario.

**Factores que pide §5.8.3:**

| Factor | Riesgo del registro |
|---|---|
| Relación con el adquirente | RSG-13 |
| Tecnología | RSG-04, RSG-05, RSG-09 y RSG-10 |
| Tamaño y complejidad | RSG-07 |
| Entorno destino | RSG-15 y RSG-16 |
| Personal | RSG-14 |
| Aceptación del producto | RSG-06 y RSG-11 |
| Contractuales y legales | RSG-01 y RSG-03 |
| Dominio | RSG-02, RSG-08 y RSG-12, que no son obvios en una plataforma web genérica |

### 8.4 Gestión de la configuración

| Elemento (§5.8.4) | Plan |
|---|---|
| Identificación | Ítems de configuración: requisitos (Issues), PMP y documentación (wiki), arquitectura y ADR (wiki), código, configuración de los entornos, dependencias con su versión, hoja de estimación y casos de prueba |
| Líneas base | Una por hito: especificación y arquitectura (1.2), versiones `v1`, `v2` y `v3` del código con sus informes (1.3 a 1.5) y versión final (1.6) |
| Control de cambios | Rama principal protegida (*pull request* revisado y pruebas aprobadas). Los cambios a las líneas base de requisitos o alcance pasan por el CCB (6.2) |
| Registro del estado | Historial de Git y de la wiki, estado de los Issues y vista Roadmap |
| Evaluación y liberación | Antes de cada etiqueta de versión, el analista de pruebas comprueba que el informe de verificación esté aprobado (6.4.9) |
| Notificación | Al crear o cambiar una línea base, se avisa al Contratante en el siguiente punto de control, con el enlace a la versión |
| Herramientas | Git y GitHub (automatizadas, como recomienda §5.8.4) |

El responsable es el líder técnico (4.6.3).

### 8.5 Gestión de la información

**Adaptación.** 6.3.6 Gestión de la información no se seleccionó como proceso independiente: la wiki, los Issues y el repositorio cubren el registro, el almacenamiento y la disponibilidad de la información (03a). Este plan agrega lo que §5.8.5 exige y que esos procesos no cubrían: la **protección de la información**.

- **Del Contratante.** Las credenciales de producción tienen acceso restringido (4.3).
- **De los usuarios.** Los datos de los participantes en las validaciones (correo, respuestas del SUS) se recogen con autorización conforme a la Ley 1581. Se guardan fuera del repositorio público y se eliminan al cierre (6.7). Ningún entorno de pruebas usa datos personales reales.
- **De la consultora.** El repositorio es público por exigencia del curso. Por eso ningún secreto, como claves de servicios o contraseñas, se guarda en el código: se configuran como variables de los entornos.

#### 8.5.1 Documentación

| Documento | Plantilla o norma | Prepara | Revisa | Línea base |
|---|---|---|---|---|
| Especificación de requisitos | Formularios de Issues (BABOK v3) | Líder del proyecto y desarrolladores | Analista de pruebas; aprueba el Contratante | 12-feb |
| Documento de arquitectura y ADR | Modelo C4 y formato ADR (07c) | Líder técnico | Otro desarrollador; aprueba el Contratante | 22-feb |
| Informes de verificación | Criterios de aceptación y RNF | Analista de pruebas | Líder técnico | Con cada incremento |
| Actas de aceptación | Criterios de paso de 04c | Líder del proyecto | Contratante | Con cada hito |
| Informe de pruebas finales | 17 RNF y métodos de 4.5 | Analista de pruebas | Líder del proyecto | Julio |
| Documentación técnica y manuales | Documentación de funciones públicas (RNF-13) y manuales por tipo de usuario | Desarrolladores ([ACT-23]) | Analista de pruebas | 22-jul |
| PMP | ISO/IEC/IEEE 16326:2009 | Líder del proyecto | Todo el equipo (revisión cruzada) | Firma del contrato |

**Distribución.** Las versiones de revisión y de línea base se distribuyen por enlace a la wiki o al issue.

#### 8.5.2 Comunicación y publicidad

**Brecha.** Los Pasos 1 a 7 no desarrollaron un plan de comunicaciones. 6.3.6 no se seleccionó, y la práctica CMMI PP SP 2.6 (participación de los interesados) quedó fuera del ejemplo de planificación. Para que el plan sea ejecutable, se propone este mínimo:

| Interesado | Información | Formato y medio | Frecuencia | Responsable |
|---|---|---|---|---|
| Contratante | Avance, SPI y CPI, riesgos altos, cambios y entregables | Reunión y reporte en la wiki | En cada punto de control y reporte mensual | Líder del proyecto |
| Contratante | Aviso de nueva versión y notas de cambio | Correo con enlace | Con cada despliegue | Líder técnico |
| Equipo | Avance semanal, bloqueos y revisiones pendientes | Reunión y GitHub | Semanal y diaria | Líder del proyecto |
| Refugios piloto y adoptantes de las validaciones | Convocatoria, instrucciones y autorización de datos | Correo | Antes de cada validación | Analista de pruebas |

**Escalamiento.** Un asunto que no se resuelve en el equipo en una semana se escala al Contratante en el siguiente punto de control, o antes si afecta un hito. La **publicidad y el mercadeo** de la plataforma están fuera del alcance ([[04b-Declaracion-Alcance]]) y corresponden al Contratante. El glosario del proyecto es la sección 3.

### 8.6 Aseguramiento de la calidad

| Elemento (§5.8.6) | Plan |
|---|---|
| Compromisos que se aseguran | Los 17 RNF, los criterios de aceptación de los 40 RF, los umbrales de las 11 medidas de producto y de las 3 de calidad en uso, la estrategia de implementación (07d) y los procesos de este PMP |
| Procedimientos | Revisión de pares de cada *pull request* (VER SG 2); controles automáticos de RNF-13; auditoría de accesibilidad (RNF-06) y pruebas de vulnerabilidad (RNF-10) en cada incremento; revisión del cumplimiento de la Ley 1581 (RNF-11); medición de las medidas de producto en la verificación de cada incremento (8.9); seguimiento semanal de los 12 KPI (PR-5): cuando uno cruza su umbral de alerta, se analiza su causa con un ciclo PDCA (4.2) |
| Responsable | Analista de pruebas (6.3.8), con la independencia descrita en 4.6.2 |
| Relación con otros procesos | El aseguramiento revisa que la verificación y la validación (8.9) se hagan según lo planificado. Usa las líneas base de la configuración (8.4) y reporta las no conformidades al punto de control, donde se analiza su causa raíz (4.2) |

**Adaptación.** La independencia es limitada: el analista de pruebas pertenece al equipo y no a un área de calidad separada. Las prácticas genéricas GP 2.9 de 05a, 06a y 07c a 07e lo declaran como "parcial".

**Brecha parcial.** No hay un plan de aseguramiento de la calidad (SQAP) como documento aparte, con calendario de auditorías. Sus elementos están repartidos en este PMP y en las páginas de *tailoring*.

### 8.7 Medición

| Necesidad de información | Medida | Fuente y frecuencia | Uso |
|---|---|---|---|
| ¿El proyecto va según el plan? | SPI, CPI, consumo de la reserva de cronograma | Horas reales y actas; semanal y en cada hito | Secciones 6.3 y 6.4 |
| ¿El producto cumple la calidad exigida? | Las 17 métricas de los RNF: p95 de carga y de búsqueda, usuarios simultáneos, % de disponibilidad, SUS, % de tareas completadas, complejidad, cobertura, vulnerabilidades abiertas, peso de las imágenes | Verificación de cada incremento y pruebas finales; disponibilidad, mensual con INT-04 | Aceptación (4.5) |
| ¿El código se puede mantener? | Complejidad ciclomática, cobertura, % de funciones documentadas | Integración continua, en cada *pull request* | 07d, b.4 |
| ¿La revisión frena la ruta crítica? | Tiempo de espera de los *pull requests*, defectos que escapan a la revisión | GitHub, semanal | 07d, VER SP 2.3 |
| ¿La estimación fue buena? | Horas reales por PF frente a 12 h/PF | Por incremento | Reestimación (5.1.1) |

**Plan de medición de calidad (versión 2.0).** La Entrega 2 construyó el modelo de medición con el enfoque GQM en tres niveles. Cada medida tiene su objetivo, su función de medición, su escala, su umbral y su momento de recolección:

| Nivel | Norma o modelo | Contenido | Dónde está |
|---|---|---|---|
| Calidad del producto | ISO/IEC 25010 y 25023 | 4 características (eficiencia de desempeño, usabilidad, fiabilidad y seguridad) y 11 medidas (dos de ellas por necesidades implícitas), cada una con su código de la 25023 | [[E2-01a-Seleccion-Caracteristicas]], issues `[CAR-XX]` y `[MED-XX]`, vista "Plan de Medición" del Project |
| Calidad en uso | ISO/IEC 25010 y 25022 | Escenarios de uso y medidas de calidad en uso por característica | [[E2-02a-Calidad-En-Uso]] |
| Calidad del proceso | GQM | 12 KPI de los tres procesos críticos, con meta y umbral de alerta | [[E2-03b-KPI-Definicion-Arquitectura]], [[E2-03c-KPI-Implementacion]] y [[E2-03d-KPI-Definicion-Requisitos]] |

Los KPI de proceso se revisan en la reunión semanal (8.1), y las medidas de producto y de calidad en uso, en la verificación y la validación de cada incremento (8.9).

**Brecha parcial restante.** No se adopta formalmente la ISO/IEC 15939; el modelo de medición sigue el enfoque GQM visto en clase.

### 8.8 Revisiones y auditorías

| Tipo (§5.8.8) | Cuándo | Participantes | Resultado |
|---|---|---|---|
| Revisiones conjuntas con el Contratante | En los cinco puntos de control | Equipo y Contratante | Acta de aceptación o lista de acciones |
| Revisión de avance de la gestión | Semanal | Equipo | Acciones correctivas de cronograma y costo |
| Revisiones de pares | En cada *pull request*; dos revisores en MOD-01 y MOD-08 | Desarrolladores | Aprobación o cambios pedidos |
| Revisión de requisitos y de arquitectura | En ACT-01 y ACT-02 | Equipo y Contratante | Líneas base aprobadas |
| Auditorías de aseguramiento de la calidad | Accesibilidad y seguridad en cada verificación; Ley 1581 antes del despliegue del incremento 1 | Analista de pruebas y asesor jurídico | Informe de no conformidades |

**Entes externos.** Ningún ente aprueba el producto antes de su salida. La Superintendencia de Industria y Comercio vigila el cumplimiento de la Ley 1581 en el tratamiento de datos personales. Por eso la revisión jurídica de la política de tratamiento es una auditoría obligatoria del plan, no opcional.

### 8.9 Verificación y validación

| Elemento (§5.8.9) | Plan |
|---|---|
| Alcance | Verificación: cada RF frente a sus criterios de aceptación y cada RNF frente a su umbral, más regresión de las versiones anteriores ([ACT-09], [ACT-15], [ACT-19] y pruebas finales en [ACT-21]). Validación: tareas reales con adoptantes y refugios y medición del SUS en cada incremento ([ACT-10], [ACT-16], [ACT-20]) y al cierre.  Las medidas de calidad del producto y de calidad en uso del plan de medición (8.7) se recogen en esas mismas verificaciones y validaciones. |
| Técnicas | Verificación: trazabilidad, revisiones de hito, revisiones de pares y pruebas (funcionales, de regresión, de carga, de vulnerabilidad, de compatibilidad y de accesibilidad). Validación: pruebas con usuarios, demostración, análisis e inspección (4.5) |
| Herramientas automatizadas | Integración continua con pruebas unitarias y de regresión; herramienta de carga basada en Python, coherente con la tecnología del proyecto; analizador automático de accesibilidad, complementado con revisión manual. La elección final de cada herramienta se registra en la sección 4.4 |
| Responsables e independencia | El analista de pruebas planifica y ejecuta la verificación y la validación, separado de quienes desarrollan (4.6.2). Los desarrolladores solo escriben las pruebas unitarias |
| Entornos | Entorno de pruebas para la verificación (sin datos personales reales) y producción para la validación, que necesita la versión desplegada ([[04c-Modelo-Ciclo-Vida]]) |

**Casos de prueba.** Los casos concretan la verificación y la validación de esta sección sin añadir umbrales nuevos: cada caso toma su criterio de éxito de una medida ya definida en [[E2-01a-Seleccion-Caracteristicas]] o en [[E2-02a-Calidad-En-Uso]]. Los ejecuta el analista de pruebas en la verificación de cada incremento (ACT-09, ACT-15 y ACT-19) y en su validación (ACT-10, ACT-16 y ACT-20), en el entorno de pruebas y con datos de prueba, sin datos personales reales.
 
| Caso | Qué se prueba | Requisito y medida | Datos de prueba | Criterio de éxito (ya definido en el plan) | Momento |
|---|---|---|---|---|---|
| CP-01 | Buscar con dos filtros en teléfono móvil, sin ayuda | ESC-01; RF-18 #29, RF-19 #30; RNF-08 #60; Ef-1-G | Catálogo de prueba con mascotas de refugios verificados; adoptante nuevo sin capacitación previa | Al menos 90 % de las tareas completadas sin ayuda | Validación de cada incremento |
| CP-02 | Enviar una consulta desde la ficha de una mascota | ESC-02; RF-17, RF-25 #36; RNF-08 #60; Ef-1-G | Cuenta de prueba con sesión iniciada; ficha de una mascota disponible | Al menos 90 % de las tareas completadas sin ayuda, con la consulta enviada a la mascota y refugio correctos y confirmación del sistema | Validación |
| CP-03 | Publicar una mascota con fotografía y texto alternativo | ESC-03; RF-13, RF-16; RNF-06 #58; Ey-1-G | Cuenta de refugio ya verificada; datos obligatorios de una mascota y una fotografía de prueba | Ficha publicada en estado «disponible» y mediana del tiempo de la tarea ≤ 6 min | Validación |
| CP-04 | Satisfacción con la plataforma | RNF-07; SUs-1-G | Los participantes de CP-01 a CP-03 (8 personas o más) | SUS ≥ 80 | Validación |
| CP-05 | Tiempo de respuesta de la búsqueda | RNF-02 #54; MED-01 #113 | Catálogo de prueba y carga de usuarios simulados con la herramienta de carga | Cumple el umbral de MED-01 | Verificación |
| CP-06 | Carga de páginas con red lenta | RNF-01 #53; MED-11 #123 | Páginas con fotografías de prueba y una red de velocidad limitada | Cumple el umbral de MED-11 (p95) | Verificación |
| CP-07 | Capacidad de usuarios simultáneos | RNF-03 #55; MED-02 #114 | Usuarios simulados en el entorno de pruebas | Cumple el umbral de MED-02 | Verificación |
| CP-08 | Accesibilidad de las pantallas | RNF-06 #58; MED-04 #116 | Pantallas de los tres escenarios; analizador automático y revisión manual | Cumple el umbral de MED-04 | Verificación |
| CP-09 | Acceso por rol y registro de decisiones | RNF-12 #64, RNF-16 #45; MED-07 #119 y MED-09 #121 | Cuentas de prueba de adoptante, refugio y administrador; una solicitud de adopción y una verificación de refugio | Cumple los umbrales de MED-07 y MED-09 | Verificación |
| CP-10 | Cifrado y autorización del tratamiento de datos | RNF-09 #61, RNF-11 #63; MED-08 #120; KPI-4 de [[E2-03c-KPI-Implementacion]] | Registro de una cuenta de prueba | Cumple el umbral de MED-08 y sin defectos de seguridad y privacidad escapados (KPI-4: meta 0) | Verificación |
 
**Trazabilidad y orden.** Cada caso se ejecuta primero en la verificación del incremento que construye el requisito y se repite como regresión en los siguientes. Los defectos se registran con el label `defecto` y el proceso de origen, que alimentan los KPI-4 de [[E2-03b-KPI-Definicion-Arquitectura]] y [[E2-03c-KPI-Implementacion]]. Los casos de los demás RF y RNF se elaboran de la misma forma al inicio de cada incremento.

---

## 9. Planes adicionales

| Plan adicional (§5.9) | Estado en PetAdopt |
|---|---|
| Seguridad y privacidad | **Cubierto por partes.** RNF-09 (cifrado), RNF-10 (vulnerabilidades), RNF-11 (Ley 1581), RNF-12 (roles) y RNF-16 (confidencialidad de las solicitudes); riesgos RSG-01 y RSG-03; asesoría jurídica; principios de arquitectura 2 y 4 (07c). Falta consolidarlo en un plan único |
| Instalación | Cubierto en 6.4.10 Transición y en la sección 7 |
| Capacitación de usuarios | **No aplica.** RNF-08 exige que la plataforma se use sin instrucciones extensas |
| Integración | Cubierto en 6.4.8: cada incremento se integra con la versión anterior y con INT-01 a INT-04 |
| Conversión de datos | **No aplica.** No hay migración de datos (exclusión de 04b) |
| Transición del sistema al Contratante | Cubierto en 6.7 (traspaso de cuentas, repositorio y credenciales) |
| Mantenimiento y soporte | **Excluido** del alcance (6.4.12 y 6.4.13). Durante el proyecto, los defectos de un incremento se corrigen en el siguiente |
| SEMP y SDP | No se elaboran como documentos aparte. La estrategia de implementación de [[07d-Proceso-Implementacion]] hace las veces del plan de desarrollo de software |

---

## Anexo A. Cobertura de la norma y brechas

**Leyenda.** **Cubierta** significa que los Pasos 1 a 7 tienen el contenido que pide la norma. **Parcial** significa que existe pero le falta algún elemento exigido. **Brecha** significa que no hay contenido previo; la sección del PMP propone el mínimo. **No aplica** significa que se omite con justificación.

| Sección del PMP (§ de la norma) | Estado | Fuente principal |
|---|---|---|
| Portada, firmas, historial, prefacio, listas (§5) | Cubierta (firmas simbólicas) | Este documento |
| 1.1.1 Propósito, alcance y objetivos (§5.1.1.1) | Cubierta | 02c, 04b |
| 1.1.2 Supuestos y restricciones (§5.1.1.2) | Cubierta | 01, 04b, 06a |
| 1.1.3 Entregables (§5.1.1.3) | Cubierta | 04b, Milestones |
| 1.1.4 Cronograma y presupuesto (§5.1.1.4) | Cubierta; el calendario de pagos es nuevo | 06a, 06b |
| 1.2 Evolución del plan (§5.1.2) | Cubierta | Historial de la wiki |
| 2 Referencias (§5.2) y 3 Definiciones (§5.3) | Cubierta | Este documento |
| 4.1 Modelo de procesos (§5.4.1) | Cubierta | 03a, 04c |
| 4.2 Mejora de procesos (§5.4.2) | Cubierta para el proyecto desde la versión 2.0 (PDCA y prácticas); sin mejora a nivel de la organización | 04c, 07d, E2-04a, E2-05a |
| 4.3 Infraestructura (§5.4.3) | Cubierta | 03a (6.2.2), 06b |
| 4.4 Métodos, herramientas y técnicas (§5.4.4) | Cubierta | 06a, 07c, 07d, 07e |
| 4.5 Aceptación del producto (§5.4.5) | Cubierta | 04c, Issues RNF |
| 4.6 Organización (§5.4.6) | Parcial: roles propuestos, falta asignarlos a los integrantes | Este documento |
| 5.1.1 Estimación (§5.5.1.1) | Parcial: Planning Poker parcialmente simulado (versiones 2.2 y 2.7), con la Ronda 1 de dos integrantes; falta la sesión con todo el equipo | 06a |
| 5.1.2 Personal (§5.5.1.2) | Cubierta | 06a |
| 5.1.3 Adquisición de recursos (§5.5.1.3) | Cubierta | 06b |
| 5.1.4 Capacitación (§5.5.1.4) | Brecha parcial | 05a, 07c, 07d (GP 2.5) |
| 5.2.1 a 5.2.4 Actividades, cronograma, recursos y presupuesto (§5.5.2) | Cubierta | 04b, Issues ACT, Roadmap, 06b |
| 5.2.5 Adquisiciones (§5.5.2.5) | Cubierta | 06b, 02e |
| 6.1 Gestión de requisitos (§5.6.1) | Cubierta | 07e |
| 6.2 Control de cambios de alcance (§5.6.2) | Cubierta: label `solicitud-cambio` creado en el repositorio | 04c, 07e, RSG-13 |
| 6.3 y 6.4 Control del cronograma y del presupuesto (§5.6.3 y §5.6.4) | Cubierta; los umbrales de SPI y CPI son nuevos | 06b, 07d |
| 6.5 Aseguramiento de la calidad (§5.6.5) | Parcial; desde la versión 2.0, con KPI de los procesos críticos | 03a (6.2.5, 6.3.8), E2-03b a E2-03d |
| 6.6 Subcontratistas (§5.6.6) | No aplica | — |
| 6.7 Cierre (§5.6.7) | Parcial | 04b (1.6) |
| 7 Entrega del producto (§5.7) | Cubierta | 04b, 04c |
| 8.1 Supervisión y ambiente de trabajo (§5.8.1) | Cubierta | 07d |
| 8.2 Gestión de decisiones (§5.8.2) | Cubierta por adaptación (6.3.3 no seleccionado) | 03a, 07c |
| 8.3 Gestión de riesgos (§5.8.3) | Cubierta | 05a, Registro de Riesgos |
| 8.4 Gestión de la configuración (§5.8.4) | Cubierta | 03a (6.3.5), 07c, 07d |
| 8.5 Gestión de la información (§5.8.5) | Parcial; la protección de la información es nueva | 03a |
| 8.5.1 Documentación (§5.8.5.1) | Cubierta | 04b (entregables) |
| 8.5.2 Comunicación y publicidad (§5.8.5.2) | **Brecha**; se propone un mínimo | — |
| 8.6 Aseguramiento de la calidad (§5.8.6) | Parcial: no hay SQAP aparte | 03a, 07d |
| 8.7 Medición (§5.8.7) | Cubierta desde la versión 2.0: modelo GQM con ISO/IEC 25023, 25022 y KPI de proceso; no se adopta la 15939 | Issues RNF, 06b, E2-01a a E2-03d |
| 8.8 Revisiones y auditorías (§5.8.8) | Cubierta | 04c, 07c, 07d, 07e |
| 8.9 Verificación y validación (§5.8.9) | Parcial: casos de prueba de los escenarios y los RNF críticos (versión 2.6); el resto se elabora en cada incremento | 03a, 04c, E2-02a |
| 9 Planes adicionales (§5.9) | Parcial | Ver la sección 9 |
| Anexos e índice (§5.10) | Anexos incluidos; índice omitido (opcional) | — |

**Brechas que el equipo debe cerrar antes de la sustentación:**

1. Completar la sesión de Planning Poker con todo el equipo (la registrada en 06a tiene la Ronda 1 de dos integrantes y el resto simulado) y comparar la velocidad de los dos primeros sprints con los 20 puntos por sprint que exige el cronograma.
2. Asignar los roles de 4.6.2 a los integrantes del grupo en [[Home]].

Las demás brechas (capacitación formal, plan de comunicaciones completo, SQAP y plan de pruebas detallado) son propias de un proyecto académico en fase de propuesta. El plan las reconoce y define cuándo se cierran.

## Anexo B. Correspondencia entre los pasos de la entrega y las secciones del PMP

| Paso de la entrega | Secciones del PMP que lo consolidan |
|---|---|
| 1 Extensión del modelo verbal | 1.1.1 (OBJ-5), 1.1.2 (supuestos A7 a A9) |
| 2 Requisitos | 1.1.1, 4.5, 6.1 |
| 3 Mapa de procesos | 4.1, 4.3, 4.6.3, 8.2, 8.5 |
| 4 Alcance, EDT y ciclo de vida | 1.1.1 a 1.1.3, 4.1, 4.5, 5.2.1, 6.2, 7 |
| 5 Gestión de riesgos | 8.3, 6.4 (contingencia), 5.2.5 |
| 6 Estimación, cronograma y presupuesto | 1.1.4, 5.1.1, 5.1.2, 5.2.2 a 5.2.4, 6.3, 6.4 |
| 7 Aplicación normativa | 4.4, 6.1, 8.1, 8.2, 8.4, 8.6, 8.9 |
| Entrega 2 · 1 Calidad del producto | 8.7 |
| Entrega 2 · 2 Calidad en uso | 8.7 |
| Entrega 2 · 3 KPI de los procesos críticos | 6.5, 8.7 |
| Entrega 2 · 4 Ciclo PDCA | 4.2, 5.1.1, 6.3 |
| Entrega 2 · 5 Prácticas de mejora continua | 4.2, 5.1.1 |
| Entrega 2 · 6 Actualización del PMP | Historial de revisiones |
