# Paso 8.3 — Contrato

> **Nota sobre la estructura.** El equipo no tuvo a mano el material de clase sobre contratos, así que este documento usa la estructura habitual de un contrato colombiano de prestación de servicios para desarrollo de software: partes, consideraciones, cláusulas y anexos. Si la estructura vista en clase es otra, se reordenan las cláusulas sin cambiar su contenido. Las cifras, fechas y criterios salen del [[08a-PMP]] y de las páginas que este referencia; por eso cualquier cambio en el PMP debe reflejarse aquí.

---

## CONTRATO DE PRESTACIÓN DE SERVICIOS PARA EL DESARROLLO DE LA PLATAFORMA WEB PETADOPT

**Contrato n.º:** PETADOPT-2027-001

**Entre los suscritos:**

- **EL CONTRATANTE**, la organización que abrió la convocatoria para el desarrollo de PetAdopt, representada legalmente por quien firma al final de este documento (en adelante, *el Contratante*).
- **GRUPO 12 CONSULTORES**, sociedad dedicada al desarrollo de software, representada legalmente por quien firma al final de este documento (en adelante, *el Contratista*).

Los datos de identificación de las partes (NIT, domicilio y representantes) se completan al firmar.

### Consideraciones

1. El Contratante abrió una convocatoria para contratar el desarrollo de una plataforma web de adopción de mascotas que conecte a personas interesadas en adoptar con refugios y centros de adopción.
2. El Contratista presentó una propuesta compuesta por el Plan de Gestión del Proyecto ([[08a-PMP]]), la especificación de requisitos y el presente contrato, y la sustentó ante el comité evaluador.
3. El Contratante seleccionó la propuesta del Contratista.
4. Las partes conocen que la plataforma tratará datos personales de adoptantes y refugios, y que ese tratamiento se rige por la Ley 1581 de 2012.

Con base en lo anterior, las partes acuerdan las siguientes cláusulas.

---

### Cláusula 1. Definiciones

Los términos técnicos de este contrato tienen el significado que les da la sección 3 del [[08a-PMP]]. En particular:

- **Incremento:** grupo de módulos que se entrega como una versión desplegada.
- **Hito:** cada uno de los elementos 1.2 a 1.6 de la EDT.
- **Acta de aceptación:** documento con el que el Contratante acepta un hito.
- **Línea base de requisitos:** especificación aprobada por el Contratante en el hito 1.2.
- **Punto de función (PF):** unidad de tamaño con la que se valoran los cambios.

### Cláusula 2. Objeto

El Contratista se obliga, con autonomía técnica y administrativa, a diseñar, construir, verificar, desplegar y documentar la plataforma web **PetAdopt**, y a entregarla en producción y aceptada por el Contratante. Lo hará en el plazo, por el valor y con la calidad que fija este contrato.

### Cláusula 3. Alcance

**3.1 Incluye:**

1. Los once módulos MOD-00 a MOD-10, con sus 40 requisitos funcionales (RF-01 a RF-40).
2. Los 17 requisitos no funcionales (RNF-01 a RNF-17), con las métricas y umbrales de la línea base de requisitos.
3. La integración con cuatro servicios externos: correo, geocodificación, almacenamiento de imágenes y monitoreo (INT-01 a INT-04).
4. La construcción en tres incrementos, cada uno desplegado en producción y validado con usuarios.
5. Las pruebas finales del sistema completo: carga con 1.000 usuarios simultáneos, vulnerabilidades, auditoría de accesibilidad WCAG 2.1 AA y medición del SUS.
6. La documentación técnica y los manuales para adoptantes, refugios y administradores.
7. Los artefactos de gestión del PMP: informes de avance, registro de riesgos e informes de verificación.

**3.2 No incluye:**

1. La operación, el soporte y el mantenimiento posteriores al acta de aceptación final.
2. Aplicaciones móviles nativas.
3. Pagos, cobros o donaciones en la plataforma.
4. La logística física de la adopción: transporte, entrega y visitas domiciliarias.
5. La historia clínica veterinaria.
6. Notificaciones por SMS, WhatsApp o *push* nativas.
7. Campañas de promoción o mercadeo.
8. La migración de datos desde sistemas o registros previos de los refugios.

Cualquiera de estos elementos solo puede incorporarse mediante el procedimiento de la Cláusula 10.

**3.3 Tecnología.** La plataforma se construye con HTML, CSS y JavaScript en el frontend, Python con Django en el backend y una base de datos SQL. El Contratista elige la arquitectura dentro de estas restricciones, con aprobación del Contratante en el hito 1.2.

### Cláusula 4. Documentos del contrato y orden de prelación

Forman parte de este contrato, en este orden de prelación en caso de contradicción:

1. Este contrato.
2. La línea base de requisitos aprobada en el hito 1.2 (Issues `[MOD-XX]`, `[RF-XX]`, `[RNF-XX]` y [[02e-Requisitos-Interfaz]]).
3. El [[08a-PMP]] en su versión aprobada.
4. Las actas de aceptación y las solicitudes de cambio aprobadas.
5. La propuesta del Contratista.

### Cláusula 5. Plazo

El plazo de ejecución es de **seis (6) meses**, del **1 de febrero al 31 de julio de 2027**, contados a partir del cumplimiento de los requisitos de la Cláusula 26. El cronograma del PMP prevé terminar el 22 de julio de 2027, con una probabilidad estimada del 93 % de cumplir el plazo.

El plazo se amplía, por el mismo número de días hábiles, en estos casos:

- La demora del Contratante en las aprobaciones de la Cláusula 12.
- La suspensión acordada según la Cláusula 21.
- Los cambios aprobados que así lo determinen (Cláusula 10).
- La fuerza mayor (Cláusula 23).

### Cláusula 6. Entregables e hitos

| Hito | Entregables | Fecha prevista (2027) | Fecha límite (2027) |
|---|---|---|---|
| 1.2 Requisitos y arquitectura base | Especificación de requisitos aprobada, documento de arquitectura, entornos de desarrollo, pruebas y producción operativos | 24-feb | 3-mar |
| 1.3 Incremento 1 — Publicación y búsqueda | Versión 1 en producción (MOD-01, MOD-03, MOD-04, MOD-05), informe de verificación y resultado de la validación con usuarios | 20-abr | 27-abr |
| 1.4 Incremento 2 — Proceso de adopción | Versión 2 en producción (MOD-02, MOD-06, MOD-07, MOD-08), informe de verificación y resultado de la validación | 10-jun | 17-jun |
| 1.5 Incremento 3 — Comunidad y administración | Versión 3 en producción (MOD-09, MOD-10), informe de verificación y resultado de la validación | 29-jun | 7-jul |
| 1.6 Cierre y lanzamiento | Informe de pruebas finales, versión final en producción, documentación técnica, manuales y traspaso de cuentas y credenciales | 22-jul | 31-jul |

La **fecha prevista** es el fin esperado del cronograma PERT. La **fecha límite** es la que cuenta para las penalizaciones de la Cláusula 14: cinco días hábiles después de la fecha prevista, que es aproximadamente la reserva de cronograma del plan. Para el hito 1.6, la fecha límite es el fin del plazo.

### Cláusula 7. Valor

| Concepto | Valor (COP) |
|---|---:|
| **Valor fijo** (línea base de costos más reserva de contingencia) | **384.193.520** |
| Bolsa para cambios aprobados (reserva de gestión), de uso exclusivo del Contratante | 38.419.352 |
| **Valor máximo del contrato** | **422.612.872** |

El valor fijo cubre todo el trabajo, los servicios en la nube y los servicios externos durante el plazo, la asesoría jurídica sobre la Ley 1581 y los incentivos de las validaciones con usuarios. Incluye también la reserva de contingencia del Contratista, dimensionada con los siete riesgos altos de su registro. Esa reserva no se cobra por separado ni se reintegra si no se usa.

La bolsa para cambios solo se ejecuta mediante solicitudes de cambio aprobadas según la Cláusula 10. Lo que no se use no se paga.

Los valores no incluyen el IVA ni otros impuestos, que se liquidan según la ley vigente.

### Cláusula 8. Forma de pago

El valor fijo se paga en seis pagos, cada uno contra la factura y el acta de aceptación correspondiente. El Contratante paga dentro de los treinta (30) días calendario siguientes a recibir la factura.

| Pago | Condición | % del valor fijo | Valor (COP) |
|---|---|---:|---:|
| 1 | Perfeccionamiento del contrato y aprobación del PMP | 10 % | 38.419.352 |
| 2 | Acta del hito 1.2 | 10 % | 38.419.352 |
| 3 | Acta del incremento 1 (hito 1.3) | 30 % | 115.258.056 |
| 4 | Acta del incremento 2 (hito 1.4) | 25 % | 96.048.380 |
| 5 | Acta del incremento 3 (hito 1.5) | 15 % | 57.629.028 |
| 6 | Acta de aceptación final (hito 1.6) | 10 % | 38.419.352 |
| | **Total** | **100 %** | **384.193.520** |

El pago 6 funciona como **retención**: solo se paga cuando el informe de pruebas finales demuestra los 17 RNF sobre la plataforma completa. Los cambios aprobados con cargo a la bolsa se facturan junto con el pago del hito en que se entregan.

### Cláusula 9. Aceptación

**9.1 Aceptación de cada incremento.** El Contratista presenta el incremento al cierre del hito. El Contratante lo acepta cuando se cumplen los seis criterios de paso del [[04c-Modelo-Ciclo-Vida]]:

1. Todos los RF del incremento cumplen sus criterios de aceptación en el informe de verificación.
2. No quedan defectos abiertos de severidad crítica o alta.
3. Los RNF medibles en el incremento cumplen su umbral, o tienen una acción correctiva registrada con responsable y fecha.
4. La validación con usuarios quedó registrada, con el puntaje SUS y la tasa de tareas completadas.
5. Los riesgos fueron reevaluados.
6. La línea base del incremento quedó bajo gestión de la configuración.

**9.2 Aceptación final.** El Contratante acepta el producto cuando el informe de pruebas finales demuestra los 17 RNF sobre la plataforma completa, con los métodos de la sección 4.5 del PMP (prueba, demostración, análisis, inspección y validación con usuarios), y cuando el Contratista completa el traspaso de la Cláusula 17.

**9.3 Procedimiento.** El Contratante tiene **cinco (5) días hábiles** para revisar cada entrega:

- **Si la acepta,** firma el acta.
- **Si la rechaza,** entrega por escrito la lista de incumplimientos, referidos a criterios de aceptación o a umbrales de RNF concretos. No son válidos los rechazos por preferencias que no estén en la línea base. El Contratista corrige y vuelve a presentar en un máximo de diez (10) días hábiles, y el Contratante revisa de nuevo en cinco (5) días hábiles.
- **Si no se pronuncia** en el plazo, la entrega se entiende aceptada.

**9.4 Aceptación con desviaciones.** El Contratante puede aceptar un incremento que incumpla algún criterio. Debe dejar constancia escrita de la desviación y de la acción correctiva acordada, que el Contratista cierra en el incremento siguiente. Esta opción no existe para la aceptación final en los RNF de seguridad y datos personales (RNF-09, RNF-11, RNF-12 y RNF-16).

### Cláusula 10. Cambios de alcance

**10.1 Quién solicita.** Solo el representante del Contratante (Cláusula 25) puede solicitar cambios. Las solicitudes de usuarios, refugios o miembros del Contratista se canalizan a través de él.

**10.2 Procedimiento.**

1. **Registro.** La solicitud se registra por escrito en el repositorio del proyecto (issue `solicitud-cambio`).
2. **Evaluación.** En cinco (5) días hábiles, el Contratista entrega el impacto: tamaño en puntos de función, horas, efecto en el cronograma y en la ruta crítica, costo y riesgos.
3. **Decisión.** Decide el comité de control de cambios, integrado por el representante del Contratante, el líder del proyecto y el líder técnico. El voto del Contratante es necesario para aprobar.
4. **Entrada en vigor.** Los cambios aprobados se incorporan al inicio del incremento siguiente, nunca a mitad de uno.

**10.3 Valoración.** Cada punto de función nuevo o modificado se valora en **COP 840.000**: la productividad del plan, 12 h/PF, por la tarifa de COP 70.000 por hora. Un cambio puede pagarse de dos maneras:

- Con cargo a la bolsa de la Cláusula 7.
- Sustituyendo requisitos del incremento 3 de igual tamaño, sin costo adicional.

Si un cambio no cabe en el plazo, la aprobación debe ampliar el plazo de forma expresa.

**10.4 Agotamiento de la bolsa.** Cuando la bolsa se agote, cualquier cambio adicional exige un otrosí al contrato.

**10.5 Retrasos del proyecto.** Si en un punto de control el proyecto tiene un retraso que compromete el plazo (SPI menor que 0,90), las partes renegocian primero el alcance del incremento 3. En ningún caso se reducen las pruebas finales ni se relajan los umbrales de los RNF.

### Cláusula 11. Obligaciones del Contratista

1. Ejecutar el proyecto según el PMP y mantenerlo actualizado. Los cambios del PMP que afecten el alcance, el plazo o el valor requieren aprobación del Contratante.
2. Presentar un reporte mensual de avance, con el valor ganado (SPI y CPI) y el estado de los riesgos altos, y uno en cada punto de control.
3. Mantener el registro de riesgos e informar al Contratante, dentro de los dos (2) días hábiles siguientes, cuando un riesgo alto se materialice.
4. Verificar cada incremento con un analista de pruebas que no haya desarrollado el código verificado.
5. No usar datos personales reales en los entornos de desarrollo y pruebas.
6. Mantener el código, la documentación y los requisitos bajo control de versiones, en el repositorio del proyecto, accesible al Contratante.
7. Cumplir la Ley 1581 de 2012 en todo tratamiento de datos personales derivado del proyecto (Cláusula 16).
8. Realizar el traspaso de la Cláusula 17 al cierre.

### Cláusula 12. Obligaciones del Contratante

1. Designar un representante con facultad para aprobar requisitos, actas y cambios (Cláusula 25).
2. Aprobar o rechazar con fundamento la especificación de requisitos, la arquitectura y cada entrega dentro de los **cinco (5) días hábiles** siguientes a su presentación. Cada día hábil adicional de demora amplía el plazo en un día hábil, sin penalidad para el Contratista. Esto protege la ruta crítica, que no tiene holgura en la aprobación de la especificación.
3. Abrir a su nombre las cuentas de los servicios en la nube y de los servicios externos (INT-01 a INT-04), y dar acceso delegado al Contratista. El costo de esas cuentas durante el plazo está incluido en el valor fijo, y el Contratista lo asume. Desde la aceptación final, su costo es del Contratante.
4. Convocar al menos **cinco (5) refugios** para el piloto de la versión 1 y facilitar su participación en las validaciones con usuarios de cada incremento. Responde así al riesgo RSG-08, catálogo vacío por baja participación de los refugios.
5. Pagar en los plazos de la Cláusula 8.
6. Adoptar y publicar la política de tratamiento de datos personales de la plataforma, revisada por la asesoría jurídica del proyecto, como responsable del tratamiento (Cláusula 16).

### Cláusula 13. Niveles de calidad del producto

El Contratista garantiza que la plataforma entregada cumple los umbrales de la línea base de requisitos. Los principales son los siguientes:

| Característica | Umbral | RNF |
|---|---|---|
| Tiempo de carga | p95 < 3 s en la conexión lenta de referencia | RNF-01 |
| Búsqueda crítica | p95 ≤ 2 s con 300 usuarios concurrentes | RNF-02 |
| Capacidad | 1.000 usuarios simultáneos durante 30 min, con menos del 1 % de errores y búsquedas ≤ 2 s (p95) | RNF-03 |
| Disponibilidad | 99 % mensual, medida por el servicio de monitoreo | RNF-04 |
| Accesibilidad | Cero incumplimientos de WCAG 2.1 niveles A y AA en las vistas principales | RNF-06 |
| Usabilidad | SUS promedio ≥ 80 con al menos 8 usuarios representativos | RNF-07 |
| Seguridad y datos personales | Cifrado, control de acceso por rol, sin vulnerabilidades críticas o altas abiertas, confidencialidad de las solicitudes y cumplimiento de la Ley 1581 | RNF-09 a RNF-12 y RNF-16 |
| Mantenibilidad | Complejidad ≤ 10 por función, cobertura ≥ 70 % y funciones públicas documentadas | RNF-13 |

**Disponibilidad.** Se mide desde que la versión 1 está en producción. No cuentan como indisponibilidad imputable al Contratista:

- Las caídas del proveedor de hosting cubiertas por su acuerdo de nivel de servicio, que se reclaman a ese proveedor con las cuentas a nombre del Contratante (riesgo RSG-15, transferido).
- Las ventanas de mantenimiento avisadas con 48 horas de anticipación.
- Las fallas de los servicios externos INT-01 a INT-04 que la plataforma maneje según lo previsto en los requisitos: reintentos, mensajes al usuario y coordenadas guardadas.

### Cláusula 14. Penalizaciones

**14.1 Retraso en un hito.** Si el Contratista entrega un hito después de su fecha límite (Cláusula 6) por causas que le sean imputables, paga una multa del **0,5 % del valor del pago asociado a ese hito por cada día hábil de retraso**.

**14.2 Incumplimiento de un RNF en la aceptación final.** Se consideran críticos RNF-01, RNF-02, RNF-03, RNF-04, RNF-06, RNF-07, RNF-09, RNF-11, RNF-12 y RNF-16. Si uno de ellos no se cumple en las pruebas finales y el Contratista no lo corrige en el plazo de la Cláusula 9.3, el Contratante puede:

- Retener el pago 6 hasta que se corrija.
- Aplicar un descuento del **2 % del valor fijo por cada RNF crítico** que siga sin cumplirse treinta (30) días calendario después de la fecha límite del hito 1.6.

**14.3 Disponibilidad durante el proyecto.** Si en un mes la disponibilidad imputable al Contratista es inferior al 99 %, se descuenta el **1 % del siguiente pago por cada punto porcentual** por debajo del umbral.

**14.4 Incidente de seguridad sobre datos personales.** Si un incidente se origina en un incumplimiento del Contratista, por ejemplo exposición de datos del formulario de idoneidad (riesgo RSG-01), el Contratista debe:

- Notificar al Contratante dentro de las **veinticuatro (24) horas** siguientes a su detección.
- Asumir el costo de la contención, la remediación y una auditoría de seguridad independiente.
- Mantener indemne al Contratante frente a reclamaciones de terceros derivadas del incidente.

**14.5 Topes y exclusiones.** La suma de las multas y descuentos de 14.1 a 14.3 no puede superar el **10 % del valor fijo**. Si se alcanza el tope, el Contratante puede terminar el contrato según la Cláusula 22. No hay penalización cuando el incumplimiento se debe a:

- Demoras del Contratante en sus obligaciones de la Cláusula 12.
- Cambios aprobados que modificaron el hito.
- Fuerza mayor.

Las multas se descuentan del pago siguiente, previa comunicación escrita con su liquidación. El Contratista puede objetarla en cinco (5) días hábiles.

**14.6 Cláusula penal.** En caso de incumplimiento total o de terminación por causa imputable al Contratista, este paga a título de pena el **10 % del valor fijo**, sin perjuicio de la indemnización de los perjuicios que excedan esa suma.

### Cláusula 15. Garantías

El Contratista constituye a favor del Contratante, con una aseguradora legalmente autorizada en Colombia, estas pólizas:

| Amparo | Valor asegurado | Vigencia |
|---|---|---|
| Cumplimiento del contrato | 10 % del valor fijo | El plazo del contrato y cuatro (4) meses más |
| Calidad del servicio | 10 % del valor fijo | Desde el acta de aceptación final y seis (6) meses más |
| Pago de salarios y prestaciones sociales del personal del Contratista | 5 % del valor fijo | El plazo del contrato y tres (3) años más |

**Defectos ocultos.** La póliza de calidad cubre los defectos que existían al momento de la aceptación final y no pudieron detectarse con las pruebas acordadas. El Contratista los corrige sin costo durante los **sesenta (60) días calendario** siguientes al acta final. Esa corrección no incluye mantenimiento, cambios de requisitos ni fallas causadas por la operación del Contratante (Cláusula 3.2).

### Cláusula 16. Confidencialidad y protección de datos personales

1. **Roles en el tratamiento.** Para efectos de la Ley 1581 de 2012, el Contratante es el **responsable del tratamiento** de los datos personales de los usuarios de PetAdopt, y el Contratista actúa como **encargado del tratamiento** durante la ejecución.
2. **Uso limitado.** El Contratista solo trata datos personales para ejecutar este contrato y siguiendo las instrucciones del Contratante. No los usa en entornos de desarrollo o pruebas. Los datos de los participantes en las validaciones se recogen con autorización y se eliminan al cierre.
3. **Diseño de la plataforma.** La plataforma se construye para que el Contratante pueda cumplir sus deberes de responsable: autorización expresa en el registro, política de tratamiento visible, eliminación de la cuenta y los datos (RF-05) y acceso restringido a las solicitudes de adopción (RNF-16).
4. **Confidencialidad.** Ambas partes mantienen confidencial la información de la otra parte que conozcan por el contrato, durante el plazo y dos (2) años más. El repositorio del proyecto es público por exigencia académica; por eso no contiene credenciales, claves ni datos personales.

### Cláusula 17. Propiedad intelectual y traspaso

1. **Derechos patrimoniales.** Los derechos patrimoniales sobre el código fuente, la documentación y los demás productos desarrollados para PetAdopt se transfieren al Contratante con el pago 6. Los derechos morales de los autores se respetan conforme a la ley.
2. **Software de terceros.** Django y los paquetes de terceros conservan sus licencias de código abierto. El Contratista entrega la lista de dependencias con su licencia y garantiza que ninguna impide el uso comercial de la plataforma.
3. **Traspaso al cierre.** El Contratista entrega:
   - El repositorio completo, con su historial.
   - La documentación técnica y los manuales.
   - Las credenciales de producción.
   - La administración de las cuentas de los servicios, ya a nombre del Contratante.

   Luego revoca sus propios accesos y deja constancia en el acta final.

### Cláusula 18. Riesgos compartidos

| Riesgo | Cómo se reparte |
|---|---|
| RSG-08 Catálogo vacío por baja participación de los refugios | El Contratante convoca a los refugios piloto (Cláusula 12, numeral 4). El Contratista despliega la versión 1 en producción para que puedan cargar mascotas desde el incremento 1 |
| RSG-09 Cuota, costo o caída de la geocodificación | El Contratista diseña la búsqueda con coordenadas guardadas. Los cambios de precio del proveedor después de la aceptación final son del Contratante |
| RSG-13 Cambios de alcance | Se gestionan solo con la Cláusula 10 |
| RSG-15 Caída del hosting | Se transfiere al proveedor mediante su acuerdo de nivel de servicio, contratado a nombre del Contratante (Cláusula 13) |
| Riesgos altos de la línea base (RSG-01 a RSG-07) | Los asume el Contratista dentro del valor fijo, con su reserva de contingencia |

### Cláusula 19. Personal del Contratista

El Contratista ejecuta el proyecto con un equipo de seis personas: líder del proyecto, líder técnico, tres desarrolladores y un analista de pruebas (sección 5.1.2 del PMP).

Si un integrante sale del proyecto (riesgo RSG-14), el Contratista lo reemplaza por una persona de perfil igual o superior en un máximo de **diez (10) días hábiles** y lo informa al Contratante. El reemplazo no amplía el plazo ni el valor.

### Cláusula 20. Autonomía e independencia

El Contratista ejecuta el contrato con plena autonomía técnica, administrativa y financiera. No existe relación laboral entre el Contratante y el personal del Contratista, que es responsable exclusivo de sus salarios, prestaciones y aportes a seguridad social.

### Cláusula 21. Suspensión

Las partes pueden suspender la ejecución de común acuerdo, por escrito, indicando la causa y la fecha de reanudación. El tiempo de suspensión no se cuenta en el plazo. Si la suspensión supera treinta (30) días calendario, las partes revisan el cronograma y el valor de los servicios en la nube.

### Cláusula 22. Terminación anticipada

El contrato puede terminarse antes del plazo por cualquiera de estas causas:

1. Mutuo acuerdo.
2. Incumplimiento grave de una de las partes que no se corrija dentro de los quince (15) días hábiles siguientes a la notificación escrita.
3. Alcance del tope de penalizaciones de la Cláusula 14.5.
4. Fuerza mayor que impida la ejecución por más de sesenta (60) días calendario.

En cualquier caso, el Contratante paga los hitos aceptados y el trabajo en curso verificado, valorado con el avance del valor ganado. A su vez, el Contratista entrega todo lo construido hasta la fecha, con el traspaso de la Cláusula 17.

### Cláusula 23. Fuerza mayor y caso fortuito

Ninguna parte responde por el incumplimiento causado por fuerza mayor o caso fortuito, en los términos de la ley colombiana, siempre que lo notifique a la otra dentro de los tres (3) días hábiles siguientes a su ocurrencia.

No son fuerza mayor:

- Las fallas de los servicios externos o del hosting, que se gestionan con las Cláusulas 13 y 18.
- La salida de integrantes del equipo, que se gestiona con la Cláusula 19.

### Cláusula 24. Solución de controversias

Las diferencias se resuelven primero por arreglo directo entre los representantes de las partes, en un plazo de quince (15) días hábiles. Si no hay acuerdo, se acude a la conciliación. Si esta fracasa, a un tribunal de arbitramento del Centro de Arbitraje y Conciliación de la Cámara de Comercio de Medellín para Antioquia, que decide en derecho.

### Cláusula 25. Supervisión y comunicaciones

El Contratante designa un representante que supervisa la ejecución, aprueba requisitos, actas y cambios, y es el único canal para las solicitudes de cambio. El Contratista designa como interlocutor a su líder del proyecto.

Las comunicaciones formales se hacen por escrito, por correo electrónico o en el repositorio del proyecto, y se presentan en los puntos de control según el plan de comunicaciones de la sección 8.5.2 del PMP.

### Cláusula 26. Perfeccionamiento y ejecución

El contrato se perfecciona con la firma de las partes. Su ejecución inicia con la aprobación de las pólizas de la Cláusula 15 y del PMP. El contrato no puede cederse sin autorización escrita de la otra parte.

### Cláusula 27. Domicilio

Para todos los efectos, el domicilio contractual es la ciudad de Medellín.

---

**Firmas**

| Por el Contratante | Por el Contratista |
|---|---|
| Nombre: | Nombre: |
| Cargo: Representante legal | Cargo: Representante legal, Grupo 12 Consultores |
| Firma: | Firma: |
| Fecha: | Fecha: |

---

## Anexo. Escenarios de incumplimiento y cambio previstos

Esta tabla resume cómo el contrato responde a los escenarios que el registro de riesgos y el cronograma señalan como más probables. Sirve de guía para la sustentación.

| Escenario | Origen en el plan | Respuesta del contrato |
|---|---|---|
| El incremento 1 se atrasa por subestimar la base técnica | RSG-07; ACT-07 tiene la mayor desviación de la ruta crítica | Fechas límite con margen de cinco días hábiles (Cl. 6); reasignación interna y reserva de contingencia a cargo del Contratista (Cl. 7 y 18); multa solo después de la fecha límite (Cl. 14.1) |
| El Contratante tarda en aprobar la especificación o un acta | ACT-01 es crítica y sin holgura | Cinco días hábiles para aprobar; cada día adicional amplía el plazo; aceptación tácita si no responde (Cl. 9.3 y 12) |
| El Contratante pide donaciones o una app nativa | Exclusiones de 04b; RSG-13 | Fuera del alcance (Cl. 3.2); solo entran por cambio valorado en PF, con cargo a la bolsa o sustituyendo el incremento 3 (Cl. 10) |
| El proyecto acumula retraso a mitad de camino | SPI < 0,90 (PMP 6.3) | Renegociación del incremento 3, nunca de las pruebas finales ni de los umbrales (Cl. 10.5) |
| La búsqueda no aguanta 1.000 usuarios en las pruebas finales | RSG-04 | RNF crítico: retención del pago 6 y descuento si no se corrige (Cl. 8 y 14.2) |
| Se exponen datos del formulario de idoneidad | RSG-01, RSG-03 | Notificación en 24 h, costo de remediación e indemnidad (Cl. 14.4); roles de la Ley 1581 (Cl. 16) |
| Cae el hosting y la disponibilidad baja del 99 % | RSG-15 | Riesgo transferido al proveedor con cuentas a nombre del Contratante; no se penaliza al Contratista (Cl. 13 y 18) |
| Los refugios no publican mascotas | RSG-08 | Obligación del Contratante de convocar al menos cinco refugios piloto (Cl. 12) |
| Un desarrollador sale del equipo | RSG-14 | Reemplazo con perfil equivalente en diez días hábiles, sin ampliar plazo ni valor (Cl. 19) |
| Aparece un defecto después de la aceptación final | Exclusión de mantenimiento en 04b | Corrección sin costo solo de defectos ocultos durante 60 días, respaldada por la póliza de calidad; el resto es mantenimiento, fuera del alcance (Cl. 15) |
