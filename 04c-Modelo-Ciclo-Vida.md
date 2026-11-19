# Paso 4.4 — Modelo de Ciclo de Vida

Esta página define formalmente el modelo de ciclo de vida de PetAdopt a partir del mapa de procesos del Paso 3 ([[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos.md`). Explica el orden y la relación entre los procesos seleccionados y justifica por qué el modelo se ajusta al dominio y al alcance declarados en [[04b-Declaracion-Alcance]]. Corresponde a la tarea de 6.3.1 de definir un modelo de ciclo de vida compuesto por etapas, y a la práctica CMMI PP SP 1.3, *Definir el ciclo de vida del proyecto*.

## 1. Modelo seleccionado

**Ciclo de vida incremental con una base técnica común.**

La plataforma se construye en tres incrementos. Cada uno agrega un grupo de módulos a la versión anterior y termina en una versión desplegada, validada con usuarios y aceptada por el cliente. Dentro de cada incremento, los procesos técnicos se ejecutan en secuencia, como una cascada corta. Así describe el modelo el material de la sesión 4: una repetición del ciclo en cascada aplicada a cada grupo de funcionalidades, que entrega al cliente una versión con funcionalidad nueva al final de cada ciclo.

Se agregan dos etapas fuera de los incrementos:

- **Base del proyecto (EDT 1.2):** antes del primer incremento se establecen la línea base completa de requisitos y la arquitectura. Todos los incrementos la reutilizan.
- **Cierre y lanzamiento (EDT 1.6):** después del tercer incremento se prueba la plataforma completa, se despliega la versión final y se firma el acta de aceptación final.

| Etapa | Contenido | Resultado |
| :-- | :-- | :-- |
| Base del proyecto | Necesidades, línea base de requisitos (40 RF, 17 RNF) y arquitectura | Línea base de requisitos y arquitectura |
| Incremento 1 — Publicación y búsqueda | MOD-01 Cuentas y acceso, MOD-03 Gestión de refugios, MOD-04 Gestión de mascotas, MOD-05 Búsqueda y filtrado | Versión 1 |
| Incremento 2 — Proceso de adopción | MOD-02 Perfil del adoptante, MOD-06 Notificaciones, MOD-07 Comunicación, MOD-08 Solicitudes de adopción y seguimiento | Versión 2 = V1 + cuatro módulos |
| Incremento 3 — Comunidad y administración | MOD-09 Calificaciones y reseñas, MOD-10 Administración de la plataforma | Versión 3 = V2 + dos módulos |
| Cierre y lanzamiento | Pruebas finales del sistema, despliegue final, validación final | PetAdopt operativa y aceptada |

El MOD-00 Transversal (seguridad, accesibilidad y bitácora) se construye en la base técnica y se amplía en cada incremento, a medida que los módulos nuevos lo usan. La duración de cada etapa se fija en el cronograma del Paso 6, dentro del plazo de seis meses.

## 2. Diagrama del modelo

![Modelo de ciclo de vida incremental de PetAdopt](https://github.com/user-attachments/assets/72bbb4ca-c7eb-4615-9023-abdbec4e850e)

## 3. Orden y relación entre los procesos seleccionados

El modelo organiza en el tiempo los 19 procesos del mapa del Paso 3. Los procesos se relacionan de cuatro formas distintas.

### 3.1 Procesos estratégicos y de apoyo: acompañan todo el ciclo

Los procesos estratégicos y de apoyo no forman parte de la secuencia de ningún incremento. Se ejecutan de forma continua y gobiernan a los procesos clave:

- **6.1.2 Suministro** abre el ciclo con el contrato y cierra cada incremento con un acta de aceptación.
- **6.2.1 Gestión del modelo de ciclo de vida** mantiene este modelo y lo revisa al cierre de cada incremento.
- **6.3.1 Planificación del proyecto** detalla el plan de cada incremento antes de iniciarlo.
- **6.2.5 Gestión de la calidad** fija los objetivos de calidad que comprueban la verificación y la validación.
- **6.3.2 Evaluación y control** es el punto de control entre incrementos (sección 5).
- **6.3.4 Gestión de riesgos** reevalúa los riesgos en cada punto de control.
- **6.3.5 Gestión de la configuración** congela una línea base al cerrar cada incremento: requisitos en los Issues, documentación en la wiki y código con una etiqueta de Git.
- **6.2.2 Gestión de la infraestructura**, **6.3.7 Medición** y **6.3.8 Aseguramiento de la calidad** proveen entornos, mediciones y revisiones independientes en cada incremento.

### 3.2 Base del proyecto: los procesos de definición se ejecutan primero en extenso

Antes del primer incremento, **6.4.2 Necesidades**, **6.4.3 Requisitos** y **6.4.4 Arquitectura** se ejecutan una vez para todo el sistema, en ese orden:

- Las necesidades de los interesados (Paso 2) dan origen a los requisitos.
- Los requisitos, en especial los RNF de capacidad (RNF-03), escalabilidad (RNF-05), disponibilidad (RNF-04) y seguridad, condicionan la arquitectura.

Este orden es una decisión deliberada. En un modelo incremental, la arquitectura se suele degradar porque cada incremento la ajusta solo a sus módulos. Para 1.000 usuarios simultáneos y búsquedas en menos de 2 segundos, corregir la arquitectura en el tercer incremento costaría mucho más que definirla al inicio.

### 3.3 Dentro de cada incremento: secuencia de los procesos clave

En cada incremento, los nueve procesos clave se ejecutan en este orden. Cada proceso usa como entrada la salida del anterior:

1. **6.4.2 Necesidades:** se confirman con el cliente las necesidades que cubre el incremento y se incorpora la retroalimentación de la validación anterior.
2. **6.4.3 Requisitos:** se toman de la línea base los RF y RNF de los módulos del incremento y se ajustan si la retroalimentación lo exige. Cualquier cambio queda registrado en los Issues.
3. **6.4.4 Revisión de la arquitectura:** se comprueba que los módulos nuevos encajan en la arquitectura base. Solo se modifica si un requisito del incremento lo exige, y la decisión se registra.
4. **6.4.5 Diseño:** se diseñan el modelo de datos, las vistas y las pantallas de los módulos del incremento.
5. **6.4.7 Implementación:** se construyen los módulos con sus pruebas unitarias.
6. **6.4.8 Integración:** los módulos nuevos se unen a la versión anterior y a los servicios externos INT-01 a INT-04.
7. **6.4.9 Verificación:** se prueban los RF frente a sus criterios de aceptación y los RNF frente a sus umbrales. Las pruebas de regresión confirman que la versión anterior sigue funcionando.
8. **6.4.10 Transición:** el incremento verificado se despliega en producción.
9. **6.4.11 Validación:** usuarios reales (adoptantes y refugios) ejecutan tareas, se mide el SUS y el cliente firma el acta de aceptación del incremento.

La validación va después de la transición porque necesita la versión en producción, usada por usuarios reales. Esto sigue el orden de la ISO/IEC/IEEE 12207 y el mapa del Paso 3.

### 3.4 Entre incrementos: retroalimentación y acumulación

Los incrementos se relacionan de dos formas, que el diagrama distingue:

- **Retroalimentación (línea punteada):** las solicitudes de mejora de 6.4.11 pasan por el punto de control de 6.3.2 y se convierten en entrada de 6.4.2 del siguiente incremento. Los defectos encontrados en un incremento ya entregado se corrigen en el siguiente, dentro de 6.4.7 y 6.4.9, porque el mantenimiento posterior a la entrega está fuera del alcance.
- **Acumulación (línea continua inferior):** cada versión contiene a la anterior. La versión 3 es la plataforma completa, que el cierre somete a las pruebas finales de sistema antes del despliegue y la validación finales.

## 4. Composición y orden de los incrementos

Los módulos se asignaron a los incrementos según sus dependencias funcionales y según el valor que cada incremento entrega al cliente.

| Incremento | Por qué va en este orden | Dependencias que respeta |
| :-- | :-- | :-- |
| 1 — Publicación y búsqueda | Entrega el núcleo del enunciado: refugios verificados que publican mascotas y adoptantes que las buscan y filtran. Con la versión 1 en producción, los refugios empiezan a cargar sus mascotas. Así, el incremento 2 parte de un catálogo real, y la plataforma empieza antes a contribuir a la meta de 500 adopciones (N-2). | Las cuentas (MOD-01) son requisito de todo lo demás. Solo un refugio verificado (RF-10) puede publicar mascotas (MOD-04). La búsqueda (MOD-05) solo muestra mascotas publicadas por refugios verificados. |
| 2 — Proceso de adopción | Formaliza el vínculo entre adoptante y refugio: preferencias, notificaciones, mensajes, solicitudes con formulario de idoneidad y seguimiento post-adopción. | Las notificaciones de nuevas mascotas (RF-22) requieren preferencias (MOD-02) y mascotas publicadas (MOD-04). Las solicitudes (MOD-08) requieren cuentas, refugios y mascotas del incremento 1. |
| 3 — Comunidad y administración | Agrega las funciones que dependen de la actividad generada en los incrementos anteriores. Es el más liviano porque comparte el último tramo del plazo con el cierre. | Solo reseña quien tuvo una interacción verificable (MOD-09), que proviene de MOD-07 y MOD-08. La moderación de reportes (RF-38) atiende los reportes de mensajes de MOD-07 (RF-28). Los indicadores (RF-39) requieren adopciones registradas (MOD-08). |

**Tratamiento de los catálogos.** La gestión de catálogos (RF-40, MOD-10) queda en el incremento 3, pero el incremento 1 ya necesita los catálogos de especies, razas y tamaños para publicar y buscar mascotas. Por eso el equipo carga esos catálogos como datos iniciales en el incremento 1. El incremento 3 agrega solo la pantalla que permite al administrador modificarlos.

**Orden en caso de retraso.** El incremento 3 contiene los módulos de menor prioridad para la necesidad central del negocio. Si en un punto de control se detecta un retraso que compromete el plazo, el alcance de este incremento se renegocia con el cliente en lugar de recortar las pruebas finales.

## 5. Criterios de paso entre incrementos

En cada punto de control, el proceso 6.3.2 decide si el proyecto pasa al siguiente incremento. El equipo propone estos criterios, que se consolidarán en el contrato:

1. Todos los RF del incremento cumplen sus criterios de aceptación en el informe de verificación.
2. No quedan defectos abiertos de severidad crítica o alta.
3. Los RNF que se pueden medir en el incremento cumplen su umbral. Si alguno no se cumple, queda registrada una acción correctiva con responsable y fecha.
4. La validación con usuarios quedó registrada, con el puntaje SUS y la tasa de tareas completadas.
5. El cliente firmó el acta de aceptación del incremento.
6. Los riesgos fueron reevaluados y la línea base del incremento quedó congelada en la gestión de la configuración.

Si un criterio no se cumple, el proyecto no avanza hasta corregirlo, o el cliente acepta formalmente la desviación y la decisión queda registrada en los Issues.

## 6. Justificación

### 6.1 Por qué el modelo incremental se ajusta a PetAdopt

1. **Los requisitos son conocidos y están estables.** El material de la sesión 4 distingue el modelo incremental del evolutivo: el incremental parte de un problema conocido y lo divide, mientras que el evolutivo gestiona la incertidumbre. PetAdopt tiene una línea base de 40 RF y 17 RNF con criterios de aceptación (Paso 2), y el enunciado fija los umbrales de calidad. No hay incertidumbre que justifique un modelo evolutivo.
2. **El sistema se divide de forma natural en módulos.** El Paso 2 organizó los requisitos en once módulos con dependencias claras entre ellos. El modelo incremental construye precisamente por módulos y aumenta las capacidades del software de forma gradual.
3. **Entregas tempranas con valor para el negocio.** Según el material de clase, este modelo es más útil cuando el cliente necesita entregas rápidas, aunque sean parciales. Para PetAdopt, poner en producción la publicación y la búsqueda en el primer incremento permite que los refugios carguen mascotas mientras se construye el resto.
4. **Menor riesgo en un plazo fijo de seis meses.** Construir un sistema pequeño es menos riesgoso que construir uno grande, y un error grave afecta solo al último incremento. Cada punto de control permite detectar retrasos a tiempo y decidir sobre el alcance del incremento 3, en lugar de descubrir el problema al final.
5. **Los requisitos de calidad se miden desde el principio.** La usabilidad (SUS ≥ 80), el rendimiento y la accesibilidad se verifican y se validan en cada incremento. Si el primer incremento no alcanza el SUS esperado, el diseño se corrige antes de construir los módulos siguientes.

### 6.2 Por qué no se eligieron otros modelos

| Modelo | Característica según el material de clase | Por qué no se eligió |
| :-- | :-- | :-- |
| Cascada | Requiere todos los requisitos al inicio; los resultados solo se ven al final y los errores tardíos son costosos de corregir | PetAdopt sí tiene los requisitos, pero no habría ninguna versión en uso hasta el sexto mes. Problemas de usabilidad o de carga aparecerían al final, sin tiempo para corregirlos. |
| Iterativo | Repite ciclos sobre el producto completo; el cliente evalúa cada versión y propone mejoras hasta quedar satisfecho | Está pensado para refinar un producto cuando hay riesgo de malentendidos en los requisitos. PetAdopt necesita agregar funcionalidades distintas, no refinar la misma, y un número abierto de iteraciones no encaja en un plazo fijo. |
| Evolutivo y espiral | Parten de un alto grado de incertidumbre; el espiral agrega análisis de riesgo en cada vuelta, con mayor costo y comunicación continua con el cliente | Los requisitos están definidos y la tecnología (Django y SQL) es conocida. El costo de cada vuelta no se justifica en un proyecto de seis meses. Los riesgos se gestionan con el proceso 6.3.4 (Paso 5). |
| Por prototipos | Útil cuando no se conocen las especificaciones o la tecnología | No es el caso del proyecto. Sí se usan prototipos de pantallas como técnica dentro de 6.4.5 Diseño, para revisar la accesibilidad y la usabilidad antes de implementar. |

### 6.3 Debilidades del modelo y cómo se controlan

| Debilidad | Control en el proyecto |
| :-- | :-- |
| Cada incremento puede degradar la arquitectura | Arquitectura definida en la base del proyecto y revisada en cada incremento (6.4.4); los cambios quedan registrados |
| Los módulos nuevos pueden romper los ya entregados | Pruebas de regresión en cada verificación (6.4.9) y líneas base por incremento (6.3.5) |
| Dependencias entre incrementos que retrasan el siguiente | Orden de los incrementos según dependencias (sección 4) y punto de control 6.3.2 antes de cada inicio |
| Requisitos que cambian entre incrementos | Cambios incorporados solo en 6.4.2 y 6.4.3 del incremento siguiente y registrados en los Issues |
