<html><head></head><body><h1>Entrega 2 · Paso 2a — Calidad en uso</h1>
<blockquote>
<p><strong>Tipo de documento:</strong> página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para <strong>un usuario, una tarea y un contexto</strong> determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).</p>
</blockquote>
<hr>
<h2>1. Escenarios de uso</h2>
<p>Cada escenario indica el <strong>actor</strong> (de la Entrega 1, página [[02b-Actores]]), la <strong>tarea</strong> que realiza y las <strong>condiciones</strong> en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.</p>

Escenario | Actor | Tarea | Condiciones
-- | -- | -- | --
ESC-01 | ROL-02 Adoptante, en su primera visita a la plataforma | Buscar una mascota con dos filtros (especie y municipio) y enviar una consulta al refugio que la publicó (RF-18 #29, RF-19 #30 y RF-25 #36). Son las dos tareas de RNF-08 #60. | Desde su celular, con pantalla de 360 px o más y conexión móvil. Sin instrucciones ni ayuda: es un usuario del público general que llega a la plataforma por primera vez.
ESC-02 | ROL-03 Administrador de refugio (o ROL-04 Colaborador) | Publicar una mascota con su ficha completa y tres fotografías (RF-13 #24 y RF-16 #27). | Desde el computador del refugio o desde un celular, con fotos tomadas en el lugar. Lo hace un voluntario con poco tiempo y sin formación técnica, varias veces por semana. Participan los refugios piloto que convoca el Contratante ([[08b-Contrato]], Cláusula 12).
ESC-03 | ROL-02 Adoptante con discapacidad visual | Buscar una mascota y consultar su ficha completa, incluidas las descripciones de las fotos (RF-18 #29 y RF-17 #28). | En computador, con un lector de pantalla y solo el teclado. Es el contexto de inclusión que exigen el enunciado y RNF-06 #58 (WCAG 2.1 nivel AA).


<p><strong>Nota sobre la selección de medidas (ISO/IEC 25022, cláusula 2).</strong> La norma recomienda usar, para cada característica seleccionada, todas sus medidas generales (G), o justificar las que se excluyen:</p>
<ul>
<li><strong>Efectividad.</strong> Ef-3-G (errores en una tarea), Ef-4-G (tareas con errores) y Ef-5-G (intensidad de error) se registran en la misma hoja de observación de Ef-1-G, como datos de diagnóstico para corregir la interfaz. No llevan umbral propio, porque RNF-08 fija el criterio en las tareas completadas.</li>
<li><strong>Eficiencia.</strong> Ey-1-G es la única medida general.</li>
<li><strong>Satisfacción.</strong> SUs-3-G a SUs-6-G (uso discrecional, uso de funciones y quejas) requieren datos de operación real, que llegan después de la entrega. STr-1-G, SPl-1-G y SCo-1-G requieren cuestionarios psicométricos adicionales; el SUS, exigido por el enunciado, ya cubre la confianza en su ítem 9. SUs-2-G (satisfacción con funciones) se descarta porque usaría un cuestionario no validado.</li>
<li><strong>Cobertura del contexto.</strong> CCm-1-G es la única medida general.</li>
</ul></body></html>
