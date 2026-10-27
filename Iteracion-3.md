# Trotamundos · Iteración 3 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de los drivers de rendimiento, seguridad y usabilidad (P2, P3, SEC2, U1, U2), del driver heredado S1 y de las entradas de las Iteraciones 1 y 2. Además de RF-03, RF-06 y RF-09, incorpora los requerimientos que las iteraciones anteriores dejaron sin diseño: **RF-04** (precedencia entre edición manual y proveedores), **RF-08** (filtros y whitelists) y la **agrupación de reservas por viaje** (RF-03, ciclo de vida del viaje).

| ID | Requerimiento | Driver | Tratamiento en la Iteración 3 |
|---|---|---|---|
| RF-03 | Consulta del panel de viajes | P2, P3, S1 | Resumen `itinerary_summary` (JSONB) con control optimista, réplica de lectura regional, PgBouncer y caché local desechable (ADR-09) |
| RF-04 | Gestión manual de reservas | P2 (indirecto) | Origen de la reserva y overrides por campo; recalculo del resumen en la misma transacción (ADR-13) |
| RF-01 / RF-02 | Integración con terceros e ingesta de correo | P2, P3 (indirecto) | Upsert idempotente y ordenado de reservas; asignación automática a viajes (ADR-13) |
| — | Agrupación de reservas por viaje | P2 | Reglas de dominio `TripAssigner` (ADR-13) |
| RF-06 | Resolución de problemas con la agencia preferida | U2 | `AgencyServicePort` con adaptador resiliente y reintentos (ADR-12) |
| RF-08 | Filtros y whitelists de correo | SEC1, P5 | Filtrado previo al parsing, whitelist por usuario y catálogo global (ADR-14) |
| RF-09 | Compartir itinerarios con personas designadas | SEC2 | `shared_links` con destinatario designado, OTP y revocación inmediata (ADR-10) |
| — | Reserva más cercana por GPS | U1 | Base local cifrada y sincronización delta (ADR-11) |

**Entradas heredadas**

- Capas con dependencias estrictas e inversión de dependencias mediante puertos (ADR-01, ADR-02).
- Tabla de tareas con workers locales (ADR-06), circuit breaker en memoria (ADR-07), cifrado AES-256 de credenciales (ADR-08).
- Multi-AZ y multirregión, CDN, load shedding y PostgreSQL relacional (ADR-03, ADR-04).

**Decisiones previas que esta iteración refina**

| Decisión previa | Refinamiento |
|---|---|
| ADR-04 (caché distribuida y réplicas de lectura) | La lectura del panel usa réplica de lectura regional y caché **local** de TTL corto; no se incorpora Redis en esta etapa (ADR-09) |
| ADR-05 (agencia como proveedor con `ProviderPort`) | La agencia pasa a un puerto propio, porque su semántica es de comando y soporte, no de sincronización (ADR-12) |
| ADR-06 (tabla de tareas) | Las tareas de esta iteración se registran con clave de idempotencia (el detalle de leases queda en la Iteración 4, ADR-16) |

## Paso 2 · Elementos del sistema a refinar

| Capa | Elemento a refinar | Motivo y ajuste |
|---|---|---|
| Presentación | App móvil y panel web | Base local cifrada, cálculo GPS en cliente, render inicial desde almacenamiento local (P3, U1); vista de itinerario compartido con verificación de identidad (SEC2) |
| Aplicación | Casos de uso del panel, edición, compartir, sincronización y soporte con agencia | Recalculo optimista del resumen, validación de destinatario, sincronización delta, manejo de fallos de la agencia |
| Dominio | `Trip`, `Reservation`, `SharedLink`, `AgencyServicePort`, `TripAssigner`, `ReservationMergePolicy`, `EmailFilterPolicy` | Reglas de agrupación, precedencia manual vs proveedor, vigencia de enlaces, política de filtrado |
| Infraestructura e Integración | PostgreSQL (primario y réplica regional), PgBouncer, caché local, `AgencyAdapter`, `EmailFilterModule`, `OtpSender` | Modelo de datos, lectura escalable, adaptador resiliente, filtrado de correo previo al parsing |

**Objetivos de la iteración**

- Cumplir P2 ≤ 800 ms (p95, panel web) y P3 < 1,4 s (primer render móvil) sin joins en la lectura.
- Bloquear el 100 % de los accesos no autorizados a itinerarios compartidos, con revocación efectiva en ≤ 1 min (SEC2).
- Destacar la reserva más cercana por GPS en ≤ 2 interacciones y ≤ 5 s (U1).
- Establecer contacto con la agencia en ≤ 2 min, con fallback automático si no responde (U2).
- Definir cómo se agrupan las reservas en viajes y quién gana cuando el usuario y un proveedor discrepan.
- Evitar que correos no relevantes sean leídos o almacenados (RF-08).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| P2 | Carga del panel de viajes en web | (H, M) | Latencia ≤ 800 ms en el p95 en operación normal |
| P3 | Primer render de la app móvil | (H, M) | First Contentful Paint < 1,4 s leyendo la base local mientras se sincronizan deltas en segundo plano |
| SEC2 | Acceso a un itinerario compartido | (H, M) | 100 % de accesos no autorizados bloqueados; solo destinatarios designados; revocación efectiva ≤ 1 min |
| U1 | Reserva más cercana por GPS al llegar a destino | (M, M) | Reserva activa más cercana destacada en ≤ 2 interacciones y ≤ 5 s |
| U2 | Contacto y transferencia de contexto a la agencia preferida | (M, M) | Contacto establecido en ≤ 2 min y ≤ 3 interacciones; si la agencia falla, se encola el reintento y se ofrece un canal alternativo |
| S1 (heredado) | Pico por disrupción masiva | (H, H) | La lectura del panel se mantiene dentro de P2 durante la ráfaga |

## Paso 4 · Conceptos de diseño

### Decisión A · Lectura del panel: resumen precalculado, réplica regional y caché desechable (P2, P3, S1) → ADR-09

**Problema:** unir reservas de vuelos, hoteles y transporte en cada lectura no escala en picos.

**Diseño**

- Columna `itinerary_summary` (JSONB) en `trips`, acotada a lo que muestra la lista del panel (el detalle completo se carga bajo demanda).
- Control optimista con columna `version`. El recalculo y el cambio de la reserva ocurren en la misma transacción:

```sql
UPDATE trips
   SET itinerary_summary = :summary,
       version           = version + 1,
       change_seq        = nextval('trip_change_seq'),
       updated_at        = now()
 WHERE id = :id AND version = :version;
-- 0 filas afectadas => releer reservas, recalcular y reintentar (máx. 5, backoff con jitter)
-- agotados los intentos => la tarea pasa a RETRY en la tabla de tareas
```

- Lectura: `GET /api/v1/trips` y `GET /api/v1/trips/{id}` se sirven desde la **réplica de lectura de la región**, detrás de PgBouncer, con caché LRU local (TTL 15 s) que no guarda estado de sesión.
- Lectura posterior a una escritura: el endpoint de escritura devuelve el resumen actualizado y el cliente envía `X-Min-Version`; si la réplica está atrasada respecto de esa versión, la lectura se enruta al primario.
- Criterio de reevaluación: si el p95 supera 800 ms con la caché local, se evalúa una caché distribuida (hoy descartada por costo operativo).

### Decisión B · Itinerarios compartidos con destinatario designado (SEC2) → ADR-10

- Tabla `shared_links(id, trip_id, token_hash, recipient_email, expires_at, is_active, created_at, revoked_at)`.
- El token es aleatorio de 256 bits y se guarda **hasheado**, no en claro.
- El destinatario debe demostrar identidad: sesión autenticada cuyo email coincida con `recipient_email`, o código OTP de 6 dígitos enviado a ese email (TTL 10 min, máximo 5 intentos, rate limiting por enlace e IP).
- Validación siempre contra el **primario** (nunca réplica ni caché):

```sql
SELECT 1 FROM shared_links
 WHERE token_hash = :hash AND recipient_email = :email
   AND is_active = true AND expires_at > now();
```

- Revocación: `UPDATE shared_links SET is_active = false, revoked_at = now() WHERE id = :id`. Cada request del destinatario revalida, por lo que la revocación aplica en la siguiente petición.
- Las respuestas llevan `Cache-Control: private, no-store` (no pasan por CDN).
- La **proyección compartida** excluye por defecto códigos de reserva (PNR) y datos de otros pasajeros; el dueño puede habilitarlos explícitamente.
- Cada acceso se registra en `shared_link_access` (auditoría).

### Decisión C · App móvil con base local cifrada y sincronización delta (P3, U1) → ADR-11

- SQLite/Room cifrada (SQLCipher con clave en Android Keystore / iOS Keychain).
- Sincronización: `GET /api/v1/trips/sync?cursor={change_seq}`. Como `change_seq` puede confirmarse fuera de orden entre transacciones, el cliente solicita con un **solapamiento** (cursor menos una ventana) y deduplica por `(id, version)`.
- Los borrados se propagan como *tombstones* (`deleted_at`) y el estado `ARCHIVED` viaja como cualquier otro cambio.
- Ediciones sin conexión: se encolan como operaciones con la `version` base; al reconectar se aplican con control optimista y, si hay conflicto, rige la política por campo de ADR-13 (si no resuelve, gana el servidor y se avisa al usuario).
- GPS: la distancia Haversine se calcula en el dispositivo contra las coordenadas de las reservas (geocodificadas por el servidor al ingerir). La ubicación del usuario **no se envía al servidor**.

### Decisión D · Agencia preferida: puerto propio, breaker y reintentos (U2) → ADR-12

- `AgencyServicePort` (Dominio) implementado por `AgencyAdapter` (Infraestructura) bajo circuit breaker (ADR-07) y timeout de 5 s.
- `AgencySupportUseCase` empaqueta el contexto canónico del viaje y llama al puerto. Si el circuito está abierto o hay timeout, registra una tarea `AGENCY_SUPPORT` en la tabla de tareas y devuelve un **ticket provisional** con teléfono/WhatsApp directo de la agencia.
- Reintentos con backoff: 10 s, 30 s, 60 s (primer contacto dentro de los 2 min de U2) y luego intervalos crecientes hasta 24 h.
- Estados de la solicitud: `RECEIVED → SENT → ACKNOWLEDGED`, o `PENDING_RETRY → FALLBACK_NOTIFIED`. Los cambios de estado se notifican al usuario por el canal de RF-07 (ADR-24, Iteración 5).

### Decisión E · Agrupación en viajes y precedencia manual vs proveedor (RF-03, RF-04, RF-01, RF-02) → ADR-13

**Modelo de `Reservation`:** `source` (PROVIDER / EMAIL / MANUAL), `external_ref`, `provider_version`, `manual_overrides` (conjunto de campos editados por el usuario), `trip_id`, `trip_locked`, `status`.

**Ingesta idempotente y ordenada**

- Clave de deduplicación `(provider_id, external_ref, provider_version)`.
- Un evento con `provider_version` menor o igual al ya aplicado se descarta (cubre reordenamientos, p. ej. una cancelación que llega antes que la creación: se guarda como estado pendiente de aplicar).

**Asignación automática a un viaje (`TripAssigner`)**

1. Candidatos: viajes del usuario no archivados cuyo rango de fechas se solapa con la reserva o está a ≤ 3 días, y cuyo destino coincide (ciudad o país).
2. Si hay varios, se elige el de mayor solapamiento; si no hay candidatos, se crea un viaje nuevo con título automático.
3. El usuario puede mover, fusionar o dividir; al mover una reserva queda `trip_locked = true` y no se reasigna.

**Precedencia (`ReservationMergePolicy`)**

- Los campos en `manual_overrides` no se sobrescriben por actualizaciones del proveedor; el resto sí.
- Si el proveedor **cancela** una reserva editada manualmente, no se borra: pasa a `CANCELLED_BY_PROVIDER` y se notifica.
- Si el usuario **elimina** una reserva, queda un tombstone y las ingestas posteriores con el mismo `external_ref` se suprimen salvo que el usuario la restaure.

### Decisión F · Filtros y whitelists de correo previos al parsing (RF-08) → ADR-14

Se aplica en `EmailFilterModule`, antes de leer cuerpos de mensajes.

1. **Obtención en dos fases:** primero solo cabeceras (From, Message-ID, Authentication-Results); el cuerpo se pide únicamente si el mensaje pasa los filtros.
2. **Whitelist por usuario** (direcciones o dominios) y **catálogo global** de dominios de proveedores verificados.
3. **Verificación de autenticidad:** se exige SPF/DKIM/DMARC en *pass* según Authentication-Results; si no, el mensaje va a **cuarentena** y el usuario puede aprobarlo (lo que agrega el remitente a su whitelist).
4. **Filtros del usuario:** bloqueo de remitentes y palabras clave de asunto.
5. **Minimización:** de un mensaje descartado solo se conserva el hash de Message-ID y la decisión (para deduplicar); no se almacena el cuerpo.
6. Cuando el proveedor de correo lo permite, la consulta de escaneo ya incluye el filtro por remitente, para no traer correo irrelevante.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad | Decisión |
|---|---|---|---|
| Presentación | App móvil (Room + SQLCipher, cliente de sync, módulo GPS) | Render inicial local, sincronización delta, proximidad por GPS | C |
| Presentación | Panel web y UI móvil | Visualización de resúmenes, edición manual, compartir | A, B |
| Presentación | Vista de itinerario compartido | Verificación de identidad (sesión u OTP) y visualización de la proyección compartida | B |
| Aplicación | `TripQueryUseCase` | Leer `itinerary_summary` desde réplica regional (o primario según `X-Min-Version`) | A |
| Aplicación | `TripCommandUseCase` | Alta, edición y baja manual; recalculo del resumen en la misma transacción | A, E |
| Aplicación | `ShareItineraryUseCase` | Crear, validar y revocar enlaces compartidos | B |
| Aplicación | `SyncUseCase` | Servir deltas por cursor y aplicar operaciones offline | C |
| Aplicación | `AgencySupportUseCase` | Empaquetar contexto, llamar al puerto, encolar reintentos y emitir ticket provisional | D |
| Aplicación | Workers de ingesta (ADR-06) | Upsert idempotente, asignación a viaje, recalculo optimista del resumen | A, E |
| Dominio | `Trip`, `Reservation` | Entidades con origen, versión y overrides | E |
| Dominio | `TripAssigner`, `ReservationMergePolicy` | Reglas de agrupación y precedencia | E |
| Dominio | `SharedLink` | Vigencia, destinatario y revocación | B |
| Dominio | `AgencyServicePort` | Contrato de soporte con la agencia | D |
| Dominio | `EmailFilterPolicy` | Reglas de whitelist, catálogo global y cuarentena | F |
| Infraestructura | PostgreSQL primario + réplica de lectura regional | Datos, control optimista, lectura escalable | A |
| Infraestructura | PgBouncer y caché LRU local (TTL 15 s) | Proteger la base en picos | A |
| Infraestructura | `AgencyAdapter` + circuit breaker | Llamadas HTTP resilientes a la agencia | D |
| Infraestructura | `EmailFilterModule` | Aplicar la política antes del parsing | F |
| Infraestructura | `OtpSender` | Enviar códigos OTP al destinatario | B |

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
|---|---|---|
| `GET /api/v1/trips`, `GET /api/v1/trips/{id}` | UI → `TripQueryUseCase` | Devuelve `itinerary_summary`; acepta `X-Min-Version` |
| `POST/PATCH/DELETE /api/v1/trips/{id}/reservations` | UI → `TripCommandUseCase` | Gestión manual; responde con el resumen actualizado |
| `POST /api/v1/trips/{id}/share` | UI → `ShareItineraryUseCase` | Recibe `recipient_emails`, crea registros en `shared_links` |
| `DELETE /api/v1/shared-links/{id}` | UI → `ShareItineraryUseCase` | Revoca un enlace |
| `POST /api/v1/shared-trips/{token}/otp` y `GET /api/v1/shared-trips/{token}` | Destinatario → `ShareItineraryUseCase` | Solicita OTP y accede validando contra el primario |
| `GET /api/v1/trips/sync?cursor=` | App móvil → `SyncUseCase` | Deltas, tombstones y cursor siguiente |
| `POST /api/v1/sync/operations` | App móvil → `SyncUseCase` | Operaciones realizadas sin conexión, con versión base |
| `POST /api/v1/agency/support` | UI → `AgencySupportUseCase` | Transfiere el contexto o devuelve ticket provisional |
| `AgencyServicePort` | Dominio ← Infraestructura | Contrato versionado (OpenAPI) de soporte con la agencia |
| `EmailFilterPolicy` | Dominio ← Infraestructura | Decide aceptar, descartar o enviar a cuarentena un mensaje |

### Modelo de datos (vista lógica)

```mermaid
erDiagram
  USERS ||--o{ TRIPS : posee
  TRIPS ||--o{ RESERVATIONS : agrupa
  TRIPS ||--o{ SHARED_LINKS : comparte
  SHARED_LINKS ||--o{ SHARED_LINK_ACCESS : audita
  USERS ||--o{ EMAIL_WHITELIST : define
  USERS ||--o{ AGENCY_REQUESTS : solicita
  TRIPS {
    uuid id PK
    uuid user_id FK
    string status
    timestamptz start_date
    timestamptz end_date
    jsonb itinerary_summary
    int version
    bigint change_seq
  }
  RESERVATIONS {
    uuid id PK
    uuid trip_id FK
    string source
    string external_ref
    int provider_version
    jsonb manual_overrides
    boolean trip_locked
    string status
  }
  SHARED_LINKS {
    uuid id PK
    uuid trip_id FK
    string token_hash
    string recipient_email
    timestamptz expires_at
    boolean is_active
  }
  EMAIL_WHITELIST {
    uuid id PK
    uuid user_id FK
    string sender_pattern
  }
  AGENCY_REQUESTS {
    uuid id PK
    uuid user_id FK
    string state
    string provisional_ticket
  }
```

### Vista de secuencia: acceso a un itinerario compartido

```mermaid
sequenceDiagram
  actor D as Destinatario
  participant UI as Vista compartida
  participant App as ShareItineraryUseCase
  participant DB as PostgreSQL primario
  D->>UI: abre el enlace con el token
  UI->>App: solicita OTP para el token
  App->>DB: valida hash del token, email, is_active y expires_at
  DB-->>App: enlace vigente
  App-->>D: envía OTP al email designado
  D->>UI: ingresa el OTP
  UI->>App: GET shared-trips con OTP
  App->>DB: revalida el enlace en cada request
  DB-->>App: vigente o revocado
  App-->>UI: proyección compartida o 403
```

### Vista de secuencia: soporte con la agencia y fallback

```mermaid
sequenceDiagram
  actor U as Usuario
  participant S as AgencySupportUseCase
  participant A as AgencyAdapter con breaker
  participant T as Tabla de tareas
  participant W as Worker
  U->>S: pide soporte para el viaje
  S->>A: envía contexto canónico
  alt agencia responde en menos de 5 s
    A-->>S: confirmación
    S-->>U: contacto establecido
  else timeout o circuito abierto
    S->>T: registra tarea AGENCY_SUPPORT
    S-->>U: ticket provisional y canal directo
    W->>T: toma la tarea
    W->>A: reintenta con backoff
    A-->>W: confirmación
    W-->>U: notificación de estado
  end
```

## Paso 7 · Verificación y refinamiento

El diseño cubre los cinco drivers y cierra RF-04, RF-08 y la agrupación por viaje. Los criterios siguientes se **medirán sobre el prototipo**; hasta entonces su estado es *pendiente*.

| Driver | Cómo lo cubre el diseño | Criterio de verificación | Método | Estado |
|---|---|---|---|---|
| P2 | Resumen JSONB, réplica regional, PgBouncer, caché local | p95 ≤ 800 ms con carga nominal y con ráfaga S1 | Prueba de carga (k6) sobre `GET /trips` | Pendiente |
| P2 / E | Control optimista | N workers y ediciones sobre el mismo viaje no pierden actualizaciones | Prueba de concurrencia | Pendiente |
| P3 | Base local y sync en segundo plano | FCP < 1,4 s en dispositivo de gama media sin red | Medición en dispositivo | Pendiente |
| SEC2 | Token hasheado, destinatario, OTP, validación en primario | 0 accesos de no designados; revocación efectiva en la siguiente petición (≤ 1 min) | Tests de autorización y revisión de seguridad | Pendiente |
| U1 | Cálculo local | Reserva más cercana en ≤ 5 s y ≤ 2 interacciones | Prueba de usabilidad con datos locales | Pendiente |
| U2 | Puerto, breaker, tarea con backoff | 100 % de solicitudes con agencia caída quedan encoladas; ticket en ≤ 2 min | Fault injection sobre un mock de agencia | Pendiente |
| RF-08 | Filtrado en dos fases | 0 cuerpos almacenados de mensajes descartados | Test sobre buzón de prueba | Pendiente |

**Trade-offs aceptados**

- El resumen JSONB suma costo de escritura (recalculo en cada cambio) a cambio de lecturas sin joins.
- La réplica regional puede estar levemente atrasada; se compensa con `X-Min-Version`.
- La asignación automática a viajes puede equivocarse; el usuario puede corregirla y la corrección es permanente (`trip_locked`).
- La sincronización offline agrega lógica de conflictos en el cliente.

**Pendientes que pasan a la Iteración 4:** datos multirregión (A1), concurrencia de workers con leases (ADR-06), réplica analítica, migraciones sin interrupción, contratos con proveedores, localización y observabilidad.

---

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