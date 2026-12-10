# Entrega 2 · Paso 3c — KPI del proceso 6.4.7 Implementación

> Página creada a partir del molde [[E2-03a-Molde-KPI-Proceso]]. Los números `#NN` enlazan los issues de la Entrega 1.

---

## 1. Identificación del proceso

- **Proceso:** 6.4.7 Implementación (ISO/IEC/IEEE 12207:2017).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Implementacion]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]], es el origen de 6 de las 17 actividades de la **ruta crítica** (ACT-05, ACT-07, ACT-08, ACT-11, ACT-13 y ACT-17), incluida ACT-07 (MOD-04), la de mayor incertidumbre de la ruta (σ = 2,5 días). Concentra más de la mitad del esfuerzo del proyecto y no tiene holgura. También origina la estructura y la documentación del código (RNF-13) y la compatibilidad (RNF-14), y en él se materializan los controles de seguridad y privacidad (RNF-09, RNF-12, RNF-16; RSG-01 y RSG-03).

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> **Objetivo:** Analizar el proceso de Implementación con el propósito de controlarlo con respecto al cumplimiento del cronograma de las actividades críticas de desarrollo y al retrabajo que generan los criterios de calidad del código, desde el punto de vista del líder del proyecto, en el contexto del proyecto PetAdopt, una plataforma web de adopción de mascotas desarrollada en Django y SQL en tres incrementos durante seis meses.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Las actividades críticas de desarrollo avanzan dentro de la variación que prevé el PERT? | ACT-05 #89, ACT-07 #91, ACT-08 #92, ACT-11 #95, ACT-13 #97, ACT-17 #101; RSG-07 #75 |
| P2 | ¿La revisión de pares retrasa las actividades críticas? | ACT-05 #89, ACT-07 #91, ACT-08 #92, ACT-11 #95, ACT-13 #97, ACT-17 #101; RNF-13 #65 |
| P3 | ¿Cuánto retrabajo genera entregar código que no cumple los criterios de calidad acordados? | RNF-13 #65 |
| P4 | ¿Los controles de seguridad y privacidad quedan bien construidos desde la implementación? | RNF-09 #61, RNF-12 #64, RNF-16 #45; RSG-01 #69, RSG-03 #71 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Retraso proyectado de la actividad crítica en curso | P1 | **X = F_proy − F_PERT**, en días hábiles, para cada actividad crítica de desarrollo abierta. *F_PERT* = fecha de fin esperada en el cronograma ([[06b-Presupuesto-Curva-S]]). *F_proy* = fecha de fin que estima el responsable de la actividad según las horas consumidas y el trabajo pendiente. **Fuente:** issue de la actividad (`[ACT-XX]`), horas registradas y acta de la reunión semanal. **Recolección:** el responsable de cada actividad crítica, cada viernes en la reunión semanal ([[08a-PMP]]). | Intervalo, en días hábiles (negativo si se adelanta) | ≤ 0 días | > σ de la actividad: 0,67 días en ACT-05 y ACT-08; 1,17 en ACT-11 y ACT-17; 1,67 en ACT-13; 2,5 en ACT-07 | Un retraso dentro de una desviación estándar es la variación normal que el PERT ya prevé. Superarla indica una desviación real, y como la actividad no tiene holgura, el retraso pasa completo al fin del proyecto. El umbral es distinto por actividad porque la incertidumbre también lo es: ACT-07 (MOD-04, formulario con varias fotos y estados de la mascota) tolera más que ACT-05. |
| KPI-2. Tiempo de espera por revisión en actividades críticas | P2 | **X = mediana**, en horas hábiles, del tiempo entre la solicitud de revisión de un *pull request* vinculado a una actividad crítica y la primera revisión registrada (aprobación o solicitud de cambios). Se calcula sobre los *pull requests* de la semana. **Fuente:** marcas de tiempo de los eventos de cada *pull request* en GitHub. **Recolección:** el líder técnico, cada viernes, para la reunión semanal. | Razón, en horas hábiles | ≤ 8 h (un día hábil) | > 12 h | La meta es el compromiso de revisar en menos de un día hábil, acordado en la estrategia de implementación (VER SP 2.1 en [[07d-Proceso-Implementacion]]). En una actividad sin holgura, un *pull request* que espera bloquea el trabajo siguiente. Doce horas hábiles equivalen a un día y medio, más que la σ de ACT-05 y ACT-08 (0,67 días): una espera así ya consume toda la variación normal de esas actividades. |
| KPI-3. Tasa de rechazo por criterios de calidad del código | P3 | **X = A / B × 100.** *A* = número de *pull requests* cuya primera ejecución de la integración continua falla por alguno de los criterios de RNF-13 (complejidad ciclomática > 10, cobertura < 70 % o funciones públicas sin documentar). *B* = número de *pull requests* abiertos en la semana. **Fuente:** resultados de la integración continua (GitHub Actions) en cada *pull request*. **Recolección:** el líder técnico, cada viernes. | Razón, de 0 a 100 % | ≤ 20 % | > 35 % | Algún rechazo es esperable y demuestra que el control funciona, como el caso de complejidad 14 en MOD-04 descrito en 07d. Una tasa alta indica que los criterios no se aplican al escribir el código sino al final, lo que genera retrabajo sobre actividades sin holgura. Los valores son una propuesta del equipo y se recalibran con los datos del incremento 1. |
| KPI-4. Defectos de seguridad y privacidad escapados a la verificación | P4 | **X = número de defectos** registrados en la verificación de un incremento (ACT-09 #93, ACT-15 #99 y ACT-19 #103) cuyo proceso de origen es la implementación y que afectan RNF-09, RNF-12 o RNF-16, o la autorización del tratamiento de datos (RSG-03). **Fuente:** issues con el label `defecto`, con el proceso de origen y el RNF afectado. **Recolección:** el analista de pruebas, al cerrar cada verificación de incremento. | Absoluta (conteo por incremento) | 0 | ≥ 1 por incremento | Las reglas de autorización y de acceso a las solicitudes se construyen con las pruebas escritas antes del código, y los módulos con datos sensibles (MOD-01 y MOD-08) tienen doble revisión ([[07d-Proceso-Implementacion]]). Si aun así escapa un defecto, esos controles fallaron. Además, el formulario de idoneidad contiene datos del hogar y la familia del adoptante (RSG-01), y su exposición incumpliría la Ley 1581 (RSG-03). |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
