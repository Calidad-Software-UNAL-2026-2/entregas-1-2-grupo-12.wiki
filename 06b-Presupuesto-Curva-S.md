# Paso 6.4 — Presupuesto y Curva S

El presupuesto se construye de abajo hacia arriba. Primero se calcula la **línea base de costos**: el costo laboral de cada actividad del cronograma, la gestión del proyecto y los costos no laborales. Encima de ella van dos reservas. La **reserva de contingencia** cubre los riesgos identificados en el Registro de Riesgos, y la **reserva de gestión** cubre los imprevistos que nadie identificó. La curva S distribuye la línea base en las 25 semanas del cronograma. Las cifras salen de la hoja de estimación adjunta en [[06a-Intro-Estimacion]] y de los issues `[ACT-XX]` del Project.

## 1. Línea base de costos

**Costo laboral.** Se presupuesta el trabajo planificado: esfuerzo × tarifa de COP 70.000 por hora-persona. Las 4.200 horas técnicas del FPA se reparten entre las 24 actividades (pestaña `Crono_Esfuerzo`), y la gestión del proyecto (EDT 1.1, el 10 % del esfuerzo técnico) se reparte de manera uniforme entre el 1 de febrero y el 22 de julio. El equipo tiene una capacidad de 6.098 horas, pero el plan solo asigna 4.620. La diferencia no se presupuesta como costo: funciona como holgura del cronograma, porque el equipo se contrata por las horas dedicadas al proyecto.

**Costos no laborales.** Son estimaciones del equipo, que se confirmarán con cotizaciones al iniciar el proyecto:

| Concepto | Cálculo | Valor (COP) | Origen |
|---|---|---:|---|
| Infraestructura en la nube (desarrollo, pruebas y producción) | 1.500.000 / mes × 6 | 9.000.000 | EDT 1.2.3, b.5 |
| INT-01 Correo transaccional | 100.000 / mes × 6 | 600.000 | [[02e-Requisitos-Interfaz]] |
| INT-02 Geocodificación | 200.000 / mes × 6 | 1.200.000 | [[02e-Requisitos-Interfaz]] |
| INT-03 Almacenamiento de imágenes | 150.000 / mes × 6 | 900.000 | [[02e-Requisitos-Interfaz]] |
| INT-04 Monitoreo de disponibilidad | 100.000 / mes × 6 | 600.000 | [[02e-Requisitos-Interfaz]] |
| Incentivos para la validación con usuarios (SUS) | 4 rondas × 10 participantes × 50.000 | 2.000.000 | ACT-10, ACT-16, ACT-20 y ACT-21 |
| Asesoría legal sobre la Ley 1581 (autorizaciones y política de datos) | Valor único | 4.000.000 | Mitigación de RSG-03, al inicio (ACT-01) |
| **Total no laboral** | | **18.300.000** | |

| Componente de la línea base | Valor (COP) |
|---|---:|
| Trabajo técnico (4.199,76 h × 70.000) | 293.983.200 |
| Gestión del proyecto (419,98 h × 70.000) | 29.398.320 |
| **Costo laboral** (4.619,74 h) | **323.381.520** |
| Costos no laborales | 18.300.000 |
| **Línea base de costos (sin reservas)** | **341.681.520** |

## 2. Reservas

### 2.1 Reserva de contingencia

Como anunció [[06a-Intro-Estimacion]], la reserva de contingencia se dimensiona con los siete riesgos de nivel alto del Registro de Riesgos ([[05a-Intro-Gestion-Riesgos]]). Para cada uno se calcula el valor monetario esperado (VME = probabilidad × impacto), igual que en el material de clase de gestión de riesgos (diapositivas 19 y 40).

- **Probabilidad.** El Registro usa una escala de tres niveles. Cada nivel se traduce al punto medio de su rango en la escala de la sesión de riesgos (diapositiva 29): media = 40 % y alta = 60 %.
- **Impacto.** Son las horas de trabajo adicional que exigiría el plan de acción si el riesgo ocurre, a la tarifa del equipo, más los costos externos cuando los hay.

| Riesgo | Descripción | Probabilidad | Impacto si ocurre | VME |
|---|---|---|---|---:|
| RSG-01 | Exposición de los datos del formulario de idoneidad | Media → 40 % | 200 h de remediación y auditoría de seguridad = COP 14.000.000 | COP 5.600.000 |
| RSG-02 | Refugios falsos que usan la plataforma para vender animales | Media → 40 % | 120 h para reforzar la verificación de refugios = COP 8.400.000 | COP 3.360.000 |
| RSG-03 | Incumplimiento de la Ley 1581 en la autorización del tratamiento de datos | Media → 40 % | 120 h de ajustes en autorizaciones y borrado de datos = COP 8.400.000 | COP 3.360.000 |
| RSG-04 | Búsqueda lenta o caída con 1.000 usuarios simultáneos | Media → 40 % | 240 h de optimización + COP 3.000.000 de infraestructura adicional = COP 19.800.000 | COP 7.920.000 |
| RSG-05 | Fotos pesadas subidas por los refugios degradan la carga | Alta → 60 % | 80 h para el procesamiento de imágenes + COP 1.000.000 de almacenamiento = COP 6.600.000 | COP 3.960.000 |
| RSG-06 | Contenido de los refugios que incumple WCAG 2.1 AA | Alta → 60 % | 100 h de ayudas de accesibilidad y una auditoría adicional = COP 7.000.000 | COP 4.200.000 |
| RSG-07 | Retraso del incremento 1 por subestimar la base técnica | Media → 40 % | 2 semanas del equipo de seis (504 h) = COP 35.280.000 | COP 14.112.000 |
| **Total** | | | | **COP 42.512.000** |

La reserva de contingencia equivale al 12,4 % de la línea base. RSG-07 aporta un tercio del total: es el mismo riesgo que motivó el ajuste de recursos de SP 3.2, y su costo es el de mantener al equipo dos semanas más si el incremento 1 se retrasa. Los riesgos de nivel medio y bajo no entran en la reserva; se atienden con sus planes de acción y con la holgura de capacidad del equipo.

### 2.2 Reserva de gestión

La reserva de gestión cubre los imprevistos no identificados en el Registro. El equipo la fija en el **10 %** de la línea base más la reserva de contingencia: 0,10 × (341.681.520 + 42.512.000) = **COP 38.419.352**. Solo el cliente puede autorizar su uso, mediante un cambio formal registrado en los Issues. La reserva de contingencia, en cambio, la libera el líder del proyecto cuando se activa el plan de acción del riesgo correspondiente.

### 2.3 Resumen del presupuesto

| Concepto | Valor (COP) | % del presupuesto total | Justificación |
|---|---:|---:|---|
| Línea base de costos (trabajo planificado) | 341.681.520 | 80,8 % | Esfuerzo FPA × tarifa + costos no laborales (sección 1) |
| Reserva de contingencia | 42.512.000 | 10,1 % | VME de los siete riesgos de nivel alto (sección 2.1) |
| **Línea base del costo con contingencia** | **384.193.520** | 90,9 % | Base para controlar el avance con valor ganado (EVM) |
| Reserva de gestión | 38.419.352 | 9,1 % | 10 % para imprevistos no identificados (sección 2.2) |
| **Presupuesto total del proyecto** | **422.612.872** | **100 %** | Valor que se lleva al contrato ([[08b-Contrato]]) |

## 3. Curva S

El costo de cada actividad se reparte de manera uniforme entre sus días hábiles, desde su fecha de inicio hasta su fecha de fin en el Project. La gestión y los servicios recurrentes se reparten de manera uniforme a lo largo del proyecto, y los costos únicos (incentivos SUS y asesoría legal) se cargan en la semana en que ocurren. Las líneas horizontales marcan la línea base con contingencia y el presupuesto total.

![Curva S del presupuesto de PetAdopt](https://github.com/user-attachments/assets/b565d411-32b1-4c51-b144-1cfec4937497)

| Semana | Inicio | Costo de la semana (M COP) | Acumulado (M COP) | % de la línea base | Hito |
|---:|---|---:|---:|---:|---|
| 1 | 01-feb | 18,5 | 18,5 | 5,4 % |  |
| 2 | 08-feb | 21,1 | 39,6 | 11,6 % |  |
| 3 | 15-feb | 14,8 | 54,4 | 15,9 % |  |
| 4 | 22-feb | 16,1 | 70,5 | 20,6 % | 1.2 (24-feb) |
| 5 | 01-mar | 16,8 | 87,3 | 25,5 % |  |
| 6 | 08-mar | 16,0 | 103,3 | 30,2 % |  |
| 7 | 15-mar | 16,0 | 119,3 | 34,9 % |  |
| 8 | 22-mar | 3,6 | 122,9 | 36,0 % |  |
| 9 | 29-mar | 13,0 | 135,9 | 39,8 % |  |
| 10 | 05-abr | 15,6 | 151,5 | 44,3 % |  |
| 11 | 12-abr | 16,8 | 168,2 | 49,2 % |  |
| 12 | 19-abr | 14,9 | 183,1 | 53,6 % | 1.3 (20-abr) |
| 13 | 26-abr | 15,3 | 198,4 | 58,1 % |  |
| 14 | 03-may | 16,3 | 214,7 | 62,9 % |  |
| 15 | 10-may | 12,1 | 226,8 | 66,4 % |  |
| 16 | 17-may | 11,6 | 238,4 | 69,8 % |  |
| 17 | 24-may | 9,3 | 247,7 | 72,5 % |  |
| 18 | 31-may | 13,0 | 260,7 | 76,3 % |  |
| 19 | 07-jun | 12,4 | 273,1 | 79,9 % | 1.4 (10-jun) |
| 20 | 14-jun | 14,9 | 288,0 | 84,3 % |  |
| 21 | 21-jun | 14,2 | 302,2 | 88,4 % |  |
| 22 | 28-jun | 16,8 | 319,0 | 93,4 % | 1.5 (29-jun) |
| 23 | 05-jul | 11,7 | 330,7 | 96,8 % |  |
| 24 | 12-jul | 9,0 | 339,7 | 99,4 % |  |
| 25 | 19-jul | 2,0 | 341,7 | 100,0 % | 1.6 (22-jul) |

La curva sube casi en línea recta, con una pendiente de unos COP 13,7 millones por semana. Se aleja de la forma clásica en S porque el equipo trabaja completo desde la primera semana y los incrementos se encadenan sin pausas largas. Se aplana en tres momentos:

- En la semana 8 (Semana Santa y San José, con tres festivos).
- En las semanas 15 a 17, cuando el incremento 2 trabaja con cinco de las seis personas.
- En las semanas 23 a 25, al cierre, cuando solo quedan el despliegue final y el acta.

Durante la ejecución, esta curva es el valor planificado (PV) contra el que se comparan el valor ganado (EV) y el costo real (AC) en cada punto de control. Así se calculan los índices de desempeño de costo (CPI) y de cronograma (SPI), como propone la sesión 6.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- **Hitos.** Hay cinco Milestones, uno por cada elemento de segundo nivel de la EDT desde 1.2 hasta 1.6. Su fecha de vencimiento es el fin esperado de su última actividad: 24-feb, 20-abr, 10-jun, 29-jun y 22-jul de 2027.
- **Actividades.** Hay 24 issues `[ACT-01]` a `[ACT-24]` (formulario *Actividad de cronograma*), uno por paquete de trabajo. Cada uno registra su descripción, sus predecesoras, el esfuerzo asignado, las personas, las semanas, los riesgos asociados, el análisis PERT (O, M, P, TE y σ en días hábiles) y el análisis CPM (ES, EF, LS, LF y holgura).
- **Ruta crítica.** Tiene 17 actividades, marcadas con el label `ruta-critica`: ACT-01 → ACT-03 → ACT-05 → ACT-07 → ACT-08 → ACT-09 → ACT-10 → ACT-11 → ACT-13 → ACT-15 → ACT-16 → ACT-17 → ACT-19 → ACT-20 → ACT-21 → ACT-22 → ACT-24. Las actividades con holgura son ACT-02 y ACT-04 (0,83 días), ACT-06 (5,83), ACT-12 y ACT-14 (6), ACT-18 (1,17) y ACT-23 (2,5).
- **Duración.** La duración esperada es de 114,5 días hábiles, con σ = 4,3 días. El plazo deja 121 días hábiles (26 semanas menos nueve festivos), de modo que hay 6,5 días de reserva y una probabilidad cercana al 93 % de terminar a tiempo. El fin esperado es el 22 de julio de 2027.
- **Diagrama de Gantt.** La vista **Roadmap** dibuja cada actividad como una barra entre su *Start date* y su *Target date*, agrupada por Milestone. Como la vista no ofrece escala semanal, las semanas se registran en cada issue y en la pestaña `Crono_Gantt` de la hoja.
- **Conclusión.** El cronograma se construyó a partir del esfuerzo del FPA, y obligó a ajustar los recursos antes de comprometer el plan: con cinco personas no cabía en el plazo. El presupuesto resultante, de COP 422,6 millones, incluye una contingencia dimensionada con los riesgos altos, y su mayor componente (RSG-07) protege el mismo punto débil que muestra la ruta crítica: el incremento 1.
