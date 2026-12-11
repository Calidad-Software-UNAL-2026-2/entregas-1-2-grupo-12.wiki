<html>
<body>
<!--StartFragment--><h1><span>E2-02a — Calidad en Uso</span></h1><h2><span>1. Introducción y alcance</span></h2><p><span>La calidad en uso de </span><strong><span>PetAdopt</span></strong><span> se refiere al grado en que los usuarios logran sus objetivos con efectividad, eficiencia y satisfacción al utilizar la plataforma en condiciones concretas. A diferencia de la calidad del producto, que evalúa sus propiedades técnicas, la calidad en uso evalúa los resultados obtenidos por las personas durante su interacción con el sistema.</span></p><p><span>Para este estudio se utiliza el modelo de calidad en uso de </span><strong><span>ISO/IEC 25010:2011</span></strong><span> y las medidas de </span><strong><span>ISO/IEC 25022:2016</span></strong><span>. Se seleccionan tres características prioritarias: Efectividad, Eficiencia y Satisfacción, tomando como referencia los actores y funcionalidades definidos en la Entrega 1.</span></p><p><span>Dado que PetAdopt aún no se encuentra implementado, este apartado establece un </span><strong><span>plan de medición</span></strong><span>, sin presentar resultados experimentales. Las mediciones se realizarían durante la validación de los incrementos correspondientes y antes de la aceptación final del sistema.</span></p><h2><span>2. Escenarios de uso</span></h2><p><span>Se definen tres escenarios representativos de las actividades principales de adoptantes y refugios.</span></p>
Escenario | Actor y tarea | Contexto de uso | Resultado esperado
-- | -- | -- | --
ESC-01 — Buscar mascotas | Adoptante nuevo que busca mascotas aplicando dos filtros. | Teléfono móvil, navegador web, conexión a Internet habitual y sin capacitación previa. Se utiliza un catálogo de prueba con mascotas disponibles de refugios verificados. | Encontrar correctamente las mascotas que cumplen ambos filtros sin asistencia.
ESC-02 — Enviar una consulta | Adoptante nuevo que consulta la ficha de una mascota y envía una pregunta al refugio. | Navegador web, sesión iniciada con una cuenta de prueba y sin instrucciones sobre la interfaz. | Enviar la consulta a la mascota y refugio correctos y recibir confirmación del sistema.
ESC-03 — Publicar una mascota | Administrador de un refugio verificado que registra una mascota para adopción. | Computador de escritorio, navegador web, conexión estable, cuenta del refugio ya verificada e información y fotografía de prueba disponibles. | Publicar correctamente la ficha con sus datos obligatorios, fotografía y texto alternativo, y verla en estado «disponible».

<p><span>Los valores anteriores son </span><strong><span>criterios planificados</span></strong><span>, no resultados obtenidos. El plan se aplicará cuando existan versiones funcionales de PetAdopt que permitan realizar las tareas definidas.</span></p><h2><span>6. Procedimiento general de evaluación</span></h2><p><span>La evaluación de calidad en uso seguirá las siguientes actividades:</span></p><ol start="1"><li><p><strong><span>Preparación:</span></strong><span> configurar una versión funcional en un entorno controlado, crear cuentas de prueba de adoptantes y refugios verificados y preparar mascotas e imágenes ficticias.</span></p></li><li><p><strong><span>Selección de participantes:</span></strong><span> incorporar usuarios representativos de los perfiles definidos, incluyendo personas sin experiencia previa con PetAdopt. La evaluación SUS deberá incluir al menos ocho participantes de ambos grupos.</span></p></li><li><p><strong><span>Ejecución:</span></strong><span> presentar las tareas y objetivos de cada escenario sin explicar los pasos de la interfaz. Observar el desempeño, registrar los resultados y medir los tiempos establecidos.</span></p></li><li><p><strong><span>Recolección:</span></strong><span> registrar tareas completadas, asistencia requerida, tiempo de publicación y respuestas al cuestionario SUS, identificando el escenario y tipo de usuario.</span></p></li><li><p><strong><span>Análisis:</span></strong><span> calcular las tres medidas, comparar sus resultados con los umbrales y documentar las dificultades encontradas. Si un indicador incumple el criterio, proponer ajustes para un incremento posterior.</span></p></li></ol><h2><span>7. Relación con el plan de calidad del producto</span></h2><p><span>Este plan complementa el </span><strong><span>Paso 1 — Calidad del Producto</span></strong><span>. Las medidas allí establecidas permiten evaluar propiedades técnicas de PetAdopt, mientras que las medidas de calidad en uso verifican sus efectos sobre el cumplimiento de las tareas y la percepción de los usuarios.</span></p><p><span>Por ejemplo, cumplir el requisito de tiempo de respuesta de una búsqueda no garantiza que un adoptante sepa utilizar los filtros. De igual forma, disponer de formularios funcionales y accesibles no garantiza que un administrador de refugio pueda publicar mascotas con suficiente eficiencia.</span></p><p><span>Los hallazgos de calidad en uso permitirán identificar mejoras en las características de producto y alimentar los procesos de validación y mejora continua del proyecto.</span></p><h2><span>Referencias</span></h2><ul><li><p><span>ISO/IEC 25010:2011. </span><em><span>Systems and software quality models</span></em><span>.</span></p></li><li><p><span>ISO/IEC 25022:2016. </span><em><span>Measurement of quality in use</span></em><span>, apartados 8.2, 8.3 y 8.4.</span></p></li><li><p><span>PetAdopt, Entrega 1. Requisitos funcionales y no funcionales publicados en los Issues del repositorio.</span></p></li><li><p><span>PetAdopt, Entrega 2, Paso 1. </span><code><span>E2-01a-Seleccion-Caracteristicas</span></code><span> y CAR-01 a CAR-04.</span></p></li><li><p><span>Brooke, J. (1996). </span><em><span>SUS: A Quick and Dirty Usability Scale</span></em><span>.</span></p></li></ul><!--EndFragment-->
</body>
</html># E2-02a — Calidad en Uso

## 1. Introducción y alcance

La calidad en uso de **PetAdopt** se refiere al grado en que los usuarios logran sus objetivos con efectividad, eficiencia y satisfacción al utilizar la plataforma en condiciones concretas. A diferencia de la calidad del producto, que evalúa sus propiedades técnicas, la calidad en uso evalúa los resultados obtenidos por las personas durante su interacción con el sistema.

Para este estudio se utiliza el modelo de calidad en uso de **ISO/IEC 25010:2011** y las medidas de **ISO/IEC 25022:2016**. Se seleccionan tres características prioritarias: Efectividad, Eficiencia y Satisfacción, tomando como referencia los actores y funcionalidades definidos en la Entrega 1.

Dado que PetAdopt aún no se encuentra implementado, este apartado establece un **plan de medición**, sin presentar resultados experimentales. Las mediciones se realizarían durante la validación de los incrementos correspondientes y antes de la aceptación final del sistema.

## 2. Escenarios de uso

Se definen tres escenarios representativos de las actividades principales de adoptantes y refugios.

| Escenario | Actor y tarea | Contexto de uso | Resultado esperado |
|---|---|---|---|
| **ESC-01 — Buscar mascotas** | Adoptante nuevo que busca mascotas aplicando dos filtros. | Teléfono móvil, navegador web, conexión a Internet habitual y sin capacitación previa. Se utiliza un catálogo de prueba con mascotas disponibles de refugios verificados. | Encontrar correctamente las mascotas que cumplen ambos filtros sin asistencia. |
| **ESC-02 — Enviar una consulta** | Adoptante nuevo que consulta la ficha de una mascota y envía una pregunta al refugio. | Navegador web, sesión iniciada con una cuenta de prueba y sin instrucciones sobre la interfaz. | Enviar la consulta a la mascota y refugio correctos y recibir confirmación del sistema. |
| **ESC-03 — Publicar una mascota** | Administrador de un refugio verificado que registra una mascota para adopción. | Computador de escritorio, navegador web, conexión estable, cuenta del refugio ya verificada e información y fotografía de prueba disponibles. | Publicar correctamente la ficha con sus datos obligatorios, fotografía y texto alternativo, y verla en estado «disponible». |

**Trazabilidad con la Entrega 1:**

- **ESC-01:** RF-18 ([[#29](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/29)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/29)), RF-19 ([[#30](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/30)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/30)) y RNF-08 ([[#60](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/60)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/60)).
- **ESC-02:** RF-17 (consultar ficha), RF-25 ([[#36](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/36)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/36)) y RNF-08 ([[#60](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/60)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/60)).
- **ESC-03:** RF-13 (publicar mascota), RF-16 (gestionar fotografías) y RNF-06 ([[#58](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/58)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/58)).
- **Satisfacción transversal:** RNF-07 ([[#59](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/59)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-12/issues/59)), evaluado después de las actividades correspondientes a cada rol.

En las pruebas se usarán únicamente cuentas, imágenes e información ficticias. La preparación de cuentas y datos no se contabilizará como parte de las tareas evaluadas.

## 3. Selección de características de calidad en uso

De las cinco características definidas por ISO/IEC 25010:2011 se seleccionan tres para el plan de medición.

| Característica | ¿Se incluye? | Justificación |
|---|---|---|
| **Efectividad** | Sí | Es fundamental comprobar que los adoptantes logren buscar mascotas y contactar refugios correctamente y sin asistencia. Se relaciona directamente con RNF-08 y las funcionalidades RF-18, RF-19 y RF-25. |
| **Eficiencia** | Sí | Los refugios deben gestionar sus publicaciones sin invertir tiempo excesivo. Medir el tiempo necesario para publicar una mascota permite identificar dificultades en el flujo de registro, carga de fotografías y validación de formularios. |
| **Satisfacción** | Sí | La aceptación de la plataforma depende de la experiencia percibida por adoptantes y refugios. RNF-07 exige explícitamente una puntuación SUS promedio de al menos 80 puntos. |
| **Ausencia de riesgo** | No, en este plan | Los riesgos de privacidad, acceso indebido y tratamiento de información personal son importantes, especialmente en las solicitudes de adopción. Sin embargo, la medición priorizada se concentra en las tareas y la satisfacción. Los riesgos identificados se abordarán mediante Seguridad del producto (CAR-04), RNF-09, RNF-11, RNF-12, RNF-16 y el registro de riesgos de la Entrega 1. Esta exclusión no significa que los riesgos sean inexistentes ni que ya estén controlados. |
| **Cobertura del contexto** | No, en este plan | Inicialmente se evaluarán contextos representativos de los usuarios principales de la plataforma web. La compatibilidad con navegadores, adaptación a dispositivos y accesibilidad están previstas en los RNF-14 y RNF-06. Una evaluación formal de cobertura de contextos puede incorporarse en fases posteriores, cuando se disponga de más escenarios y resultados de uso. |

La selección permite cubrir el éxito de las tareas, el esfuerzo temporal de los usuarios y su percepción general. Las características excluidas se mantienen como necesidades relevantes del proyecto, aunque no cuentan con medidas específicas de calidad en uso en esta entrega.

## 4. Plan de medición de calidad en uso

### 4.1. Efectividad — Tareas completadas

**Objetivo GQM**

Analizar la interacción de los adoptantes nuevos con los módulos de búsqueda y comunicación de PetAdopt con el propósito de evaluar su **efectividad**, desde el punto de vista del adoptante, en el contexto de buscar una mascota con dos filtros y enviar una consulta sin capacitación previa.

**Medida de referencia**

ISO/IEC 25022:2016 — **Ef-1-G: Tasks completed (Tareas completadas)**.

**Escenarios asociados:** ESC-01 y ESC-02.

**Pregunta de medición**

¿Qué proporción de las tareas de búsqueda y envío de consultas puede completar correctamente un adoptante nuevo sin asistencia?

**Métrica y definición operativa**

`X = A / B`

Donde:

- **A:** número de ejecuciones de la tarea completadas correctamente y sin ayuda.
- **B:** número total de ejecuciones intentadas por los usuarios participantes.
- **X:** proporción de tareas completadas satisfactoriamente.

La medida se calculará **por separado para ESC-01 y ESC-02**, evitando que un buen resultado en una tarea oculte dificultades en la otra.

Una ejecución se considerará satisfactoria cuando:

- En ESC-01, el usuario aplique los dos filtros solicitados y encuentre resultados que cumplan ambos criterios.
- En ESC-02, el usuario envíe una consulta válida desde la ficha de la mascota y obtenga confirmación, sin requerir ayuda del evaluador.

Se utilizará una lista de verificación para registrar el resultado de cada ejecución. Se anotarán también los errores y solicitudes de asistencia como información complementaria.

**Fuente y momento de recolección:** observación de sesiones con adoptantes nuevos, registro de tareas y lista de verificación, durante las pruebas de usabilidad de los módulos implementados.

**Escala:** razón; proporción entre 0 y 1, expresable como porcentaje. Valores mayores representan mejor efectividad.

**Umbral y justificación**

`X ≥ 0,90` en cada una de las dos tareas.

El umbral procede del **RNF-08 (#60)**, que exige que al menos el 90 % de los usuarios nuevos completen sin ayuda tanto la búsqueda con dos filtros como el envío de una consulta.

La medición se realizará con participantes representativos que no hayan utilizado previamente la plataforma.

**Características de calidad del producto que influyen**

- **Usabilidad (CAR-02):** capacidad de aprendizaje e interfaz autoexplicativa, relacionada con MED-03.
- **Eficiencia de desempeño (CAR-01):** comportamiento temporal de las búsquedas, relacionado con MED-01.
- **Seguridad (CAR-04):** control de acceso y protección de las comunicaciones necesarias para contactar al refugio.

Una interfaz técnicamente usable y rápida favorece el éxito de las tareas, pero su cumplimiento debe confirmarse observando a los usuarios.

### 4.2. Eficiencia — Tiempo de tarea

**Objetivo GQM**

Analizar el proceso de publicación de mascotas en PetAdopt con el propósito de evaluar su **eficiencia**, desde el punto de vista del administrador de refugio, en el contexto de registrar una nueva mascota con información y fotografía disponibles mediante un computador de escritorio.

**Medida de referencia**

ISO/IEC 25022:2016 — **Ey-1-G: Task time (Tiempo de tarea)**.

**Escenario asociado:** ESC-03.

**Pregunta de medición**

¿Cuánto tiempo necesita un administrador de refugio para publicar correctamente una mascota en PetAdopt?

**Métrica y definición operativa**

`X = T`

Donde:

- **T:** tiempo transcurrido, en minutos, desde que el usuario comienza la tarea de publicación hasta que el sistema confirma que la mascota quedó registrada correctamente.

Se registrará `Tᵢ` para cada ejecución de la tarea. Como resumen del conjunto se calculará la mediana de los tiempos de las ejecuciones completadas, conservando los valores individuales.

La tarea comprenderá completar los campos obligatorios, cargar al menos una fotografía válida, registrar el texto alternativo y confirmar la publicación. No incluye preparar previamente la información ni iniciar sesión.

Los intentos fallidos o abandonados se registrarán por separado; no se considerarán tiempos exitosos.

**Fuente y momento de recolección:** observación directa, cronometraje y registros de la aplicación durante las pruebas de usabilidad del módulo de publicación, antes de la aceptación del incremento correspondiente.

**Escala:** razón, expresada en minutos. Valores menores indican mayor eficiencia temporal para la misma tarea completada correctamente.

**Umbral y justificación**

**Umbral propuesto por el equipo:** mediana del tiempo de publicación satisfactoria `≤ 6 minutos`.

El valor de seis minutos es un criterio inicial de aceptación que busca que los refugios puedan registrar mascotas sin dedicar un tiempo excesivo al proceso administrativo. Se considera el alcance de la tarea, que incluye campos obligatorios y fotografía, con la información disponible desde el inicio.

Este valor **no procede de un RNF ni está fijado por ISO/IEC 25022**. Deberá contrastarse con una prueba piloto de usuarios representativos antes de establecerlo como criterio definitivo del proyecto.

**Características de calidad del producto que influyen**

- **Usabilidad (CAR-02):** claridad de formularios y facilidad de operación.
- **Eficiencia de desempeño (CAR-01):** velocidad de respuesta y procesamiento de imágenes.
- **Fiabilidad (CAR-03):** continuidad del servicio durante la carga y publicación de datos.

Un tiempo bajo solo será favorable cuando la publicación haya sido completada correctamente.

### 4.3. Satisfacción — Satisfacción global

**Objetivo GQM**

Analizar la experiencia de uso de PetAdopt con el propósito de evaluar la **satisfacción global**, desde el punto de vista de los adoptantes y administradores de refugios, en el contexto de la ejecución de las funcionalidades correspondientes a sus roles durante sesiones de validación.

**Medida de referencia**

ISO/IEC 25022:2016 — **SUs-1-G: Overall satisfaction (Satisfacción global)**.

**Escenarios asociados:** ESC-01, ESC-02 y ESC-03, según el rol del participante.

**Pregunta de medición**

¿Cuál es el nivel de satisfacción global de los adoptantes y administradores de refugios después de utilizar las funcionalidades principales de PetAdopt?

**Métrica y definición operativa**

Se utilizará el cuestionario **System Usability Scale (SUS)** como instrumento estandarizado para operacionalizar la medición de satisfacción global.

Cada participante responderá diez afirmaciones con una escala de 1 a 5. Para calcular el resultado:

1. En los ítems impares, se resta 1 a la respuesta.
2. En los ítems pares, se resta la respuesta de 5.
3. Se suman las diez contribuciones ajustadas.
4. Se multiplica el resultado por 2,5 para obtener la puntuación SUS individual.

`SUSᵢ = 2,5 × Σ aᵢⱼ`, para `j = 1...10`.

Donde `aᵢⱼ` corresponde a la contribución ajustada de la respuesta del participante `i` al ítem `j`.

Posteriormente:

`X = (Σ SUSᵢ) / n`

Donde:

- **SUSᵢ:** puntuación individual del participante `i`.
- **n:** número de participantes que completan el cuestionario.
- **X:** puntuación SUS promedio de PetAdopt.

La medida SUs-1-G contempla la agregación de respuestas de un cuestionario de satisfacción; el procedimiento SUS especifica cómo transformar esas respuestas en una puntuación estandarizada.

**Fuente y momento de recolección:** cuestionarios SUS diligenciados al finalizar las sesiones de validación de las funcionalidades de cada rol, con al menos ocho participantes representativos, incluyendo adoptantes y administradores de refugios.

Se reportará el promedio general y, como análisis complementario, los resultados separados por tipo de usuario para identificar diferencias relevantes.

**Escala:** puntuación SUS de 0 a 100. Es una puntuación compuesta, **no un porcentaje de satisfacción**; se tratará como índice psicométrico para fines de comparación y resumen.

**Umbral y justificación**

`X ≥ 80 puntos SUS`.

El umbral se encuentra establecido en el **RNF-07 (#59)**, que exige una puntuación SUS promedio de al menos 80 puntos, medida con un mínimo de ocho usuarios representativos de adoptantes y refugios.

Este valor es un requisito previamente definido por el equipo a partir del enunciado del proyecto; no es un umbral impuesto por ISO/IEC 25022.

**Características de calidad del producto que influyen**

- **Usabilidad (CAR-02):** facilidad de aprendizaje, operabilidad y accesibilidad.
- **Eficiencia de desempeño (CAR-01):** fluidez de navegación y tiempos de respuesta.
- **Fiabilidad (CAR-03):** disponibilidad y recuperación ante fallos.
- **Seguridad (CAR-04):** protección de información personal y control de acceso.

La satisfacción depende de la experiencia completa de los usuarios. Cumplir individualmente las medidas técnicas del producto no garantiza que el SUS alcance el valor establecido.

## 5. Resumen y trazabilidad del plan de medición

| Característica | Medida ISO/IEC 25022:2016 | Escenario | Umbral de aceptación | Requisito de origen | Calidad del producto relacionada |
|---|---|---|---|---|---|
| Efectividad | Ef-1-G — Tasks completed | ESC-01 y ESC-02 | Al menos 90 % de tareas completadas sin ayuda en cada escenario | RNF-08 (#60) | CAR-02, CAR-01, CAR-04 |
| Eficiencia | Ey-1-G — Task time | ESC-03 | Mediana ≤ 6 min, umbral propuesto por el equipo | Necesidad implícita de eficiencia operativa; RF-13 y RF-16 | CAR-02, CAR-01, CAR-03 |
| Satisfacción | SUs-1-G — Overall satisfaction | ESC-01, ESC-02 y ESC-03 | Promedio SUS ≥ 80, mínimo 8 participantes | RNF-07 (#59) | CAR-01, CAR-02, CAR-03, CAR-04 |

Los valores anteriores son **criterios planificados**, no resultados obtenidos. El plan se aplicará cuando existan versiones funcionales de PetAdopt que permitan realizar las tareas definidas.

## 6. Procedimiento general de evaluación

La evaluación de calidad en uso seguirá las siguientes actividades:

1. **Preparación:** configurar una versión funcional en un entorno controlado, crear cuentas de prueba de adoptantes y refugios verificados y preparar mascotas e imágenes ficticias.
2. **Selección de participantes:** incorporar usuarios representativos de los perfiles definidos, incluyendo personas sin experiencia previa con PetAdopt. La evaluación SUS deberá incluir al menos ocho participantes de ambos grupos.
3. **Ejecución:** presentar las tareas y objetivos de cada escenario sin explicar los pasos de la interfaz. Observar el desempeño, registrar los resultados y medir los tiempos establecidos.
4. **Recolección:** registrar tareas completadas, asistencia requerida, tiempo de publicación y respuestas al cuestionario SUS, identificando el escenario y tipo de usuario.
5. **Análisis:** calcular las tres medidas, comparar sus resultados con los umbrales y documentar las dificultades encontradas. Si un indicador incumple el criterio, proponer ajustes para un incremento posterior.

## 7. Relación con el plan de calidad del producto

Este plan complementa el **Paso 1 — Calidad del Producto**. Las medidas allí establecidas permiten evaluar propiedades técnicas de PetAdopt, mientras que las medidas de calidad en uso verifican sus efectos sobre el cumplimiento de las tareas y la percepción de los usuarios.

Por ejemplo, cumplir el requisito de tiempo de respuesta de una búsqueda no garantiza que un adoptante sepa utilizar los filtros. De igual forma, disponer de formularios funcionales y accesibles no garantiza que un administrador de refugio pueda publicar mascotas con suficiente eficiencia.

Los hallazgos de calidad en uso permitirán identificar mejoras en las características de producto y alimentar los procesos de validación y mejora continua del proyecto.

## Referencias

- ISO/IEC 25010:2011. *Systems and software quality models*.
- ISO/IEC 25022:2016. *Measurement of quality in use*, apartados 8.2, 8.3 y 8.4.
- PetAdopt, Entrega 1. Requisitos funcionales y no funcionales publicados en los Issues del repositorio.
- PetAdopt, Entrega 2, Paso 1. `E2-01a-Seleccion-Caracteristicas` y CAR-01 a CAR-04.
- Brooke, J. (1996). *SUS: A Quick and Dirty Usability Scale*.