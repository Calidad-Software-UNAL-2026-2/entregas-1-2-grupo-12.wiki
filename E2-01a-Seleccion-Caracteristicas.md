# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | | | |
| Eficiencia de desempeño | | | |
| Compatibilidad | | | |
| Usabilidad | | | |
| Fiabilidad | | | |
| Seguridad | | | |
| Mantenibilidad | | | |
| Portabilidad | | | |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.



## Selección de características de calidad del producto

Para el plan de calidad de PetAdopt se seleccionan cuatro de las ocho características del modelo ISO/IEC 25010:2011, considerando los requisitos no funcionales definidos en la Entrega 1, las necesidades de los interesados y los riesgos asociados con el funcionamiento de una plataforma web de adopción de mascotas.

Se priorizan las características cuya medición permite evaluar aspectos críticos de la experiencia de adoptantes y refugios, la protección de la información y la continuidad del servicio.

| Característica ISO 25010:2011 | ¿Se incluye? | Justificación para PetAdopt | RNF relacionados |
|---|---|---|---|
| Adecuación funcional | No | Aunque la corrección y completitud de las funcionalidades son importantes, la Entrega 1 ya establece 40 requisitos funcionales con criterios de aceptación. Se priorizan características no funcionales que representan riesgos particularmente relevantes para los usuarios. Esta exclusión corresponde únicamente al alcance del plan de medición. | RF-01 a RF-40 |
| Eficiencia de desempeño | Sí | La búsqueda de mascotas debe responder en máximo 2 segundos y las páginas cargar en menos de 3 segundos, incluso en conexiones lentas. Además, la plataforma debe soportar 1.000 usuarios simultáneos. Su medición permitirá evaluar tiempos de respuesta, capacidad y uso eficiente de recursos. | RNF-01, RNF-02, RNF-03, RNF-05, RNF-17 |
| Compatibilidad | No | PetAdopt requiere servicios externos, como notificaciones y monitoreo. Sin embargo, se priorizan las características directamente relacionadas con seguridad, rendimiento y experiencia de uso. Las integraciones seguirán sujetas a verificación, aunque no se establezcan medidas específicas de compatibilidad en este plan. | Requisitos de interfaz |
| Usabilidad | Sí | La plataforma debe ser intuitiva para adoptantes y administradores de refugios. Además, debe cumplir WCAG 2.1 nivel AA y alcanzar una puntuación SUS mínima de 80. Su medición permitirá evaluar la facilidad de aprendizaje, accesibilidad y manejo de la plataforma. | RNF-06, RNF-07, RNF-08 |
| Fiabilidad | Sí | La disponibilidad del sistema debe ser como mínimo del 99 %. Adicionalmente, se requieren copias de seguridad y mecanismos de recuperación ante fallos. Estas condiciones son importantes para conservar solicitudes de adopción y garantizar la continuidad del servicio. | RNF-04, RNF-15 |
| Seguridad | Sí | PetAdopt administra información personal de adoptantes y refugios, incluyendo formularios de idoneidad. Es necesario garantizar la confidencialidad de los datos, el control de acceso según los roles, el cifrado de información y la protección frente a vulnerabilidades. | RNF-09, RNF-10, RNF-11, RNF-12, RNF-16 |
| Mantenibilidad | No | El código estructurado, la documentación y las pruebas son importantes para futuras modificaciones. Sin embargo, este plan prioriza características con impacto directo en el funcionamiento y la experiencia de los usuarios. La mantenibilidad continúa siendo exigible mediante el RNF-13 y podrá complementarse con indicadores del proceso de desarrollo. | RNF-13 |
| Portabilidad | No | Aunque PetAdopt debe funcionar en diferentes navegadores y tamaños de pantalla, la migración del software entre entornos no constituye una prioridad inicial de medición. La compatibilidad con navegadores y la adaptación a pantallas seguirán siendo verificadas según el RNF-14. | RNF-14 |

### Justificación general

La selección de Eficiencia de desempeño, Usabilidad, Fiabilidad y Seguridad responde a las necesidades principales del dominio de PetAdopt: facilitar la búsqueda y adopción de mascotas, proteger los datos de los participantes y garantizar un servicio accesible y confiable.

Las características no seleccionadas no se consideran irrelevantes ni se eliminan de los requisitos del proyecto. Su exclusión representa una priorización del plan de medición, manteniendo los compromisos establecidos en la Entrega 1.

Para cada característica seleccionada se elaborará una caracterización específica del dominio y se definirán como mínimo dos medidas de calidad basadas en ISO/IEC 25023:2016, utilizando objetivos GQM, métricas operativas y umbrales justificados.

