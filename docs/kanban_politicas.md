# Políticas del Tablero Kanban — Proyecto Lavadoras Compartidas IoT

**Institución:** Universidad Internacional del Ecuador (UIDE) — Escuela de Ciencias de la Computación
**Asignatura:** Gestión de Proyectos de TI (Paralelo Octavo)
**Docente:** Mgtr. Daniel Patiño
**Proyecto Integrador:** Sistema IoT de lavadoras compartidas con pago digital por uso para casas de arriendo estudiantil en Loja
**Equipo:** Marjorie Lisseth Jiménez Jiménez (PO / Dev), Cristina Lisbeth Orellana Esparza (Dev Portal / QA), Fabian Israel Campoverde Muñoz (SM / Dev)
**Fecha:** 13 de diciembre de 2026

---

## 1. Arquitectura de columnas y límites WIP

El flujo Kanban se divide en seis columnas operativas sobre GitHub Projects. Las columnas activas tienen límites numéricos de trabajo en progreso (WIP) definidos para un equipo proyectizado de tres integrantes, manteniendo la separación entre ejecución (`R`) y aprobación (`A`) de la matriz RACI (`TA-2.1`) y la reserva del 20 % para deuda técnica acordada en `PE-2.1`.

| Columna | Límite WIP | Criterio de entrada (DoR / Pull) | Criterio de salida (DoD / Avance) |
| --- | :---: | --- | --- |
| **Backlog** | Sin límite | Historia redactada bajo criterios INVEST y trazada a un paquete de la EDT (`TA-2.1`). | Priorizada por la Product Owner y lista para refinamiento. |
| **Ready** | **4** | **DoR cumplido:** criterios de aceptación escritos, estimación Fibonacci (`PH`), etiqueta de módulo, responsable `R` y validador `A` (`R ≠ A`) definidos. | Un integrante con cupo libre en *In Progress* toma la tarjeta (*pull*). |
| **In Progress** | **3** | Cupo bajo `WIP ≤ 3` (máximo una historia activa por integrante); entorno listo; mock local previsto antes del Día 2 si depende de un servicio externo (`PE-2.2`). | Implementación subida al repositorio, sin credenciales ni datos personales innecesarios (LOPDP), lista para revisión. |
| **Code Review** | **2** | Implementación terminada en *In Progress* y asignada a un par revisor distinto al autor (`R ≠ A`). | Revisión aprobada por `A`, convenciones verificadas y cero comentarios bloqueantes abiertos. |
| **Testing QA** | **2** | Revisión de código aprobada y entorno de pruebas (VM de pruebas, nodo ESP32 o mock) disponible. | **DoD cumplido:** criterios de aceptación aprobados, guion de reconexión de `PE-2.1` (10 ciclos válidos, 10 sin autorización y 5 desconexiones en ≤ 35 s) sin duplicados y visto bueno de seguridad eléctrica si hay prueba con carga (`R06`). |
| **Done** | Sin límite | Validación de *Testing QA* aprobada por `A` y evidencia actualizada en el repositorio. | Incremento listo para revisión con el arrendador piloto y la Inspección de Fase II (`H2`). |

---

## 2. Políticas explícitas de flujo y bloqueos

- **Regla R ≠ A:** Ningún integrante aprueba su propia historia en *Code Review* ni la mueve a *Done*.
- **Reserva de deuda técnica (20 %):** Al menos el 20 % de los puntos por iteración se destina a historias con etiqueta `Deuda técnica` o `QA/DoD` (`PE-2.1`).
- **Política visual de bloqueo:** Toda tarjeta detenida recibe la etiqueta roja `bloqueado` y un comentario con causa, dependencia y hora de detección (Nivel 0 de `TA-2.1`).
- **Escalamiento en ruta crítica:** Si la tarjeta bloqueada pertenece a la ruta crítica (`1.4.2 → 1.4.3 → 1.4.5`) y cumple 24 horas sin desbloqueo externo, se activa el Nivel 2 (replanificación o simulador local controlado), manteniendo a Marjorie como única emisora hacia el arrendador piloto (`TA-2.1`).
- **Daily Scrum ajustado:** Reunión a las 12:45 (antes del almuerzo) con facilitación rotativa y recorrido del tablero de derecha a izquierda enfocado en bloqueos y dependencias futuras (`PE-2.2`).

---

## 3. Cálculo cuantitativo de flujo (Ley de Little)

Aplicamos la Ley de Little sobre las columnas activas del sistema (*In Progress* + *Code Review* + *Testing QA*):

`Lead Time = WIP / Throughput`

- **Capacidad del equipo:** 3 estudiantes (~42 horas reales conjuntas por sprint de dos semanas; 18 PH completados en Sprint 1 y 20 PH comprometidos en Sprint 2).
- **Throughput proyectado:** `3 historias / semana` (`0,6 historias / día hábil` en semanas de 5 días laborables).
- **WIP activo actual en tablero:** `3 (In Progress) + 1 (Code Review) + 2 (Testing QA) = 6 historias`.
- **WIP máximo por política:** `3 + 2 + 2 = 7 historias`.

| Escenario analizado | WIP activo (historias) | Throughput (hist./semana) | Lead Time estimado | Lectura operativa |
| --- | :---: | :---: | :---: | --- |
| **Flujo actual en tablero** | 6 | 3,0 | **2,00 semanas** (10 días hábiles) | Coincide con un sprint de dos semanas; `HU-01` bloqueada exige desbloqueo con mock local. |
| **Tope de política WIP** | 7 | 3,0 | **2,33 semanas** (~11,7 días hábiles) | Límite máximo antes de comprometer la compuerta H2. |
| **Meta optimizada Fase II** | 4 | 3,0 | **1,33 semanas** (~6,7 días hábiles) | Al destrabar `HU-01` y liberar *Testing QA*, el Lead Time baja en 33 %. |
| **Sin límites WIP (referencia)** | 9 | 3,0 | **3,00 semanas** (15 días hábiles) | Supera el sprint por cambio constante de contexto y retrabajo. |

---

## 4. Referencias

- Oza, N., Fagerholm, F., & Münch, J. (2013). How does Kanban impact communication and collaboration in software engineering teams? In *Proceedings of the 6th International Workshop on Cooperative and Human Aspects of Software Engineering (CHASE 2013)* (pp. 125–128). IEEE. https://doi.org/10.1109/CHASE.2013.6614747
- Schwalbe, K. (2019). *Information technology project management* (9th ed.). Cengage Learning.
