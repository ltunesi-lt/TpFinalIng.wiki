# Trotamundos · Iteración 5 (ADD)

## Paso 1 · Confirmar información de requerimientos

Esta iteración cierra los pendientes que la Iteración 4 trasladó a la 5 (acceso a buzones por OAuth, gestión y rotación de claves, notificaciones RF-07, archivado y redes sociales) y cumple la referencia anticipada de la Iteración 3 al ADR-24 (notificaciones). La numeración de ADRs continúa desde el ADR-21. Los requerimientos avanzados (recomendador, chatbot) quedan fuera del alcance actual (ADR-27).

| ID | Requerimiento | Origen | Driver | Tratamiento en la Iteración 5 |
|---|---|---|---|---|
| RF-02 (seguridad) | Acceso seguro y autorizado a los correos | Consigna (Seguridad); It. 2 (SEC1) y It. 4 (pendiente) | SEC3 | OAuth 2.0 con scopes de solo lectura (ADR-22) y claves versionadas con rotación (ADR-23) |
| RF-07 | Notificación de cambios al usuario | It. 1 y 2; ADR-24 anticipado en It. 3 | N1 | Outbox transaccional sobre la tabla de tareas y canales detrás de un puerto (ADR-24) |
| RF-05 | Ciclo de vida del viaje: archivado automático | Consigna; It. 1 | LIFE1 | Barrido incremental con estado explícito `ARCHIVED` (ADR-25) |
| RF-09 / interoperabilidad | Compartir itinerarios en redes sociales | Consigna (Interoperabilidad) | SOC1 | Tarjeta social sanitizada por lista blanca, convive con ADR-10 (ADR-26) |
| RF-06 / U2 | Agencia preferida | It. 3 (ADR-12) | — | Sin cambios; sus estados se notifican por N1 |
| Avanzados | Recomendador o chatbot | Consigna | — | Diferidos, con puntos de extensión (ADR-27, propuesto) |

**Entradas heredadas**

- Capas con dependencias estrictas y puertos definidos en el dominio (ADR-01, ADR-02).
- Tabla de tareas con leases, claim `SKIP LOCKED`, idempotencia y bulkheads (ADR-06, ADR-16); circuit breaker por instancia (ADR-07).
- Resumen JSONB con control optimista y `change_seq` (ADR-09); sincronización móvil delta (ADR-11); `shared_links` con destinatario designado (ADR-10).
- Escritor único multirregión con fencing (ADR-15); gestor de secretos y réplica analítica (ADR-17); localización (ADR-20); observabilidad (ADR-21).

**Decisiones previas que esta iteración refina**

| Decisión previa | Refinamiento |
|---|---|
| ADR-08 (AES-256 con clave en variables de entorno) | Pasa a AES-256-GCM con claves versionadas en el gestor de secretos y rotación en segundo plano; reemplazada parcialmente por ADR-23 |
| ADR-16 (tipos de tarea y prioridades) | Se agregan los tipos `NOTIFY`, `ARCHIVE_SWEEP`, `REENCRYPT` y `RENDER_SOCIAL_CARD` y se actualiza el orden de prioridad (ADR-24) |
| ADR-14 (filtrado en dos fases) | Los scopes OAuth pedidos son los mínimos que permiten esa obtención (ADR-22) |
| ADR-11 (sincronización móvil) | `ARCHIVED` viaja por `change_seq` como cualquier otro cambio (ADR-25) |
| ADR-10 (compartir con destinatario designado) | La tarjeta social es una proyección pública mínima y no reemplaza el flujo con OTP (ADR-26) |
| ADR-20 (localización) | Notificaciones y tarjetas sociales usan los mismos catálogos |

## Paso 2 · Elementos del sistema a refinar

| Capa | Elemento a refinar | Motivo y ajuste |
|---|---|---|
| Presentación | Pantallas de conexión de buzón, preferencias de notificación, historial de viajes y compartir en redes | SEC3, N1, LIFE1, SOC1 |
| Aplicación | `MailboxConnectionUseCase`, `NotificationUseCase`, `TripArchiveUseCase` (barrido), `SocialShareUseCase` | Casos de uso nuevos; el barrido y las notificaciones corren como tareas de ADR-16 |
| Dominio | `MailboxConnection`, `ChangeClassifier`, `NotificationPolicy`, `Trip` (reglas de archivado), `SocialShareCard`; puertos `MailboxAuthPort`, `KeyRingPort`, `NotificationChannelPort` | Reglas de negocio y contratos nuevos, siempre definidos en el dominio |
| Infraestructura e Integración | Adaptadores OAuth por proveedor de correo, `KeyRing` sobre el gestor de secretos, adaptadores de push y correo, `SocialCardRenderer`, endpoint `/share/social/{token}`, índices parciales | Implementan los puertos; el resto de la infraestructura no cambia |

**Objetivos de la iteración**

- 0 contraseñas de correo almacenadas; revocación del acceso a un buzón efectiva en ≤ 1 min; rotación de claves sin interrupción (SEC3).
- Notificar un cambio relevante en ≤ 60 s desde que se confirma, sin duplicados (N1).
- Archivar el 100 % de los viajes que superan la gracia configurada (48 h) en ≤ 15 min, sin degradar el panel (LIFE1).
- Servir una tarjeta social en ≤ 1,5 s (p95) exponiendo 0 campos fuera de una lista blanca (SOC1).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| SEC3 | Un usuario conecta, usa y desconecta su buzón; la clave de cifrado se rota | (H, H) | 0 contraseñas de correo en la base; tras desconectar, el sondeo deja de usar la conexión en ≤ 1 min; rotación con 0 errores de descifrado y 100 % de filas re-cifradas |
| N1 | Un proveedor cancela o cambia el horario de una reserva | (H, M) | Notificación entregada al proveedor de push en ≤ 60 s (p95) desde la confirmación del cambio; 0 duplicados por `(viaje, versión, tipo)`; si el push falla, correo en ≤ 5 min |
| LIFE1 | Un viaje termina | (M, M) | Archivado en ≤ gracia (48 h) + 15 min; esperas por bloqueo de escritura p99 < 100 ms durante el barrido |
| SOC1 | Un usuario comparte su viaje en una red social | (L, M) | Tarjeta servida en ≤ 1,5 s (p95); 0 campos fuera de la lista blanca; al revocar, deja de servirse en nuestro borde en ≤ 1 min |

## Paso 4 · Conceptos de diseño

### Decisión A · Acceso a buzones por OAuth 2.0 y claves versionadas (SEC3) → ADR-22 y ADR-23

**Problema:** el diseño previo guarda "credenciales o tokens" cifrados con una clave en variables de entorno, sin rotación y sin definir cómo se obtiene el acceso. Una contraseña de correo cifrada sigue siendo una contraseña.

**Diseño**

- Flujo Authorization Code con PKCE y parámetro `state`. Scopes mínimos de solo lectura, suficientes para la obtención en dos fases del ADR-14. Los proveedores pueden exigir un proceso de verificación de la aplicación para scopes de lectura de correo; debe contemplarse en el cronograma.
- Solo se persiste el **refresh token**, cifrado. El access token es efímero y vive en memoria del worker.
- Tabla `mailbox_connections(id, user_id, provider, scope, encrypted_refresh_token, key_version, status, last_sync_at, revoked_at)` con estados `ACTIVE`, `NEEDS_REAUTH` y `REVOKED`.
- Cada tarea de sondeo verifica `status = ACTIVE` antes de usar la conexión; al desconectar se revoca el token en el proveedor, se marca `REVOKED` y se cancelan las tareas pendientes de esa conexión. Un `invalid_grant` pasa la conexión a `NEEDS_REAUTH` y dispara una notificación (Decisión B).
- Cifrado AES-256-GCM con formato `v{key_version}.{nonce}.{texto cifrado}`. Las claves viven en el gestor de secretos ya incorporado en el ADR-17 (una clave de cifrado distinta del pepper HMAC) y se replican a cada región (ADR-15).
- **Rotación:** (1) se crea la versión N+1 y se verifica su disponibilidad en todas las regiones; (2) se activa para escrituras; (3) tareas `REENCRYPT` en lotes, idempotentes, re-cifran las filas con versión menor; (4) con 0 filas en la versión anterior se deshabilita y luego se destruye. Ante compromiso de clave, rotación de emergencia y revocación de los tokens OAuth afectados.

### Decisión B · Notificación de cambios con outbox transaccional (RF-07, N1) → ADR-24

**Problema:** hay que avisar al usuario de cambios relevantes sin notificar algo que luego no se confirmó, sin duplicar avisos ante reintentos y sin que la caída del servicio de push bloquee la ingesta.

**Diseño**

- El `ChangeClassifier` (dominio) compara la reserva antes y después de aplicar `ReservationMergePolicy` (ADR-13) y clasifica: `CANCELLATION`, `SCHEDULE_CHANGE` u otros cambios silenciosos. También generan notificación los estados de la agencia (ADR-12) y `NEEDS_REAUTH` (ADR-22).
- En la **misma transacción** que actualiza la reserva y el resumen, se inserta una tarea `NOTIFY` con `idempotency_key = notify:{trip_id}:{trip_version}:{tipo}` (outbox transaccional sobre la tabla `tasks`, ADR-16).
- Un worker de tipo `NOTIFY` resuelve preferencias por categoría y canal, renderiza el texto en el idioma del usuario (ADR-20) y envía mediante `NotificationChannelPort` (push y correo), cada adaptador con su propio circuit breaker (ADR-07). Si el push falla tras los reintentos, se envía por correo.
- Los cambios del mismo viaje dentro de una ventana de 30 s se agrupan en un solo aviso.
- Carga mínima: el push no incluye códigos de reserva ni datos personales visibles en pantalla bloqueada.
- Prioridad entre tareas (actualiza ADR-16): webhooks > `NOTIFY` > escaneo de correo > soporte de agencia > mantenimiento (`ARCHIVE_SWEEP`, `REENCRYPT`, `RENDER_SOCIAL_CARD`).

### Decisión C · Archivado incremental con estado explícito (RF-05, LIFE1) → ADR-25

**Problema:** el panel solo debe mostrar viajes activos; la app móvil y la analítica necesitan además saber que un viaje pasó a archivado.

**Diseño**

- Estado explícito `status = ACTIVE | ARCHIVED`, con `archived_at` y `archive_pinned` (si el usuario desarchiva manualmente un viaje pasado, el barrido lo respeta).
- **Barrido incremental** en lugar de un cron nocturno (el sistema es global y no hay una ventana común de poco tráfico): una tarea `ARCHIVE_SWEEP` se reprograma a sí misma cada 15 min con `idempotency_key` por ventana y procesa lotes de 500:

```sql
WITH batch AS (
  SELECT id FROM trips
   WHERE status = 'ACTIVE' AND archive_pinned = false
     AND end_date < now() - interval '48 hours'
   ORDER BY end_date
   LIMIT 500
   FOR UPDATE SKIP LOCKED)
UPDATE trips t
   SET status = 'ARCHIVED', archived_at = now(), updated_at = now(),
       version = t.version + 1, change_seq = nextval('trip_change_seq')
  FROM batch WHERE t.id = batch.id
RETURNING t.id;
```

- Incrementar `version` y `change_seq` es obligatorio: así la app móvil recibe el cambio por la sincronización delta (ADR-11) y cualquier worker que esté editando ese viaje falla su control optimista y relee (ADR-09). `SKIP LOCKED` evita esperar por viajes en edición; se recogen en la corrida siguiente.
- Índices parciales: `trips_active_by_user_idx ON trips (user_id, start_date) WHERE status = 'ACTIVE'` para el panel y `trips_archive_candidates_idx ON trips (end_date) WHERE status = 'ACTIVE' AND archive_pinned = false` para el barrido. Así los viajes archivados no ocupan los índices que usa el panel.
- El historial se consulta con `status=ARCHIVED` y paginación. No se borra físicamente: la réplica analítica (ADR-17) conserva los datos. La política de retención y borrado a pedido del usuario queda como pendiente.
- La gracia de 48 h es un parámetro de configuración: cubre reclamos o reembolsos posteriores al viaje (RF-06) y diferencias horarias.

### Decisión D · Tarjeta social sanitizada por lista blanca (SOC1) → ADR-26

**Problema:** la consigna pide interoperar con redes sociales para compartir itinerarios, pero también que solo personas designadas los visualicen (SEC2, ADR-10). Ambas cosas se reconcilian así: la red social recibe una **vista previa mínima**, nunca el itinerario.

**Diseño**

- La tarjeta social es opt-in. Se crea en `shared_links` con `kind = SOCIAL_CARD`, token aleatorio de 256 bits guardado hasheado, `expires_at` (30 días por defecto, máximo 90) y revocación.
- `SocialShareCard` se construye en el dominio por **lista blanca** de campos: destino, duración en días y contadores de vuelos y hoteles. Las fechas exactas están desactivadas por defecto y el usuario puede habilitarlas. Nunca incluye nombres, PNR, asientos, emails ni enlaces de check-in.
- Al crear el enlace, una tarea `RENDER_SOCIAL_CARD` genera un snapshot (JSON, texto localizado e imagen) almacenado aparte. `GET /share/social/{token}` solo lee ese snapshot, sin joins ni datos del viaje, lo que sostiene el 1,5 s.
- La respuesta es HTML con `og:title`, `og:description`, `og:image`, `twitter:card` y `noindex`. Una persona que abre el enlace ve una página de presentación de Trotamundos, no el viaje. Para ver el itinerario completo debe ser designada por el flujo del ADR-10.
- Caché pública de 5 min en CDN, con purga al revocar. Las plataformas sociales también guardan su propia copia de la vista previa y eso no se puede controlar; por eso la proyección es mínima y la garantía de ≤ 1 min se limita a nuestro borde.
- Rate limiting por token e IP.

### Decisión E · Alcance de los requerimientos avanzados (propuesta) → ADR-27

Se mantiene fuera del prototipo, con puntos de extensión identificados. La elección entre recomendador y chatbot queda para confirmar por el equipo.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad | Decisión |
|---|---|---|---|
| Presentación | Pantalla de conexión de buzón | Iniciar OAuth y mostrar estado de la conexión (activa, requiere reautorización) | A |
| Presentación | Preferencias de notificación | Elegir categorías y canales | B |
| Presentación | Historial y panel de viajes | Panel con `ACTIVE`; historial con `ARCHIVED`; desarchivar | C |
| Presentación | Compartir en redes | Elegir campos a mostrar, crear, previsualizar y revocar la tarjeta | D |
| Aplicación | `MailboxConnectionUseCase` | Conectar, renovar y revocar buzones | A |
| Aplicación | `NotificationUseCase` y worker `NOTIFY` | Resolver preferencias, renderizar y enviar | B |
| Aplicación | `TripArchiveUseCase` (tarea `ARCHIVE_SWEEP`) | Barrido incremental y reprogramación | C |
| Aplicación | `SocialShareUseCase` | Crear snapshot, expiración y revocación | D |
| Dominio | `MailboxConnection`, `MailboxAuthPort`, `KeyRingPort` | Estados de conexión y contratos de OAuth y claves | A |
| Dominio | `ChangeClassifier`, `NotificationPolicy`, `NotificationChannelPort` | Qué se notifica y por qué canal | B |
| Dominio | `Trip` (reglas de archivado) | Condición de archivado, `archive_pinned` | C |
| Dominio | `SocialShareCard` | Construcción por lista blanca | D |
| Infraestructura e Integración | Adaptadores OAuth por proveedor | Intercambio de código, renovación y revocación de tokens | A |
| Infraestructura e Integración | `KeyRing` (gestor de secretos) y tarea `REENCRYPT` | Claves versionadas y re-cifrado | A |
| Infraestructura e Integración | Adaptadores de push y correo con breaker | Entrega de notificaciones | B |
| Infraestructura e Integración | Índices parciales de `trips` | Panel y barrido eficientes | C |
| Infraestructura e Integración | `SocialCardRenderer`, almacenamiento de imágenes y endpoint público | Snapshot y servicio de la tarjeta | D |

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
|---|---|---|
| `GET /api/v1/mailboxes/connect/{provider}` y `GET /api/v1/mailboxes/callback` | UI → `MailboxConnectionUseCase` | Inicio y cierre del flujo OAuth con `state` y PKCE |
| `DELETE /api/v1/mailboxes/{id}` | UI → `MailboxConnectionUseCase` | Revoca el token en el proveedor y marca `REVOKED` |
| `MailboxAuthPort`, `KeyRingPort` | Dominio ← Infraestructura | Contratos de OAuth y de claves versionadas |
| `GET/PUT /api/v1/notification-preferences` | UI → `NotificationUseCase` | Preferencias por categoría y canal |
| `POST /api/v1/devices` | App móvil → `NotificationUseCase` | Registro de token de push |
| `NotificationChannelPort` | Dominio ← Infraestructura | Contrato de envío; adaptadores de push y correo |
| `GET /api/v1/trips?status=ACTIVE\|ARCHIVED&cursor=` | UI → `TripQueryUseCase` | Panel o historial, paginado |
| `POST /api/v1/trips/{id}/archive` y `/unarchive` | UI → `TripCommandUseCase` | Archivado manual; el desarchivado fija `archive_pinned` |
| `POST /api/v1/trips/{id}/share/social` | UI → `SocialShareUseCase` | Crea la tarjeta con los campos elegidos |
| `DELETE /api/v1/shared-links/{id}` | UI → `ShareItineraryUseCase` | Revoca enlaces de ambos tipos (ya existía en ADR-10); purga la caché si es social |
| `GET /share/social/{token}` | Crawlers y navegadores → API | HTML con metadatos OpenGraph del snapshot |
| Tareas `NOTIFY`, `ARCHIVE_SWEEP`, `REENCRYPT`, `RENDER_SOCIAL_CARD` | Aplicación → tabla `tasks` | Nuevos tipos con `idempotency_key` y bulkhead propio (ADR-16) |

### Modelo de datos (cambios sobre la Iteración 3)

```mermaid
erDiagram
  USERS ||--o{ MAILBOX_CONNECTIONS : conecta
  USERS ||--o{ NOTIFICATION_PREFERENCES : configura
  USERS ||--o{ DEVICE_TOKENS : registra
  TRIPS ||--o{ SHARED_LINKS : comparte
  MAILBOX_CONNECTIONS {
    uuid id PK
    uuid user_id FK
    string provider
    string scope
    bytea encrypted_refresh_token
    int key_version
    string status
    timestamptz last_sync_at
    timestamptz revoked_at
  }
  NOTIFICATION_PREFERENCES {
    uuid user_id FK
    string category
    string channel
    boolean enabled
  }
  DEVICE_TOKENS {
    uuid id PK
    uuid user_id FK
    string platform
    string push_token
  }
  TRIPS {
    uuid id PK
    string status
    timestamptz archived_at
    boolean archive_pinned
  }
  SHARED_LINKS {
    uuid id PK
    string kind
    string token_hash
    jsonb card_snapshot
    string image_url
    timestamptz expires_at
    boolean is_active
  }
```
Convenciones de todos los diagramas:

- Los elementos en **verde** son nuevos en la Iteración 5; los grises vienen de las Iteraciones 1 a 4.
- Línea continua: llamada síncrona. Línea punteada: comunicación asíncrona mediante la tabla `tasks` (ADR-16).

---

## 1. Vista de componentes y conectores (runtime)

```mermaid
flowchart LR
    subgraph CLI["Clientes"]
        WEB["Panel web"]
        MOB["App móvil<br/>SQLCipher y sync delta"]
        CRAW["Crawlers y navegadores<br/>de redes sociales"]
    end

    CDN["CDN<br/>caché pública 5 min con purga"]
    GW["API Gateway / BFF<br/>rate limiting y load shedding"]

    subgraph APP["Aplicación · casos de uso"]
        TQ["TripQueryUseCase<br/>ACTIVE o ARCHIVED"]
        TC["TripCommandUseCase<br/>archivar y desarchivar"]
        SH["ShareItineraryUseCase<br/>destinatario designado y OTP"]
        AG["AgencySupportUseCase"]
        MBU["MailboxConnectionUseCase"]
        NU["NotificationUseCase"]
        SS["SocialShareUseCase"]
    end

    subgraph WRK["Workers con lease y bulkheads · ADR-16"]
        WI["Worker de ingesta"]
        WP["Worker de sondeo de buzones"]
        WN["Worker NOTIFY"]
        WA["Worker ARCHIVE_SWEEP"]
        WR["Worker REENCRYPT"]
        WS["Worker RENDER_SOCIAL_CARD"]
    end

    subgraph INF["Infraestructura e Integración"]
        CBP["Adaptadores de proveedores<br/>con circuit breaker"]
        OAU["Adaptadores OAuth<br/>MailboxAuthPort"]
        KR["KeyRing<br/>AES-256-GCM versionado"]
        CHP["Adaptador push<br/>con breaker"]
        CHM["Adaptador correo<br/>con breaker"]
        SCR["SocialCardRenderer"]
        OTP["OtpSender"]
        CL["Caché LRU local<br/>TTL 15 s"]
    end

    subgraph DATA["Datos"]
        DBW[("PostgreSQL escritor<br/>trips, reservations, shared_links,<br/>mailbox_connections, tasks")]
        DBR[("Réplica de lectura regional")]
        OBJ[("Almacenamiento de imágenes<br/>de tarjetas sociales")]
    end

    SM["Gestor de secretos<br/>claves de cifrado y pepper HMAC"]

    subgraph EXT["Sistemas externos"]
        PROV["Proveedores de viaje<br/>aerolíneas, hoteles, rentadoras"]
        MAIL["Proveedores de correo<br/>OAuth 2.0"]
        PUSH["Servicios de push<br/>APNs y FCM"]
        SMTP["Servicio de envío de correo"]
        AGE["Agencia preferida"]
        SOC["Redes sociales"]
    end

    WEB --> GW
    MOB --> GW
    CRAW --> CDN
    CDN -->|"GET /share/social/token"| GW

    GW --> TQ
    GW --> TC
    GW --> SH
    GW --> AG
    GW --> MBU
    GW --> NU
    GW --> SS

    TQ --> CL
    CL --> DBR
    TC --> DBW
    SH --> DBW
    SH --> OTP
    SS --> DBW
    NU --> DBW
    MBU --> OAU
    MBU --> DBW
    MBU --> KR
    AG --> AGE

    SS -. "RENDER_SOCIAL_CARD" .-> DBW
    TC -. "ARCHIVE_SWEEP se reprograma" .-> DBW
    DBW -. "claim SKIP LOCKED" .-> WI
    DBW -. "claim SKIP LOCKED" .-> WP
    DBW -. "claim SKIP LOCKED" .-> WN
    DBW -. "claim SKIP LOCKED" .-> WA
    DBW -. "claim SKIP LOCKED" .-> WR
    DBW -. "claim SKIP LOCKED" .-> WS

    PROV -->|"webhooks y APIs"| CBP
    CBP --> WI
    WI -->|"upsert, resumen y tarea NOTIFY<br/>en una transacción"| DBW

    WP --> OAU
    OAU --> MAIL
    WP --> KR
    WP -->|"crea tareas de ingesta"| DBW

    WN --> CHP
    WN --> CHM
    CHP --> PUSH
    CHM --> SMTP

    WA -->|"ACTIVE a ARCHIVED<br/>version y change_seq"| DBW
    WR --> KR
    WR -->|"re-cifra filas con versión menor"| DBW
    WS --> SCR
    SCR --> OBJ
    WS -->|"card_snapshot"| DBW
    SS -->|"URL pública de la tarjeta"| SOC
    CRAW -. "lee la vista previa" .-> SOC

    KR --> SM

    classDef nuevo fill:#d6f5d6,stroke:#2e7d32,color:#000;
    classDef previo fill:#eeeeee,stroke:#777,color:#000;
    class MBU,NU,SS,WN,WA,WR,WS,OAU,KR,CHP,CHM,SCR,OBJ,SOC nuevo;
    class TQ,TC,SH,AG,WI,WP,CBP,OTP,CL,DBW,DBR,SM,PROV,MAIL,AGE previo;
```

**Conectores clave**

| Conector | Tipo | Garantía |
|---|---|---|
| Ingesta → `NOTIFY` | Outbox transaccional en la misma transacción que el cambio | No se notifica un cambio no confirmado; `idempotency_key = notify:{trip}:{version}:{tipo}` evita duplicados |
| Workers ← `tasks` | Claim con `SKIP LOCKED`, lease y heartbeat | Sin doble toma; las tareas de un worker caído vuelven a `RETRY` |
| Sondeo → buzón | OAuth con access token en memoria | Solo se persiste el refresh token cifrado; se verifica `status = ACTIVE` antes de cada uso |
| `GET /share/social/{token}` | HTTP público vía CDN | Lee solo el snapshot; sin joins ni datos del viaje |
| `ARCHIVE_SWEEP` → `trips` | Lotes de 500 con `SKIP LOCKED` | Incrementa `version` y `change_seq`, así la app móvil lo recibe por sync delta |

---

## 2. Vista de módulos (capas y puertos)

```mermaid
flowchart TB
    subgraph PRES["Presentación"]
        P1["Conexión de buzón"]
        P2["Preferencias de notificación"]
        P3["Panel e historial de viajes"]
        P4["Compartir en redes"]
        P5["Vista de itinerario compartido"]
        P6["Módulo i18n"]
    end

    subgraph APPL["Aplicación"]
        A1["MailboxConnectionUseCase"]
        A2["NotificationUseCase"]
        A3["TripArchiveUseCase"]
        A4["SocialShareUseCase"]
        A5["TripQueryUseCase<br/>TripCommandUseCase<br/>ShareItineraryUseCase<br/>AgencySupportUseCase<br/>SyncUseCase"]
    end

    subgraph DOM["Dominio"]
        D1["MailboxConnection"]
        D2["ChangeClassifier<br/>NotificationPolicy"]
        D3["Trip<br/>reglas de archivado"]
        D4["SocialShareCard<br/>lista blanca"]
        D5["Reservation<br/>TripAssigner<br/>ReservationMergePolicy<br/>SharedLink<br/>EmailFilterPolicy"]
        subgraph PORTS["Puertos"]
            PT1["MailboxAuthPort"]
            PT2["KeyRingPort"]
            PT3["NotificationChannelPort"]
            PT4["TaskQueuePort"]
            PT5["ProviderPort<br/>AgencyServicePort"]
        end
    end

    subgraph INFR["Infraestructura e Integración"]
        I1["Adaptadores OAuth<br/>por proveedor de correo"]
        I2["KeyRing sobre gestor de secretos<br/>AES-256-GCM"]
        I3["Adaptadores push y correo<br/>con circuit breaker"]
        I4["Repositorio de tareas<br/>PostgreSQL"]
        I5["SocialCardRenderer<br/>endpoint público"]
        I6["Adaptadores de proveedores<br/>y agencia"]
        I7["Repositorios PostgreSQL<br/>índices parciales"]
    end

    PRES --> APPL
    APPL --> DOM

    PT1 -. "implementa" .- I1
    PT2 -. "implementa" .- I2
    PT3 -. "implementa" .- I3
    PT4 -. "implementa" .- I4
    PT5 -. "implementa" .- I6
    D3 -. "persistido por" .- I7
    D4 -. "snapshot por" .- I5

    classDef nuevo fill:#d6f5d6,stroke:#2e7d32,color:#000;
    classDef previo fill:#eeeeee,stroke:#777,color:#000;
    class P1,P2,P3,P4,A1,A2,A3,A4,D1,D2,D3,D4,PT1,PT2,PT3,I1,I2,I3,I5,I7 nuevo;
    class P5,P6,A5,D5,PT4,PT5,I4,I6 previo;
```

La regla de ADR-01 se mantiene: cada capa solo conoce a la inferior, y los puertos nuevos (`MailboxAuthPort`, `KeyRingPort`, `NotificationChannelPort`) se definen en el dominio y los implementa la infraestructura.

---

## 3. Vista de despliegue (multirregión)

```mermaid
flowchart TB
    USR["Usuarios web y móvil"]
    CRW["Crawlers de redes sociales"]
    GLB["Balanceador global con health checks<br/>TTL DNS 30 s"]
    CDN["CDN global<br/>tarjetas sociales y recursos i18n"]

    subgraph RA["Región A · escritora"]
        A_LB["Entrada regional"]
        subgraph A_APP["Capas sin estado · autoescalado multi-AZ"]
            A_API["API y casos de uso"]
            subgraph A_POOLS["Pools de workers con bulkheads"]
                A_WH["webhooks"]
                A_WN["NOTIFY"]
                A_WM["escaneo de correo"]
                A_WG["agencia"]
                A_WT["mantenimiento:<br/>ARCHIVE_SWEEP, REENCRYPT,<br/>RENDER_SOCIAL_CARD"]
            end
        end
        A_PGB["PgBouncer"]
        A_DB[("PostgreSQL escritor<br/>Multi-AZ síncrono")]
        A_AN[("Réplica analítica")]
        A_SM["Gestor de secretos<br/>claves versionadas"]
        A_OBJ[("Almacenamiento de imágenes")]
        A_OTEL["Colector OpenTelemetry"]
    end

    subgraph RB["Región B · recuperación y lecturas"]
        B_LB["Entrada regional"]
        subgraph B_APP["Capas sin estado · autoescalado multi-AZ"]
            B_API["API y casos de uso"]
            B_POOLS["Workers en espera<br/>solo actúan si la base es escribible"]
        end
        B_DB[("Réplica entre regiones")]
        B_SM["Gestor de secretos<br/>réplica de claves"]
        B_OBJ[("Almacenamiento de imágenes<br/>replicado")]
        B_OTEL["Colector OpenTelemetry"]
    end

    CTL["Controlador de failover con fencing"]

    subgraph EXT["Servicios externos"]
        MAILP["Proveedores de correo OAuth"]
        PUSHP["APNs y FCM"]
        SMTPP["Servicio de correo saliente"]
        PROVP["Proveedores de viaje y agencia"]
    end

    USR --> GLB
    CRW --> CDN
    CDN --> GLB
    GLB --> A_LB
    GLB --> B_LB
    A_LB --> A_API
    B_LB --> B_API

    A_API --> A_PGB --> A_DB
    A_POOLS --> A_PGB
    A_DB --> A_AN
    A_DB == "WAL asíncrono<br/>RPO objetivo menor a 5 s" ==> B_DB
    B_API --> B_DB
    B_POOLS -.-> B_DB

    A_SM == "replicación de claves<br/>antes de activar una versión" ==> B_SM
    A_API --> A_SM
    B_API --> B_SM
    A_OBJ == "replicación" ==> B_OBJ
    A_WT --> A_OBJ

    A_WM --> MAILP
    A_WN --> PUSHP
    A_WN --> SMTPP
    A_WH --> PROVP
    A_WG --> PROVP

    A_API -.-> A_OTEL
    B_API -.-> B_OTEL
    CTL -.-> A_DB
    CTL -.-> B_DB

    classDef nuevo fill:#d6f5d6,stroke:#2e7d32,color:#000;
    classDef previo fill:#eeeeee,stroke:#777,color:#000;
    class A_WN,A_WT,A_SM,B_SM,A_OBJ,B_OBJ,CDN,MAILP,PUSHP,SMTPP nuevo;
    class USR,GLB,A_LB,A_API,A_WH,A_WM,A_WG,A_PGB,A_DB,A_AN,A_OTEL,B_LB,B_API,B_POOLS,B_DB,B_OTEL,CTL,PROVP,CRW previo;
```


### Vista de secuencia: conexión de un buzón y revocación

```mermaid
sequenceDiagram
  actor U as Usuario
  participant UI as App o web
  participant M as MailboxConnectionUseCase
  participant P as Proveedor de correo
  participant DB as PostgreSQL
  participant W as Worker de sondeo
  U->>UI: conectar buzón
  UI->>M: iniciar conexión
  M-->>UI: URL de autorización con state y PKCE
  U->>P: autoriza scopes de solo lectura
  P-->>UI: código de autorización
  UI->>M: callback con código y state
  M->>P: intercambia código por tokens
  P-->>M: access token y refresh token
  M->>DB: guarda refresh token cifrado con key_version
  W->>DB: toma conexión ACTIVE
  W->>P: renueva access token en memoria y escanea
  U->>M: desconectar buzón
  M->>P: revoca el token
  M->>DB: status REVOKED y cancela tareas pendientes
  W->>DB: verifica status antes de cada sondeo
  DB-->>W: REVOKED, se omite la conexión
```

### Vista de secuencia: notificación con outbox transaccional

```mermaid
sequenceDiagram
  participant I as Worker de ingesta
  participant DB as PostgreSQL
  participant N as Worker NOTIFY
  participant PU as Canal push
  participant EM as Canal correo
  actor U as Usuario
  I->>DB: aplica cambio, recalcula resumen e inserta tarea NOTIFY en una transacción
  N->>DB: reclama tarea con SKIP LOCKED
  N->>N: resuelve preferencias e idioma
  N->>PU: envía push
  alt push entregado al proveedor
    PU-->>U: aviso del cambio
  else falla tras reintentos
    N->>EM: envía correo
    EM-->>U: aviso del cambio
  end
  N->>DB: marca tarea DONE
```

## Paso 7 · Verificación y refinamiento

Los criterios se medirán sobre el prototipo o en pruebas de ingeniería; hasta entonces su estado es *pendiente*.

| Driver | Cómo lo cubre el diseño | Criterio de verificación | Método | Estado |
|---|---|---|---|---|
| SEC3 | OAuth con scopes mínimos, refresh token cifrado, estado verificado en cada sondeo | 0 contraseñas en la base; conexión revocada deja de usarse en ≤ 1 min; `invalid_grant` pasa a `NEEDS_REAUTH` | Escaneo de la base, pruebas de revocación y de token vencido | Pendiente |
| SEC3 | Claves versionadas y tarea `REENCRYPT` | 0 errores de descifrado durante la rotación; 100 % de filas en la versión nueva | Rotación de prueba con carga activa | Pendiente |
| N1 | Outbox transaccional, idempotencia, fallback a correo | p95 ≤ 60 s hasta el proveedor de push; 0 duplicados con reintentos y workers caídos | Prueba de carga y fault injection en el canal | Pendiente |
| LIFE1 | Barrido incremental con índices parciales | Archivado en ≤ gracia + 15 min; esperas p99 < 100 ms; el panel no ve archivados; la app móvil recibe el cambio | Dataset sintético grande, concurrencia con ediciones y prueba de sincronización | Pendiente |
| SOC1 | Snapshot por lista blanca, CDN y purga | p95 ≤ 1,5 s; 0 campos fuera de la lista blanca; purga ≤ 1 min | Prueba de carga, prueba de propiedades sobre la serialización, validadores de OpenGraph | Pendiente |

**Trade-offs aceptados**

- OAuth depende de procesos de verificación de los proveedores de correo y suma flujos de reautorización.
- El outbox sobre `tasks` aumenta la carga sobre la tabla de tareas; se mitiga con el pool, la partición y el camino de salida de ADR-16 (`TaskQueuePort`).
- Los viajes quedan visibles hasta 48 h y 15 min después de terminar; es deliberado y configurable.
- La vista previa en redes puede persistir en cachés de terceros tras revocar; se mitiga con una proyección mínima.

**Pendientes identificados**

- Autenticación de los usuarios en Trotamundos (login, sesiones, proveedor de identidad): ninguna iteración la diseñó explícitamente; requiere un ADR.
- Política de retención y borrado a pedido del usuario de viajes archivados y datos personales.
- Elección definitiva del requerimiento avanzado (ADR-27).

---

## Modificaciones a ADRs anteriores

- **ADR-08:** estado *Accepted, parcialmente reemplazada por ADR-23* (cifrado, clave y rotación).
- **ADR-16:** el orden de prioridad y los tipos de tarea se actualizan según ADR-24 y ADR-25.
- **ADR-12:** sin cambios; sus estados se notifican por ADR-24.

## Registros de Decisiones Arquitectónicas (MADR)

### ADR-22 · Acceso a buzones de correo por OAuth 2.0 con scopes de solo lectura

- **Status:** Accepted. Refina ADR-08 y ADR-14.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

- **Status:** Accepted. Reemplaza parcialmente ADR-08.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

- **Status:** Accepted. Se apoya en ADR-06, ADR-07, ADR-16 y ADR-20.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

- **Status:** Accepted
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

- **Status:** Accepted. Complementa ADR-10.
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

- **Status:** Proposed
- **Date:** 2026-10-27
- **Deciders:** Equipo de Arquitectura Trotamundos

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

## Consolidación y trazabilidad

| Requerimiento funcional | ADRs |
|---|---|
| RF-01 Integración con terceros | 02, 06, 07, 16, 18 |
| RF-02 Procesamiento de correo | 06, 14, 16, 22, 23 |
| RF-03 Panel de viajes | 09, 11, 13 |
| RF-04 Gestión manual | 13 |
| RF-05 Ciclo de vida del viaje | 25 |
| RF-06 Resolución de problemas con la agencia | 05, 12, 24 |
| RF-07 Notificación de cambios | 24 |
| RF-08 Filtros y whitelists | 14 |
| RF-09 Compartir itinerarios | 10, 26 |
| RF-10 Analítica de datos | 17 |

| Atributo de calidad (consigna) | ADRs |
|---|---|
| Rendimiento y latencia | 06, 09, 11, 25 |
| Disponibilidad | 03, 15, 19 |
| Escalabilidad | 04, 09, 16 |
| Interoperabilidad | 02, 18, 22, 26 |
| Seguridad y privacidad | 08 (parcial), 10, 14, 17, 22, 23, 26 |
| Evolucionabilidad y mantenibilidad | 01, 02, 18, 21, 27 |
| Usabilidad e internacionalización | 11, 20, 24 |