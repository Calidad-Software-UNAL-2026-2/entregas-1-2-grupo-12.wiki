# Paso 1 — Extensión del Modelo Verbal

> **Convención de lectura.** La sección 🟦 **Modelo verbal original** transcribe el enunciado entregado por el profesor, sin modificaciones. Todas las secciones siguientes, marcadas con 🟧, son **decisiones del equipo** y no forman parte del enunciado original.

## 🟦 Modelo verbal original

*Fuente: "Plataforma de Adopción de Mascotas PetAdopt", Calidad de Software, Grupo 12. Profesor Albeiro Espinosa Bedoya, Ph.D., M.Sc. Transcripción textual.*

<details>
<summary><b>Ver el enunciado completo</b></summary>

### 1. Título del Proyecto

Plataforma de Adopción de Mascotas "PetAdopt"

### 2. Contexto del Proyecto

En los últimos años, la tasa de abandono de mascotas ha aumentado significativamente, lo que ha llevado a una crisis en muchos refugios y centros de adopción. En este contexto, se observa una desconexión entre las personas que desean adoptar un animal y los refugios que tienen mascotas en busca de un hogar. La falta de una plataforma accesible y eficiente para unir a ambos actores ha generado un vacío que afecta tanto a los animales como a las personas que pueden ofrecerles un hogar.

La idea de "PetAdopt" surge como respuesta a esta problemática. En un entorno donde la tecnología se ha vuelto indispensable en la vida cotidiana, es esencial implementar una solución digital que facilite la adopción de mascotas y fomente la responsabilidad en su cuidado. Este proyecto no solo es relevante para los refugios y las personas interesadas en adoptar, sino también para las comunidades, al promover el bienestar animal y la concienciación sobre la adopción responsable. Los actores sociales involucrados incluyen refugios, centros de adopción, voluntarios, adoptantes potenciales y la comunidad en general.

### 3. Descripción del Proyecto

"PetAdopt" es una plataforma web que conecta a personas interesadas en adoptar mascotas con refugios y centros de adopción en su área. El objetivo general es facilitar el proceso de adopción, ofreciendo a los usuarios una interfaz intuitiva y amigable donde puedan buscar, filtrar y contactar refugios según sus preferencias. Los objetivos específicos incluyen el desarrollo de un sistema de gestión de perfiles para refugios, la implementación de un motor de búsqueda avanzado para mascotas, y la creación de un espacio de comunicación entre adoptantes y refugios. La duración estimada del proyecto es de seis meses, considerando las fases de desarrollo, pruebas y lanzamiento. Las tecnologías a utilizar abarcan HTML, CSS y JavaScript para el frontend, y un backend en Python con Django, así como bases de datos SQL para el almacenamiento de datos. Las metas esperadas incluyen la adopción de al menos 500 mascotas en el primer año y la creación de una comunidad activa de adopción responsable.

### 4. Requisitos Funcionales

La plataforma "PetAdopt" ofrecerá diversas funcionalidades. Los usuarios, que serán las personas interesadas en adoptar, podrán crear un perfil personal, buscar mascotas por tipo, tamaño, edad y otros filtros relevantes. Además, tendrán la opción de recibir notificaciones sobre nuevas mascotas disponibles que coincidan con sus preferencias.

Por otro lado, los administradores de refugios podrán gestionar sus perfiles, publicar información sobre las mascotas en adopción, actualizar su estado y responder a las consultas de los adoptantes. También se implementará un sistema de calificaciones y reseñas que permitirá a los adoptantes valorar la experiencia con el refugio, lo que fomentará la transparencia y confianza en el proceso de adopción.

### 5. Requisitos No Funcionales

La usabilidad es un aspecto clave para "PetAdopt". La plataforma debe ser intuitiva, permitiendo a los usuarios navegar fácilmente sin necesidad de instrucciones extensivas. El rendimiento del sistema debe garantizar tiempos de carga inferiores a 3 segundos para una experiencia óptima, incluso en conexiones lentas. En cuanto a la disponibilidad, se espera que el sistema esté operativo el 99% del tiempo, asegurando que los usuarios puedan acceder a la plataforma en cualquier momento.

La accesibilidad es igualmente importante; el diseño debe ser inclusivo para personas con discapacidades, cumpliendo con las pautas de accesibilidad WCAG 2.1. La escalabilidad también será un factor crítico, ya que se anticipa un crecimiento en la base de usuarios, por lo que la infraestructura debe poder adaptarse a un aumento en la carga sin afectar el rendimiento.

### 6. Requisitos de Calidad

Para asegurar la calidad de "PetAdopt", se establecerán métricas precisas. Los tiempos máximos de respuesta para acciones críticas, como la búsqueda de mascotas, no deben exceder los 2 segundos bajo condiciones normales de carga. En términos de seguridad, se implementarán protocolos de cifrado para proteger la información personal de los usuarios, y se realizarán pruebas regulares de vulnerabilidad.

La usabilidad se medirá utilizando el System Usability Scale (SUS), donde se espera obtener una puntuación mínima de 80, indicando una experiencia de usuario satisfactoria. La confiabilidad del sistema se evaluará mediante pruebas de carga, asegurando que pueda manejar al menos 1,000 usuarios simultáneos sin fallos. Finalmente, la mantenibilidad se considerará a través de un código estructurado y documentado que facilite futuras actualizaciones y mejoras.

Con "PetAdopt", se espera no solo facilitar la adopción de mascotas, sino también crear un impacto positivo en la sociedad, promoviendo la adopción responsable y el bienestar animal.

</details>

## 🟧 Funcionalidad adicional propuesta por el equipo

**Solicitud formal de adopción y seguimiento post-adopción.**

El adoptante que se interese por una mascota podrá enviar al refugio una solicitud de adopción, acompañada de un formulario de idoneidad en el que describe su tipo de vivienda, el espacio disponible, los otros animales del hogar, su experiencia previa con mascotas y el tiempo que puede dedicarles. El refugio revisará cada solicitud y la aprobará o la rechazará indicando el motivo, mientras el adoptante consulta en todo momento el estado de su proceso. Cuando la entrega de la mascota se concrete, el refugio registrará la adopción y la mascota pasará al estado "adoptada". A partir de esa fecha, la plataforma pedirá al adoptante reportes de bienestar al primer, tercer y sexto mes, con una fotografía y una breve descripción, que el refugio podrá revisar.

## 🟧 Requisito de calidad asociado

**Confidencialidad de la información de las solicitudes de adopción.**

El formulario de idoneidad recoge datos personales del hogar del adoptante, como su dirección, la composición familiar y las condiciones de la vivienda. Por ello, cada solicitud solo podrá ser consultada por el refugio al que fue dirigida y por el administrador de la plataforma; los voluntarios o colaboradores del refugio no tendrán acceso a ella. Todo acceso a una solicitud quedará registrado en una bitácora con el usuario, la fecha y la hora.

- **Característica (ISO/IEC 25010):** seguridad, subcaracterística confidencialidad.
- **Criterio de aceptación:** cero accesos no autorizados a solicitudes en las pruebas de seguridad, y el 100 % de las consultas a solicitudes registradas en la bitácora.

## 🟧 Justificación de la decisión

El enunciado describe la comunicación entre adoptantes y refugios, pero se detiene en el contacto: no define cómo se formaliza una adopción ni cómo la plataforma sabe que ocurrió. Esta omisión tiene tres consecuencias que la extensión resuelve:

1. **La meta del proyecto no es verificable.** El enunciado espera al menos 500 adopciones en el primer año, pero sin un registro de adopciones concretadas esa cifra no puede medirse.
2. **Las reseñas pueden no ser confiables.** Si cualquier usuario puede calificar a un refugio, nada impide reseñas falsas. Con un proceso de adopción registrado, la reseña puede restringirse a quienes tuvieron una interacción real con el refugio.
3. **La adopción responsable queda en el discurso.** El proyecto declara como propósito fomentar la responsabilidad en el cuidado de las mascotas. La evaluación de idoneidad antes de la adopción y el seguimiento posterior convierten ese propósito en funciones concretas.

El requisito de calidad se asocia a la confidencialidad porque la funcionalidad introduce el dato más sensible de toda la plataforma: la información del hogar del adoptante. El enunciado ya exige proteger la información personal, pero no distingue niveles de acceso. Sin un control específico, la funcionalidad propuesta aumentaría el riesgo de exposición de datos.

## 🟧 Ambigüedades identificadas en el modelo verbal

Además de la extensión, el equipo identificó las siguientes ambigüedades del enunciado y la forma en que se tratarán en los requisitos (Paso 2).

| # | Fragmento del enunciado | Ambigüedad | Tratamiento propuesto |
|---|---|---|---|
| A1 | "refugios … en su área" | No se define cómo se determina el área del usuario. | Búsqueda por municipio y por radio de distancia desde la ubicación del adoptante. |
| A2 | "facilitar el proceso de adopción" | No se describe el proceso formal de adopción. | Se resuelve con la funcionalidad adicional de esta página. |
| A3 | "al menos 500 mascotas adoptadas en el primer año" | La meta no es medible sin registrar las adopciones. | Registro de adopción concretada y panel de indicadores. |
| A4 | "calificaciones y reseñas" | No se indica quién puede reseñar. | Solo reseña quien tuvo una interacción verificable con el refugio. |
| A5 | "voluntarios" (contexto) | Se mencionan como actores, pero no tienen funciones. | Rol de colaborador del refugio con permisos limitados. |
| A6 | Gestión de perfiles de refugios | Nadie valida que un refugio sea legítimo; en el dominio hay perfiles que simulan ser refugios para vender animales. | Verificación de refugios por un administrador de la plataforma. |
| A7 | "incluso en conexiones lentas" | No se cuantifica qué es una conexión lenta. | Se fija un perfil de red de referencia en el requisito de rendimiento. |
| A8 | "condiciones normales de carga" | No se define la carga normal. | Se fija un supuesto, a validar con el cliente. |
| A9 | "pautas WCAG 2.1" | No se indica el nivel de conformidad. | Se propone el nivel AA. |
| A10 | "notificaciones" | No se indica el canal. | Correo electrónico y notificaciones dentro de la plataforma. |
