# Entrega 2 · Paso 1a — Selección de características de calidad de producto
 
> **Tipo de documento:** página de trabajo del equipo. La caracterización y las medidas de cada característica seleccionada se gestionan con Issues (`[CAR-XX]` y `[MED-XX]`) y se ven agrupadas en la vista **Plan de Medición** del Project.
 
---
 
## 1. Selección (ISO/IEC 25010:2011)
 
Para el plan de calidad de PetAdopt se seleccionan cuatro de las ocho características del modelo ISO/IEC 25010:2011, considerando los requisitos no funcionales definidos en la Entrega 1, las necesidades de los interesados y los riesgos asociados con el funcionamiento de una plataforma web de adopción de mascotas.
 
Se priorizan las características cuya medición permite evaluar aspectos críticos de la experiencia de adoptantes y refugios, la protección de la información y la continuidad del servicio.
 
| Característica ISO 25010:2011 | ¿Se incluye? | Justificación para PetAdopt | RNF relacionados | Issue `[CAR-XX]` |
|---|---|---|---|---|
| Adecuación funcional | No | Aunque la corrección y completitud de las funcionalidades son importantes, la Entrega 1 ya establece 40 requisitos funcionales con criterios de aceptación. Se priorizan características no funcionales que representan riesgos particularmente relevantes para los usuarios. Esta exclusión corresponde únicamente al alcance del plan de medición. | RF-01 a RF-40 | — |
| Eficiencia de desempeño | Sí | La búsqueda de mascotas debe responder en máximo 2 segundos y las páginas cargar en menos de 3 segundos, incluso en conexiones lentas. Además, la plataforma debe soportar 1.000 usuarios simultáneos. Su medición permitirá evaluar tiempos de respuesta, capacidad y uso eficiente de recursos. | RNF-01, RNF-02, RNF-03, RNF-05, RNF-17 | #109 `[CAR-01]` |
| Compatibilidad | No | PetAdopt requiere servicios externos, como notificaciones y monitoreo. Sin embargo, se priorizan las características directamente relacionadas con seguridad, rendimiento y experiencia de uso. Las integraciones seguirán sujetas a verificación, aunque no se establezcan medidas específicas de compatibilidad en este plan. | Requisitos de interfaz | — |
| Usabilidad | Sí | La plataforma debe ser intuitiva para adoptantes y administradores de refugios. Además, debe cumplir WCAG 2.1 nivel AA y alcanzar una puntuación SUS mínima de 80. Su medición permitirá evaluar la facilidad de aprendizaje, accesibilidad y manejo de la plataforma. | RNF-06, RNF-07, RNF-08 | #110 `[CAR-02]` |
| Fiabilidad | Sí | La disponibilidad del sistema debe ser como mínimo del 99 %. Adicionalmente, se requieren copias de seguridad y mecanismos de recuperación ante fallos. Estas condiciones son importantes para conservar solicitudes de adopción y garantizar la continuidad del servicio. | RNF-04, RNF-15 | #111 `[CAR-03]` |
| Seguridad | Sí | PetAdopt administra información personal de adoptantes y refugios, incluyendo formularios de idoneidad. Es necesario garantizar la confidencialidad de los datos, el control de acceso según los roles, el cifrado de información y la protección frente a vulnerabilidades. | RNF-09, RNF-10, RNF-11, RNF-12, RNF-16 | #112 `[CAR-04]` |
| Mantenibilidad | No | El código estructurado, la documentación y las pruebas son importantes para futuras modificaciones. Sin embargo, este plan prioriza características con impacto directo en el funcionamiento y la experiencia de los usuarios. La mantenibilidad continúa siendo exigible mediante el RNF-13 y podrá complementarse con indicadores del proceso de desarrollo. | RNF-13 | — |
| Portabilidad | No | Aunque PetAdopt debe funcionar en diferentes navegadores y tamaños de pantalla, la migración del software entre entornos no constituye una prioridad inicial de medición. La compatibilidad con navegadores y la adaptación a pantallas seguirán siendo verificadas según el RNF-14. | RNF-14 | — |
 
### Justificación general
 
La selección de Eficiencia de desempeño, Usabilidad, Fiabilidad y Seguridad responde a las necesidades principales del dominio de PetAdopt: facilitar la búsqueda y adopción de mascotas, proteger los datos de los participantes y garantizar un servicio accesible y confiable.
 
Las características no seleccionadas no se consideran irrelevantes ni se eliminan de los requisitos del proyecto. Su exclusión representa una priorización del plan de medición, manteniendo los compromisos establecidos en la Entrega 1.
 
Cada característica seleccionada tiene su caracterización específica del dominio en el issue `[CAR-XX]` indicado en la tabla, y sus medidas de calidad basadas en la ISO/IEC 25023:2016 (objetivo GQM, métrica operativa y umbral justificado) como sub-issues `[MED-XX]`, visibles en la vista **Plan de Medición** del Project.
 
Claude ha terminado la respuesta
