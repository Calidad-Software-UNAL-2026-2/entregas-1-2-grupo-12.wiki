# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

Los actores están descritos en [[02b-Actores]] y las necesidades del negocio en [[02c-Necesidades-Negocio]]. Cada necesidad tiene un identificador `NI-XX`, que los requisitos de solución (Issues) citan como origen. La última columna permite comprobar que ninguna necesidad queda sin requisitos que la satisfagan.

## Interesados que usan el sistema

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) | Requisitos que la cubren |
|---|---|---|---|---|
| NI-01 | ROL-02 Adoptante | Encontrar con rapidez mascotas compatibles con su estilo de vida y su hogar, en refugios cercanos a su ubicación. | N-1, N-2 | RF-07, RF-17 a RF-21, RNF-02 |
| NI-02 | ROL-02 Adoptante | Enterarse a tiempo de las nuevas mascotas que coinciden con sus preferencias, sin tener que revisar la plataforma constantemente. | N-2, N-4 | RF-22, RF-23 |
| NI-03 | ROL-02 Adoptante | Comunicarse con el refugio y conocer en todo momento el estado de su proceso de adopción. | N-1, N-3 | RF-24 a RF-27, RF-29, RF-31 |
| NI-04 | ROL-02 Adoptante | Confiar en que el refugio con el que trata es legítimo y en que su información personal y la de su hogar están protegidas. | N-3, N-6 | RF-10, RF-12, RF-36, RNF-09, RNF-11, RNF-16 |
| NI-05 | ROL-01 Visitante y ROL-02 Adoptante | Usar la plataforma sin instrucciones extensas, aunque tenga una discapacidad o una conexión lenta. | N-5 | RNF-01, RNF-06 a RNF-08, RNF-14, RNF-17 |
| NI-06 | ROL-03 Administrador de refugio | Dar visibilidad a sus mascotas y mantener su información actualizada con poco esfuerzo. | N-1, N-2 | RF-09, RF-13 a RF-16 |
| NI-07 | ROL-03 Administrador de refugio | Evaluar la idoneidad de quienes solicitan una adopción y conocer el bienestar de las mascotas después de entregarlas. | N-3 | RF-29, RF-30, RF-32, RF-33 |
| NI-08 | ROL-03 Administrador de refugio | Atender las consultas de forma ordenada y construir una reputación verificable ante los adoptantes. | N-3, N-4 | RF-26, RF-27, RF-34, RF-35 |
| NI-09 | ROL-04 Colaborador de refugio | Apoyar al refugio en la publicación de mascotas sin acceder a la información sensible de los adoptantes. | N-1, N-6 | RF-11, RNF-12 |
| NI-10 | ROL-05 Administrador de la plataforma | Evitar fraudes, contenido abusivo y reseñas falsas. | N-3 | RF-10, RF-28, RF-37, RF-38 |
| NI-11 | ROL-05 Administrador de la plataforma | Medir el avance hacia la meta de 500 adopciones y el uso de la plataforma. | N-2, N-4 | RF-39 |

## Interesados que no usan el sistema directamente

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) | Requisitos que la cubren |
|---|---|---|---|---|
| NI-12 | Mascotas en adopción (representadas por los refugios) | Ser adoptadas por hogares idóneos y que su bienestar pueda verificarse después de la adopción. | N-2, N-3 | RF-29, RF-30, RF-33 |
| NI-13 | Cliente (entidad que contrata el proyecto) | Recibir en seis meses una plataforma que cumpla los requisitos de calidad acordados y que pueda evolucionar. | N-5 | RNF-13, RNF-15 |
| NI-14 | Comunidad general | Conocer la oferta de adopción de su zona y contribuir a reducir el abandono animal. | N-1, N-4 | RF-12, RF-17, RF-18 |
| NI-15 | Equipo de desarrollo y mantenimiento | Trabajar sobre un código estructurado y documentado que facilite los cambios futuros. | N-5 | RNF-13 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
