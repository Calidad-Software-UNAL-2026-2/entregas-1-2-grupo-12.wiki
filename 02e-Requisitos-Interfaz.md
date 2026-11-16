# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

El enunciado de PetAdopt no menciona sistemas externos: todas las interfaces de esta página se infieren de las funcionalidades descritas y de las ambigüedades registradas en [[01-Extension-Modelo-Verbal]]. Siguiendo la práctica **CMMI RD SP 2.3 Identificar Requerimientos de Interfaz**, con la profundidad acotada definida en [[02a-Tailoring-Normativo-Requisitos]], aquí se identifica cada interacción, qué datos se intercambian y por qué existe, sin especificar todavía el protocolo en detalle. La elección del proveedor concreto de cada servicio se hará durante el diseño.

PetAdopt no incluye pasarela de pagos: el enunciado no contempla cobros, y la plataforma no debe intermediar dinero en las adopciones.

| ID | Sistema/Servicio externo | Tipo de interacción | Datos que se intercambian | Justificación/Origen | Requisitos relacionados |
|---|---|---|---|---|---|
| INT-01 | Servicio de correo electrónico transaccional (SMTP o API HTTP) | Salida. PetAdopt envía los correos a través de una cola asíncrona; si el proveedor falla, reintenta el envío al menos tres veces sin bloquear la operación del usuario. | Destinatario, asunto, cuerpo del mensaje y plantilla. | Inferido: el enunciado exige notificaciones sin definir el canal (A10). Además, la confirmación de cuenta y la recuperación de contraseña requieren correo. | RF-01, RF-04, RF-22 a RF-24, RF-33; RNF-04 |
| INT-02 | Servicio de geocodificación | Salida y entrada. PetAdopt envía un municipio o una dirección y recibe sus coordenadas. Las coordenadas se guardan al registrar la ubicación, para que cada búsqueda no dependa del servicio externo. | Municipio o dirección; latitud y longitud. | Inferido: la búsqueda de refugios "en su área" requiere calcular distancias (A1). Guardar las coordenadas protege el tiempo de respuesta de la búsqueda. | RF-06, RF-09, RF-20; RNF-02 |
| INT-03 | Almacenamiento de objetos para imágenes | Salida y entrada. PetAdopt almacena las fotografías fuera de la base de datos relacional y las sirve en versiones redimensionadas. | Archivos de imagen y sus direcciones (URL). | Inferido: las fichas de mascota y los reportes de seguimiento dependen de fotografías, y servirlas optimizadas es necesario para cargar en menos de 3 segundos en conexiones lentas. | RF-13, RF-16, RF-33; RNF-01, RNF-17 |
| INT-04 | Servicio de monitoreo de disponibilidad | Entrada. Un servicio externo consulta cada minuto el estado de la plataforma y guarda el historial. | Código de respuesta HTTP, tiempo de respuesta y marca de tiempo. | Inferido: sin una medición independiente no es posible demostrar ante el cliente la disponibilidad del 99 % exigida en el enunciado. | RNF-04 |
