# TA-2.1 — Matriz RACI y plan de comunicaciones

**Universidad Internacional del Ecuador (UIDE)** · Escuela de Ciencias de la Computación · Gestión de Proyectos de TI · Docente: Mgtr. Daniel Patiño

**Proyecto:** Sistema IoT de lavadoras compartidas con pago digital por uso para casas de arriendo estudiantil en Loja

**Integrantes:** Marjorie Lisseth Jiménez Jiménez (Product Owner), Cristina Lisbeth Orellana Esparza (Arquitectura y gestión de riesgos), Fabian Israel Campoverde Muñoz (Project Manager)

**Fecha:** 6 de diciembre de 2026

## 1. Estructura organizacional adoptada

Nuestro proyecto trabaja con una estructura proyectizada con prácticas ágiles. Somos tres integrantes dedicados al mismo proyecto dentro de la materia, no dependemos de un jefe funcional y organizamos el trabajo por paquetes de la EDT, con revisiones semanales y compuertas por fase. Schwalbe (2019) explica que en una organización proyectizada el Project Manager tiene una autoridad alta, casi total, sobre el proyecto, mientras que en una matricial la comparte con los gerentes funcionales que controlan los recursos.

La autoridad de Fabian como PM es alta dentro del equipo: coordina el cronograma, el presupuesto y los cambios, y decide cómo usar las holguras del plan. Sin embargo, no es total. El docente aprueba cada compuerta (H0 a H3) y el responsable de seguridad eléctrica puede detener cualquier prueba con carga. No elegimos una estructura matricial porque nadie fuera del equipo decide sobre nuestro tiempo dentro del proyecto; las otras materias reducen nuestra disponibilidad, pero no deciden sobre el trabajo.

Para los canales de comunicación usamos C = n(n − 1)/2 (Schwalbe, 2019). Tomamos n = 7: los tres integrantes, el docente, el arrendador piloto, un representante de los estudiantes arrendatarios y el responsable de seguridad eléctrica. Dejamos fuera al proveedor de red y del servicio MQTT, porque es un servicio que vigilamos con pruebas y no una persona con la que coordinemos. El resultado es C = 7 × 6 / 2 = **21 canales**. Si contáramos solo al equipo serían 3 × 2 / 2 = 3, así que al sumar cuatro interesados los canales se multiplican por siete. Por eso el plan de la sección 3 asigna un solo emisor para cada interesado externo.

## 2. Matriz RACI del proyecto

La Tabla 1 cruza 11 paquetes de trabajo de nuestra EDT con los tres integrantes y los cuatro interesados clave. R es quien hace el trabajo, A quien responde por el resultado y lo aprueba, C quien debe ser consultado antes y I quien se informa después (Schwalbe, 2019). Cada fila tiene una sola A.

**Tabla 1.** _Matriz RACI por paquete de trabajo de la EDT_

| Paquete de la EDT | Fabian (PM) | Marjorie (PO) | Cristina (Arq. y riesgos) | Docente | Arrend. piloto | Estud. arrend. | Resp. seg. eléctrica |
|---|---|---|---|---|---|---|---|
| 1.1.1 Acta de constitución | A | R | C | I | I | – | – |
| 1.2.1 Requisitos y criterios de aceptación | R | A | C | C | C | C | – |
| 1.2.2 Arquitectura y ADR (MQTT y control local) | C | A | R | I | – | – | C |
| 1.2.3 Plan de pruebas y seguridad | C | R | A | I | – | – | C |
| 1.3.2 Nodo de medición (ESP32) | A | I | R | – | – | – | C |
| 1.3.3 Control de autorización | A | R | C | – | – | – | C |
| 1.4.2 API y base de datos | R | A | C | – | – | – | – |
| 1.4.3 Portal web y pago de prueba | C | A | R | – | C | C | – |
| 1.4.5 Conciliación de pagos y ciclos | C | R | A | – | C | – | – |
| 1.5.2 Pruebas de fallas | R | I | A | I | – | – | – |
| 1.5.3 Manual y dossier de cierre | A | C | R | I | I | – | – |

_Nota._ R = responsable de ejecutar; A = aprueba y responde (una por fila); C = consultado; I = informado; – = no participa. Paquetes tomados del diccionario de la EDT del dossier de Fase I.

Las cargas R quedan en 3 para Fabian y 4 para Marjorie y Cristina. Fabian tiene una menos porque, como PM, además coordina el seguimiento de todo el plan. Las A también están repartidas (4, 4 y 3) y en ninguna fila la misma persona es R y A, así nadie aprueba su propio trabajo. Respetamos los responsables de revisión que ya habíamos fijado en el diccionario de la EDT: Fabian responde por el nodo ESP32 y el control de autorización, Marjorie por los requisitos, la arquitectura y la API, y Cristina por las pruebas de fallas. El arrendador piloto y los estudiantes aparecen como C en requisitos y en el portal, porque son quienes usarán el sistema.

## 3. Plan formal de comunicaciones (5W1H) y escalamiento

La Tabla 2 define cada artefacto o evento, para qué sirve, quién lo emite, a quién va según la RACI, cuándo ocurre y por qué canal. Separamos los canales síncronos, que usamos para decidir y negociar, de los asíncronos, que dejan registro en GitHub.

**Tabla 2.** _Matriz 5W1H del plan de comunicaciones_

| Qué (artefacto o evento) | Por qué | Quién emite | A quién (RACI) | Cuándo | Dónde / cómo | Tipo |
|---|---|---|---|---|---|---|
| Reunión de seguimiento | Revisar avance, ruta crítica y riesgos | Fabian | R y A del equipo | Semanal, lunes, 30 min | Presencial en la UIDE o Google Meet | S |
| Tablero del proyecto | Ver el estado de cada paquete (un issue por paquete) | Cada R; revisa Fabian | Todo el equipo | Continuo; revisión diaria | GitHub Projects del repositorio | A |
| Acta de reunión | Dejar decisiones, responsables y fechas | Marjorie | Equipo (I: docente) | Hasta 24 h después de cada reunión | Markdown y PDF en la carpeta actas/ de GitHub | A |
| Aviso de bloqueo | Alertar a tiempo | Quien lo detecta | R y A del paquete | En cuanto ocurre | Grupo de WhatsApp y etiqueta “bloqueado” en GitHub | A |
| Informe de pruebas y riesgos | Mostrar resultados y alertas del registro de riesgos | Cristina | Equipo (I: docente) | Cada dos semanas y al cerrar cada paquete de pruebas | Markdown en GitHub | A |
| Revisión de compuerta | Aprobar el paso de fase | Fabian | Docente (aprueba) y equipo | En cada compuerta H0–H3 | Revisión en clase y PDF en Canvas | S |
| Validación con usuarios | Confirmar requisitos y facilidad de uso | Marjorie | Arrendador piloto y estudiantes (C) | Al cerrar 1.2.1 y en la demo de H2 | Reunión presencial con demostración | S |
| Consulta de seguridad eléctrica | Autorizar pruebas con carga | Fabian | Resp. seguridad eléctrica (C) | Antes de cada prueba con carga | Reunión presencial y registro en el acta | S |

_Nota._ S = síncrono; A = asíncrono. Las compuertas H0–H3 son las definidas en el dossier de Fase I.

Para los bloqueos críticos definimos cuatro niveles (Tabla 3). Si el paquete bloqueado está en la ruta crítica, que no tiene holgura según nuestro CPM, se salta directamente al nivel 2 al cumplir 24 h.

**Tabla 3.** _Protocolo de escalamiento ante bloqueos_

| Nivel | Cuándo | Qué se hace | Quién |
|---|---|---|---|
| 0 | Al detectar el bloqueo | Se etiqueta el issue como “bloqueado” en GitHub Projects y se avisa en WhatsApp qué se necesita y de quién. | R del paquete |
| 1 | 24 h sin solución | Reunión síncrona de 15 minutos por Meet con la A del paquete para acordar una acción y un responsable. | A del paquete y Fabian |
| 2 | 48 h sin solución, o 24 h si el paquete está en la ruta crítica | Se replanifica: se usa holgura o se reasigna la R, y el cambio queda en el acta y en el Gantt. | Fabian (PM) |
| 3 | 72 h, o si afecta el alcance, una compuerta o la seguridad | Se informa al docente por correo institucional y se pide revisión. Si es un tema eléctrico, la prueba se detiene de inmediato (riesgo R06). | Fabian (PM) |

_Nota._ La ruta crítica es 1.1.1 → 1.1.2 → 1.2.1 → 1.2.2 → 1.4.1 → 1.4.2 → 1.4.3 → 1.4.5 → 1.5.1 → 1.5.2 → 1.5.3 (dossier de Fase I).

## 4. Análisis crítico y fundamentación empírica

Hidellaarachchi et al. (2022) revisaron 74 estudios sobre aspectos humanos en la Ingeniería de Requerimientos y encontraron que la comunicación es el aspecto más estudiado. Varios de esos estudios relacionan la poca interacción y la comunicación insuficiente con requisitos de mala calidad. En nuestro registro hay dos riesgos de este tipo: R04 (desacuerdo sobre pago y reserva) y R08 (escasa validación con arrendadores). La RACI los ataca desde el inicio: el arrendador piloto y los estudiantes son C en 1.2.1, es decir, se les consulta antes de cerrar los requisitos y no solo se les informa al final. La fila de validación con usuarios del plan fija además cuándo ocurre esa consulta y quién la convoca.

La revisión también muestra que aspectos individuales como la personalidad o la motivación pueden afectar el proceso para bien o para mal (Hidellaarachchi et al., 2022). No podemos cambiar eso, pero sí quitar ambigüedad. Tenemos un ejemplo propio: el README del repositorio pedía subir el archivo .gan del cronograma como una “acción requerida por el equipo”, sin nombre. El archivo ya se subió, pero el aviso sigue escrito porque nadie quedó a cargo de actualizarlo. Con una sola A por fila y un issue con responsable en GitHub Projects, ese tipo de tarea deja de ser de todos y de nadie.

Das y Gary (2025), en su mapeo de 14 estudios sobre comunicación en equipos ágiles, señalan que los problemas van más allá del medio: aparecen requisitos rígidos, control excesivo del proceso y clientes sin poder de decisión. Recomiendan definir bien el rol del cliente y destacan que la retroalimentación continua construye entendimiento compartido. Nuestro plan sigue esa idea con validaciones síncronas con el arrendador. Pero hay una diferencia consciente: le damos voz (C) y no decisión (A) sobre el alcance, porque en Fase I debemos evitar pedidos como los cobros bancarios reales (R05) y el docente es quien aprueba las compuertas. Asumimos ese costo y lo compensamos consultándolo en los dos momentos en que su opinión cambia el producto.

Por último, Schwalbe (2019) advierte que los canales crecen rápido con cada persona que se suma; en nuestro caso pasan de 3 a 21. Si cada integrante hablara por su cuenta con el docente o el arrendador, cada uno tendría una versión distinta del proyecto. Por eso cada interesado externo tiene un solo emisor (Fabian con el docente y seguridad eléctrica, Marjorie con los usuarios) y las decisiones tomadas en reuniones síncronas quedan en un acta asíncrona en GitHub. El punto débil del plan es la disciplina: si no actualizamos el tablero, la RACI queda solo en el papel. Por eso la revisión del tablero es el primer punto de cada reunión semanal.

## Referencias

Campoverde, F. I., Jiménez, M. L., & Orellana, C. L. (2026). _Dossier ejecutivo — Fase I: Lavadora compartida con pago digital por uso para casas de arriendo estudiantil en Loja_ [Documento académico inédito]. Universidad Internacional del Ecuador.

Das, S., & Gary, K. (2025). _Communication in agile software development: A mapping study_ (arXiv:2504.20186) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2504.20186

Hidellaarachchi, D., Grundy, J., Hoda, R., & Madampe, K. (2022). The effects of human aspects on the requirements engineering process: A systematic literature review. _IEEE Transactions on Software Engineering, 48_(6), 2105–2127. https://doi.org/10.1109/TSE.2021.3051898

Schwalbe, K. (2019). _Information technology project management_ (9th ed.). Cengage Learning.
