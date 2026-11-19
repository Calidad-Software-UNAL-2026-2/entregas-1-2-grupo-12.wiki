# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

Esta página declara qué busca lograr el proyecto PetAdopt, bajo qué restricciones se ejecuta, qué entra y qué no entra en su alcance, cuáles son sus entregables y cómo se desglosa el trabajo en la EDT. Toma como insumo la línea base de requisitos del Paso 2 y el mapa de procesos del Paso 3. Los criterios de aceptación quedan cubiertos por los requisitos no funcionales y las necesidades del negocio ([[02c-Necesidades-Negocio]]); las exclusiones, por la sección 4. El modelo de ciclo de vida que organiza la EDT se justifica en [[04c-Modelo-Ciclo-Vida]].

## 1. Objetivos del proyecto

| ID | Objetivo | Origen | Necesidad que atiende |
| :-- | :-- | :-- | :-- |
| OBJ-1 | Entregar en seis meses una plataforma web operativa que conecte a las personas interesadas en adoptar con refugios y centros de adopción. | Enunciado, §3 (objetivo general) | N-1 |
| OBJ-2 | Desarrollar un sistema de gestión de perfiles de refugios que incluya su verificación por el administrador de la plataforma. | Enunciado, §3; ambigüedad A6 | N-1, N-3 |
| OBJ-3 | Implementar un motor de búsqueda avanzado de mascotas por atributos, filtros y cercanía. | Enunciado, §3 y §4; ambigüedad A1 | N-1 |
| OBJ-4 | Crear un espacio de comunicación entre adoptantes y refugios, con notificaciones según las preferencias del adoptante. | Enunciado, §3 y §4 | N-1, N-4 |
| OBJ-5 | Formalizar el proceso de adopción, desde la solicitud con formulario de idoneidad hasta el seguimiento post-adopción. | Extensión del Paso 1 | N-2, N-3 |
| OBJ-6 | Dejar la plataforma preparada para medir la meta de 500 adopciones en el primer año, mediante el registro de adopciones concretadas y un panel de indicadores. | Enunciado, §3; ambigüedad A3 | N-2 |
| OBJ-7 | Cumplir los requisitos de calidad (RNF-01 a RNF-17) y demostrarlo con pruebas antes de la aceptación final. | Enunciado, §5 y §6 | N-5, N-6 |

La meta de 500 adopciones y la comunidad activa son resultados del negocio que se producen durante la operación de la plataforma, después de terminado el proyecto. Por eso el objetivo del proyecto (OBJ-6) es entregar los medios para medirlas, no alcanzarlas.

## 2. Restricciones del proyecto

| Tipo | Restricción | Origen |
| :-- | :-- | :-- |
| Gestión | El proyecto dura seis meses e incluye desarrollo, pruebas y lanzamiento. | Enunciado, §3 |
| Gestión | El presupuesto se fija en el Paso 6 a partir de la estimación de esfuerzos; el alcance de esta página es la base para calcularlo. | Rúbrica, Paso 6 |
| Gestión | La planificación sigue la ISO/IEC/IEEE 12207:2017, el CMMI y la ISO/IEC/IEEE 16326:2009, y se documenta en GitHub (wiki, Issues, Projects y Actions). | Lineamientos de la asignatura |
| Tecnológica | El frontend se construye con HTML, CSS y JavaScript; el backend, con Python y Django; los datos se almacenan en una base de datos SQL. | Enunciado, §3 |
| Tecnológica | La solución es una aplicación web adaptable a dispositivos móviles, accesible desde navegadores actuales (RNF-14). | Enunciado, §3; decisión del equipo |
| Tecnológica | La plataforma depende de servicios externos de correo, geocodificación, almacenamiento de imágenes y monitoreo (INT-01 a INT-04). | [[02e-Requisitos-Interfaz]] |
| Calidad | Los umbrales del enunciado no son negociables: carga inferior a 3 s, búsqueda inferior a 2 s, disponibilidad del 99 %, WCAG 2.1, SUS mínimo de 80 y 1.000 usuarios simultáneos. | Enunciado, §5 y §6 |
| Legal | El tratamiento de datos personales se rige por la Ley 1581 de 2012. | Supuesto del equipo, a confirmar con el cliente |

## 3. Qué entra en el alcance

- Los once módulos funcionales definidos en el Paso 2, con sus 40 requisitos funcionales: MOD-00 Transversal, MOD-01 Cuentas y acceso, MOD-02 Perfil del adoptante, MOD-03 Gestión de refugios, MOD-04 Gestión de mascotas, MOD-05 Búsqueda y filtrado, MOD-06 Notificaciones, MOD-07 Comunicación, MOD-08 Solicitudes de adopción y seguimiento, MOD-09 Calificaciones y reseñas y MOD-10 Administración de la plataforma.
- El cumplimiento de los 17 requisitos no funcionales y la integración con los cuatro servicios externos (INT-01 a INT-04).
- La construcción por incrementos: tres incrementos, cada uno diseñado, implementado, verificado, desplegado y validado con usuarios.
- La arquitectura de la plataforma y los entornos de desarrollo, pruebas y producción.
- Las pruebas finales del sistema: carga con 1.000 usuarios simultáneos, vulnerabilidades, auditoría de accesibilidad y medición del SUS.
- El despliegue final en producción, la documentación técnica y los manuales de usuario para adoptantes, refugios y administradores.
- Los artefactos de gestión: contrato, PMP, registro de riesgos, plan de calidad, gestión de la configuración e informes de seguimiento.

## 4. Qué NO entra en el alcance

- **Operación y mantenimiento posteriores a la entrega** (procesos 6.4.12 y 6.4.13 de la ISO/IEC/IEEE 12207). Tras la aceptación final, la plataforma pasa al cliente, que asume su operación, el hospedaje y la corrección de defectos posteriores. Durante el proyecto, los defectos de un incremento se corrigen en el siguiente.
- **Aplicaciones móviles nativas** (Android o iOS). Los dispositivos móviles se atienden con el diseño adaptable de la aplicación web.
- **Pagos, cobros o donaciones.** La plataforma no incluye pasarela de pagos ni intermedia dinero en las adopciones.
- **Logística física de la adopción**: entrega o transporte de la mascota y visitas domiciliarias. La plataforma registra la adopción, pero la entrega se hace fuera de ella.
- **Historia clínica veterinaria.** La ficha de la mascota solo informa datos generales como la vacunación y la esterilización.
- **Canales de notificación distintos del correo electrónico y de las notificaciones dentro de la plataforma**, como SMS, WhatsApp o notificaciones push nativas (ambigüedad A10).
- **Campañas de promoción o mercadeo** para atraer usuarios o alcanzar la meta de 500 adopciones.
- **Migración de datos** desde sistemas o registros que los refugios usen actualmente. Cada refugio registra sus mascotas en la plataforma.

## 5. Entregables

| Entregable | Descripción | Elemento de la EDT |
| :-- | :-- | :-- |
| Contrato | Acuerdo de suministro que fija el alcance, el plazo y los criterios de aceptación. | 1.1.1 |
| Plan de gestión del proyecto (PMP) | Alcance, EDT, ciclo de vida, estimación, cronograma, presupuesto, riesgos y aplicación normativa. | 1.1.2 a 1.1.4 |
| Especificación de requisitos | Línea base de necesidades, requisitos funcionales, no funcionales y de interfaz. | 1.2.1 |
| Documento de arquitectura | Arquitectura de la plataforma y de su integración con los servicios externos. | 1.2.2 |
| Incremento 1 — Publicación y búsqueda | Cuentas, refugios verificados, publicación de mascotas y búsqueda, desplegados y aceptados. | 1.3 |
| Incremento 2 — Proceso de adopción | Perfil y preferencias del adoptante, notificaciones, comunicación, solicitudes y seguimiento post-adopción. | 1.4 |
| Incremento 3 — Comunidad y administración | Calificaciones y reseñas, moderación, indicadores y catálogos de la plataforma. | 1.5 |
| Informes de verificación | Resultados de las pruebas de cada incremento frente a sus requisitos. | 1.3.5, 1.4.5, 1.5.3 |
| Informe de pruebas finales | Resultados de carga, seguridad, accesibilidad y SUS de la plataforma completa. | 1.6.1 |
| Plataforma en producción | Versión final desplegada y operativa. | 1.6.2 |
| Documentación técnica y manuales | Documentación del código y de la arquitectura, y manuales por tipo de usuario. | 1.6.3 |
| Actas de aceptación | Una por incremento y una final, que cierra el contrato. | 1.3.6, 1.4.6, 1.5.4, 1.6.4 |

## 6. Estructura de Desglose del Trabajo (EDT)

La EDT está orientada a entregables y sigue el modelo de ciclo de vida incremental. El segundo nivel contiene los seis entregables principales: la gestión del proyecto, la base técnica, los tres incrementos y el cierre. El tercer nivel contiene los paquetes de trabajo. Dentro de cada incremento, cada módulo es un paquete de trabajo que incluye su diseño, implementación y pruebas unitarias. Cada incremento cierra con un informe de verificación y con su despliegue y acta de aceptación, que corresponden a los procesos de verificación, transición y validación del mapa de procesos ([[03a-Mapa-Procesos-Caracterizacion]]).

![EDT del proyecto PetAdopt](https://github.com/user-attachments/assets/e555b452-5b1f-435b-8152-23d8aeb13eaf)

**Diccionario de la EDT (segundo nivel)**

| Código | Entregable | Contenido | Proceso ISO/IEC/IEEE 12207 principal |
| :-- | :-- | :-- | :-- |
| 1.1 | Gestión del proyecto | Contrato, PMP, riesgos, calidad, configuración y seguimiento. Se ejecuta durante todo el proyecto. | 6.1.2, 6.3.1, 6.3.2, 6.3.4, 6.3.5, 6.2.5 |
| 1.2 | Requisitos y arquitectura base | Línea base de requisitos, arquitectura, entornos y componentes transversales del MOD-00 (seguridad, accesibilidad y bitácora) que todos los incrementos reutilizan. | 6.4.2, 6.4.3, 6.4.4, 6.2.2 |
| 1.3 | Incremento 1 — Publicación y búsqueda | MOD-01, MOD-03, MOD-04 y MOD-05 (18 RF). Los refugios verificados publican mascotas y cualquier visitante puede buscarlas. | 6.4.5 a 6.4.11 |
| 1.4 | Incremento 2 — Proceso de adopción | MOD-02, MOD-06, MOD-07 y MOD-08 (15 RF). El adoptante define preferencias, recibe notificaciones, se comunica con el refugio y solicita la adopción. | 6.4.2 a 6.4.11 |
| 1.5 | Incremento 3 — Comunidad y administración | MOD-09 y MOD-10 (7 RF). Reseñas de adoptantes con interacción verificable, moderación, indicadores y catálogos. | 6.4.2 a 6.4.11 |
| 1.6 | Cierre y lanzamiento | Pruebas finales del sistema completo, despliegue final, documentación y acta final. | 6.4.9, 6.4.10, 6.4.11, 6.1.2 |

Los elementos del segundo nivel 1.3 a 1.6 serán los hitos del cronograma, y los paquetes de trabajo darán origen a sus actividades en el Paso 6.
