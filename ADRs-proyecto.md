## ADRs de la Iteración 1

Cinco decisiones arquitectónicas salen de esta iteración. Todas figuran como aceptadas.

### ADR-01 · Arquitectura en capas con dependencias estrictas

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
-----
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Contexto y planteamiento del problema

El requerimiento RF-06 pide resolver problemas con la agencia preferida del usuario. 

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

### ADR-06 · Pipeline de ingesta con tabla de tareas y workers locales

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Contexto y planteamiento del problema

Hay que recibir eventos de dos fuentes distintas, webhooks o consultas a APIs de proveedores (P1) y sondeo periódico de buzones (P5), procesarlos de forma asíncrona y normalizarlos al modelo canónico sin perder datos. P1 exige propagar un cambio externo en ≤ 5 min y P5 exige que una reserva detectada por correo sea visible en ≤ 15 min. Esta decisión concreta la "cola de ingesta" del ADR-04.

#### Factores de decisión

* Cumplir P1 (≤ 5 min) y P5 (≤ 15 min).
* Tolerancia a fallas externas, sin perder eventos.
* Baja complejidad operativa.
* Reutilizar la infraestructura existente.

#### Opciones consideradas

* Alt-A1. Ingesta síncrona directa
* Alt-A2. Broker externo (Kafka / RabbitMQ)
* Alt-A3. Workers locales con cola en base de datos

#### Resultado de la decisión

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

### ADR-07 · Circuit breaker en memoria con degradación controlada
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Contexto y planteamiento del problema

Los terceros (aerolíneas, hoteles, proveedores de correo) pueden caerse o responder lento, y el panel debe seguir disponible. A2 exige que el 100 % de las lecturas del panel se sigan sirviendo si un proveedor cae o responde lento. Esta decisión se apoya en el `ProviderPort` del ADR-02.

#### Factores de decisión

* A2: 100 % de las lecturas del panel servidas con un proveedor caído o lento.
* Aislar las fallas externas de los hilos de la aplicación.
* Complejidad baja a media.

#### Opciones consideradas

* Alt-B1. Timeout y reintentos simples
* Alt-B2. Circuit breaker en memoria con degradación controlada

#### Resultado de la decisión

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

### ADR-08 · Cifrado simétrico de aplicación (AES-256) para credenciales de correo
---
status: superseded by ADR-23
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Contexto y planteamiento del problema

El escaneo de buzones maneja credenciales o tokens de usuarios que hay que proteger frente a vulnerabilidades y accesos no autorizados. SEC1 exige 0 credenciales en texto plano y aislamiento de acceso.

#### Factores de decisión

* SEC1: 0 credenciales en texto plano y aislamiento de acceso.
* No sumar infraestructura externa innecesaria para el alcance del sistema.

#### Opciones consideradas

* Alt-C1. Texto plano
* Alt-C2. Cifrado simétrico de aplicación (AES-256)
* Alt-C3. Vault dedicado con KMS

#### Resultado de la decisión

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

### ADR-09 · Resumen JSONB precalculado con control optimista y lectura desde réplica regional
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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

### ADR-15 · Datos multirregión con escritor único, réplica entre regiones y failover con fencing
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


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
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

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

## ADRs iteracion 5

## Modificaciones a ADRs anteriores

- **ADR-08:** estado *Accepted, parcialmente reemplazada por ADR-23* (cifrado, clave y rotación).
- **ADR-16:** el orden de prioridad y los tipos de tarea se actualizan según ADR-24 y ADR-25.
- **ADR-12:** sin cambios; sus estados se notifican por ADR-24.

### ADR-22 · Acceso a buzones de correo por OAuth 2.0 con scopes de solo lectura
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


#### Context and Problem Statement

La consigna exige acceso seguro y autorizado a los correos. El diseño previo guarda credenciales cifradas, lo que implica custodiar contraseñas de terceros, sin consentimiento granular ni revocación del lado del proveedor.

#### Decision Drivers

- SEC3: 0 contraseñas almacenadas y revocación en ≤ 1 min.
- Mínimo privilegio, coherente con la obtención en dos fases (ADR-14).
- Interoperar con varios proveedores de correo sin acoplar el dominio.

#### Considered Options

1. Contraseñas IMAP o de aplicación cifradas (ADR-08 original).
2. OAuth 2.0 Authorization Code con PKCE, scopes de solo lectura, refresh token cifrado y access token efímero.
3. Reenvío de correos a una casilla de Trotamundos configurado por el usuario.

#### Decision Outcome

Chosen option: **2**. La opción 1 obliga a custodiar secretos reutilizables. La opción 3 elimina el acceso al buzón pero no permite sondear ni leer correos previos, que la consigna pide; puede sumarse como complemento futuro.

- **Good:** no se guardan contraseñas; el consentimiento es explícito y revocable también desde el proveedor; el acceso queda limitado a lectura.
- **Bad:** dependencia de procesos de verificación de los proveedores; flujos de reautorización y un adaptador por proveedor (`MailboxAuthPort`).

#### Confirmation

Escaneo de la base sin contraseñas, prueba de revocación (≤ 1 min), prueba de token vencido (`NEEDS_REAUTH` y notificación).

---

### ADR-23 · Cifrado AES-256-GCM con claves versionadas y rotación en segundo plano
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


#### Context and Problem Statement

El ADR-08 deja la clave en variables de entorno, sin rotación y con disponibilidad por región sin resolver. La Iteración 4 ya incorporó un gestor de secretos (ADR-17), por lo que el argumento de no sumar infraestructura dejó de aplicar.

#### Decision Drivers

- Rotar claves sin interrupción y sin pérdida de datos.
- Disponibilidad de las claves en cada región (ADR-15).
- Cifrado autenticado.

#### Considered Options

1. Mantener la clave única en variables de entorno.
2. Claves versionadas en el gestor de secretos, AES-256-GCM, `key_version` por registro y re-cifrado en segundo plano.
3. Envelope encryption con KMS y una clave de datos por registro.

#### Decision Outcome

Chosen option: **2**. La opción 3 se anota como evolución si crecen los requisitos de cumplimiento.

- **Good:** rotación sin downtime; ante compromiso se rota y se re-cifra; GCM detecta alteraciones.
- **Bad:** las claves deben replicarse a todas las regiones antes de activarse; la tarea `REENCRYPT` consume la tabla de tareas (prioridad más baja).

#### Confirmation

Rotación de prueba con carga activa: 0 errores de descifrado y 100 % de filas en la versión nueva.

---

### ADR-24 · Notificaciones mediante outbox transaccional sobre la tabla de tareas
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


#### Context and Problem Statement

RF-07 pide notificar cambios derivados de RF-01. Notificar desde el worker de ingesta puede avisar de un cambio que luego no se confirma, duplicar avisos ante reintentos y bloquear la ingesta si el canal de push falla.

#### Decision Drivers

- N1: ≤ 60 s y 0 duplicados.
- Aislar las fallas de los canales de la ingesta.
- Reutilizar la infraestructura existente (ADR-16).

#### Considered Options

1. Envío síncrono desde el worker de ingesta.
2. Sondeo periódico desde el cliente, sin notificación activa.
3. Tarea `NOTIFY` insertada en la misma transacción del cambio, con idempotencia, puerto de canales con breaker y fallback a correo.

#### Decision Outcome

Chosen option: **3**. La opción 1 acopla ingesta y notificación; la opción 2 no cumple con avisar al usuario.

- **Good:** no hay avisos de cambios no confirmados; los reintentos no duplican; la caída de un canal no frena la ingesta; el idioma sale de ADR-20.
- **Bad:** más carga sobre la tabla de tareas; hay que mantener preferencias y tokens de dispositivo.

#### Confirmation

Prueba de carga y fault injection en el canal de push: p95 ≤ 60 s y 0 duplicados.

---

### ADR-25 · Archivado incremental con estado explícito y sincronización delta
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Context and Problem Statement

RF-05 exige archivar o eliminar automáticamente los viajes completados. La app móvil (ADR-11) y la analítica (ADR-17) necesitan conocer ese cambio de estado, y el sistema es global, sin ventana común de poco tráfico.

#### Decision Drivers

- Panel limpio y rápido (P2, P3).
- Propagar el cambio por la sincronización delta.
- No interferir con ediciones concurrentes (ADR-09).
- Conservar datos para analítica.

#### Considered Options

1. Filtrado dinámico por fecha en cada consulta.
2. Borrado físico al terminar el viaje.
3. Barrido incremental que cambia `status` a `ARCHIVED` en lotes, con `version` y `change_seq`, índices parciales y `archive_pinned`.

#### Decision Outcome

Chosen option: **3**. La opción 1 no deja un estado que la app móvil y la analítica puedan sincronizar ni consultar, y repite la condición en cada lectura. La opción 2 destruye datos que la analítica necesita.

- **Good:** el panel lee solo activos con índice parcial; la app recibe `ARCHIVED` como cualquier cambio; el control optimista evita pisadas; el usuario puede desarchivar.
- **Bad:** un viaje queda visible hasta gracia + 15 min; el barrido agrega una tarea recurrente; la retención de históricos queda pendiente.

#### Confirmation

Dataset sintético grande con ediciones concurrentes: archivado ≤ gracia + 15 min, esperas p99 < 100 ms y llegada del cambio a un cliente móvil de prueba.

---

### ADR-26 · Tarjeta social sanitizada por lista blanca, convive con itinerarios compartidos con destinatario designado
---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---


#### Context and Problem Statement

La consigna pide interoperar con redes sociales para compartir itinerarios y, a la vez, que solo personas designadas los vean. El ADR-10 descartó el enlace público con identificador anónimo; compartir en redes exige una URL pública que los crawlers puedan leer.

#### Decision Drivers

- SOC1: tarjeta en ≤ 1,5 s y 0 campos fuera de la lista blanca.
- SEC2: el itinerario completo solo para designados.
- Privacidad por defecto: destino y fechas son datos sensibles.

#### Considered Options

1. Enlace público a la vista completa del viaje.
2. SDKs de compartir de cada red social.
3. Tarjeta `SOCIAL_CARD` en `shared_links`: opt-in, token hasheado, expiración, revocación, snapshot construido por lista blanca, endpoint solo de metadatos con `noindex` y caché pública corta con purga.

#### Decision Outcome

Chosen option: **3**. La opción 1 contradice ADR-10; la opción 2 acopla el sistema a cada red y a sus rastreadores.

- **Good:** la red recibe una vista previa mínima y nunca el itinerario; lectura sin joins; el usuario controla qué se muestra y por cuánto tiempo.
- **Bad:** las plataformas guardan su propia copia de la vista previa, por lo que la revocación solo se garantiza en nuestro borde (≤ 1 min); el snapshot puede quedar desactualizado si cambia el viaje.

#### Confirmation

Prueba de propiedades sobre la serialización (sin nombres, PNR, emails ni asientos), carga del endpoint (p95 ≤ 1,5 s), validadores de OpenGraph y prueba de purga al revocar.

---

### ADR-27 · Requerimientos avanzados fuera del prototipo, con puntos de extensión

---
status: accepted
decision-makers: [Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia]
consulted: [Catedra de Ing. Software]
---

#### Context and Problem Statement

La consigna pide elegir al menos un módulo avanzado (recomendador o chatbot). Por ahora no se implementan, pero el diseño no debe impedirlos.

#### Decision Drivers

- Acotar el alcance del prototipo.
- No cerrar la evolución futura (evolucionabilidad).

#### Considered Options

1. Elegir e incorporar el recomendador (Opción A).
2. Elegir e incorporar el chatbot (Opción B).
3. Diferir ambos, documentando los puntos de extensión.

#### Decision Outcome

Proposed: **3**, a confirmar por el equipo, que deberá elegir A o B para la entrega que lo requiera. Puntos de extensión: el chatbot reutilizaría `TripQueryUseCase`, `AgencySupportUseCase` y `AgencyServicePort` (ADR-12) para escalar casos complejos, y `NotificationChannelPort` (ADR-24); el recomendador consumiría la réplica analítica (ADR-17) y registraría las interacciones del usuario como eventos.

- **Good:** no se agrega alcance al prototipo; la arquitectura ya tiene los puertos necesarios.
- **Bad:** queda una decisión pendiente.

#### Confirmation

Revisión del equipo antes de la entrega que incluya el módulo avanzado.

---
# Trotamundos · ADRs Iteración 6 (corregidos, MADR)

Versión corregida para que los ADR-27 a ADR-35 coincidan con la Iteración 6. Los cambios respecto de la versión anterior están marcados con **\[Corregido\]** o **\[Nuevo\]**.

## Modificaciones a ADRs anteriores

- **ADR-27:** `status: superseded by ADR-28`. Se elige la Opción B (asistente virtual); la Opción A (recomendador) sigue fuera del alcance. En el documento general de ADRs, el encabezado del ADR-27 debe decir `status: superseded by ADR-28` (antes figuraba `accepted` aunque el texto decía "Proposed: 3").
- **ADR-04:** refinado por ADR-31 (el chat pasa a ser la clase de tráfico de menor prioridad en el load shedding).
- **ADR-12:** sin cambios; el chat lo reutiliza (agencia como opción 6).
- **ADR-20:** **\[Corregido\]** refinado por ADR-35. El diseño objetivo reutiliza los catálogos es/en sin cambios; el prototipo resuelve es/en directamente en `ChatUsecase`, sin pasar por el módulo i18n.
- **ADR-21:** **\[Corregido\]** refinado por ADR-32. Se agregan métricas del chat sin contenido (`chat.fallback_menu`, id de acción, resultado y latencia).

## Supuestos de dimensionamiento usados en estos ADR (a validar en el prototipo)

| Supuesto | Valor | Fuente |
| --- | --- | --- |
| Usuarios activos por semana | 2 M | Consigna |
| Usuarios con el chat abierto en el pico de una disrupción | 5 % de 2 M = 100 000 | Supuesto del equipo |
| Mensajes por usuario con el chat abierto | 4 por minuto (menú, parámetro, resultado) | Supuesto del equipo |
| Carga pico del chat | 100 000 × 4 = 400 000 msg/min ≈ 6 700 req/s | Cálculo |
| Carga normal del chat | 6 700 / 10 ≈ 670 req/s | Cálculo (supone pico = 10× lo normal); a validar con k6 |
| Carga sobre las réplicas en el pico | Solo el mensaje de resultado toca la base (1 de cada 3 mensajes) ≈ 2 200 req/s | Cálculo; a validar con k6 |
| Carga de la prueba de CHAT3 | 10× la carga normal (≈ 6 700 req/s), más ráfaga S1; se prueba con k6 | Iteración 6, Paso 3 |
| Tamaño máximo del state | < 1 KB; ≤ 10 viajes en las opciones | Iteración 6, ADR-30 |

---

## ADR-28 · Asistente virtual como menú numerado determinista

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

La consigna pide elegir al menos un módulo avanzado y el ADR-27 dejó la decisión propuesta. El chatbot (Opción B) debe actuar como primer nivel de soporte. El sistema tiene 15 M de cuentas, 2 M de usuarios activos por semana, maneja datos personales y debe sostener picos (S1). ¿Cómo interpreta el asistente lo que pide el usuario?

### Decision Drivers

- CHAT1: menú y pedido de parámetros ≤ 300 ms (p95); acción de lectura ≤ 800 ms (p95).
- SEC4: sin salida de datos personales a terceros; 0 accesos a recursos ajenos.
- CHAT3: sin dependencias externas que fallen durante un pico (A2).
- Verificabilidad: poder probar el 100 % de los caminos.

### Considered Options

1. Modelo de lenguaje externo con llamado a funciones.
2. Detección de intención por palabras clave sobre texto libre.
3. Menú numerado con pedido de parámetros paso a paso.

### Decision Outcome

Chosen option: **3**, porque cumple los cuatro factores sin sumar un proveedor externo y es totalmente determinista. En el diseño objetivo el texto libre no se interpreta: cualquier mensaje que no sea una opción válida devuelve el menú. La Opción 1 se descarta por latencia de segundos, costo por mensaje y salida de datos del viaje hacia un tercero (más riesgo de inyección de instrucciones). La Opción 2 se descarta por falsos positivos y negativos, que en acciones con efecto (archivar, pedir ayuda) son inaceptables.

**\[Corregido\]** La Opción 2 se implementa únicamente como alcance del prototipo (ADR-35), no como parte del diseño objetivo: en el sistema completo no hay atajos por palabras clave.

- Good: latencia muy baja y costo variable nulo; sin salida de datos personales; 100 % verificable con tests.
- Bad: el usuario no puede pedir cosas con sus palabras; el bot resuelve menos casos que uno conversacional (ver ADR-33).

### Confirmation

Prueba de carga (k6) sobre `POST /api/v1/chat` y prueba de usabilidad con las opciones del catálogo: ≤ 3 interacciones por acción. El prototipo se verifica con `make demo` (ADR-35).

### More Information

Reabrir si más del 30 % de los mensajes de un mes no corresponden a ninguna opción válida (métrica `chat.fallback_menu`). La métrica cuenta solo los mensajes que no corresponden a ninguna opción válida en el paso actual; no cuenta la apertura del chat (state nulo) ni la opción 0, para que el 30 % no se infle. El camino de evolución es exponer el registro de acciones (ADR-29) como herramientas de un modelo de lenguaje, sin cambiar los casos de uso.

Reemplaza al ADR-27. Relacionados: ADR-29, ADR-30, ADR-33, ADR-35.

---

## ADR-29 · Registro de acciones del chat sobre los casos de uso existentes

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

Cada opción del menú debe ejecutar funcionalidad que ya existe como endpoint (ADR-09, ADR-12, ADR-24, ADR-25). Hay que conectarlas sin duplicar reglas de negocio y sin abrir un camino que se salte la autorización.

### Decision Drivers

- CHAT2: opción nueva en ≤ 1 día-persona, con 0 cambios en `ChatUseCase`.
- SEC4: la identidad del usuario debe llegar a cada caso de uso.
- Baja complejidad operativa de una startup.

### Considered Options

1. El chat llama por HTTP a los endpoints REST propios.
2. Registro declarativo de `ChatAction` que invoca los casos de uso dentro del mismo proceso.
3. Microservicio de chat separado que llama al API.

### Decision Outcome

Chosen option: **2**. Cada entrada define `id`, clave de etiqueta, `ParamSpec` y ejecutor; el ejecutor recibe el `user_id` de la sesión y llama al mismo caso de uso que usa el endpoint equivalente (`TripQueryUseCase`, `TripCommandUseCase`, `NotificationUseCase`, `AgencySupportUseCase`). En la acción 4 (archivar y desarchivar), el ejecutor lee en el servidor la `version` vigente del viaje justo antes de ejecutar (control optimista, ADR-09 y ADR-25); el state no la lleva. La Opción 1 obliga a reemitir la credencial del usuario hacia el propio API y suma un salto de red por acción. La Opción 3 agrega una superficie de autenticación entre servicios y más operación, sin un driver que la justifique.

**\[Corregido\]** En el prototipo (ADR-35) no existe el registro: `ChatUsecase` recibe `*TripUsecase` inyectado e invoca `GetItinerarySummary(ctx, "trip-123")`. Es el único caso de uso conectado.

- Good: una opción nueva es una entrada nueva; las reglas de negocio no se duplican; autorización idéntica a la del endpoint.
- Bad: el registro queda atado al despliegue de la aplicación; los ejecutores deben mantenerse alineados con la firma de los casos de uso.

### Confirmation

Alta cronometrada de una opción de prueba (≤ 1 día-persona, 0 cambios en `ChatUseCase`). Tests de autorización por acción con `user_id` ajeno.

### More Information

Si el chat necesitara escalar por separado de la API (disparador: el chat consume más del 20 % del CPU de los nodos en operación normal), se reevalúa la Opción 3. Relacionados: ADR-01, ADR-28, ADR-33, ADR-35.

---

## ADR-30 · Estado del diálogo conservado por el cliente

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

El flujo "elegir opción y entregar parámetros" tiene varios pasos. Las capas de aplicación son sin estado y se replican en varias regiones (ADR-03, ADR-15). ¿Dónde vive el paso actual de la conversación?

### Decision Drivers

- CHAT3 y A1: un diálogo debe sobrevivir a un failover o a un despliegue Blue/Green (ADR-19).
- No escribir en el primario por cada mensaje durante un pico (S1): a ≈ 6 700 req/s, una escritura por mensaje sería carga innecesaria sobre el escritor único (ADR-15).
- SEC4: el estado no puede ser un vector de escalamiento.

### Considered Options

1. Estado en memoria de la instancia.
2. Tabla `chat_sessions` en PostgreSQL.
3. Estado devuelto al cliente y reenviado en cada mensaje.

### Decision Outcome

Chosen option: **3**. El servidor responde con `state` (paso, acción, parámetros acumulados, opciones numeradas) de menos de 1 KB. El state no es una credencial: cada acción se autoriza de nuevo con el `user_id` de la sesión y los parámetros se revalidan con `ParamSpec`, por lo que un state alterado no da acceso a nada. La Opción 1 pierde el diálogo ante reinicio, Blue/Green o failover. La Opción 2 escribe en el primario en cada mensaje, justo en el momento de mayor carga.

El state guarda únicamente `{v, step, action, params, opts:[{n, id}], tries}`: el mapeo número → id de viaje, sin títulos (los títulos viajan en `reply`, no en el state). Una request con state nulo, vencido o malformado se trata como apertura del chat y devuelve el menú (200), sin revelar el motivo.

**\[Corregido\]** En el prototipo (ADR-35) no hay state: cada `POST /api/chat` es autocontenida (`{message, lang}`) y se resuelve en un único turno.

- Good: cualquier instancia de cualquier región atiende el mensaje; carga nula sobre el escritor.
- Bad: cada mensaje transporta hasta 1 KB; toda validación debe repetirse en el servidor; el usuario podría reutilizar un state viejo (aceptable para consultas y archivado: solo repite un paso que él mismo ya dio; la opción 6, que tiene efecto externo, se protege con idempotencia, ver ADR-33).

### Confirmation

Prueba con state manipulado (número de viaje ajeno, paso inexistente, acción distinta): 0 accesos indebidos. Game day de failover con conversaciones activas. Test unitario: state ≤ 1 KB con 10 viajes; state nulo o malformado devuelve el menú.

### More Information

Reabrir si el state supera 1 KB sostenido o si se agregan acciones con confirmaciones que no deban poder repetirse (en ese caso, firmar el state con HMAC y un vencimiento corto). Relacionados: ADR-15, ADR-19, ADR-28, ADR-35.

---

## ADR-31 · Aislamiento del chat: rate limiting por usuario, prioridad más baja en el load shedding y timeout por acción

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

En una disrupción masiva (S1) los usuarios abren el chat cuando el sistema está más cargado, y el chat comparte nodos y base con el panel y la ingesta. Con los supuestos de este documento, el chat aporta ≈ 6 700 req/s en el pico. Hay que evitar que degrade P2 o la ingesta.

### Decision Drivers

- CHAT3: degradación del p95 del panel ≤ 5 % con el chat al 10× de su carga.
- Reutilizar tácticas ya existentes (ADR-04, ADR-21).
- Complejidad operativa acorde a una startup.

### Considered Options

1. Sin tratamiento especial: el chat compite como cualquier tráfico.
2. Rate limiting por usuario e IP, clase de menor prioridad en el load shedding del gateway y timeout por acción.
3. Pool de nodos dedicado al chat con escalado propio.

### Decision Outcome

Chosen option: **2**. Parámetros iniciales: 20 mensajes por minuto por usuario y 300 mensajes por minuto por IP (valor a validar: con NAT compartido un límite bajo bloquearía a usuarios legítimos), mensajes de hasta 500 caracteres. La opción 6 admite como máximo 3 solicitudes por viaje por hora. El deadline de la acción es de 2 s; para la opción 6 el intento síncrono tiene un tope de 1,5 s (menor que el timeout de 5 s del `AgencyAdapter`, ADR-12) y, al vencer, se encola `AGENCY_SUPPORT` y se devuelve el ticket provisional en lugar de un error. El chat es lo primero que se descarta ante sobrecarga: el gateway, que no dispone de los catálogos i18n, responde 503 con `Retry-After` y código `chat.busy`, y el cliente muestra el texto localizado que sugiere usar el panel (ADR-20). La Opción 1 permite que el chat degrade el panel. La Opción 3 aísla del todo pero suma infraestructura para una funcionalidad básica; queda como evolución.

**\[Corregido\]** En el prototipo (ADR-35) no se implementan rate limiting ni load shedding; solo existe el límite defensivo de 1 MB de body (`http.MaxBytesReader`).

- Good: el chat se sacrifica antes que el panel y la ingesta; sin infraestructura nueva.
- Bad: en el pico, parte de los usuarios no podrá usar el chat; el chat sigue compartiendo CPU y réplica con el panel hasta que el gateway lo descarte.

### Confirmation

Prueba de carga combinada: chat al 10× más ráfaga S1; degradación del p95 del panel ≤ 5 % y el chat se descarta primero con 503 `chat.busy`. Con agencia lenta (> 1,5 s), el ticket provisional llega dentro de 2 s.

### More Information

Reabrir si, aun con el descarte, la degradación del p95 del panel supera 5 % (pasar a la Opción 3). Refina el ADR-04. Los límites por IP y por viaje (opción 6) son valores iniciales a validar con k6. Relacionados: ADR-12, ADR-20, ADR-21, ADR-30, ADR-35.

---

## ADR-32 · Privacidad del chat: logs y métricas sin contenido y validación estricta de entrada

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

El chat recibe texto libre del usuario, que puede contener nombres, códigos de reserva o datos de salud o de pago pegados por error. Si ese texto llega a los logs, la telemetría o un tercero, se rompe el principio de minimización que ya aplican ADR-14 y ADR-21.

### Decision Drivers

- SEC4: 0 datos personales en logs y métricas del chat.
- Poder operar y depurar el chat (CHAT1).
- Reducir la superficie de entrada no confiable.

### Considered Options

1. Registrar el mensaje completo para depurar.
2. Registrar el mensaje con enmascarado automático de datos personales.
3. Registrar solo id de acción, resultado y latencia; validar longitud y tipo antes del caso de uso.

### Decision Outcome

Chosen option: **3**. El texto del usuario no se registra. En el diseño objetivo, los parámetros se validan por tipo y longitud con `ParamSpec` antes de llegar al caso de uso; el único campo de texto libre es el mensaje de la opción 6, que viaja a la agencia y no a los logs, y los mensajes están limitados a 500 caracteres. El gateway, el APM y el WAF tampoco registran el body de las requests al chat, y las respuestas de error nunca devuelven el texto del usuario. La Opción 1 contradice SEC4. La Opción 2 depende de detectar todos los patrones de datos personales y siempre deja falsos negativos.

**\[Corregido\]** En el prototipo (ADR-35) todo mensaje es texto libre, con tope de 1 MB de body y sin límite de 500 caracteres ni `ParamSpec`. Lo que sí se cumple: `ChatHandler` y `ChatUsecase` no loguean `req.Message` y las respuestas de error son genéricas ("JSON inválido", "error interno del servidor").

- Good: nada que filtrar ni borrar; la depuración se apoya en `trace_id` y en el id de acción.
- Bad: no se pueden reproducir conversaciones reales para depurar; hay que reproducir con casos sintéticos.

### Confirmation

Revisión de logs y métricas durante una corrida de pruebas con mensajes que contienen datos personales de prueba: 0 apariciones. Revisar también los logs del gateway y del APM y las respuestas de error: 0 apariciones del texto del usuario. Prototipo: revisión de `internal/delivery/chat_handler.go`.

### More Information

Refina el ADR-21 (métricas del chat sin contenido). Relacionados: ADR-14, ADR-21, ADR-30, ADR-35.

---

## ADR-33 · Alcance del catálogo inicial del chat y derivación de casos complejos a la agencia

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

La consigna describe el chatbot como primer nivel de soporte para gestionar reprogramaciones, consultas de estado y problemas menores, delegando a la agencia solo los casos complejos. El sistema no expone una operación de reprogramación sobre proveedores: la reprogramación la ejecuta el proveedor o la agencia, y el usuario solo edita sus reservas manualmente (ADR-13). ¿Qué cubre el chat?

### Decision Drivers

- Cumplir el requerimiento sin operaciones cuyo efecto sea difícil de revertir desde un menú rígido.
- Alcance acotado del prototipo.
- Reutilizar la agencia como único camino de derivación (ADR-12).

### Considered Options

1. Solo consultas (opciones 1, 2, 3, 5), sin acciones ni derivación.
2. Consultas, archivar/desarchivar (4) y pedir ayuda a la agencia (6); sin edición de reservas.
3. Lo anterior más edición de reservas (reprogramaciones manuales) desde el chat.

### Decision Outcome

Chosen option: **2**. Las consultas de estado y los problemas menores (archivar, revisar preferencias) se resuelven en el chat; la reprogramación y cualquier caso complejo se derivan con la opción 6, que reutiliza `AgencySupportUseCase` con el contexto del viaje. La Opción 1 no cubre la derivación que pide la consigna. La Opción 3 exige capturar varios campos y confirmar un efecto difícil de revertir con un menú numerado; se difiere.

**\[Corregido\]** En el prototipo (ADR-35) la derivación es solo textual: ante palabras clave críticas ("cancelar"/"cancel", "problema"/"problem", "urgente"/"urgent", "grave"/"serious") se devuelve `escalated: true` con un mensaje de derivación, sin invocar `AgencySupportUseCase` ni encolar `AGENCY_SUPPORT`. La clave de idempotencia, el límite de 3 solicitudes por viaje por hora y el ticket provisional pertenecen al diseño objetivo.

- Good: cubre consulta de estado, problemas menores y derivación; la derivación es la de ADR-12, con ticket provisional si la agencia falla.
- Bad: el chat no reprograma por sí mismo; esto es una desviación explícita de la redacción de la consigna y debe aclararse en la entrega.

### Confirmation

Tests de cada opción del catálogo; prueba de la opción 6 con agencia caída (tarea `AGENCY_SUPPORT` y ticket provisional). Revisión con la cátedra de que la derivación cumple el requerimiento. Prototipo: `scripts/demo_chat.sh` caso 3 (`escalated: true`).

### More Information

Reabrir si la cátedra exige que el chat modifique reservas: se agregaría una `ChatAction` con confirmación de dos pasos (ADR-29), sin cambiar el motor. La opción 6 usa `idempotency_key = agency:{user_id}:{trip_id}:{hash(mensaje)}:{ventana de 10 min}` en la tarea (ADR-16), de modo que reenviar un state viejo no duplica solicitudes a la agencia; además rige el límite de 3 solicitudes por viaje por hora (ADR-31). Relacionados: ADR-12, ADR-13, ADR-16, ADR-28, ADR-29, ADR-31, ADR-35.

---

## ADR-34 · Autenticación de usuarios y sesión de la que el chat obtiene el user\_id

- status: proposed
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

Las Iteraciones 5 y 6 dejan pendiente la autenticación de usuarios: ninguna la diseñó. SEC4, SEC2 (sesión autenticada cuyo email coincide con el destinatario, ADR-10) y todos los endpoints dependen de un `user_id` confiable. Sin este ADR, esa premisa queda sin sostén.

### Decision Drivers

- SEC4: 0 acciones sin sesión autenticada.
- 15 M de cuentas; autenticación en el borde para no cargar la base en el pico (S1).
- Multirregión sin estado (ADR-15): la validación de sesión no debe depender de una sola región.
- No custodiar contraseñas si no es necesario.

### Considered Options

1. Autenticación propia (email y contraseña con hash) y sesiones en PostgreSQL.
2. Proveedor de identidad externo (OIDC) y tokens de acceso de vida corta firmados, validados en el gateway sin consultar la base.
3. Solo inicio de sesión social (Google/Apple) sin cuenta propia.

### Decision Outcome

Proposed: **2**, a confirmar por el equipo. La Opción 1 obliga a custodiar contraseñas y a consultar la base en cada request. La Opción 3 depende de cada red y no sirve para quien no tenga cuenta social. Con la Opción 2, el gateway valida la firma, extrae `user_id` y lo propaga a los casos de uso; la revocación se apoya en vencimiento corto (por ejemplo 10 min) más refresco. El token incluye `sub` (user\_id) y `email` (necesario para SEC2). Cada región cachea las claves públicas del IdP (JWKS), con el refresco fuera del camino de la request: la caída del IdP impide nuevos logins pero no invalida los tokens vigentes. Disponibilidad exigida al IdP: ≥ 99,99 % (para no comprometer A1, ≤ 5 min/mes), o aceptar el riesgo explícitamente.

**\[Corregido\]** En el prototipo (ADR-35) la autenticación se omite: se usa el identificador fijo `trip-123` precargado en el servidor de desarrollo.

- Good: validación local y sin estado, compatible con multirregión; no se guardan contraseñas.
- Bad: dependencia de un proveedor externo; la revocación inmediata de un token no es posible dentro de su vencimiento.

### Confirmation

Tests de autorización sobre todos los endpoints (incluido el chat) con token ausente, vencido y de otro usuario.

### More Information

Reabrir si SEC2 exige revocación inmediata de sesión (ahí se agrega una lista de revocación en memoria replicada). El estado sigue siendo `proposed`, pero debe resolverse (confirmar o rechazar) antes de consolidar en los ADR generales; si queda propuesto, recibe el mismo tratamiento que tuvo el ADR-27 en la Iteración 5. Relacionados: ADR-10, ADR-15, ADR-22, ADR-29, ADR-35.

---

## ADR-35 · Alcance del prototipo del chat: subconjunto por palabras clave integrado con TripUsecase

**\[Nuevo\]**

- status: accepted
- decision-makers: \[Barragan, Esteban - Keegan, Ian - Tome, Micaela Luana - Tunesi, Lucia\]
- consulted: \[Cátedra de Ing. Software\]

### Context and Problem Statement

El diseño objetivo del chat (ADR-28 a ADR-34) incluye un menú numerado multi-paso, `state` en el cliente, registro de acciones, autenticación OIDC, rate limiting y derivación real a la agencia. El prototipo no implementa interfaz gráfica y tiene un alcance acotado. ¿Qué subconjunto se implementa para validar la integración vertical, y cómo se documenta la frontera con el diseño objetivo para que ADRs, iteración y código sean consistentes?

### Decision Drivers

- Alcance acotado del prototipo (sin UI, sin motor de diálogo multi-paso).
- Validar de extremo a extremo la integración con un caso de uso real (CHAT1, SEC4 a nivel de handler).
- Cumplir parcialmente el requerimiento de derivación (Avanzado B) y el bilingüismo es/en (M2).
- Consistencia entre documentación y código: la frontera debe ser explícita.

### Considered Options

1. Implementar el diseño objetivo completo (menú numerado, state, registro de acciones, auth).
2. Subconjunto: endpoint de turno único con atajos por palabras clave (es/en), integrado con `TripUsecase`, y derivación textual (`escalated`).
3. Respuestas estáticas sin integración con casos de uso.

### Decision Outcome

Chosen option: **2**. Contrato implementado: `POST /api/chat` con `{message, lang}` y respuesta `{reply, escalated}`.

- `ChatHandler` (`internal/delivery/chat_handler.go`): decodifica JSON, limita el body con `http.MaxBytesReader(w, r.Body, 1<<20)`, delega en `ChatUsecase` y no loguea el contenido.
- `ChatUsecase` (`internal/usecase/chat_usecase.go`): evalúa palabras clave por subcadena sobre el mensaje en minúsculas; para la consulta de estado invoca `TripUsecase.GetItinerarySummary(ctx, "trip-123")` y extrae el destino real del JSON.
- Derivación: las palabras clave críticas ("cancelar"/"cancel", "problema"/"problem", "urgente"/"urgent", "grave"/"serious") se evalúan **antes** que la consulta de estado, por lo que un mensaje que combina ambas se deriva.
- Idioma: `lang = "en"` responde en inglés; cualquier otro valor, incluido vacío, se resuelve como español. La resolución es directa en `ChatUsecase`, sin pasar por el módulo i18n (refina el ADR-20).
- Dominio: `ChatRequest` y `ChatResponse` (`internal/domain/chat.go`). Infraestructura: `cmd/devserver/main.go` con repositorio en memoria y el viaje `trip-123` precargado; puerto desde `PORT` (por defecto `:8080`).

Las palabras clave son **exclusivas del prototipo**: el diseño objetivo es el menú numerado del ADR-28, sin interpretación de texto libre.

La Opción 1 excede el alcance del prototipo. La Opción 3 no valida la integración vertical.

**Códigos HTTP del prototipo:** 200 (respuesta procesada); 400 (JSON inválido o body > 1 MB; 413 sería más preciso y queda como mejora); 500 previsto pero no alcanzable hoy.

**Fuera del prototipo:** UI, autenticación (ADR-34), menú numerado y `state` (ADR-28, ADR-30), registro de acciones (ADR-29), rate limiting y load shedding (ADR-31), validación `ParamSpec` y límite de 500 caracteres (ADR-32), derivación real a `AgencySupportUseCase` (ADR-33).

- Good: endpoint compilable e integrado con un caso de uso real; bilingüe; verificable con `make demo`; frontera con el diseño objetivo explícita.
- Bad: falsos positivos por subcadena ("no hay problema, quiero ver el estado de mi viaje" se deriva a la agencia; "trip" puede coincidir dentro de "strip"); el handler no valida el método HTTP (un GET sin body devuelve 400 en lugar de 405); los errores usan `text/plain` mientras los éxitos son JSON; solo se consulta el viaje `trip-123`.

### Confirmation

`scripts/demo_chat.sh` (`make demo`): caso 1 (saludo/idioma), caso 2 (estado con destino "Buenos Aires"), caso 3 (`escalated: true`, en español) y caso 4 (consulta de estado en inglés). Pendiente: caso automatizado de palabras clave críticas en inglés y pruebas de latencia p95 bajo carga.

### More Information

Reabrir y eliminar este ADR (o marcarlo superseded) cuando se implemente el motor de diálogo del diseño objetivo. Refina el ADR-20. Relacionados: ADR-20, ADR-28, ADR-29, ADR-30, ADR-31, ADR-32, ADR-33, ADR-34.

---

## Consolidación y trazabilidad (unificada, con los agregados de la Iteración 6)

### Requerimientos funcionales

| Requerimiento | ADRs |
| --- | --- |
| RF-01 Integración con terceros | 02, 06, 07, 16, 18 |
| RF-02 Procesamiento de correo | 06, 14, 16, 22, 23 |
| RF-03 Panel de viajes | 09, 11, 13, 29, 35 |
| RF-04 Gestión manual | 13 |
| RF-05 Ciclo de vida del viaje | 25, 29 |
| RF-06 Resolución de problemas con la agencia | 05, 12, 24, 33, 35 |
| RF-07 Notificación de cambios | 24, 29 |
| RF-08 Filtros y whitelists | 14 |
| RF-09 Compartir itinerarios | 10, 26 |
| RF-10 Analítica de datos | 17 |
| Avanzado B · Asistente virtual | 27 (superseded), 28, 29, 30, 31, 32, 33, 35 |
| Autenticación de usuarios (pendiente de iteraciones 5 y 6) | 34 (proposed) |

### Atributos de calidad

| Atributo de calidad | ADRs |
| --- | --- |
| Rendimiento y latencia | 06, 09, 11, 25, 28, 31, 35 |
| Disponibilidad | 03, 15, 19, 30, 34 |
| Escalabilidad | 04, 09, 16, 30, 31 |
| Interoperabilidad | 02, 18, 22, 26 |
| Seguridad y privacidad | 08 (parcial), 10, 14, 17, 22, 23, 26, 29, 30, 32, 34 |
| Evolucionabilidad y mantenibilidad | 01, 02, 18, 21, 27 (superseded), 28, 29, 33, 35 |
| Usabilidad e internacionalización | 11, 20, 24, 28, 35 |

### Nota para la Iteración 6

Para que el documento de la iteración quede alineado con estos ADRs, la Decisión A debe decir que las palabras clave son alcance exclusivo del prototipo (ADR-35) y no un atajo del sistema completo, y la tabla de "Decisiones previas que esta iteración refina" debe incluir ADR-20 y ADR-21 como refinados (por ADR-35 y ADR-32 respectivamente).
