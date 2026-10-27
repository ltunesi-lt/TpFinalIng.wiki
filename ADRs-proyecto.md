## ADRs de la Iteración 1

Cinco decisiones arquitectónicas salen de esta iteración. Todas figuran como aceptadas.

### ADR-01 · Arquitectura en capas con dependencias estrictas

**Estado:** Aceptada

#### Contexto y planteamiento del problema

Hay que cubrir los escenarios de calidad A1 (caída de región), S1 (pico por disrupción masiva) e I1/M1 (nuevo proveedor con API estándar) con un equipo de startup. Se necesita un estilo arquitectónico simple y trazable.

#### Factores de decisión

- A1 · Disponibilidad (H, H): máximo 5 minutos por mes de inactividad no planificada (BG3).
- S1 · Escalabilidad (H, H): soportar ráfagas sin perder actualizaciones (BG4).
- I1/M1 · Modificabilidad (H, M): sumar proveedores de forma desacoplada (BG6).
- Baja complejidad operativa, adecuada para una startup.
- Facilidad de trazar las decisiones con ADRs.

#### Opciones consideradas

- Capas (N-tier) con regla de dependencias estricta
- Monolito modular
- Microservicios
- Arquitectura orientada a eventos
- Serverless

#### Resultado de la decisión

Opción elegida: **«Capas (N-tier) con regla de dependencias estricta»**, porque es simple, conocida y fácil de trazar con ADRs.

Se definen cuatro capas: Presentación, Aplicación, Dominio e Infraestructura e Integración. Cada capa solo conoce a la inferior. El dominio no depende de nadie y la infraestructura depende del dominio a través de puertos (inversión de dependencias).

Arquitectura Hexagonal (Ports & Adapters) no es excluyente: es una regla de dependencias que se combina con este estilo y se aplica en el [ADR-02](#adr-02).

**Consecuencias**

- Bueno: se gana simplicidad y trazabilidad.
- Bueno: un proveedor nuevo toca solo la capa de integración (modificabilidad media-alta).
- Malo: la escalabilidad es por capa y no por función. Es el principal trade-off aceptado y se compensa con las tácticas de [ADR-03](#adr-03) y [ADR-04](#adr-04).

**Confirmación**

Se verifica en la revisión de dependencias entre paquetes (el dominio no importa a ninguna otra capa) y con las pruebas de cada driver definidas en el [Paso 7](#paso-7--verificación-y-refinamiento).

#### Pros y contras de las opciones

**Capas (N-tier)**

- Bueno: simple, conocido y fácil de trazar con ADRs.
- Bueno: modificabilidad media-alta, un proveedor nuevo toca solo la capa de integración.
- Neutro: disponibilidad media, depende de replicar cada capa y de las tácticas.
- Malo: escala por capa, no por función (escalabilidad media).

**Monolito modular**

- Bueno: modificabilidad media-alta, similar a capas pero organizado por módulos de negocio.
- Malo: escala todo junto (escalabilidad media-baja).
- Neutro: disponibilidad media.

**Microservicios**

- Bueno: alta disponibilidad por aislamiento de fallos, escalan por servicio, modificabilidad alta.
- Malo: mucha complejidad operativa para una startup.

**Arquitectura orientada a eventos**

- Bueno: disponibilidad y escalabilidad altas (absorbe ráfagas), modificabilidad alta.
- Malo: consistencia eventual y más difícil de depurar.

**Serverless**

- Bueno: disponibilidad y escalabilidad altas.
- Malo: dependencia del proveedor cloud y latencia en arranques en frío.
- Neutro: modificabilidad media.

#### Más información

- Iteración 1 (ADD), Pasos 4 y 5: conceptos de diseño y elementos instanciados.
- Relacionados: [ADR-02](#adr-02), [ADR-03](#adr-03), [ADR-04](#adr-04).

---

<a id="adr-02"></a>

### ADR-02 · Puerto `ProviderPort` con adaptadores y modelo canónico

**Estado:** Aceptada

#### Contexto y planteamiento del problema

El escenario I1/M1 exige integrar proveedores nuevos (aerolíneas, hoteles, rentadoras, trenes y buses) de forma desacoplada, para cumplir el business goal BG6 (evolución y ecosistema). ¿Cómo integramos los proveedores externos sin que cada uno afecte al resto del sistema?

#### Factores de decisión

- I1/M1 · Modificabilidad (H, M): un proveedor nuevo no debe cambiar dominio ni aplicación.
- BG6: crecer sumando proveedores e integraciones de forma fluida y desacoplada.
- RF-01: integración con terceros (detalles, actualizaciones y cancelaciones).

#### Opciones consideradas

- Puerto `ProviderPort` en el dominio, con un adaptador por proveedor y modelo canónico
- Integrar cada proveedor directamente en la capa de aplicación

#### Resultado de la decisión

Opción elegida: **«Puerto `ProviderPort` en el dominio, con un adaptador por proveedor y modelo canónico»**, porque es la única que cumple I1/M1 sin tocar dominio ni aplicación.

El dominio define `ProviderPort` sobre un modelo canónico, con contrato versionado (OpenAPI). La infraestructura implementa un adaptador por proveedor y los adaptadores se validan con pruebas de contrato.

**Consecuencias**

- Bueno: un proveedor nuevo es un adaptador nuevo y no cambia dominio ni aplicación.
- Malo: hay que mantener el modelo canónico y las pruebas de contrato.

**Confirmación**

Agregar un proveedor de prueba solo con un adaptador nuevo, sin cambios en dominio ni aplicación. Pruebas de contrato por adaptador.

#### Pros y contras de las opciones

**Puerto `ProviderPort` con adaptadores y modelo canónico**

- Bueno: desacopla el núcleo de cada proveedor.
- Bueno: contrato común versionado y verificable con pruebas de contrato.
- Malo: costo de mantener el modelo canónico y las pruebas de contrato.

**Integración directa en la capa de aplicación**

- Malo: cada proveedor nuevo obliga a modificar la capa de aplicación.
- Malo: acopla la lógica de negocio a las API de terceros.

#### Más información

- Iteración 1 (ADD), Pasos 4 y 6: la interfaz clave es `ProviderPort`, definida por el dominio e implementada por un adaptador por aerolínea, hotel, rentadora, tren, bus y agencia preferida.
- Relacionados: [ADR-01](#adr-01), [ADR-05](#adr-05).

---

<a id="adr-03"></a>

### ADR-03 · Multi-AZ y multirregión con failover automático

**Estado:** Aceptada

#### Contexto y planteamiento del problema

El escenario A1 exige redirigir el tráfico a una región sana manteniendo la persistencia cuando cae una región, con un máximo de 5 minutos por mes de inactividad no planificada (≈ 99,988 %, BG3). ¿Cómo desplegamos Trotamundos para cumplirlo?

#### Factores de decisión

- A1 · Disponibilidad (H, H).
- BG3: acceso global permanente, máximo 5 minutos por mes de inactividad.
- No perder datos ante la caída de una región.

#### Opciones consideradas

- Redundancia multi-AZ y multirregión con failover automático
- Una sola región con varias zonas de disponibilidad

#### Resultado de la decisión

Opción elegida: **«Redundancia multi-AZ y multirregión con failover automático»**, porque una sola región no cubre la caída total de esa región.

Tácticas: capas sin estado, replicación de datos, health checks con failover vía DNS global y despliegue blue/green. Cada capa se replica y el tráfico se redirige a una región sana.

**Consecuencias**

- Bueno: cumple A1.
- Malo: aumenta el costo y la complejidad de replicar datos entre regiones.

**Confirmación**

Simular la caída de una región: el tráfico pasa a otra y no hay pérdida de datos (≤ 5 min/mes de inactividad).

#### Pros y contras de las opciones

**Multi-AZ y multirregión con failover automático**

- Bueno: tolera la caída completa de una región.
- Bueno: failover automático por DNS global y health checks.
- Malo: mayor costo y complejidad de replicación entre regiones.

**Una sola región con varias zonas**

- Bueno: más simple y barata.
- Malo: no cubre la caída total de la región, por lo que no cumple A1.

#### Más información

- Iteración 1 (ADD), Pasos 4, 6 y 7: tácticas de A1, DNS global y health checks, y criterio de verificación.
- Relacionados: [ADR-01](#adr-01), [ADR-04](#adr-04).

---

<a id="adr-04"></a>

### ADR-04 · Absorción de picos con autoescalado, caché y cola de ingesta

**Estado:** Aceptada

#### Contexto y planteamiento del problema

El escenario S1 exige soportar ráfagas simultáneas de consultas y actualizaciones (tormentas, cancelaciones masivas) sin perder datos ni degradar los SLAs (BG4, resiliencia en momentos críticos). ¿Cómo absorbemos esos picos?

#### Factores de decisión

- S1 · Escalabilidad (H, H).
- BG4: no perder actualizaciones ni degradar SLAs.
- RF-03: consulta del panel de viajes (lectura).
- RF-01 y RF-02: ingesta de actualizaciones de proveedores y de correo (escritura).

#### Opciones consideradas

- Autoescalado horizontal por capa, caché distribuida y CDN, cola de ingesta, réplicas de lectura, rate limiting y load shedding
- Escalar solo verticalmente
- Procesar la ingesta de forma síncrona

#### Resultado de la decisión

Opción elegida: **«Autoescalado horizontal por capa, caché distribuida y CDN, cola de ingesta, réplicas de lectura, rate limiting y load shedding»**, porque es la combinación que evita perder actualizaciones en un pico.

La lectura (RF-03) se protege con caché y CDN. La ingesta (RF-01 y RF-02) entra por una cola para no perder actualizaciones. El API Gateway / BFF aplica rate limiting y load shedding.

**Consecuencias**

- Bueno: no se pierden actualizaciones en un pico.
- Malo: aparece cierta latencia en la ingesta.
- Malo: se suma la operación de la cola y la caché (se detalla en las Iteraciones 2 y 3).

**Confirmación**

Prueba de carga con ráfaga de consultas y actualizaciones: no se pierden actualizaciones ni se degradan los SLAs.

#### Pros y contras de las opciones

**Autoescalado horizontal, caché, cola de ingesta y load shedding**

- Bueno: absorbe ráfagas sin perder datos.
- Bueno: protege la lectura con caché y réplicas, y la escritura con la cola.
- Malo: latencia en la ingesta y más componentes que operar.

**Escalar solo verticalmente**

- Malo: tiene un techo y no absorbe ráfagas dramáticas.

**Procesar la ingesta de forma síncrona**

- Malo: en un pico bloquea la API y arriesga perder actualizaciones.

#### Más información

- Iteración 1 (ADD), Pasos 4, 6 y 7: tácticas de S1, interfaces (cola de ingesta, caché y persistencia) y criterio de verificación.
- Refinamiento: Iteración 2 (cola y Task Table para RF-02) e Iteración 3 (resumen JSON para RF-03).
- Relacionados: [ADR-01](#adr-01), [ADR-03](#adr-03).

---

<a id="adr-05"></a>

### ADR-05 · La agencia preferida como un proveedor más

**Estado:** Aceptada

#### Contexto y planteamiento del problema

El requerimiento RF-06 pide resolver problemas con la agencia preferida del usuario. ¿Modelamos la agencia como un caso especial o como un proveedor más?

#### Factores de decisión

- RF-06: resolución de problemas con la agencia preferida.
- I1/M1 · Modificabilidad: reutilizar el mecanismo de integración existente.
- Evitar sumar un módulo aparte que mantener.

#### Opciones consideradas

- Modelar la agencia como un proveedor con el mismo contrato `ProviderPort`
- Un módulo específico para la agencia, fuera del contrato común

#### Resultado de la decisión

Opción elegida: **«Modelar la agencia como un proveedor con el mismo contrato `ProviderPort`»**, porque reutiliza el mecanismo de integración definido en el [ADR-02](#adr-02).

**Consecuencias**

- Bueno: se reutiliza el mecanismo de integración.
- Neutro: el refinamiento queda para la Iteración 3 (U2).

**Confirmación**

La agencia se integra con un adaptador de `ProviderPort`, sin cambios en dominio ni aplicación.

#### Pros y contras de las opciones

**Agencia como proveedor con `ProviderPort`**

- Bueno: un solo contrato para todos los proveedores.
- Bueno: sin código ni módulo especial que mantener.

**Módulo específico fuera del contrato común**

- Malo: duplica el mecanismo de integración.
- Malo: rompe la uniformidad que busca el ADR-02.

#### Más información

- Iteración 1 (ADD), Pasos 1 y 6.
- Relacionado: [ADR-02](#adr-02).

## ADRs iteracion 2

## ADR-06 · Pipeline de ingesta con tabla de tareas y workers locales

---
status: "accepted"
date: 2026-10-27
---

### Contexto y planteamiento del problema

Hay que recibir eventos de dos fuentes distintas, webhooks o consultas a APIs de proveedores (P1) y sondeo periódico de buzones (P5), procesarlos de forma asíncrona y normalizarlos al modelo canónico sin perder datos. P1 exige propagar un cambio externo en ≤ 5 min y P5 exige que una reserva detectada por correo sea visible en ≤ 15 min. Esta decisión concreta la "cola de ingesta" del ADR-04.

### Factores de decisión

* Cumplir P1 (≤ 5 min) y P5 (≤ 15 min).
* Tolerancia a fallas externas, sin perder eventos.
* Baja complejidad operativa.
* Reutilizar la infraestructura existente.

### Opciones consideradas

* Alt-A1. Ingesta síncrona directa
* Alt-A2. Broker externo (Kafka / RabbitMQ)
* Alt-A3. Workers locales con cola en base de datos

### Resultado de la decisión

Opción elegida: **"Alt-A3. Workers locales con cola en base de datos"**. Una tabla relacional de tareas con estados PENDING, PROCESSING, DONE y FAILED, procesada por workers locales en hilos de segundo plano. Usa el motor relacional existente, separa la recepción del evento de su procesamiento pesado y permite reintentos con backoff y manejo de errores mediante transacciones.

#### Consecuencias

* Bueno, porque reutiliza el motor de base de datos existente y no suma infraestructura.
* Bueno, porque absorbe variaciones de carga y permite reintentos con backoff.
* Malo, porque las tareas comparten motor con las lecturas del panel.
* Malo, porque en multirregión hay que evitar que dos workers tomen la misma tarea.

### Pros y contras de las opciones

#### Alt-A1. Ingesta síncrona directa

Cada fuente invoca el caso de uso y persiste de inmediato.

* Bueno, porque la complejidad operativa es baja.
* Neutro, porque cumple P1 y P5 solo de forma media.
* Malo, porque se bloquea ante fallas externas (tolerancia baja).

#### Alt-A2. Broker externo (Kafka / RabbitMQ)

Cola distribuida con brokers dedicados.

* Bueno, porque cumple P1 y P5 en forma alta.
* Bueno, porque la tolerancia a fallas es alta.
* Malo, porque la complejidad operativa es alta.

#### Alt-A3. Workers locales con cola en base de datos

* Bueno, porque cumple P1 y P5 en forma alta.
* Bueno, porque la tolerancia a fallas es alta.
* Bueno, porque la complejidad operativa es baja a media.
* Malo, por el riesgo de contención y de doble toma de tareas en multirregión (ver consecuencias).

---

## ADR-07 · Circuit breaker en memoria con degradación controlada

---
status: "accepted"
date: 2026-10-27
---

### Contexto y planteamiento del problema

Los terceros (aerolíneas, hoteles, proveedores de correo) pueden caerse o responder lento, y el panel debe seguir disponible. A2 exige que el 100 % de las lecturas del panel se sigan sirviendo si un proveedor cae o responde lento. Esta decisión se apoya en el `ProviderPort` del ADR-02.

### Factores de decisión

* A2: 100 % de las lecturas del panel servidas con un proveedor caído o lento.
* Aislar las fallas externas de los hilos de la aplicación.
* Complejidad baja a media.

### Opciones consideradas

* Alt-B1. Timeout y reintentos simples
* Alt-B2. Circuit breaker en memoria con degradación controlada

### Resultado de la decisión

Opción elegida: **"Alt-B2. Circuit breaker en memoria con degradación controlada"**, integrado en la capa de infraestructura. Ante fallos consecutivos corta el tráfico al proveedor y sirve el último dato conocido desde la base local, marcando su antigüedad cuando corresponda.

#### Consecuencias

* Bueno, porque las fallas externas no saturan los hilos de la aplicación.
* Bueno, porque las consultas siguen operativas con la última versión sincronizada.
* Malo, porque el estado del breaker es por instancia y no se comparte.

### Pros y contras de las opciones

#### Alt-B1. Timeout y reintentos simples

Corte por tiempo límite con reintentos inmediatos.

* Bueno, porque la complejidad es baja.
* Malo, porque ante un proveedor lento hay alto consumo de recursos compartidos y bloqueos en cascada.

#### Alt-B2. Circuit breaker en memoria con degradación controlada

* Bueno, porque aísla totalmente la falla; la lectura se sirve desde la base local.
* Neutro, porque la complejidad es media.
* Malo, porque el estado es por instancia (ver consecuencias).

---

## ADR-08 · Cifrado simétrico de aplicación (AES-256) para credenciales de correo

---
status: "accepted"
date: 2026-10-27
---

### Contexto y planteamiento del problema

El escaneo de buzones maneja credenciales o tokens de usuarios que hay que proteger frente a vulnerabilidades y accesos no autorizados. SEC1 exige 0 credenciales en texto plano y aislamiento de acceso.

### Factores de decisión

* SEC1: 0 credenciales en texto plano y aislamiento de acceso.
* No sumar infraestructura externa innecesaria para el alcance del sistema.

### Opciones consideradas

* Alt-C1. Texto plano
* Alt-C2. Cifrado simétrico de aplicación (AES-256)
* Alt-C3. Vault dedicado con KMS

### Resultado de la decisión

Opción elegida: **"Alt-C2. Cifrado simétrico de aplicación (AES-256)"**. Las credenciales se cifran desde la aplicación y la clave maestra se administra mediante variables de entorno aisladas. Los datos sensibles quedan cifrados en reposo sin infraestructura externa.

#### Consecuencias

* Bueno, porque protege ante la exposición directa de la base.
* Bueno, porque no requiere infraestructura externa.
* Malo, porque la clave debe estar disponible en cada región.
* Malo, porque no hay rotación de la clave definida.

### Pros y contras de las opciones

#### Alt-C1. Texto plano

Credenciales directas en la base.

* Bueno, porque la complejidad es baja.
* Malo, porque el nivel de seguridad es nulo.

#### Alt-C2. Cifrado simétrico de aplicación (AES-256)

* Bueno, porque el nivel de seguridad es alto.
* Bueno, porque la complejidad es baja a media.
* Malo, por la disponibilidad de la clave por región y la falta de rotación (ver consecuencias).

#### Alt-C3. Vault dedicado con KMS

Infraestructura externa para secretos y cifrado por sobre.

* Bueno, porque el nivel de seguridad es muy alto.
* Malo, porque la complejidad es alta para el alcance del sistema.


### ADRs Iteracion 3

## Registros de Decisiones Arquitectónicas (MADR)

### ADR-09 · Resumen JSONB precalculado con control optimista y lectura desde réplica regional

- **Status:** Accepted. Refina la parte de caché del ADR-04.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

P2 (≤ 800 ms) y P3 (< 1,4 s) exigen evitar joins en la lectura del panel, y S1 exige sostener la lectura en picos. Varios workers y ediciones manuales pueden actualizar el mismo resumen y generar condiciones de carrera.

#### Decision Drivers

- Latencia de lectura del panel.
- Evitar bloqueos pesados durante ráfagas de ingesta.
- Consistencia del dato derivado.
- Baja complejidad operativa de una startup.

#### Considered Options

1. Joins relacionales en tiempo real.
2. Caché distribuida externa (Redis/Memcached).
3. Columna JSONB `itinerary_summary` con `version` (control optimista), lectura desde réplica regional, PgBouncer y caché local de TTL corto.

#### Decision Outcome

Chosen option: **3**, porque elimina joins en lectura, resuelve colisiones sin bloqueos largos y evita operar un clúster de caché.

- **Good:** lecturas por clave primaria; sin sobrescrituras silenciosas; la carga de lectura se reparte entre réplicas.
- **Bad:** recalculo del JSON en cada cambio; posible atraso de réplica (mitigado con `X-Min-Version`); la caché local es por instancia.

#### Confirmation

Prueba de carga con ráfaga S1 (p95 ≤ 800 ms) y prueba de concurrencia sobre un mismo viaje sin pérdida de actualizaciones.

#### More Information

Si la caché local no alcanza P2, se reevalúa la caché distribuida de la Opción 2 (disparador: p95 > 800 ms sostenido).

---

### ADR-10 · Itinerarios compartidos restringidos a destinatarios designados

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

SEC2 y RF-09 exigen que solo personas específicas designadas vean un itinerario compartido, con revocación en ≤ 1 min. Un enlace público con identificador anónimo permite acceso a cualquiera que lo obtenga.

#### Decision Drivers

- Bloquear el 100 % de accesos no designados.
- Revocación inmediata.
- Resistencia a adivinación y filtración del enlace.

#### Considered Options

1. Enlace público con UUID anónimo.
2. JWT firmado sin estado (revocación difícil).
3. Tabla `shared_links` con `recipient_email`, token aleatorio hasheado, verificación de identidad (sesión u OTP) y validación contra el primario en cada request.

#### Decision Outcome

Chosen option: **3**.

- **Good:** un enlace interceptado no sirve sin demostrar identidad; la revocación aplica en la siguiente petición; hay auditoría de accesos.
- **Bad:** el destinatario debe autenticarse (OTP); se agrega carga de lectura al primario por validación.

#### Confirmation

Tests de autorización (token ajeno, email distinto, enlace revocado o vencido) y de límites de intentos de OTP.

---

### ADR-11 · Base local cifrada en la app móvil y sincronización delta

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

El primer render (P3) y el cálculo de proximidad por GPS (U1) deben funcionar al llegar a destino aun con mala conectividad. Guardar reservas en el dispositivo implica proteger datos personales.

#### Decision Drivers

- Render inmediato y uso offline.
- Bajo consumo de batería y datos.
- Privacidad de la ubicación y de los datos almacenados.

#### Considered Options

1. Consultar siempre la API antes de renderizar.
2. SQLite/Room cifrada con sincronización delta por cursor, tombstones y cola de operaciones offline.

#### Decision Outcome

Chosen option: **2**.

- **Good:** render local, GPS sin red, la ubicación no sale del dispositivo.
- **Bad:** lógica de sincronización y conflictos en el cliente; el cursor exige solapamiento y deduplicación por `(id, version)`.

#### Confirmation

Pruebas de sincronización con cortes de red, borrados y ediciones concurrentes; medición de FCP en dispositivo.

---

### ADR-12 · `AgencyServicePort` con adaptador resiliente y reintentos asíncronos

- **Status:** Accepted. Refina parcialmente el ADR-05.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

U2 exige transferir el contexto del viaje a la agencia preferida en ≤ 2 min. Si la agencia no responde, la experiencia del usuario no puede bloquearse.

#### Decision Drivers

- Contacto en ≤ 2 min con tolerancia a caídas.
- Respetar capas y puertos (ADR-01, ADR-02).
- Reutilizar breaker y tabla de tareas (ADR-06, ADR-07).

#### Considered Options

1. Llamada HTTP directa desde el controlador.
2. Reutilizar `ProviderPort` para la agencia (ADR-05 original).
3. Puerto propio `AgencyServicePort` en Dominio, adaptador con circuit breaker y reintentos mediante la tabla de tareas.

#### Decision Outcome

Chosen option: **3**. La agencia recibe y gestiona solicitudes (comando), mientras `ProviderPort` modela sincronización de reservas; separar los contratos evita forzar una semántica común. Se comparten el patrón de adaptador, el breaker y las pruebas de contrato.

- **Good:** entrega eventual garantizada; el usuario siempre recibe ticket y canal alternativo.
- **Bad:** estados asíncronos de ticket que gestionar y notificar.

#### Confirmation

Fault injection con agencia caída: 100 % de solicitudes encoladas y ticket emitido en ≤ 2 min.

---

### ADR-13 · Agrupación automática en viajes y precedencia manual vs proveedor

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

El producto organiza reservas por viaje (RF-03) y permite edición manual (RF-04) mientras los proveedores siguen actualizando (RF-01) y los eventos pueden llegar duplicados o fuera de orden.

#### Decision Drivers

- Panel centrado en el viaje sin trabajo manual del usuario.
- No perder ediciones del usuario.
- Ingesta idempotente y robusta a reordenamientos.

#### Considered Options

1. Agrupación solo manual.
2. Reglas automáticas de dominio (solapamiento de fechas y destino) con corrección manual persistente, overrides por campo y deduplicación por versión de proveedor.
3. Agrupamiento por modelo de aprendizaje automático.

#### Decision Outcome

Chosen option: **2**, por simplicidad, explicabilidad y trazabilidad; la Opción 3 se descarta por costo y falta de datos iniciales.

- **Good:** viajes armados automáticamente; el usuario siempre puede corregir; duplicados y desorden no corrompen datos.
- **Bad:** heurísticas imperfectas; mayor complejidad del modelo de `Reservation`.

#### Confirmation

Tests de dominio con casos de solapamiento, múltiples candidatos, eventos duplicados, cancelación previa a creación y edición manual seguida de actualización del proveedor.

---

### ADR-14 · Filtrado y whitelists de correo previos al parsing

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

RF-08 pide filtros y listas de remitentes seguros. Escanear y almacenar correo irrelevante es un riesgo de privacidad (SEC1) y un costo para P5.

#### Decision Drivers

- Minimizar datos personales leídos y almacenados.
- Rechazar correos falsificados.
- Reducir volumen procesado.

#### Considered Options

1. Leer todo el correo y clasificar después.
2. Solo whitelist por usuario.
3. Catálogo global de proveedores verificados, whitelist por usuario, verificación SPF/DKIM/DMARC, cuarentena y obtención en dos fases (cabeceras primero).

#### Decision Outcome

Chosen option: **3**.

- **Good:** no se leen cuerpos de mensajes descartados; menor superficie de phishing; el usuario controla sus remitentes.
- **Bad:** mantener el catálogo; posibles falsos positivos en cuarentena (mitigado con aprobación del usuario).

#### Confirmation

Buzón de prueba con remitentes permitidos, falsificados y no listados: ningún cuerpo descartado queda almacenado.

## ADRS iteracion 4

## Registros de Decisiones Arquitectónicas (MADR)

### ADR-15 · Datos multirregión con escritor único, réplica entre regiones y failover con fencing

- **Status:** Accepted. Concreta la replicación de datos del ADR-03.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

A1 exige redirigir el tráfico a una región sana manteniendo la persistencia, con ≤ 5 min/mes de inactividad (BG3). La capa de datos es el punto difícil: hay que definir quién escribe, cuánto dato puede perderse y cómo evitar dos escritores.

#### Decision Drivers

- Disponibilidad global y RTO corto.
- Consistencia simple de los datos transaccionales.
- Complejidad operativa acorde a una startup.

#### Considered Options

1. Una sola región con varias zonas (no cubre la caída de región).
2. Escritor único con réplica asíncrona entre regiones y failover automático con fencing.
3. Base distribuida multi-escritor (distributed SQL) o multi-master.
4. Particionamiento geográfico de usuarios por región de residencia.

#### Decision Outcome

Chosen option: **2**. Mantiene PostgreSQL y consistencia fuerte local, y cumple A1 con RTO ≤ 3 min. La Opción 3 se descarta por complejidad y riesgo de conflictos; la Opción 4 se anota como evolución futura si aparecen requisitos de residencia de datos.

- **Good:** consistencia simple; failover automatizable; lecturas locales por región.
- **Bad:** RPO distinto de cero entre regiones (≤ 5 s); escrituras desde regiones secundarias con latencia adicional; costo de réplicas y transferencia.

#### Confirmation

Game day de caída de la región escritora midiendo RTO, RPO y ausencia de doble escritor.

#### More Information

Los datos perdidos en la ventana de RPO se recuperan por reingesta idempotente de proveedores y correo (ADR-13) y por reenvío de cambios desde la base local móvil (ADR-11).

---

### ADR-16 · Tabla de tareas con lease, claim concurrente seguro e idempotencia

- **Status:** Accepted. Completa el ADR-06.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

Con varias instancias, dos workers pueden tomar la misma tarea, un worker caído puede dejar tareas en `PROCESSING` indefinidamente y una ráfaga de un tipo de tarea puede dejar sin recursos a las demás.

#### Decision Drivers

- No perder ni duplicar efectos de tareas.
- Recuperación automática ante caídas y despliegues.
- Mantener la simplicidad de la tabla de tareas.

#### Considered Options

1. Estados sin lease (el ADR-06 original).
2. Claim con `FOR UPDATE SKIP LOCKED`, lease con heartbeat, reaper, dead-letter, idempotencia y bulkheads por tipo.
3. Broker externo (Kafka/RabbitMQ) desde ahora.

#### Decision Outcome

Chosen option: **2**, con `TaskQueuePort` para migrar a la Opción 3 si se cumplen los disparadores definidos (lag de ingesta sostenido o contención).

- **Good:** recuperación automática; sin doble toma; prioridades bajo S1.
- **Bad:** más lógica en el worker; la tabla comparte motor con el resto (mitigado con pool propio, partición y purga).

#### Confirmation

Pruebas con N workers, caídas inyectadas y reinicios: 0 duplicados aplicados y 0 tareas perdidas.

---

### ADR-17 · Réplica analítica dedicada con gobernanza y seudonimización HMAC

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

RF-10 y P4 exigen analítica pesada sin degradar el p95 operativo (≤ 5 %). Una réplica física contiene credenciales cifradas, datos personales y tokens de enlaces compartidos.

#### Decision Drivers

- Aislar CPU e I/O de la analítica.
- Protección de datos personales y secretos.
- Reutilizar PostgreSQL.

#### Considered Options

1. Consultas analíticas sobre el primario.
2. Pipeline de eventos (Kafka/Debezium) hacia un data warehouse.
3. Réplica asíncrona dedicada con esquema `analytics_views`, rol restringido y seudonimización con HMAC.

#### Decision Outcome

Chosen option: **3**. El HMAC con clave secreta evita la reversión por diccionario que permitiría un hash simple; se complementa con exclusión de tablas sensibles y tamaño mínimo de grupo en exportaciones.

- **Good:** sin impacto de I/O en el primario; datos personales no expuestos; poca infraestructura nueva.
- **Bad:** atraso de replicación (aceptable en analítica histórica); gestión del pepper.

#### Confirmation

Pruebas de permisos del rol de datos y prueba de carga combinada midiendo la degradación del p95.

---

### ADR-18 · Pruebas de contrato OpenAPI en CI y verificación programada de drift

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

T1 exige detectar en ≤ 10 min incompatibilidades al agregar o modificar adaptadores (ADR-02). Los proveedores pueden cambiar su API sin aviso.

#### Decision Drivers

- Detección temprana en el pipeline.
- Detección de drift externo.
- Desarrollo guiado por especificaciones.

#### Considered Options

1. Pruebas manuales de integración antes de cada despliegue.
2. Contratos solo en cada Pull Request.
3. Contratos en cada PR más diff de contratos y ejecución nocturna contra sandboxes o grabaciones.

#### Decision Outcome

Chosen option: **3**.

- **Good:** el merge se bloquea ante contratos rotos; el drift se descubre antes de afectar usuarios.
- **Bad:** mantener especificaciones, mocks y cuentas de prueba.

#### Confirmation

Cambios de contrato deliberados sobre un adaptador de prueba, midiendo el tiempo de detección.

---

### ADR-19 · Despliegue Blue/Green con Expand-Contract y drenaje coordinado con leases

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

D1 exige despliegues sin interrupción y rollback ≤ 5 min. Hay que resolver compatibilidad de esquema entre versiones (incluidas las apps móviles antiguas) y la interrupción de tareas en curso.

#### Decision Drivers

- Cero caída en despliegues.
- No perder ni corromper tareas.
- Rollback inmediato.

#### Considered Options

1. Despliegue in-place con detención.
2. Blue/Green estándar sin migración compatible ni drenaje.
3. Blue/Green progresivo con probes, Expand-Contract y drenaje por SIGTERM con liberación explícita de tareas.

#### Decision Outcome

Chosen option: **3**.

- **Good:** cambio imperceptible; el rollback sigue siendo posible porque el esquema expandido es compatible hacia atrás; las tareas liberadas se reprocesan sin duplicar efectos.
- **Bad:** cómputo duplicado durante el despliegue; las fases *contract* se retrasan hasta que no queden versiones antiguas.

#### Confirmation

Despliegue con fallas inyectadas en Green: 0 requests fallidas, 0 tareas perdidas y rollback ≤ 5 min.

---

### ADR-20 · Localización con recursos JSON, formato nativo y tiempos con zona horaria

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

M2 pide sumar un idioma en ≤ 5 días-persona sin cambiar código. Los viajes cruzan husos horarios, por lo que además hay que mostrar bien los horarios.

#### Decision Drivers

- Alta modificabilidad para idiomas.
- Bajo peso de descarga y buen uso de caché.
- Horarios correctos en el lugar del evento.

#### Considered Options

1. Textos incrustados en el código.
2. Servicio externo de traducciones consultado por API.
3. Recursos JSON versionados en CDN y empaquetados, ICU MessageFormat, `Intl`, y almacenamiento en UTC más zona IANA.

#### Decision Outcome

Chosen option: **3**.

- **Good:** un idioma nuevo es un archivo; horarios coherentes con el lugar; catálogos reutilizables por notificaciones.
- **Bad:** estrategia de actualización de recursos en la app móvil; requiere revisión de traducciones.

#### Confirmation

Alta cronometrada de un idioma de prueba y pruebas de visualización de horarios entre husos.

---

### ADR-21 · Observabilidad con OpenTelemetry y alertas por SLO

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement

Los objetivos medibles (P1 ≤ 5 min, P5 ≤ 15 min, P2 ≤ 800 ms, ≤ 5 min/mes de inactividad) no pueden verificarse ni sostenerse sin telemetría, y el failover depende de health checks confiables.

#### Decision Drivers

- Medir los SLIs de los drivers críticos.
- Detección de incidentes en ≤ 1 min.
- Cumplir privacidad en logs.

#### Considered Options

1. Logs de texto sin métricas ni trazas.
2. Herramienta propietaria acoplada a un proveedor.
3. OpenTelemetry (métricas, trazas, logs estructurados) con `trace_id` propagado por la tabla de tareas, sondas sintéticas multirregión y alertas por consumo del presupuesto de error.

#### Decision Outcome

Chosen option: **3**.

- **Good:** verificación continua de drivers; trazabilidad de punta a punta; sin lock-in.
- **Bad:** costo de almacenamiento de telemetría y esfuerzo de instrumentación; enmascarado de datos personales obligatorio.

#### Confirmation

Incidentes inyectados (proveedor lento, región caída, cola atrasada) disparan alerta en ≤ 1 min.

