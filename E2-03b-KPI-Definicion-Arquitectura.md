# Entrega 2 · Paso 3b — KPI del proceso 6.4.4 Definición de la arquitectura

> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Los números `#NN` enlazan los issues de la Entrega 1.

---

## 1. Identificación del proceso

- **Proceso:** 6.4.4 Definición de la arquitectura (ISO/IEC/IEEE 12207:2017).
- **Caracterización en la Entrega 1:** [[07c-Proceso-Definicion-Arquitectura]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es la causa raíz probable de 8 de los 17 RNF (RNF-01, RNF-02, RNF-03, RNF-04, RNF-05, RNF-09, RNF-16 y RNF-17) y de 3 riesgos altos (RSG-01, RSG-04 y RSG-05). Es el principal origen de la dimensión de **calidad**. Un error de arquitectura se descubre tarde, en las pruebas de carga o de seguridad, y su corrección afecta a todos los incrementos.

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> **Objetivo:** Analizar el proceso de Definición de la arquitectura con el propósito de controlarlo con respecto a la cobertura y la comprobación temprana de los requisitos de calidad que dependen de él, desde el punto de vista del líder técnico, en el contexto del proyecto PetAdopt, una plataforma web de adopción de mascotas desarrollada en Django y SQL en tres incrementos durante seis meses.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿La arquitectura aprobada da una respuesta explícita a cada RNF y riesgo que depende de ella? | RNF-01 #53, RNF-02 #54, RNF-03 #55, RNF-04 #56, RNF-05 #57, RNF-09 #61, RNF-16 #45, RNF-17 #68; RSG-01 #69, RSG-04 #72, RSG-05 #73 |
| P2 | ¿Se comprobó, antes de fijar la línea base, que la arquitectura elegida puede cumplir los umbrales de rendimiento, capacidad y disponibilidad? | RNF-01 #53, RNF-02 #54, RNF-03 #55, RNF-04 #56, RNF-05 #57, RNF-17 #68; RSG-04 #72 |
| P3 | ¿Se define la arquitectura sin retrasar la base técnica del incremento 1? | RSG-07 #75 |
| P4 | ¿Cuántas fallas que se originan en decisiones de arquitectura llegan hasta las verificaciones de incremento? | RSG-01 #69, RSG-04 #72, RSG-05 #73; ACT-09 #93, ACT-15 #99, ACT-19 #103 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Cobertura arquitectónica de RNF y riesgos críticos | P1 | **X = A / B × 100.** *A* = número de los 11 elementos de la sección 1 de [[07c-Proceso-Definicion-Arquitectura]] (8 RNF y 3 riesgos) que tienen asignada una entidad arquitectónica (tarea c.3) **y** un ADR o principio de diseño (d.5) que los atiende, con el enlace registrado en su issue. *B* = 11. **Fuente:** documento de arquitectura y ADR de la wiki, y enlaces en los issues. **Recolección:** el analista de pruebas, al cierre de ACT-02 (hito 1.2) y en el paso 3 de cada incremento ([[04c-Modelo-Ciclo-Vida]]). | Razón, de 0 a 100 % | 100 % | < 100 % al cierre del hito 1.2 | Meta y umbral coinciden a propósito. Los 11 elementos son justamente los que hacen crítico el proceso: uno sin respuesta solo aparecería en las pruebas de carga o de seguridad, cuando corregirlo afecta a todos los incrementos ([[07a-Aplicacion-Normativa]]). Además, el contrato descuenta el 2 % del valor por cada RNF crítico incumplido ([[08b-Contrato]], Cláusula 14). |
| KPI-2. Comprobación temprana de RNF de rendimiento y capacidad | P2 | **X = A / B × 100.** *A* = número de los 6 RNF cuantitativos asignados a la arquitectura (RNF-01, RNF-02, RNF-03, RNF-04, RNF-05 y RNF-17) que cuentan, antes de la línea base, con evidencia objetiva de que la estructura elegida puede cumplirlos: el resultado de la prueba de concepto de carga o un cálculo de capacidad documentado en el ADR. *B* = 6. **Fuente:** informes de la prueba de concepto en el entorno de pruebas de ACT-03, adjuntos al ADR correspondiente. **Recolección:** el analista de pruebas, al cierre de ACT-02. | Razón, de 0 a 100 % | 100 % | < 83 % (más de un RNF sin evidencia), o RNF-02 o RNF-03 sin prueba de concepto | La búsqueda en menos de 2 s y los 1.000 usuarios simultáneos son la necesidad más visible de los adoptantes y el origen de RSG-04, calificado como alto. Por eso esos dos RNF no admiten excepción. Se tolera un RNF sin evidencia entre los otros cuatro, porque algunos, como la disponibilidad del 99 %, dependen también del proveedor de hosting y se comprueban por completo solo en producción. |
| KPI-3. Retraso proyectado de la definición de la arquitectura | P3 | **X = F_proy − F_plan**, en días hábiles. *F_plan* = fin planificado de ACT-02 #86 (22 de febrero de 2027). *F_proy* = fecha de fin que estima el líder técnico según el trabajo pendiente. **Fuente:** issue #86, milestone 1.2 y estimación registrada en el acta de la reunión semanal. **Recolección:** el líder del proyecto, cada viernes en la reunión semanal ([[08a-PMP]]) mientras ACT-02 está abierta. | Intervalo, en días hábiles (negativo si se adelanta) | ≤ 0 días | > 0,5 días | ACT-02 no está en la ruta crítica, pero su holgura es de solo 0,83 días ([[07c-Proceso-Definicion-Arquitectura]]). Si se agota, ACT-02 retrasa ACT-04 y, con ella, todo el incremento 1, que es el escenario de RSG-07. El umbral se fija en 0,5 días, cerca del 60 % de la holgura, para que la alerta llegue antes de que el retraso pase a la ruta crítica. |
| KPI-4. Defectos de origen arquitectónico por incremento | P4 | **X = número de defectos** registrados en la verificación de un incremento (ACT-09, ACT-15 y ACT-19) cuya causa raíz, según el análisis del analista de pruebas y del líder técnico, es una decisión de arquitectura y no un error de diseño o de código. **Fuente:** issues de defecto con el label `defecto` y el campo de proceso de origen. **Recolección:** el analista de pruebas, al cerrar cada verificación de incremento. | Absoluta (conteo por incremento) | 0 | ≥ 1 por incremento | La arquitectura se define una sola vez, al inicio. Un defecto que nace en ella obliga a revisar los módulos ya construidos y los siguientes, de modo que cualquier caso ya justifica analizar el proceso. Los riesgos más graves (exposición del formulario de idoneidad en RSG-01 y fotos pesadas en RSG-05) llegarían por esta vía. |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
