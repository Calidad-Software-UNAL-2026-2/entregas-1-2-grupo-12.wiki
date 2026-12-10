# Entrega 2 · Paso 3d — KPI del proceso 6.4.3 Definición de requisitos del sistema/software

> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Los números `#NN` enlazan los issues de la Entrega 1.

---

## 1. Identificación del proceso

- **Proceso:** 6.4.3 Definición de requisitos del sistema/software (ISO/IEC/IEEE 12207:2017).
- **Caracterización en la Entrega 1:** [[07e-Proceso-Definicion-Requisitos]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es la causa raíz de 4 de los 16 **riesgos** (RSG-02, RSG-03, RSG-12 y RSG-13), más que cualquier otro proceso, de la protección de datos personales (RNF-11) y de la primera actividad de la ruta crítica (ACT-01). Todos los criterios de aceptación que se verifican y validan después nacen aquí, de modo que un requisito ambiguo se propaga a todos los procesos siguientes.

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> **Objetivo:** Analizar el proceso de Definición de requisitos del sistema/software con el propósito de controlarlo con respecto a la validez y la estabilidad de la línea base de requisitos, desde el punto de vista del líder del proyecto, en el contexto del proyecto PetAdopt, una plataforma web de adopción de mascotas desarrollada en Django y SQL en tres incrementos durante seis meses.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Los requisitos de cada incremento llegan al desarrollo con sus criterios de aceptación validados por el cliente? | RSG-02 #70, RSG-03 #71, RSG-12 #80; RNF-11 #63 |
| P2 | ¿Cuántos requisitos de la línea base hay que corregir después por ambigüedad, omisión o inconsistencia? | RSG-13 #81; RSG-03 #71 |
| P3 | ¿Los cambios de alcance se mantienen dentro de lo que el proyecto puede absorber? | RSG-13 #81 |
| P4 | ¿Se consolida la especificación sin retrasar la ruta crítica? | ACT-01 #85 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Requisitos validados antes del desarrollo | P1 | **X = A / B × 100.** *A* = número de RF del incremento cuyos criterios de aceptación tienen la aprobación del cliente registrada en su issue (comentario o acta de la sesión de revisión) **antes** de abrirse el primer *pull request* que los implementa. *B* = número de RF del incremento. **Fuente:** issues `[RF-XX]` del incremento (fecha de la aprobación) y fecha del primer *pull request* enlazado. **Recolección:** el analista de pruebas, en el paso 2 de cada incremento ([[04c-Modelo-Ciclo-Vida]]) y al abrirse cada *pull request* de un RF. | Razón, de 0 a 100 % | 100 % | < 90 %, o cualquiera de los RF ligados a riesgos (RF-01 #12, RF-02 #13, RF-10 #21, RF-13 #24, RF-29 #40, RF-32 #43, RF-33 #44 y RF-38 #50) sin validar | Es el ejemplo que da la rúbrica de un KPI de requisitos, adaptado al dominio. Los ocho RF ligados a riesgos no admiten excepción: un criterio sin validar en ellos es exactamente lo que hace posibles los refugios falsos (RSG-02), el tratamiento de datos sin autorización (RSG-03) y las adopciones impulsivas (RSG-12). Para el resto se tolera hasta un 10 %, porque un incremento tiene unos 13 RF y un requisito menor puede validarse en la primera semana de desarrollo sin poner en riesgo el incremento. |
| KPI-2. Tasa de corrección de requisitos después de la línea base | P2 | **X = A / B × 100.** *A* = número de requisitos (RF o RNF) del incremento que tuvieron que corregirse después de aprobada la línea base por ambigüedad, omisión o inconsistencia, detectada en el diseño, la implementación, la verificación o la validación. **No** se cuentan los cambios que pide el cliente, que van por KPI-3. *B* = número de requisitos del incremento. **Fuente:** historial de los issues de requisitos e issues con el label `defecto` cuyo proceso de origen es la definición de requisitos. **Recolección:** el analista de pruebas, al cerrar la validación de cada incremento (ACT-10 #94, ACT-16 #100 y ACT-20 #104). | Razón, de 0 a 100 % | ≤ 5 % | > 10 % | La referencia es un dato del propio proyecto: en la revisión cruzada de la Entrega 1 hubo que corregir 2 de los 40 RF (RF-29 y RF-38), es decir, el 5 %, que se toma como meta. Si la tasa se duplica, la revisión de la línea base dejó de ser eficaz. Además, los requisitos ambiguos son una de las fuentes de cambios de alcance de RSG-13 ([[07a-Aplicacion-Normativa]]). |
| KPI-3. Volatilidad de la línea base por cambios aprobados | P3 | **X = A / B × 100.** *A* = puntos de función nuevos o modificados por las solicitudes de cambio aprobadas, acumulados desde la línea base del hito 1.2. *B* = 350 PF, el tamaño de la línea base según el FPA ([[06a-Intro-Estimacion]]). **Fuente:** issues con el label `solicitud-cambio` aprobados, con su evaluación de impacto en PF. **Recolección:** el líder del proyecto, cada vez que se aprueba un cambio y en cada punto de control. | Razón, de 0 a 100 % (acumulada) | ≤ 5 % | > 6,5 % | El umbral sale del contrato. La reserva de gestión es de COP 38.419.352 y cada PF cambiado cuesta COP 840.000 ([[08b-Contrato]], Cláusula 10), de modo que la reserva cubre unos 46 PF, el 13 % de la línea base. Con un 6,5 % de volatilidad ya se habría consumido la mitad de la reserva antes del cierre del proyecto, y conviene analizar el proceso antes de agotarla. La meta deja margen para cambios en el incremento 3. |
| KPI-4. Retraso proyectado de la consolidación de requisitos | P4 | **X = F_proy − F_PERT**, en días hábiles. *F_PERT* = fin esperado de ACT-01 #85 (12 de febrero de 2027). *F_proy* = fecha de fin que estima el coordinador de la especificación según los módulos pendientes de revisar con el cliente. **Fuente:** issue #85 y registro del avance diario. **Recolección:** el líder del proyecto, a diario mientras ACT-01 está abierta (GP 2.8 en [[07e-Proceso-Definicion-Requisitos]]). | Intervalo, en días hábiles (negativo si se adelanta) | ≤ 0 días | > 1,17 días (σ de ACT-01) | ACT-01 es la primera actividad de la ruta crítica y no tiene holgura: cada día de retraso mueve la fecha de entrega. Un retraso dentro de una desviación estándar es la variación normal prevista por el PERT; superarla indica una desviación real. Es el mismo criterio que se usa para las actividades críticas de [[E2-03c-KPI-Implementacion]]. |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
