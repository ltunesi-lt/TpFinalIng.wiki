# Trotamundos · Iteración 4 (ADD)

## Paso 1 · Confirmar información de requerimientos

Esta iteración aborda los drivers de analítica, disponibilidad en despliegues, evolucionabilidad e internacionalización (P4, D1, T1, M2) y cierra los pendientes de las Iteraciones 1 a 3 que condicionan la disponibilidad global: **datos multirregión (A1)**, **concurrencia de workers** sobre la tabla de tareas (P1, S1) y **observabilidad** para poder verificar los objetivos medibles.

| Requerimiento / driver | Origen | Tratamiento en la Iteración 4 |
|---|---|---|
| A1 · Caída de región (datos) | Iteración 1, ADR-03 | Topología de datos, RPO/RTO, failover con fencing (ADR-15) |
| P1, S1 · Ingesta sin pérdida ni duplicados | Iteración 2, ADR-06 | Claim con `SKIP LOCKED`, leases, heartbeat, idempotencia y bulkheads (ADR-16) |
| RF-10 · Analítica de datos (P4) | Iteración 1 | Réplica analítica dedicada, seudonimización con HMAC y roles (ADR-17) |
| T1 · Nuevo proveedor / evolución de contratos | ADR-02 | Pruebas de contrato en CI y detección de drift (ADR-18) |
| D1 · Despliegue sin interrupción | ADR-03 | Blue/Green, Expand-Contract y drenaje de workers (ADR-19) |
| M2 · Internacionalización | Consigna | Recursos JSON, `Intl`, zonas horarias (ADR-20) |
| OBS1 · Observabilidad (derivado) | Soporte de verificación | Métricas, trazas, logs y alertas por SLO (ADR-21) |

**Entradas heredadas:** capas estrictas (ADR-01), `ProviderPort` (ADR-02), multi-AZ/multirregión (ADR-03), tabla de tareas (ADR-06), circuit breaker por instancia (ADR-07), resumen JSONB con réplica regional (ADR-09), sincronización móvil (ADR-11).

**Decisiones previas que esta iteración refina:** ADR-03 (la replicación de datos pasa a tener topología explícita en ADR-15), ADR-06 (se completa con leases e idempotencia en ADR-16).

## Paso 2 · Elementos del sistema a refinar

| Capa o ámbito | Elemento a refinar | Motivo y ajuste |
|---|---|---|
| Infraestructura | Topología de datos y enrutamiento global | A1: un solo escritor, réplica entre regiones, balanceador global con health checks y fencing |
| Infraestructura | Tabla de tareas y workers | Claim concurrente seguro, leases, dead-letter, bulkheads por tipo de tarea |
| Infraestructura | Réplica analítica | P4: aislamiento de consultas pesadas, esquema `analytics_views`, seudonimización con HMAC |
| Entrega (CI/CD) | Pipeline de GitHub Actions | T1: contratos OpenAPI en cada PR y verificación nocturna |
| Infraestructura / Entrega | Orquestador y balanceador | D1: Blue/Green con probes, drenaje por SIGTERM y rollback |
| Presentación / Aplicación | Módulo de localización | M2: recursos JSON, formato con `Intl`, tiempos en UTC con zona horaria del evento |
| Transversal | Observabilidad | Telemetría con OpenTelemetry, SLIs y alertas por consumo de presupuesto de error |

**Objetivos de la iteración**

- Sostener A1: inactividad no planificada ≤ 5 min por mes, con RTO objetivo ≤ 3 min y RPO objetivo ≤ 5 s ante la caída de una región.
- Procesar cada tarea exactamente una vez a efectos prácticos (al menos una vez con handlers idempotentes), incluso con varias instancias y regiones.
- Ejecutar analítica pesada con degradación del p95 operativo ≤ 5 %.
- 0 minutos de inactividad en despliegues y rollback automático en ≤ 5 min.
- Detectar incompatibilidades de contrato en ≤ 10 min en CI.
- Incorporar un idioma nuevo en ≤ 5 días-persona sin tocar código.
- Poder medir P1, P5, P2 y la disponibilidad de forma continua.

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| A1 (refinamiento) | Caída total de una región | (H, H) | RTO ≤ 3 min, RPO ≤ 5 s, ≤ 5 min/mes de inactividad no planificada |
| P4 | Reportes y analítica pesada de monetización | (M, H) | Degradación del p95 operativo ≤ 5 %; consulta típica ≤ 15 min |
| D1 | Despliegue de una nueva versión en producción | (H, M) | 0 min de caída; rollback automático ≤ 5 min |
| T1 | Alta o cambio de un adaptador de proveedor | (M, M) | Incompatibilidad de contrato detectada ≤ 10 min en el pipeline |
| M2 | Ingreso a un mercado nuevo | (M, M) | Idioma nuevo en ≤ 5 días-persona modificando solo recursos |
| OBS1 (derivado) | Degradación de ingesta o panel | (M, M) | Incidente detectado y alertado ≤ 1 min |

## Paso 4 · Conceptos de diseño

### Decisión A · Datos multirregión: un escritor, réplica entre regiones y failover automático (A1) → ADR-15

**Problema:** ADR-03 pide replicación de datos pero no define quién escribe, cuánto dato se puede perder ni cómo se evita un doble escritor.

**Diseño**

- **Capa de aplicación activa-activa** (sin estado) en dos o más regiones, y **capa de datos de un solo escritor**: PostgreSQL gestionado con Multi-AZ síncrono dentro de la región (RPO = 0 ante caída de zona) y réplica asíncrona entre regiones.
- Las lecturas se sirven desde la réplica de cada región (ADR-09); las escrituras de regiones secundarias viajan al escritor.
- **Failover:** el balanceador global con health checks (TTL de DNS ≤ 30 s) desvía el tráfico; un controlador de failover promueve la réplica de la región sana y aplica **fencing** del primario anterior (se lo deja en solo lectura y fuera del balanceador) para evitar doble escritor.
- Los workers corren en todas las regiones pero solo trabajan donde la base es escribible (consultan `pg_is_in_recovery()`), por lo que tras la promoción retoman sin intervención.
- **Presupuesto:** con un failover al mes, detección + promoción + redirección deben sumar ≤ 3 min para mantener los 5 min/mes.

**Qué se acepta y qué se compensa:** la replicación entre regiones es asíncrona, por lo que existe una ventana de RPO ≤ 5 s. Se compensa porque los datos ingeridos se pueden **re-consultar** al proveedor o re-escanear del correo (idempotente, ADR-13), y los cambios manuales recientes siguen en la base local del cliente (ADR-11) y se reenvían al reconectar.

### Decisión B · Concurrencia segura de workers y tareas con lease (P1, S1) → ADR-16

**Esquema de la tabla de tareas:** `id, type, payload, status, attempts, max_attempts, next_run_at, locked_by, lease_expires_at, idempotency_key (UNIQUE), trace_id, created_at`.

**Claim sin colisiones**

```sql
UPDATE tasks SET status = 'PROCESSING', locked_by = :worker,
                 lease_expires_at = now() + interval '60 seconds',
                 attempts = attempts + 1
 WHERE id IN (
   SELECT id FROM tasks
    WHERE status IN ('PENDING','RETRY') AND next_run_at <= now() AND type = :type
    ORDER BY next_run_at
    FOR UPDATE SKIP LOCKED
    LIMIT :batch)
RETURNING *;
```

- **Heartbeat** cada 10 s extiende el lease. Un *reaper* devuelve a `RETRY` las tareas `PROCESSING` con lease vencido (worker caído o desplegado).
- Superado `max_attempts`, la tarea pasa a `FAILED` (dead-letter) y dispara alerta.
- **Handlers idempotentes**, apoyados en `idempotency_key` y en la deduplicación de ADR-13.
- **Bulkheads:** concurrencia máxima por tipo de tarea y prioridad (webhooks > escaneo de correo > soporte de agencia > mantenimiento) para que una ráfaga no deje sin recursos a las demás.
- **Aislamiento del motor:** pool de conexiones propio para workers, tabla particionada por fecha y purga de `DONE` a los 7 días.
- **Camino de evolución:** la aplicación depende de un `TaskQueuePort`; si la tabla se convierte en cuello de botella (disparadores: lag de ingesta > 1 min sostenido o contención de bloqueos), el adaptador puede reemplazarse por un broker sin tocar casos de uso.
- El estado del circuit breaker (ADR-07) sigue siendo por instancia: es una decisión consciente, porque cada instancia protege sus propios hilos; las métricas se agregan en observabilidad (ADR-21).

### Decisión C · Analítica aislada, con seudonimización robusta (P4) → ADR-17

- Réplica de lectura asíncrona **dedicada a analítica**, distinta de la réplica de recuperación y de las réplicas operativas.
- En esa réplica se configura `max_standby_streaming_delay` alto: se acepta más atraso (analítica histórica) para que las consultas largas no sean canceladas por conflictos de replicación.
- Rol `data_analytics_user` con acceso solo al esquema `analytics_views`, `statement_timeout` de 30 min y límites de recursos.
- Las vistas excluyen `user_credentials`, `shared_links`, tokens de correo y cualquier tabla con secretos. Identificadores y emails se seudonimizan con **HMAC-SHA256 con clave secreta (pepper)**, no con SHA-256 simple (reversible por diccionario). El pepper se guarda en el gestor de secretos y no lo tiene el equipo de datos.
- Las exportaciones agregadas aplican un tamaño mínimo de grupo (k ≥ 10) para evitar reidentificación.

### Decisión D · Contratos OpenAPI verificados de forma continua (T1) → ADR-18

- Especificaciones versionadas en el repositorio: `contracts/provider-port/v1/openapi.yaml` (modelo canónico) y `contracts/providers/<proveedor>/openapi.yaml`.
- En cada PR (GitHub Actions): lint del contrato, detección de cambios incompatibles entre versiones (`oasdiff`) y pruebas de contrato de cada adaptador contra un mock (Prism) con validación de esquemas (Dredd o Schemathesis). Los jobs corren en paralelo y con caché para mantenerse ≤ 10 min.
- Ejecución nocturna (cron) contra sandboxes o cuentas de prueba de los proveedores, validando respuestas reales contra su especificación para detectar *drift*; donde no hay sandbox se usan grabaciones de respuestas y una sonda de solo lectura.
- Un contrato roto bloquea el merge; el drift abre un issue y alerta.

### Decisión E · Despliegue Blue/Green con migraciones Expand-Contract y drenaje coordinado con leases (D1) → ADR-19

- Dos entornos idénticos; el balanceador cambia tráfico gradualmente (5 % → 50 % → 100 %) solo cuando las *readiness probes* de Green pasan. Rollback automático si la tasa de errores o la readiness se degradan durante la ventana de observación.
- **Expand-Contract:** primero se expande el esquema con cambios compatibles hacia atrás; la fase *contract* (eliminar lo obsoleto) ocurre en un despliegue posterior, cuando la versión anterior y los **clientes móviles antiguos** dentro del rango soportado ya no usan lo eliminado.
- **Drenaje por SIGTERM:** los workers de Blue dejan de reclamar tareas, tienen 30 s de gracia para terminar y, al vencer, **liberan explícitamente** sus tareas (`PROCESSING → RETRY`); los workers de Green las retoman gracias a los handlers idempotentes y a los leases (ADR-16).
- Las probes distinguen *liveness* (proceso vivo) de *readiness* (conexión a base, versión de esquema compatible y atraso de réplica bajo umbral).

### Decisión F · Localización con recursos JSON y zonas horarias (M2) → ADR-20

- Cadenas externalizadas en `es.json`, `en.json`, etc., con hash de versión, servidas por CDN en web y empaquetadas con actualización en segundo plano en móvil, con cadena de fallback (idioma → idioma base → inglés).
- Plurales y variables con formato ICU MessageFormat. Fechas, números y monedas con `Intl.*`.
- Los instantes se guardan en **UTC junto con la zona horaria IANA** del lugar del evento (los horarios de vuelo son locales al aeropuerto) y se muestran en esa zona.
- Los textos de notificaciones y correos del servidor usan catálogos del mismo formato y el idioma del usuario.
- Lista de verificación para sumar un idioma: archivo de recursos, revisión de traducción, prueba de truncamiento de UI y soporte de escritura de derecha a izquierda si corresponde.

### Decisión G · Observabilidad transversal (OBS1) → ADR-21

- Instrumentación con OpenTelemetry (métricas, trazas, logs estructurados) y propagación de `trace_id` a través de la tabla de tareas.
- SLIs: latencia de propagación de evento externo a visible en la app (P1), antigüedad de mensajes de correo pendientes (P5), p95 del panel (P2), tamaño y antigüedad de la cola de tareas, estado de breakers y atraso de réplicas.
- Sondas sintéticas desde varias regiones para medir disponibilidad real (A1).
- Alertas por consumo del presupuesto de error del SLO de disponibilidad. Los logs enmascaran datos personales.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa o ámbito | Elemento | Responsabilidad | Decisión |
|---|---|---|---|
| Infraestructura | Balanceador global y health checks | Detectar región caída y redirigir tráfico (TTL ≤ 30 s) | A |
| Infraestructura | PostgreSQL gestionado (escritor Multi-AZ + réplica entre regiones) | Persistencia sin pérdida dentro de la región y RPO ≤ 5 s entre regiones | A |
| Infraestructura | Controlador de failover y fencing | Promover réplica y evitar doble escritor | A |
| Infraestructura | Tabla `tasks` (particionada) + `TaskQueuePort` | Cola transaccional con claim, leases y dead-letter | B |
| Aplicación | Workers con heartbeat, reaper y bulkheads | Procesamiento idempotente y recuperación de tareas | B |
| Infraestructura | Réplica analítica + esquema `analytics_views` + rol de datos | Consultas pesadas aisladas y seudonimizadas | C |
| Infraestructura | Gestor de secretos (pepper HMAC) | Proteger la clave de seudonimización | C |
| Entrega | Workflow de GitHub Actions (lint, diff de contratos, pruebas, cron) | Verificación de contratos y drift | D |
| Entrega | Orquestador y balanceador Blue/Green | Conmutación progresiva y rollback | E |
| Aplicación | Gestor de apagado suave | Detener claims, esperar y liberar tareas | E |
| Presentación | Módulo i18n y CDN de recursos | Carga de idioma y formato regional | F |
| Transversal | Colector OpenTelemetry, tablero y alertas | Medición de SLIs y alertado | G |

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
|---|---|---|
| Health checks globales | Balanceador global → entradas regionales | Verificación activa de cada región; base del failover |
| Replicación entre regiones | Escritor → réplica de recuperación | Streaming de WAL asíncrono (RPO ≤ 5 s) |
| Claim de tareas | Workers → tabla `tasks` | `SKIP LOCKED` con lease, heartbeat y liberación |
| Replicación analítica | Primario → réplica analítica | Streaming de WAL asíncrono con atraso tolerado |
| Acceso a analítica | Equipo de datos → `analytics_views` | SQL de solo lectura con `data_analytics_user` |
| Contract check | GitHub Actions → mocks y sandboxes | Validación de especificaciones OpenAPI de `ProviderPort` y de proveedores |
| `/health/liveness`, `/health/readiness` | Orquestador → contenedores | Probes diferenciadas |
| Recursos de idioma | Clientes → CDN | `GET /i18n/{locale}.json` versionado por hash |
| Telemetría | Servicios → colector OTel | Métricas, trazas y logs con `trace_id` |

## Vista de componentes y conectores (tiempo de ejecución, multirregión)

```mermaid
flowchart LR
    %% ---------- Clientes ----------
    subgraph CLI["Clientes"]
        WEB["Web (SPA)<br/>recursos i18n desde CDN"]
        MOB["App móvil<br/>catálogos locales en segundo plano"]
    end

    GLB["Balanceador global<br/>chequeos de salud, TTL DNS ≤ 30 s, vallado"]:::newc

    %% ---------- Región A (escritora) ----------
    subgraph RA["Región A (escritora activa)"]
        direction TB
        APIA["API sin estado<br/>capa de aplicación<br/>control optimista (change_seq)"]:::oldc
        PROBEA["Sondas /health/liveness<br/>/health/readiness"]:::newc
        WA["Trabajadores<br/>SKIP LOCKED, arrendamiento,<br/>latido 10 s, mamparos"]:::newc
        REAPA["Segador (reaper)<br/>PROCESSING vencido → RETRY"]:::newc
        CBA["Disyuntor por instancia<br/>(ADR-07)"]:::oldc
        TQA["TaskQueuePort<br/>adaptador PostgreSQL"]:::newc
        I18NA["Módulo i18n<br/>ICU MessageFormat, Intl, UTC + zona IANA"]:::newc
        PRIM[("PostgreSQL primario<br/>Multi-AZ síncrono<br/>tabla tasks particionada<br/>pool propio de trabajadores")]:::oldc
        ANA[("Réplica analítica<br/>puerto 5433<br/>esquema analytics_views<br/>max_standby_streaming_delay alto")]:::newc
    end

    %% ---------- Región B (lectura y standby) ----------
    subgraph RB["Región B (réplica, failover)"]
        direction TB
        APIB["API sin estado<br/>lecturas desde réplica regional<br/>escrituras hacia Región A"]:::oldc
        WB["Trabajadores en espera<br/>consultan pg_is_in_recovery()"]:::newc
        REPB[("Réplica regional<br/>resumen JSONB (ADR-09)")]:::oldc
    end

    FO["Controlador de conmutación<br/>promueve réplica y aplica fencing"]:::newc

    %% ---------- Operación y transversales ----------
    subgraph OPS["Entrega, operación y transversal"]
        direction TB
        GHA["GitHub Actions<br/>lint OpenAPI, oasdiff, Prism,<br/>Schemathesis, cron de deriva"]:::newc
        ORQ["Orquestador Azul/Verde<br/>tráfico 5 → 50 → 100 %<br/>rollback automático"]:::newc
        SHUT["Gestor de apagado suave<br/>SIGTERM, gracia 30 s, libera tareas"]:::newc
        SM["Gestor de secretos<br/>pepper HMAC, claves de cifrado"]:::newc
        OTEL["Colector OpenTelemetry<br/>métricas, trazas, logs"]:::newc
        SYN["Sondas sintéticas<br/>multirregión"]:::newc
        ALR["Alertas por consumo<br/>del presupuesto de error"]:::newc
    end

    subgraph EXT["Proveedores externos"]
        PROV["Proveedores de reservas y correo<br/>(vía ProviderPort)"]:::oldc
        PUSH["Push y correo<br/>de notificación"]:::oldc
    end

    ANALYST["Equipo de datos<br/>rol data_analytics_user<br/>statement_timeout 30 min"]:::newc

    %% ---------- Conectores de tráfico ----------
    WEB -->|"HTTPS"| GLB
    MOB -->|"HTTPS, sync delta"| GLB
    GLB -->|"tráfico activo"| APIA
    GLB -.->|"failover"| APIB

    APIA -->|"lectura"| PRIM
    APIA -->|"escritura"| TQA
    APIB -->|"lectura"| REPB
    APIB -->|"escritura remota"| PRIM

    %% ---------- Conectores de tareas (asíncronos) ----------
    WA -->|"reclama con SKIP LOCKED"| TQA
    REAPA -->|"devuelve tareas vencidas"| TQA
    TQA -->|"tabla tasks"| PRIM
    WB -.->|"espera promoción"| PRIM
    SHUT -->|"libera PROCESSING → RETRY"| TQA

    WA -->|"llamadas con disyuntor"| CBA
    CBA -->|"ProviderPort"| PROV
    WA -->|"NOTIFY"| PUSH

    %% ---------- Replicación y datos ----------
    PRIM ==>|"WAL síncrono intra-región"| PRIM
    PRIM ==>|"WAL asíncrono, RPO ≤ 5 s"| REPB
    PRIM ==>|"WAL asíncrono con atraso tolerado"| ANA
    PRIM -.->|"promoción"| FO
    FO -->|"fencing: primario en solo lectura"| PRIM
    FO -->|"promueve"| REPB

    ANALYST -->|"SQL solo lectura"| ANA
    APIA -->|"pseudonimización HMAC"| SM
    WA -->|"claves versionadas"| SM

    %% ---------- Idiomas y observabilidad ----------
    APIA --> I18NA
    I18NA -->|"GET /i18n/{locale}.json (hash)"| WEB
    APIA -.->|"trace_id"| OTEL
    WA -.->|"trace_id"| OTEL
    OTEL --> ALR
    SYN -->|"disponibilidad real"| GLB

    %% ---------- Despliegue ----------
    GHA -->|"verifica contratos"| PROV
    ORQ -->|"cambia tráfico tras sondas"| APIA
    ORQ -->|"sondas readiness"| PROBEA
    SHUT -.->|"drena"| WA

    %% ---------- Estilos ----------
    classDef newc fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef oldc fill:#eeeeee,stroke:#616161,stroke-width:1px,color:#212121
    style CLI fill:#ffffff,stroke:#9e9e9e
    style RA fill:#fafafa,stroke:#424242,stroke-width:2px
    style RB fill:#fafafa,stroke:#424242,stroke-width:2px
    style OPS fill:#ffffff,stroke:#9e9e9e
    style EXT fill:#ffffff,stroke:#9e9e9e
end

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="2" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Leyenda (estilo <i data-path-to-node="2" data-index-in-node="16" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Designing Software Architectures</i>)</h2><p data-path-to-node="3" style="--animation-duration: 665ms; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="3" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Tipo de vista:</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> Vista de componentes y conectores en tiempo de ejecución.</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> Muestra qué elementos existen durante la operación,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> cómo se comunican y qué garantías ofrecen sus conectores.</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> No representa módulos ni clases.</span></p><p data-path-to-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="4" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Elementos</b></p>
Símbolo | Significado
-- | --
Rectángulo | Componente o elemento de software en ejecución (API, trabajador, orquestador, conmutador).
Cilindro | Almacén de datos persistente (PostgreSQL primario, réplicas).
Recuadro con borde (subgrafo) | Nodo de despliegue o frontera de ámbito: región, grupo de operación o sistema externo.

<p data-path-to-node="8" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="8" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Colores</b></p><ul data-path-to-node="9" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Verde:</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> elementos nuevos o refinados en la Iteración 4 (failover,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> reclamo con arrendamiento,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> réplica analítica en el puerto 5433,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> pipeline de contratos,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> Azul/Verde,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> i18n,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> OpenTelemetry).</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Gris:</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> elementos heredados de las Iteraciones 1 a 3 (capas,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> API,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> primario,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> réplica regional,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> disyuntor,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> gestor de secretos,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> proveedores).</span></p></li></ul><p data-path-to-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="10" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisiones representadas</b></p><ul data-path-to-node="11" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión A (ADR-15):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> un solo escritor en la Región A; la Región B sirve lecturas y solo escribe a través del primario.</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> El controlador de conmutación aplica fencing al primario anterior.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión B (ADR-16):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> trabajadores que reclaman con </span><code data-path-to-node="11,1,0" data-index-in-node="51" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">SKIP LOCKED</code><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> latido y reaper; los trabajadores de la región en espera permanecen inactivos mientras la base no es escribible.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,2,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,2,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión C (ADR-17):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> réplica analítica dedicada,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> con rol de solo lectura y vistas seudonimizadas,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> aislada de la carga operativa.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,3,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,3,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión D (ADR-18):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> verificación de contratos en CI y en ejecución nocturna contra proveedores.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,4,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,4,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión E (ADR-19):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> despliegue Azul/Verde con sondas de vida y preparación,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> y drenaje por SIGTERM.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,5,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,5,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión F (ADR-20):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> localización con recursos JSON servidos por CDN y formato con </span><code data-path-to-node="11,5,0" data-index-in-node="83" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Intl</code><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">.</span></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="11,6,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="11,6,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Decisión G (ADR-21):</b><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> observabilidad con OpenTelemetry,</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> sondas sintéticas y alertas por presupuesto de error.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>

## Paso 7 · Verificación y refinamiento

Los criterios se medirán sobre el prototipo o en pruebas de ingeniería; hasta entonces su estado es *pendiente*.

| Driver | Cómo lo cubre el diseño | Criterio de verificación | Método | Estado |
|---|---|---|---|---|
| A1 | Escritor único con réplica entre regiones, balanceador global y fencing | RTO ≤ 3 min, RPO ≤ 5 s, 0 doble escritor | Game day: apagar la región escritora | Pendiente |
| P1 / S1 | Claim con `SKIP LOCKED`, leases, idempotencia | 0 tareas duplicadas aplicadas y 0 perdidas con N workers y caídas inyectadas | Prueba de carga y matar workers | Pendiente |
| P4 | Réplica analítica dedicada | Degradación p95 operativo ≤ 5 % con consulta pesada en curso; consulta típica ≤ 15 min | Prueba de carga combinada | Pendiente |
| P4 / SEC1 | Vistas seudonimizadas con HMAC | El rol de datos no puede leer tablas base ni secretos; identificadores no reversibles sin pepper | Pruebas de permisos | Pendiente |
| D1 | Blue/Green, Expand-Contract, drenaje | 0 requests fallidas y 0 tareas perdidas en el despliegue; rollback ≤ 5 min | Despliegue con fault injection en Green | Pendiente |
| T1 | Contratos en CI y cron | Contrato roto detectado y bloqueado ≤ 10 min; drift detectado en la corrida nocturna | Cambios de contrato deliberados sobre un adaptador de prueba | Pendiente |
| M2 | Recursos JSON, `Intl`, UTC + zona IANA | Idioma nuevo sin modificar código y ≤ 5 días-persona | Alta de un idioma de prueba cronometrada | Pendiente |
| OBS1 | OpenTelemetry y SLOs | Incidente inyectado alertado ≤ 1 min | Prueba de alertas | Pendiente |

**Trade-offs aceptados**

- Un solo escritor entre regiones simplifica la consistencia a costa de latencia de escritura desde regiones secundarias y de una ventana de RPO acotada.
- La tabla de tareas en PostgreSQL mantiene baja la complejidad operativa, con un camino de salida definido (`TaskQueuePort`).
- La réplica analítica tolera atraso para no cancelar consultas largas.
- Blue/Green duplica cómputo durante el despliegue.

Pendientes que pasan a la Iteración 5: autenticación y acceso a buzones por OAuth, gestión y rotación de claves, notificaciones (RF-07), archivado y redes sociales.

---
[Ver documentacion ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto)
