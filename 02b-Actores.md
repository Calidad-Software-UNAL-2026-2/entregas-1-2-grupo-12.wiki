# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

Se consideran **actores** los roles humanos y los sistemas que interactúan directamente con PetAdopt. Los interesados que no usan el sistema, como el cliente que contrata el proyecto o la comunidad general, se tratan en [[02d-Necesidades-Interesados]]. Los códigos A1 a A10 remiten a las ambigüedades registradas en [[01-Extension-Modelo-Verbal]].

| ID | Actor/Rol | Tipo | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|---|---|
| ROL-01 | Visitante | Humano | Persona no registrada. Puede explorar mascotas y perfiles de refugios, pero debe registrarse para contactar a un refugio, solicitar una adopción o publicar una reseña. Permitir la exploración sin registro reduce la fricción del primer contacto con la plataforma. | Inferido (decisión del equipo) |
| ROL-02 | Adoptante | Humano | Persona registrada interesada en adoptar. Gestiona su perfil y sus preferencias, busca y filtra mascotas, recibe notificaciones, se comunica con los refugios, envía solicitudes de adopción, reporta el seguimiento post-adopción y califica a los refugios. | Mencionado explícitamente ("usuarios … personas interesadas en adoptar"); las funciones de solicitud y seguimiento provienen de la extensión del Paso 1 |
| ROL-03 | Administrador de refugio | Humano | Representante de un refugio o centro de adopción. Gestiona el perfil del refugio, publica y actualiza la información y el estado de las mascotas, responde consultas, gestiona las solicitudes de adopción, registra las adopciones concretadas y responde las reseñas. | Mencionado explícitamente ("administradores de refugios") |
| ROL-04 | Colaborador de refugio (voluntario) | Humano | Persona vinculada a un refugio por su administrador. Puede publicar y actualizar mascotas, pero no accede a las solicitudes de adopción ni modifica el perfil institucional del refugio. | Inferido: el enunciado menciona a los voluntarios como actores sociales, pero no les asigna funciones (A5) |
| ROL-05 | Administrador de la plataforma | Humano | Personal del operador de PetAdopt. Verifica la legitimidad de los refugios, modera reseñas y reportes, gestiona usuarios y catálogos, y consulta los indicadores de la plataforma, como el avance hacia la meta de adopciones. | Inferido: necesario para verificar refugios (A6), moderar reseñas (A4) y medir la meta de 500 adopciones (A3) |
| ROL-06 | Servicio de correo electrónico | Sistema externo | Envía los correos de confirmación de cuenta, recuperación de contraseña y notificaciones. | Inferido: el enunciado exige notificaciones, pero no define el canal (A10) |
| ROL-07 | Servicio de geocodificación | Sistema externo | Convierte el municipio o la dirección de adoptantes y refugios en coordenadas, para calcular la cercanía entre ellos. | Inferido: necesario para buscar refugios "en su área" (A1) |
| ROL-08 | Planificador de tareas | Sistema (componente interno) | Proceso programado que ejecuta tareas periódicas sin intervención de un usuario, como el envío de resúmenes de notificaciones y las solicitudes de reportes post-adopción al primer, tercer y sexto mes. | Inferido: necesario para la extensión del Paso 1 |

> **Nota.** Las mascotas no se incluyen como actores porque no interactúan con el sistema: son la entidad principal de información de la plataforma. Su papel como beneficiarias del proyecto se recoge en [[02d-Necesidades-Interesados]].
