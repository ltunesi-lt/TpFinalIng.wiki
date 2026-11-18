# Trotamundos · Iteración 6 (ADD)

## Paso 1 · Confirmar información de requerimientos

Esta iteración incorpora el requerimiento avanzado **Opción B (Asistente Virtual)** de la consigna y cierra la decisión que el ADR-27 había dejado propuesta (ahora *superseded by ADR-28*). El alcance es deliberadamente acotado: el asistente es un **menú numerado determinista** ("elegí 1 para ver tus viajes, 2 para ver el detalle de un viaje…") que, una vez elegida la opción, le pide al usuario los parámetros y ejecuta la funcionalidad básica ya existente. Los casos complejos se derivan a la agencia (opción 6) o los resuelve el usuario desde el panel. La numeración de ADRs continúa desde el ADR-27.

### Propósito, constraints y concerns

**Propósito.** Ofrecer un primer nivel de soporte interactivo que resuelva consultas de estado y problemas menores sin costo variable por mensaje y sin que datos personales salgan a terceros, y que derive a la agencia lo que no pueda resolver, sosteniendo los picos por disrupción (S1) sin afectar al panel.

**Constraints**

| Constraint | Origen |
|---|---|
| Sin modelo de lenguaje ni proveedor externo en el camino del chat | Decisión del equipo (ADR-28) |
| Sin infraestructura nueva: el chat corre dentro de los nodos de aplicación existentes | Complejidad operativa de una startup; ADR-01, ADR-03 |
| El prototipo no implementa interfaz gráfica: el chat se ejercita por `POST /api/v1/chat`, con colección de pruebas (Postman o curl) y tests automatizados | Alcance acotado del prototipo |
| Capas con dependencias estrictas y casos de uso existentes reutilizados sin cambios | ADR-01, ADR-02 |
| Servidor sin estado de diálogo, multirregión con escritor único | ADR-03, ADR-15 |
| Textos localizados con los catálogos `es` y `en` | ADR-20 |

**Concerns**

| Concern | Tratamiento |
|---|---|
| Autenticación de usuarios: ninguna iteración la diseñó y el chat depende de un `user_id` confiable | ADR-34 (propuesto) |
| Privacidad del texto libre que escribe el usuario | ADR-32 |
| Aislamiento en picos: el chat aparece cuando el sistema está más cargado | ADR-31 |
| Desvío respecto de la consigna: la Opción B menciona "reprogramaciones" y el chat las deriva a la agencia en lugar de ejecutarlas | ADR-33; a confirmar con la cátedra |
| Rigidez del menú frente a un asistente conversacional | ADR-28 (disparador de reevaluación) |

### Requerimientos y drivers

Los drivers de esta iteración se derivan de la incorporación del chat y de los drivers heredados que el chat puede afectar (SEC2, S1, M2).

| ID | Requerimiento | Origen | Driver | Tratamiento en la Iteración 6 |
|---|---|---|---|---|
| Avanzado B | Asistente virtual como primer nivel de soporte interactivo | Consigna; ADR-27 (propuesto) | CHAT1, CHAT2 | Menú numerado determinista, sin modelo de lenguaje (ADR-28); alcance del catálogo (ADR-33) |
| RF-03 | Consulta del panel de viajes | Iteraciones 1 y 3 | CHAT1, SEC4 | Acciones 1 a 3 reutilizan `TripQueryUseCase` (ADR-29) |
| RF-05 | Ciclo de vida del viaje | Iteración 5 (ADR-25) | SEC4 | Acción 4 reutiliza `TripCommandUseCase` (archivar y desarchivar) |
| RF-07 | Notificación de cambios | Iteración 5 (ADR-24) | — | Acción 5 solo consulta preferencias; el chat no envía notificaciones |
| RF-06 / U2 | Resolución de problemas con la agencia | Iteración 3 (ADR-12) | — | Acción 6 reutiliza `AgencySupportUseCase`; es el único camino de derivación (ADR-33) |
| M2 | Internacionalización | Iteración 4 (ADR-20) | CHAT2 | Textos del menú en los catálogos `es` y `en` existentes |
| S1 / A2 | Pico por disrupción y fallas de terceros | Iteraciones 1 y 2 | CHAT3 | Aislamiento del chat: rate limiting, load shedding prioritario y timeouts (ADR-31) |
| — | Autenticación de usuarios (pendiente de la Iteración 5) | Iteración 5 | SEC4 | Proveedor de identidad externo y tokens de vida corta validados en el gateway (ADR-34, propuesto) |

**Entradas heredadas**

- Capas con dependencias estrictas y puertos definidos en el dominio (ADR-01, ADR-02).
- Casos de uso del panel, edición, compartir y agencia (ADR-09, ADR-12, ADR-13); archivado y notificaciones (ADR-24, ADR-25).
- Rate limiting y load shedding en el API Gateway (ADR-04); circuit breaker por instancia (ADR-07).
- Catálogos de mensajes localizados (ADR-20) y observabilidad con OpenTelemetry (ADR-21).
- Capas de aplicación sin estado y multirregión con escritor único (ADR-03, ADR-15).

**Decisiones previas que esta iteración refina**

| Decisión previa | Refinamiento |
|---|---|
| ADR-27 (requerimientos avanzados diferidos, propuesto) | Se resuelve: se elige la Opción B y el ADR-27 pasa a *superseded by ADR-28*; la Opción A (recomendador) sigue fuera del alcance |
| ADR-04 (load shedding en el gateway) | El chat se agrega como la clase de tráfico de menor prioridad: se descarta primero ante un pico (ADR-31) |
| ADR-12 (agencia con puerto propio) | Se reutiliza sin cambios como acción 6 del menú |
| ADR-20 (localización) | Menú y mensajes del bot usan los mismos catálogos `es` y `en` |
| ADR-21 (observabilidad) | Se agregan métricas del chat sin datos personales (ADR-32) |

## Paso 2 · Elementos del sistema a refinar

| Capa | Elemento a refinar | Motivo y ajuste |
|---|---|---|
| Presentación | Panel web y app móvil | Widget de chat que muestra el menú, envía la opción o el parámetro y conserva el estado del diálogo (CHAT1, ADR-30). En el prototipo se reemplaza por una colección de pruebas contra el endpoint |
| Presentación | API Gateway / BFF | Validación del token de sesión (ADR-34); nueva ruta de chat con rate limiting por usuario y prioridad baja en el load shedding (CHAT3) |
| Aplicación | `ChatUseCase` (nuevo) y registro de acciones | Interpreta la entrada, valida parámetros y ejecuta la acción llamando a los casos de uso existentes (CHAT2, SEC4) |
| Aplicación | Catálogos de mensajes del servidor | Se suman las claves del menú y de los mensajes del bot (ADR-20) |
| Dominio | `ChatAction`, `ChatState`, `ParamSpec` | Modelo del diálogo: qué acciones existen, qué parámetros piden y en qué paso está la conversación |
| Infraestructura e Integración | Sin elementos nuevos | El chat no agrega almacenes, colas ni proveedores externos; solo se suman métricas al colector existente |

**Objetivos de la iteración**

- Responder el menú y los pedidos de parámetros en ≤ 300 ms (p95) y ejecutar una acción de lectura en ≤ 800 ms (p95), sin llamadas a terceros en el camino (CHAT1).
- Agregar una opción nueva al menú en ≤ 1 día-persona, sin modificar el motor del chat ni los casos de uso existentes (CHAT2).
- Que la saturación o la caída del chat no degrade el panel (P2) en más de 5 % (CHAT3).
- Ejecutar el 100 % de las acciones con la identidad del usuario autenticado, con 0 accesos a viajes de otros usuarios y 0 datos personales en los logs del chat (SEC4).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| SEC4 | Un usuario usa el chat para consultar o modificar un viaje; otro intenta usar un identificador ajeno o un estado manipulado | (H, M) | 0 acciones sin sesión autenticada; 0 accesos a recursos de otro usuario; 0 datos personales en logs y métricas |
| CHAT1 | El usuario abre el chat, elige una opción y entrega los parámetros | (M, M) | Menú y pedido de parámetros ≤ 300 ms (p95); acción de lectura ≤ 800 ms (p95); acción completa en ≤ 3 interacciones |
| CHAT2 | El Product Owner pide una opción nueva en el menú | (M, M) | ≤ 1 día-persona; 0 cambios en `ChatUseCase` y en los casos de uso existentes |
| CHAT3 | Pico por disrupción masiva (S1) con ráfaga de mensajes al chat | (M, M) | Degradación del p95 del panel ≤ 5 % con el chat al 10× de su carga normal (≈ 670 req/s normales, ≈ 6 700 req/s en la prueba); el chat se descarta antes que cualquier otro tráfico |
| M2 (heredado) | Alta de un idioma nuevo | (M, M) | El menú del chat se localiza solo con recursos de idioma, sin cambios de código |

### Dimensionamiento del chat (supuestos a validar en el prototipo)

| Supuesto | Valor | Fuente |
|---|---|---|
| Usuarios activos por semana | 2 M | Consigna |
| Usuarios con el chat abierto en el pico de una disrupción | 5 % de 2 M = 100 000 | Supuesto del equipo |
| Mensajes por usuario con el chat abierto | 4 por minuto | Supuesto del equipo |
| Carga pico del chat | 100 000 × 4 = 400 000 msg/min ≈ 6 700 req/s | Cálculo |
| Tamaño máximo del `state` | < 1 KB, con a lo sumo 10 viajes en las opciones | ADR-30 |
| Carga normal del chat | 6 700 / 10 ≈ 670 req/s | Cálculo (supone que el pico es 10× lo normal) |
| Carga sobre las réplicas en el pico | Solo el mensaje de resultado toca la base (1 de cada 3 mensajes: menú, parámetro, resultado) ≈ 2 200 req/s | Cálculo |
| Carga de la prueba de CHAT3 | 10× la carga normal (≈ 6 700 req/s), más ráfaga S1 | Medida de CHAT3 |

Las cifras de carga normal y de carga sobre las réplicas son supuestos a validar con k6.

Con ≈ 2 200 req/s que llegan a la réplica regional en el pico (el menú y el pedido de parámetros se resuelven sin consultar la base) y ≈ 6 700 req/s de entrada en el gateway con un `state` de hasta 1 KB, el tráfico adicional es del orden de 6,7 MB/s de entrada: no justifica nodos dedicados, pero sí el descarte prioritario (ADR-31).

## Paso 4 · Conceptos de diseño

### Decisión A · Tipo de asistente: menú numerado determinista (CHAT1, SEC4, CHAT3) → ADR-28

**Problema:** hay que elegir cómo interpreta el asistente lo que pide el usuario. El sistema tiene 15 M de cuentas y 2 M de usuarios activos por semana, maneja datos personales y debe sostener picos.

| Alternativa | Descripción | Latencia y costo a escala | Privacidad (SEC4) | Determinismo y pruebas | Complejidad |
|---|---|---|---|---|---|
| Alt-A1. Modelo de lenguaje externo (por ejemplo Gemini) con llamado a funciones | El mensaje libre se envía al modelo, que elige la función y los parámetros | Latencia de uno o varios segundos y costo por mensaje; suma un proveedor externo que puede fallar (A2) | Datos del viaje y del usuario salen hacia un tercero; riesgo de inyección de instrucciones | Respuestas no deterministas, difíciles de verificar al 100 % | Alta |
| Alt-A2. Detección de intención por palabras clave | Se buscan términos en texto libre ("estado", "viaje", "cancelar") y se responde con frases fijas | Muy baja latencia y costo nulo | Sin salida de datos | Determinista pero frágil: falsos positivos y negativos | Baja |
| Alt-A3. Menú numerado con pedido de parámetros paso a paso | El bot muestra opciones numeradas; el usuario elige un número y luego responde los parámetros que se le piden | Muy baja latencia y costo nulo; no hay llamadas externas | Sin salida de datos | Totalmente determinista y verificable con tests | Baja |

**Decisión: Alt-A3.** Cumple los drivers sin sumar dependencias externas y es verificable de punta a punta. El texto libre no se interpreta: cualquier mensaje que no sea una opción válida devuelve el menú. Como camino de evolución, el registro de acciones de la Decisión B puede exponerse como herramientas de un modelo de lenguaje sin cambiar los casos de uso (disparador: más del 30 % de los mensajes de un mes no corresponden a ninguna opción).

### Decisión B · Cómo el chat invoca la funcionalidad: registro de acciones sobre los casos de uso (CHAT2, SEC4) → ADR-29

**Problema:** hay que conectar cada opción del menú con la funcionalidad existente sin duplicar reglas de negocio y sin abrir un camino que se salte las validaciones de autorización.

| Alternativa | Descripción | Modificabilidad | Seguridad | Complejidad |
|---|---|---|---|---|
| Alt-B1. El chat llama por HTTP a los endpoints REST propios | El `ChatUseCase` hace requests al propio API | Media: cada acción depende del formato HTTP | Hay que reemitir la credencial del usuario hacia el propio API | Media: agrega un salto de red por acción |
| Alt-B2. Registro de acciones que invoca los casos de uso | Cada opción es una entrada `ChatAction` (id, clave de etiqueta, esquema de parámetros, ejecutor) que llama al caso de uso existente | Alta: una opción nueva es una entrada nueva en el registro | Alta: la identidad del usuario viaja como parámetro del caso de uso, igual que en el endpoint | Baja |
| Alt-B3. Microservicio de chat separado | El chat corre como servicio propio y llama al API | Alta | Media: nueva superficie de autenticación entre servicios | Alta: más operación para una startup |

**Decisión: Alt-B2.** Cada opción del menú corresponde a un endpoint ya documentado, pero el chat invoca el caso de uso que ese endpoint también usa, dentro del mismo proceso y con el `user_id` de la sesión.

**Catálogo inicial de acciones.** Solo funcionalidad básica y de bajo riesgo:

| Opción | Acción | Endpoint equivalente | Caso de uso | Parámetros que pide el bot |
|---|---|---|---|---|
| 1 | Ver mis viajes activos | `GET /api/v1/trips?status=ACTIVE` | `TripQueryUseCase` | Ninguno |
| 2 | Ver el detalle de un viaje | `GET /api/v1/trips/{id}` | `TripQueryUseCase` | Número del viaje (de la lista numerada que el bot muestra al elegir la opción) |
| 3 | Ver mi historial de viajes archivados | `GET /api/v1/trips?status=ARCHIVED` | `TripQueryUseCase` | Ninguno |
| 4 | Archivar o desarchivar un viaje | `POST /api/v1/trips/{id}/archive` y `/unarchive` | `TripCommandUseCase` | Número del viaje y acción (archivar o desarchivar) |
| 5 | Ver mis preferencias de notificación | `GET /api/v1/notification-preferences` | `NotificationUseCase` | Ninguno |
| 6 | Pedir ayuda a la agencia | `POST /api/v1/agency/support` | `AgencySupportUseCase` | Número del viaje y mensaje breve |
| 0 | Volver al menú | — | — | — |

**Notas del catálogo.** Las opciones 2, 4 y 6 muestran primero la lista numerada de viajes (hasta 10) y guardan el mapeo número → id en `state.opts`. En la opción 4, el ejecutor lee la `version` vigente del viaje en el servidor justo antes de ejecutar (control optimista, ADR-09 y ADR-25); el `state` no la lleva.

### Decisión C · Estado del diálogo: lo conserva el cliente (CHAT3, A1) → ADR-30

**Problema:** el flujo "elegir opción y luego entregar parámetros" tiene varios pasos. Las capas de aplicación son sin estado y se replican en varias regiones (ADR-03, ADR-15), por lo que hay que decidir dónde vive el paso actual de la conversación.

| Alternativa | Descripción | Tolerancia a failover y escala | Carga sobre el escritor | Complejidad |
|---|---|---|---|---|
| Alt-C1. Estado en memoria de la instancia | La instancia recuerda en qué paso está cada usuario | Baja: se pierde ante reinicio, despliegue Blue/Green o failover | Nula | Baja |
| Alt-C2. Tabla `chat_sessions` en PostgreSQL | Cada mensaje lee y escribe el paso en la base | Alta | Alta: escribe en el primario en cada mensaje, con ≈ 6 700 mensajes por segundo en el pico (S1) | Media |
| Alt-C3. Estado devuelto al cliente y reenviado en cada mensaje | El servidor responde con `state` (paso, acción, parámetros acumulados, opciones numeradas) y el cliente lo reenvía | Alta: cualquier instancia de cualquier región atiende el mensaje | Nula | Baja |

**Decisión: Alt-C3.** Mantiene el servidor sin estado. El `state` es pequeño (menos de 1 KB, con a lo sumo 10 viajes en las opciones numeradas) y **no es una credencial**: aunque el cliente lo manipule, cada acción se autoriza de nuevo contra el `user_id` de la sesión dentro del caso de uso, por lo que no hay escalamiento de privilegios. Los parámetros se validan en cada paso con el `ParamSpec`.

El `state` guarda únicamente `{v, step, action, params, opts:[{n, id}], tries}`: el mapeo número → id de viaje, sin títulos (los títulos viajan en `reply`). Una request con `state` nulo, vencido o malformado se trata como apertura del chat y devuelve el menú (200), sin revelar el motivo. Un `state` viejo reenviado solo repite un paso del propio usuario; la opción 6, que tiene efecto externo, se protege con idempotencia (Decisión F).

**Máquina de estados del diálogo**

```mermaid
stateDiagram-v2
    [*] --> MENU: el usuario abre el chat
    MENU --> AWAITING_PARAMS: elige una opción que pide parámetros
    MENU --> EXECUTING: elige una opción sin parámetros
    MENU --> MENU: mensaje fuera del menú, se repite el menú
    AWAITING_PARAMS --> AWAITING_PARAMS: parámetro inválido, se vuelve a pedir
    AWAITING_PARAMS --> EXECUTING: todos los parámetros válidos
    AWAITING_PARAMS --> MENU: el usuario elige 0 o supera 3 intentos
    EXECUTING --> MENU: resultado o error mostrado, vuelve el menú
```

### Decisión D · Aislamiento del chat en picos (CHAT3) → ADR-31

**Problema:** en una disrupción masiva (S1) los usuarios abren el chat justo cuando el sistema está más cargado, y el chat comparte nodos y base con el panel y la ingesta.

| Alternativa | Descripción | Efecto sobre el panel en un pico | Complejidad |
|---|---|---|---|
| Alt-D1. Sin tratamiento especial | El chat compite igual que cualquier otro tráfico | El chat puede degradar P2 y la ingesta | Baja |
| Alt-D2. Rate limiting por usuario, prioridad baja en el load shedding y timeout por acción | El gateway limita mensajes por usuario y descarta primero el chat; cada acción tiene un plazo máximo | El chat se sacrifica antes que el panel | Baja |
| Alt-D3. Pool de nodos dedicado al chat | Despliegue separado con escalado propio | Aislamiento total | Alta: más infraestructura para una funcionalidad básica |

**Decisión: Alt-D2.** Reutiliza las tácticas del ADR-04 sin sumar infraestructura. Medidas concretas:

- Rate limiting por usuario (20 mensajes por minuto) y por IP (300 mensajes por minuto, valor inicial a validar: con NAT compartido un límite bajo bloquearía a usuarios legítimos).
- El load shedding descarta el chat primero. El gateway no tiene los catálogos i18n, por lo que responde 503 con `Retry-After` y código `chat.busy`; el cliente muestra el texto localizado que sugiere usar el panel (ADR-20).
- Timeout de 2 s por acción, que el chat pasa como deadline al caso de uso; en la opción 6 el intento síncrono tiene un tope de 1,5 s (menor que los 5 s del `AgencyAdapter`, ADR-12) y, al vencer, se encola `AGENCY_SUPPORT` y se devuelve el ticket provisional en lugar de un error. Las lecturas salen de la réplica regional y las acciones con efecto (4 y 6) respetan las reglas de sus casos de uso (control optimista, circuit breaker de la agencia).

### Decisión E · Privacidad del texto libre: logs sin contenido y validación de entrada (SEC4) → ADR-32

**Problema:** el chat recibe texto libre que puede contener datos personales. Hay que decidir qué se registra y cómo se valida la entrada antes de que llegue a los casos de uso.

| Alternativa | Descripción | Privacidad | Capacidad de depurar |
|---|---|---|---|
| Alt-E1. Registrar el mensaje completo | Logs con el texto del usuario | Nula: datos personales en logs | Alta |
| Alt-E2. Registrar con enmascarado automático | Se detectan y ocultan patrones de datos personales | Media: siempre hay falsos negativos | Media |
| Alt-E3. No registrar el texto y validar por tipo y longitud | Solo se guardan id de acción, resultado y latencia; `ParamSpec` valida antes del caso de uso | Alta | Media: se depura con `trace_id` y casos sintéticos |

**Decisión: Alt-E3.** Los mensajes se limitan a 500 caracteres; los identificadores de usuario se enmascaran como en el resto del sistema (ADR-21). El único texto libre que sale del chat es el mensaje de la opción 6, que viaja a la agencia y no a los logs. El gateway, el APM y el WAF tampoco registran el body de las requests al chat, y las respuestas de error no devuelven el texto del usuario.

### Decisión F · Alcance del catálogo y derivación de casos complejos (Avanzado B) → ADR-33

**Problema:** la consigna pide un chatbot que gestione reprogramaciones, consultas de estado y problemas menores y delegue a la agencia solo los casos complejos. El sistema no expone una operación de reprogramación sobre proveedores: la ejecuta el proveedor o la agencia, y el usuario solo edita sus reservas manualmente (ADR-13).

| Alternativa | Qué cubre | Riesgo |
|---|---|---|
| Alt-F1. Solo consultas | Opciones 1, 2, 3 y 5 | No deriva a la agencia: incumple la parte de delegación |
| Alt-F2. Consultas, archivar y derivación a la agencia | Opciones 1 a 6 | El chat no reprograma por sí mismo: desvío explícito de la consigna |
| Alt-F3. Lo anterior más edición de reservas | Capturar varios campos y confirmar un efecto difícil de revertir desde un menú numerado | Mayor superficie de error y de autorización |

**Decisión: Alt-F2.** No se exponen: alta o edición de reservas, compartir itinerarios, conexión de buzones por OAuth, cancelaciones y reprogramaciones, y cualquier operación con varios campos o con efecto difícil de revertir. Si el usuario escribe algo fuera del menú, el bot responde que no puede resolverlo, muestra el menú y le indica que puede hacerlo desde el panel o pedir ayuda con la opción 6. Si la cátedra exige que el chat modifique reservas, se agrega una `ChatAction` con confirmación en dos pasos, sin cambiar el motor.

**Protección de la opción 6 ante reenvíos.** Como reenviar un `state` viejo con la opción 6 tendría efecto externo (solicitudes duplicadas a la agencia), la tarea usa `idempotency_key = agency:{user_id}:{trip_id}:{hash(mensaje)}:{ventana de 10 min}` (ADR-16) y rige un límite propio de 3 solicitudes por viaje por hora (ADR-31).

### Decisión G · Autenticación de usuarios (SEC4, pendiente de la Iteración 5) → ADR-34 (propuesto)

**Problema:** todos los endpoints, incluido el chat, dependen de un `user_id` confiable y ninguna iteración diseñó cómo se obtiene.

| Alternativa | Descripción | Complejidad y riesgo |
|---|---|---|
| Alt-G1. Autenticación propia con contraseña y sesiones en PostgreSQL | Hash de contraseñas y una consulta a la base por request | Custodia de contraseñas; carga sobre el escritor en picos |
| Alt-G2. Proveedor de identidad externo (OIDC) y tokens de vida corta validados en el gateway | El gateway valida la firma y propaga el `user_id` | Dependencia externa; sin revocación inmediata dentro del vencimiento |
| Alt-G3. Solo inicio de sesión social | Sin cuenta propia | Depende de cada red; excluye a quien no tenga cuenta social |

**Decisión propuesta: Alt-G2**, a confirmar por el equipo. En el prototipo puede sustituirse por un token firmado de prueba emitido por un componente simulado, manteniendo el mismo contrato en el gateway.

Condiciones de la propuesta: el token incluye `sub` (user_id) y `email` (necesario para SEC2). Cada región cachea las claves públicas del IdP (JWKS), con el refresco fuera del camino de la request; la caída del IdP impide nuevos logins pero no invalida los tokens vigentes. Como el IdP compromete A1 (≤ 5 min/mes), se exige una disponibilidad ≥ 99,99 % o se acepta el riesgo explícitamente. La decisión debe resolverse antes de consolidar en los ADR generales.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad | Decisión |
|---|---|---|---|
| Presentación | Widget de chat (web y móvil) | Mostrar el menú, enviar la entrada del usuario, conservar el `state` entre mensajes y traducir `chat.busy` con sus recursos de idioma (fuera del alcance del prototipo) | A, C |
| Presentación | API Gateway / BFF | Validar el token de sesión, aplicar rate limiting por usuario y por IP, y descartar el chat primero ante sobrecarga (503 `chat.busy` con `Retry-After`) | D, G |
| Aplicación | `ChatUseCase` | Interpretar la entrada según el `state`, validar parámetros, ejecutar la acción y componer la respuesta localizada | A, B, C, E |
| Aplicación | Registro de acciones del chat | Mantener el catálogo de `ChatAction` y sus ejecutores sobre los casos de uso existentes | B, F |
| Aplicación | Catálogos de mensajes del servidor | Textos del menú y de los mensajes del bot en `es` y `en` | A |
| Dominio | `ChatAction`, `ParamSpec` | Definición declarativa de una opción: id, clave de etiqueta, parámetros, tipo y validación | B, E |
| Dominio | `ChatState` | Paso del diálogo, acción elegida, parámetros acumulados y opciones numeradas | C |
| Infraestructura e Integración | Instrumentación OpenTelemetry (existente) | Métricas del chat sin contenido de mensajes | E |

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
|---|---|---|
| `POST /api/v1/chat` | Widget de chat → `ChatUseCase` | Recibe `{message ≤ 500, lang, state o null}` y devuelve `{reply, options:[{n,label}], state, escalated}`. `state` y `options` son campos nuevos respecto del esqueleto del prototipo; `escalated` es `true` cuando la solicitud a la agencia quedó registrada (enviada o encolada), con el ticket en `reply`. Requiere token de sesión válido (ADR-34) |
| Registro de acciones | `ChatUseCase` → ejecutores | Cada ejecutor recibe el `user_id` de la sesión y los parámetros validados, y llama al caso de uso correspondiente |
| `TripQueryUseCase`, `TripCommandUseCase`, `NotificationUseCase`, `AgencySupportUseCase` | Registro de acciones → Aplicación | Casos de uso existentes, sin cambios |
| Catálogos i18n | `ChatUseCase` → catálogos | Claves `chat.menu.*`, `chat.prompt.*`, `chat.result.*` y `chat.error.*` por idioma (detalle más abajo) |

### Contrato de `POST /api/v1/chat`

- **Request:** `Authorization: Bearer …` y `{message ≤ 500, lang, state | null}`.
- **Response 200:** `{reply, options:[{n,label}], state, escalated}`.
- **`escalated`:** vale `true` cuando la solicitud a la agencia quedó registrada, ya sea enviada o encolada. El ticket va en `reply`.

| Código | Caso |
|---|---|
| 200 | Opción inválida, timeout de la acción o más de 3 intentos: se devuelve el menú con `chat.error.*`. También `state` nulo, vencido o malformado (apertura del chat). |
| 400 | `message` > 500 caracteres. |
| 401 | Token ausente, vencido o inválido. |
| 429 | Rate limit, con `Retry-After`. |
| 503 | `chat.busy`, por load shedding en el gateway, con `Retry-After`. |

**Claves i18n:** `chat.menu.title`, `chat.menu.option.{id}`, `chat.prompt.trip_number`, `chat.prompt.archive_action`, `chat.prompt.message`, `chat.result.*`, `chat.error.{invalid_option, not_found, timeout, too_many_attempts}` y `chat.busy` (esta última, solo en el cliente, porque el gateway no tiene los catálogos del servidor).

**Nota sobre el prototipo:** el esqueleto de código adjunto expone `POST /api/chat` y resuelve las respuestas con palabras clave. La documentación lo describe como `POST /api/v1/chat` con menú numerado, que es la decisión de esta iteración; el prototipo se alinea cuando se implemente el menú.

## Vista 1 · Módulos: el chat dentro de las capas

```mermaid
---
title: Vista de módulos (capas y usos) · Trotamundos · Iteración 6
---
flowchart TB
    subgraph PRES["Capa de Presentación · refinada"]
        CW["Widget de chat web y móvil<br/>menú y estado del diálogo<br/>CHAT1"]
        GW["API Gateway / BFF<br/>token de sesión, rate limiting y load shedding<br/>CHAT3, SEC4"]
    end

    subgraph APP["Capa de Aplicación · refinada"]
        CU["ChatUseCase<br/>interpreta opción o parámetro<br/>CHAT1, CHAT2"]
        REG["Registro de acciones<br/>una entrada por opción del menú<br/>CHAT2"]
        NI["Catálogos de mensajes del servidor<br/>heredado, se suman claves del chat"]
        TQ["TripQueryUseCase<br/>heredado"]
        TC["TripCommandUseCase<br/>heredado"]
        NU["NotificationUseCase<br/>heredado"]
        AS["AgencySupportUseCase<br/>heredado"]
    end

    subgraph DOM["Capa de Dominio · refinada"]
        CA["ChatAction<br/>ParamSpec"]
        CS["ChatState"]
        TLP{{"TelemetryPort<br/>heredado"}}
        ASP{{"AgencyServicePort<br/>heredado"}}
        TRP{{"TripRepositoryPort<br/>propuesto en la Iteración 3"}}
        NPP{{"Puerto de preferencias de notificación<br/>repositorio de lectura"}}
    end

    subgraph INF["Capa de Infraestructura e Integración · sin cambios"]
        OT["Instrumentación OpenTelemetry"]
        AGA["AgencyAdapter con circuit breaker"]
        REPO["Repositorios PostgreSQL<br/>réplica regional y escritor"]
    end

    CW --> GW
    GW --> CU
    CU --> REG
    CU --> NI
    CU --> CS
    CU --> TLP
    REG --> CA
    REG --> TQ
    REG --> TC
    REG --> NU
    REG --> AS
    AS --> ASP

    OT -. "implementa" .-> TLP
    AGA -. "implementa" .-> ASP
    REPO -. "implementa" .-> TRP
    REPO -. "implementa" .-> NPP
    TQ --> TRP
    TC --> TRP
    NU --> NPP

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef nuevo fill:#e3f2fd,stroke:#1565c0,color:#000;
    classDef heredado fill:#f5f5f5,stroke:#777,color:#000;
    class TLP,ASP,TRP,NPP puerto;
    class CW,CU,REG,CA,CS nuevo;
    class GW,NI,TQ,TC,NU,AS,OT,AGA,REPO heredado;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. La dependencia va hacia la capa inferior o hacia un puerto del dominio |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (ADR-01 y ADR-02) |
| Hexágono (fondo amarillo) | Puerto definido por el dominio, heredado de iteraciones anteriores |
| Fondo azul | Módulo nuevo en esta iteración |
| Fondo gris | Módulo heredado de las Iteraciones 1 a 5 |
| Etiquetas CHAT1, CHAT2, CHAT3, SEC4 | Driver que sostiene el módulo |

**Qué cambia respecto de la Iteración 5**

- Se agregan el widget de chat, `ChatUseCase` y el registro de acciones; el dominio suma `ChatAction`, `ParamSpec` y `ChatState`.
- El chat no agrega puertos propios: invoca casos de uso de la misma capa, por lo que no necesita inversión de dependencias adicional. Se explicitan `TripRepositoryPort` (propuesto en la Iteración 3) y un puerto de repositorio de preferencias de notificación, para que `TripQueryUseCase`, `TripCommandUseCase` y `NotificationUseCase` no dependan de `REPO` directamente (ADR-01).
- No hay cambios en infraestructura: el chat no persiste nada y reutiliza repositorios, adaptador de agencia y telemetría.

---

## Vista 2 · Componentes y conectores: chat en tiempo de ejecución

```mermaid
---
title: Vista de componentes y conectores (runtime) · Chat · Trotamundos · Iteración 6
---
flowchart LR
    CLI["Widget de chat<br/>web y móvil<br/>conserva el state"]
    GW["API Gateway / BFF<br/>token de sesión, rate limiting por usuario<br/>load shedding: el chat se descarta primero"]

    subgraph NODO["Nodo de aplicación · sin estado"]
        CU["ChatUseCase"]
        REG["Registro de acciones"]
        CAT["Catálogos i18n es y en"]
        TQ["TripQueryUseCase"]
        TC["TripCommandUseCase"]
        NU["NotificationUseCase<br/>solo lectura"]
        AS["AgencySupportUseCase"]
        CB["Circuit breaker<br/>AgencyAdapter"]
    end

    REP[("Réplica de lectura regional")]
    PRI[("PostgreSQL escritor<br/>incluye tabla de tareas")]
    AGE["Agencia preferida"]
    OTEL["Colector OpenTelemetry"]

    CLI -->|"POST chat<br/>message, lang, state"| GW
    GW -->|"solicitud con user_id de la sesión"| CU
    CU --> CAT
    CU --> REG
    REG -->|"acciones 1, 2, 3"| TQ
    REG -->|"acción 4"| TC
    REG -->|"acción 5"| NU
    REG -->|"acción 6"| AS

    TQ -->|"lecturas"| REP
    NU -->|"lecturas"| REP
    TC -->|"escritura con control optimista"| PRI
    AS -->|"contexto del viaje"| CB
    CB -->|"HTTP"| AGE
    AS -. "timeout o circuito abierto:<br/>tarea AGENCY_SUPPORT y ticket provisional" .-> PRI

    CU -. "métricas sin contenido del mensaje" .-> OTEL
    GW -. "mensajes descartados por load shedding" .-> OTEL
    CU -->|"reply, options, state, escalated"| CLI
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha punteada | Ruta degradada o canal de observación; la solicitud a la agencia no se pierde |
| Cilindro | Almacén de datos |
| Subgrafo | Componentes que corren juntos en el mismo proceso |

| Componente | Responsabilidad | Driver |
|---|---|---|
| Widget de chat | Conservar el `state` y reenviarlo en cada mensaje | CHAT3, ADR-30 |
| API Gateway | Validar la sesión, limitar mensajes por usuario y descartar el chat antes que el resto del tráfico | CHAT3, SEC4 |
| `ChatUseCase` | Resolver el paso del diálogo y componer la respuesta localizada | CHAT1 |
| Registro de acciones | Traducir la opción elegida en una llamada a un caso de uso con el `user_id` de la sesión | CHAT2, SEC4 |
| Casos de uso heredados | Aplicar autorización, reglas de negocio y control optimista como en cualquier otro endpoint | SEC4 |

---

## Vista 3 · Despliegue: sin nodos nuevos

```mermaid
---
title: Vista de despliegue (asignación) · Chat · Trotamundos · Iteración 6
---
flowchart TB
    USR["Usuarios web y móvil"]
    DNS["DNS global con health checks"]

    subgraph REA["Región A · escritora"]
        LBA["Balanceador regional<br/>rate limiting y load shedding"]
        subgraph A1Z["Zona de disponibilidad 1"]
            NA1["Nodo de aplicación<br/>API, workers, breakers, agente OTel<br/>incluye ChatUseCase"]
            PGA1[("PostgreSQL escritor")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            NA2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            RLA[("Réplica regional de lectura")]
        end
    end

    subgraph REB["Región B · en espera para escritura"]
        LBB["Balanceador regional"]
        NB1["Nodo de aplicación<br/>incluye ChatUseCase, sin estado"]
        RLB[("Réplica regional de lectura")]
    end

    USR --> DNS
    DNS --> LBA
    DNS -. "failover" .-> LBB
    LBA --> NA1
    LBA --> NA2
    LBB --> NB1
    NA1 -->|"lecturas"| RLA
    NA2 -->|"lecturas"| RLA
    NB1 -->|"lecturas"| RLB
    NA1 -->|"escrituras de acciones 4 y 6"| PGA1
    NB1 -->|"escrituras de región secundaria"| PGA1
```

**Leyenda:** el recuadro de región es la unidad de falla total (A1), el de zona de disponibilidad es una falla parcial; las flechas continuas son tráfico de solicitudes y datos, y la punteada es el failover. El chat corre dentro de los nodos de aplicación existentes, sin nodos, bases ni colas nuevos. Como no guarda estado, sobrevive a un failover de región sin ninguna acción adicional (el cliente simplemente reenvía su `state`).

---

## Vista de comportamiento · Consultar el detalle de un viaje

```mermaid
sequenceDiagram
    actor U as Usuario
    participant W as Widget de chat
    participant G as API Gateway
    participant C as ChatUseCase
    participant R as Registro de acciones
    participant T as TripQueryUseCase
    participant D as Réplica de lectura

    U->>W: "2"
    W->>G: POST chat con message 2 y state MENU
    G->>C: solicitud con user_id de la sesión
    C->>R: busca la acción 2
    R->>T: listar viajes del user_id (hasta 10)
    T-->>R: viajes
    R-->>C: ChatAction con ParamSpec trip_number y lista de viajes
    C-->>W: lista numerada y pedido de número; state AWAITING_PARAMS con opts número a id
    U->>W: "1"
    W->>G: POST chat con message 1 y state AWAITING_PARAMS
    G->>C: solicitud con user_id de la sesión
    C->>R: valida el parámetro contra ParamSpec y traduce el número a id con state.opts
    R->>T: obtener viaje para user_id
    T->>D: lee itinerary_summary
    D-->>T: resumen del viaje
    T-->>R: resumen
    R-->>C: resultado
    C-->>W: texto localizado, menú y state MENU
```

**Leyenda:** las flechas continuas son llamadas y las punteadas son respuestas. El caso de uso aplica la autorización con el `user_id` de la sesión: si el viaje no pertenece al usuario, responde como si no existiera y el chat muestra un mensaje de error localizado y vuelve al menú.

---

## Paso 7 · Verificación y refinamiento

Los criterios se medirán sobre el prototipo o en pruebas de ingeniería; hasta entonces su estado es *pendiente*.

| Driver | Cómo lo cubre el diseño | Criterio de verificación | Método | Estado |
|---|---|---|---|---|
| SEC4 | Acciones ejecutadas por los casos de uso con el `user_id` de la sesión; el `state` no es una credencial (ADR-29, ADR-30) | 0 acciones sin sesión; 0 accesos a viajes de otro usuario aun con un `state` o número de viaje manipulado | Tests de autorización sobre cada acción, incluyendo estados alterados | Pendiente |
| SEC4 | Logs y métricas sin contenido de mensajes (ADR-32) | 0 datos personales ni textos de usuario en logs y métricas del chat | Revisión de logs bajo una corrida con mensajes que contienen datos personales de prueba | Pendiente |
| SEC4 | Token de sesión validado en el gateway (ADR-34, propuesto) | 0 requests al chat con token ausente, vencido o de otro usuario aceptadas | Tests de autorización sobre todos los endpoints | Pendiente |
| CHAT1 | Sin llamadas externas en el camino; lecturas desde la réplica (ADR-28) | Menú ≤ 300 ms y acción de lectura ≤ 800 ms (p95); acción completa en ≤ 3 interacciones | Prueba de carga (k6) sobre `POST /chat` y prueba de usabilidad con las 6 opciones | Pendiente |
| CHAT2 | Registro de acciones declarativo (ADR-29) | Opción de prueba agregada en ≤ 1 día-persona con 0 cambios en `ChatUseCase` y en los casos de uso | Alta cronometrada de una opción nueva | Pendiente |
| CHAT3 | Rate limiting, prioridad baja en el load shedding, timeouts (ADR-31) | Con el chat al 10× de su carga y una ráfaga S1, degradación del p95 del panel ≤ 5 %; el chat se descarta primero | Prueba de carga combinada | Pendiente |
| CHAT3 / A1 | Servidor sin estado de diálogo (ADR-30) | Un diálogo en curso continúa tras un failover de región o un despliegue Blue/Green | Game day y despliegue con conversaciones activas | Pendiente |
| Avanzado B | Catálogo de 6 opciones con derivación a la agencia (ADR-33) | Opción 6 con agencia caída: 100 % de solicitudes encoladas y ticket provisional emitido | Fault injection sobre un mock de agencia | Pendiente |
| M2 | Textos en catálogos | El chat funciona en un idioma de prueba sumando solo recursos | Alta de un idioma de prueba | Pendiente |
| SEC4 / ADR-30 | `state` mínimo `{v, step, action, params, opts, tries}` sin títulos | `state` ≤ 1 KB con 10 viajes; `state` nulo o malformado devuelve el menú (200) | Test unitario | Pendiente |
| U2 / ADR-33 | `idempotency_key` y límite de 3 solicitudes por viaje por hora | Opción 6 repetida con el mismo `state`: 1 sola solicitud a la agencia | Test de idempotencia | Pendiente |
| CHAT1 / ADR-31 | Deadline de 1,5 s en la opción 6 y encolado de `AGENCY_SUPPORT` | Agencia lenta (> 1,5 s): ticket provisional dentro de 2 s | Fault injection | Pendiente |
| CHAT3 / ADR-31 | Gateway responde 503 `chat.busy` y el cliente traduce | 503 `chat.busy` bajo shedding, con el cliente mostrando el texto localizado | Prueba de carga combinada | Pendiente |
| SEC4 / ADR-32 | Gateway, APM y WAF sin body; errores sin texto del usuario | 0 textos de usuario en logs del gateway y APM ni en respuestas de error | Revisión de logs | Pendiente |
| ADR-34 | Claves del IdP cacheadas por región | Claves del IdP cacheadas por región; login caído no invalida tokens vigentes | Fault injection sobre un IdP simulado | Pendiente |

**Trade-offs aceptados**

- El menú numerado es más rígido que una conversación en lenguaje natural: el usuario no puede pedir cosas con sus propias palabras y las operaciones complejas no están disponibles en el chat.
- El chat no ejecuta reprogramaciones: las deriva a la agencia (ADR-33). Es un desvío consciente de la redacción de la consigna.
- Mantener el estado en el cliente evita escribir en el primario por cada mensaje, a cambio de que cada mensaje lleve un estado de hasta 1 KB y de validar todo en el servidor.
- Los casos de uso se invocan dentro del proceso, lo que evita un salto de red y no duplica reglas, pero ata el registro de acciones al despliegue de la aplicación.
- Sin un modelo de lenguaje, no hay costo variable por mensaje ni salida de datos personales a terceros, a costa de menos flexibilidad.
- Sin registrar el texto del usuario no se pueden reproducir conversaciones reales para depurar (ADR-32).
- El límite de 3 solicitudes por viaje por hora en la opción 6 puede frenar a un usuario legítimo con varias consultas urgentes; a cambio evita duplicados y abuso hacia la agencia (ADR-31, ADR-33).
- Con el ADR-34 propuesto, el chat y todos los endpoints dependen de un IdP externo cuya disponibilidad compromete A1 si no se exige ≥ 99,99 % o no se acepta el riesgo.

**Supuestos a confirmar por el equipo**

- La opción 6 (ayuda con la agencia) se incluye como único camino de derivación de casos complejos, reutilizando `AgencySupportUseCase`. Si se prefiere que el bot no derive nada y todo caso complejo quede en manos del usuario, se elimina la entrada del registro sin afectar el resto.
- El desvío respecto de "reprogramaciones" (ADR-33) debe confirmarse con la cátedra.
- Los valores de dimensionamiento del Paso 3 (5 % de usuarios con el chat abierto, 4 mensajes por minuto) son supuestos y deben validarse con el prototipo.
- El esqueleto de código adjunto usa palabras clave y respuestas fijas; esta iteración documenta el menú numerado. Las palabras clave de casos complejos (por ejemplo "cancelar" o "reembolso") pueden mantenerse solo para elegir un mensaje de orientación cuando el usuario escribe fuera del menú.
- La elección de OIDC con tokens de vida corta (ADR-34) está propuesta y falta su confirmación. Si queda `proposed`, el paso a los ADR generales debe llevar el mismo tratamiento que tuvo el ADR-27 en la Iteración 5.
- Valores propuestos a aceptar por el equipo: 300 mensajes por minuto por IP, 3 solicitudes por viaje por hora en la opción 6 y deadline de 1,5 s en el intento síncrono de la opción 6.

**Pendientes identificados**

- Confirmar el ADR-34 (autenticación). Hasta entonces el chat depende de una sesión autenticada y del `user_id` que esa sesión provea.
- Evaluar, con datos de uso, si conviene evolucionar a un modelo de lenguaje sobre el mismo registro de acciones (ADR-28).
- El recomendador (Opción A) permanece fuera del alcance.
- Política de retención y borrado a pedido del usuario (heredada de la Iteración 5).
- Validar con k6 los límites por IP y por viaje (opción 6) y las cifras de carga normal (≈ 670 req/s) y de carga sobre las réplicas (≈ 2 200 req/s).
- Definir la disponibilidad exigida al IdP (≥ 99,99 %) o aceptar el riesgo de forma explícita.

---
[Ver documentacion ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-6)