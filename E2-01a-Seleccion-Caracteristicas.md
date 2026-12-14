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

### Trazabilidad de los RNF de la Entrega 1

Cada RNF de la línea base llega a un control del plan de calidad: una medida de producto, una medida de calidad en uso o un KPI de proceso. Cuando un RNF no tiene medida de producto, la tabla dice por qué y dónde se controla.

| RNF | Característica (ISO/IEC 25010:2011) | Cómo se controla en el plan de calidad |
|---|---|---|
| RNF-01 (#53) Carga < 3 s (p95) | Eficiencia de desempeño · comportamiento temporal | `[MED-11]` #123, PTb-4-G. También el KPI-2 de [[E2-03b-KPI-Definicion-Arquitectura]] |
| RNF-02 (#54) Búsqueda ≤ 2 s | Eficiencia de desempeño · comportamiento temporal | `[MED-01]` #113 |
| RNF-03 (#55) 1.000 usuarios simultáneos | Eficiencia de desempeño · capacidad | `[MED-02]` #114 |
| RNF-04 (#56) Disponibilidad del 99 % | Fiabilidad · disponibilidad | `[MED-05]` #117 |
| RNF-05 (#57) Escalabilidad | Eficiencia de desempeño · capacidad | KPI-2 de [[E2-03b-KPI-Definicion-Arquitectura]] (prueba de concepto antes de la línea base). Sin medida de producto: la ISO/IEC 25010:2011 no tiene una subcaracterística de escalabilidad, y la duplicación de instancias se prueba en la verificación |
| RNF-06 (#58) WCAG 2.1 AA | Usabilidad · accesibilidad | `[MED-04]` #116 |
| RNF-07 (#59) SUS ≥ 80 | Calidad en uso · satisfacción | SUs-1-G en [[E2-02a-Calidad-En-Uso]] |
| RNF-08 (#60) Facilidad de aprendizaje | Usabilidad · capacidad de aprendizaje | `[MED-03]` #115 y Ef-1-G en [[E2-02a-Calidad-En-Uso]] |
| RNF-09 (#61) Cifrado | Seguridad · confidencialidad | `[MED-08]` #120 |
| RNF-10 (#62) Pruebas de vulnerabilidad | Seguridad | Es una actividad de verificación (6.4.9), no una propiedad del producto: la controla el KPI-4 de [[E2-03c-KPI-Implementacion]] |
| RNF-11 (#63) Ley 1581 | Seguridad | `[MED-07]` #119 y `[MED-09]` #121 en el producto, y el KPI-4 de [[E2-03c-KPI-Implementacion]], que incluye la autorización del tratamiento de datos (RSG-03) |
| RNF-12 (#64) Control por roles | Seguridad · confidencialidad | `[MED-07]` #119 |
| RNF-13 (#65) Código estructurado y documentado | Mantenibilidad | KPI-3 de [[E2-03c-KPI-Implementacion]], en cada *pull request*. Mantenibilidad se excluye como característica medida porque RNF-13 se cumple mientras se construye el código, no en el producto terminado que recibe el cliente; por eso se controla en el proceso, donde se puede corregir a tiempo |
| RNF-14 (#66) Navegadores y móviles | Portabilidad · adaptabilidad | ESC-01 de [[E2-02a-Calidad-En-Uso]] se mide en el celular y los flujos principales se verifican en los cuatro navegadores (6.4.9). Sin medida de producto: el riesgo del dominio está en la experiencia de uso, no en migrar el software |
| RNF-15 (#67) Copias y recuperación | Fiabilidad · recuperabilidad | `[MED-06]` #118 |
| RNF-16 (#45) Confidencialidad de las solicitudes (extensión del Paso 1) | Seguridad · confidencialidad y responsabilidad | `[MED-07]` #119 (acceso) y `[MED-09]` #121 (registro), y el KPI-4 de [[E2-03c-KPI-Implementacion]] |
| RNF-17 (#68) Peso de las imágenes | Eficiencia de desempeño · utilización de recursos | Contribuye a RNF-01 y se comprueba con `[MED-11]` #123 y el KPI-2 de [[E2-03b-KPI-Definicion-Arquitectura]] |
