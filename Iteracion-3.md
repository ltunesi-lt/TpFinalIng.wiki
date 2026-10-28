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
## Vista 1 · Módulos: capas refinadas con sus dependencias

```mermaid
---
title: Vista de módulos (capas y usos) · Trotamundos · Iteración 3
---
flowchart TB
    subgraph PRES["Capa de Presentación · refinada"]
        PW["Panel web<br/>A, B"]
        SHV["Vista de itinerario compartido<br/>verifica identidad · B"]
        subgraph MOBA["App móvil"]
            UIM["UI móvil<br/>A, B"]
            SYC["Cliente de sincronización<br/>C"]
            GPS["Módulo GPS<br/>Haversine en cliente · U1"]
            LDB["Base local cifrada<br/>Room + SQLCipher · P3"]
        end
        GW["API Gateway / BFF"]
    end

    subgraph APP["Capa de Aplicación · refinada"]
        TQ["TripQueryUseCase<br/>P2, P3"]
        TC["TripCommandUseCase<br/>RF-04"]
        SH["ShareItineraryUseCase<br/>SEC2"]
        SY["SyncUseCase<br/>C"]
        AS["AgencySupportUseCase<br/>U2"]
        WK["Workers de ingesta<br/>upsert idempotente y asignación a viaje"]
    end

    subgraph DOM["Capa de Dominio · refinada"]
        TRIP["Trip"]
        RES["Reservation"]
        SL["SharedLink"]
        TA["TripAssigner"]
        MP["ReservationMergePolicy"]
        EFP["EmailFilterPolicy<br/>RF-08"]
        PP{{"ProviderPort<br/>heredado"}}
        ASP{{"AgencyServicePort"}}
        TRP{{"TripRepositoryPort<br/>propuesto"}}
        TKP{{"TareaPort<br/>propuesto en Iter. 2"}}
        OTPP{{"OtpPort<br/>propuesto"}}
    end

    subgraph INF["Capa de Infraestructura e Integración · refinada"]
        REPO["Repositorio PostgreSQL<br/>primario y réplica regional"]
        PGB["PgBouncer"]
        CAC["Caché local LRU<br/>TTL 15 s"]
        TT["Tabla de tareas"]
        ADP["Adaptadores de proveedores"]
        AGA["AgencyAdapter"]
        CB["Circuit breaker"]
        OTS["OtpSender"]
        SON["Sondeo periódico de buzones"]
        EFM["EmailFilterModule<br/>filtrado previo al parsing · F"]
    end

    PW --> GW
    SHV --> GW
    UIM --> LDB
    SYC --> LDB
    GPS --> LDB
    UIM --> GW
    SYC --> GW

    GW --> TQ
    GW --> TC
    GW --> SH
    GW --> SY
    GW --> AS

    TQ --> TRIP
    TQ --> TRP
    TC --> RES
    TC --> MP
    TC --> TRP
    SY --> TRIP
    SY --> TRP
    SH --> SL
    SH --> OTPP
    SH --> TRP
    AS --> ASP
    AS --> TKP
    WK --> TA
    WK --> MP
    WK --> TKP
    WK --> TRP
    WK --> PP

    REPO -. "implementa" .-> TRP
    TT -. "implementa" .-> TKP
    ADP -. "implementa" .-> PP
    AGA -. "implementa" .-> ASP
    OTS -. "implementa" .-> OTPP

    REPO --> PGB
    REPO --> CAC
    CB -->|"envuelve"| AGA
    CB -->|"envuelve"| ADP
    SON --> EFM
    EFM -->|"aplica"| EFP
    EFM -->|"registra tarea"| TT

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef nuevo fill:#e3f2fd,stroke:#1565c0,color:#000;
    class PP,ASP,TRP,TKP,OTPP puerto;
    class SHV,SYC,GPS,LDB,TQ,TC,SH,SY,AS,SL,TA,MP,EFP,REPO,PGB,CAC,AGA,OTS,EFM nuevo;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. La dependencia va hacia la capa inferior o hacia un puerto del dominio |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (inversión de dependencias, ADR-01 y ADR-02) |
| Hexágono | Puerto definido por el dominio. Fondo amarillo |
| Fondo azul | Módulo nuevo o refinado en esta iteración |
| Sin color | Módulo heredado de las Iteraciones 1 y 2 |
| Etiquetas A, B, C, F, P2, P3, SEC2, U1, U2, RF-04, RF-08 | Decisión o driver que sostiene el módulo |

**Qué cambia respecto de la Iteración 2**

- **Presentación:** la app móvil gana base local cifrada, cliente de sincronización y módulo GPS. Aparece la vista de itinerario compartido.
- **Aplicación:** se suman los casos de uso del panel, edición, compartir, sincronización y soporte con agencia. Los workers de ingesta ahora asignan reservas a viajes.
- **Dominio:** se agregan las reglas de agrupación y precedencia (`TripAssigner`, `ReservationMergePolicy`), `SharedLink`, `EmailFilterPolicy` y el puerto propio de la agencia (`AgencyServicePort`, que refina el ADR-05).
- **Infraestructura:** se agregan `PgBouncer`, la caché local, el `AgencyAdapter`, el `EmailFilterModule` y `OtpSender`.

**Puertos propuestos por mí:** el documento nombra `AgencyServicePort`, pero no define puertos para el repositorio, la tabla de tareas ni el envío de OTP. Los agregué (`TripRepositoryPort`, `TareaPort`, `OtpPort`) para que los casos de uso no dependan de la infraestructura y se respete la regla de dependencias estricta. Si preferís otra solución, se sacan sin afectar al resto del diagrama.

---

## Vista 2A · Componentes y conectores: consulta, edición, sincronización y compartir

```mermaid
---
title: Vista de componentes y conectores (runtime) · Consulta, edición, sincronización y compartir · Trotamundos · Iteración 3
---
flowchart LR
    subgraph CLI["Clientes"]
        PW["Panel web"]
        subgraph MOB["App móvil"]
            UIM["UI móvil"]
            SYC["Cliente de sincronización"]
            LDB[("Base local cifrada<br/>SQLCipher")]
        end
        DST["Navegador del destinatario<br/>vista compartida"]
    end

    GW["API Gateway / BFF<br/>rate limiting"]

    subgraph NODO["Nodo de aplicación · sin estado"]
        TQ["TripQueryUseCase"]
        TC["TripCommandUseCase"]
        SY["SyncUseCase"]
        SH["ShareItineraryUseCase"]
        CAC["Caché local LRU<br/>TTL 15 s"]
        OTS["OtpSender"]
    end

    PGB["PgBouncer"]
    REP[("Réplica de lectura regional")]
    PRI[("PostgreSQL primario<br/>trips, reservations, shared_links")]
    MAIL["Servicio de correo saliente"]

    PW -->|"GET trips"| GW
    UIM -->|"render inicial"| LDB
    UIM -->|"edición con conexión"| GW
    SYC --> LDB
    SYC -->|"GET sync?cursor<br/>POST operations"| GW
    DST -->|"OTP y GET shared-trips"| GW

    GW -->|"solicitud / respuesta"| TQ
    GW -->|"solicitud / respuesta"| TC
    GW -->|"solicitud / respuesta"| SY
    GW -->|"solicitud / respuesta"| SH

    TQ -->|"lectura rápida"| CAC
    TQ -->|"fallo de caché"| PGB
    PGB -->|"lecturas"| REP
    TQ -. "réplica atrasada<br/>respecto de X-Min-Version" .-> PRI

    TC -->|"UPDATE con version<br/>misma transacción que la reserva"| PRI
    SY -->|"deltas"| PGB
    SY -->|"operaciones sin conexión<br/>con versión base"| PRI

    SH -->|"valida en cada request<br/>nunca réplica ni caché"| PRI
    SH -->|"genera código"| OTS
    OTS -->|"envía"| MAIL
    MAIL -.->|"correo con OTP"| DST

    PRI ==>|"replicación"| REP
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha punteada | Ruta condicional (lectura que cae al primario) o canal fuera de banda (correo con el OTP) |
| Flecha gruesa `==>` | Replicación de datos |
| Cilindro | Almacén de datos |
| Subgrafo | Agrupación de componentes que corren juntos (cliente, app móvil o proceso de aplicación) |

| Componente | Responsabilidad | Driver |
|---|---|---|
| Caché local LRU (TTL 15 s) | Absorbe lecturas repetidas sin guardar estado de sesión | P2, S1 |
| PgBouncer y réplica regional | Sirven `itinerary_summary` sin joins y protegen la base en picos | P2, S1 |
| `TripCommandUseCase` | Edita la reserva y recalcula el resumen con control optimista en una sola transacción | P2, ADR-13 |
| Base local cifrada y cliente de sync | Primer render sin red y sincronización delta en segundo plano | P3 |
| `ShareItineraryUseCase` | Valida destinatario, token hasheado y vigencia contra el primario en cada request | SEC2 |

**Notas**

- Las respuestas del itinerario compartido llevan `Cache-Control: private, no-store`, por eso en esta vista no pasan por la CDN ni por la caché local.
- El documento no indica de dónde se leen los deltas de sincronización. Los dibujé saliendo de la réplica, como el resto de las lecturas; si salen del primario, solo cambia esa flecha.

---

## Vista 2B · Componentes y conectores: ingesta, filtrado de correo y soporte con agencia

```mermaid
---
title: Vista de componentes y conectores (runtime) · Ingesta, filtrado de correo y soporte con agencia · Trotamundos · Iteración 3
---
flowchart LR
    USR["Usuario"]
    GW["API Gateway / BFF"]
    PRO["Proveedores externos"]
    MB["Buzones de correo"]
    AGE["Agencia preferida"]

    subgraph NODO["Nodo de aplicación · sin estado"]
        REC["Receptor de webhooks"]
        SON["Sondeo periódico"]
        EFM["EmailFilterModule<br/>whitelist, SPF/DKIM/DMARC,<br/>cuarentena"]
        W["Workers de ingesta<br/>TripAssigner y MergePolicy"]
        AS["AgencySupportUseCase"]
        subgraph INT["Integración resiliente"]
            CB["Circuit breaker<br/>timeout de 5 s"]
            AP["Adaptador de proveedor"]
            AGA["AgencyAdapter"]
        end
    end

    PRI[("PostgreSQL primario<br/>reservas, viajes, tabla de tareas,<br/>whitelists, agency_requests")]

    PRO -->|"webhook"| REC
    REC ==>|"tarea PENDING<br/>con clave de idempotencia"| PRI

    SON --> EFM
    EFM -->|"fase 1: cabeceras<br/>fase 2: cuerpo solo si pasa"| MB
    EFM ==>|"tarea PENDING"| PRI
    EFM -. "descartado o cuarentena:<br/>solo hash de Message-ID" .-> PRI

    W <==>|"reclama y cierra tareas"| PRI
    W -->|"upsert idempotente y recalculo<br/>del resumen en una transacción"| PRI
    W -->|"consulta de detalles<br/>y reintentos de agencia"| CB
    CB --> AP
    CB --> AGA
    AP -->|"solicitud / respuesta"| PRO
    AGA -->|"HTTP"| AGE

    USR -->|"POST agency/support"| GW
    GW --> AS
    AS -->|"contexto canónico del viaje"| CB
    AS -. "timeout o circuito abierto:<br/>tarea AGENCY_SUPPORT<br/>y ticket provisional" .-> PRI
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha gruesa `==>` | Intercambio asíncrono a través de la tabla de tareas, como en la Iteración 2 |
| Flecha punteada | Ruta degradada o de descarte: la solicitud no se pierde (agencia) o el mensaje no se almacena (correo) |
| Cilindro | Almacén de datos |
| Subgrafo | Agrupación de componentes que corren juntos |

| Componente | Responsabilidad | Driver |
|---|---|---|
| `EmailFilterModule` | Pide primero solo cabeceras, aplica whitelist y autenticidad, y descarta sin guardar el cuerpo | RF-08, SEC1 |
| Workers de ingesta | Upsert idempotente y ordenado, asignación a viaje y precedencia manual vs proveedor | ADR-13 |
| Circuit breaker + `AgencyAdapter` | Aísla la llamada a la agencia; si falla, `AgencySupportUseCase` encola la tarea y entrega un ticket provisional | U2 |
| Tabla de tareas | Reintentos con backoff de 10 s, 30 s y 60 s, y luego crecientes hasta 24 h | U2 |

---

## Vista 3 · Despliegue: lectura regional y dispositivos

```mermaid
---
title: Vista de despliegue (asignación) · Trotamundos · Iteración 3
---
flowchart TB
    subgraph DEV["Dispositivos y navegadores"]
        MOBD["Teléfono<br/>app móvil y base SQLCipher<br/>clave en Keystore / Keychain"]
        BRW["Navegador web<br/>panel y vista compartida"]
    end

    DNS["DNS global con health checks<br/>failover automático"]
    CDN["CDN<br/>solo recursos estáticos"]
    EXT["Agencia, proveedores y<br/>servicios de correo"]

    subgraph REA["Región A"]
        LBA["Balanceador regional"]
        subgraph A1Z["Zona de disponibilidad 1"]
            NA1["Nodo de aplicación<br/>casos de uso, workers, sondeo,<br/>caché local y circuit breakers"]
            PGA1["PgBouncer"]
            DBA[("PostgreSQL primario<br/>incluye tabla de tareas")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            NA2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            PGA2["PgBouncer"]
            DBA2[("Réplica de lectura regional")]
        end
    end

    subgraph REB["Región B · datos multirregión: Iteración 4"]
        LBB["Balanceador regional"]
        NB1["Nodo de aplicación<br/>mismo contenido, sin estado"]
        PGB1["PgBouncer"]
        DBB[("Réplica entre regiones")]
    end

    BRW -->|"estáticos"| CDN
    BRW -->|"API"| DNS
    MOBD -->|"API y sincronización"| DNS
    DNS --> LBA
    DNS -. "failover" .-> LBB

    LBA --> NA1
    LBA --> NA2
    NA1 -->|"lecturas"| PGA1
    NA2 -->|"lecturas"| PGA2
    PGA1 --> DBA2
    PGA2 --> DBA2
    NA1 -->|"escrituras, tareas<br/>y validación de enlaces"| DBA
    NA2 -->|"escrituras, tareas<br/>y validación de enlaces"| DBA
    DBA ==>|"replicación síncrona"| DBA2
    DBA ==>|"replicación entre regiones"| DBB

    LBB --> NB1
    NB1 -.->|"lecturas"| PGB1
    PGB1 -.-> DBB

    NA1 <-->|"llamadas salientes"| EXT
    NA2 <-->|"llamadas salientes"| EXT

    style REB stroke-dasharray: 5 5
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Subgrafo "Región" | Unidad de falla total (A1). El borde discontinuo marca lo que todavía no está definido |
| Subgrafo "Zona de disponibilidad" | Unidad de falla parcial |
| Flecha continua | Tráfico de solicitudes y de datos |
| Flecha gruesa `==>` | Replicación de datos |
| Flecha punteada | Camino que solo se activa en failover o que se define en la Iteración 4 |
| Cilindro | Nodo de almacenamiento |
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

[Ver documentacion de ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-3)