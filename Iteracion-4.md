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

## Vista 1 · Módulos: capas con los elementos nuevos de la Iteración 4

```mermaid
---
title: Vista de módulos (capas y usos) · Trotamundos · Iteración 4
---
flowchart TB
    subgraph PRES["Capa de Presentación · refinada"]
        I18N["Módulo de localización i18n<br/>ICU MessageFormat, Intl, fallback<br/>M2"]
        UIT["Formateo de fechas con zona IANA<br/>M2"]
    end

    subgraph APP["Capa de Aplicación · refinada"]
        WP["Pool de workers<br/>claim, heartbeat, bulkheads<br/>P1, S1"]
        RP["Reaper de leases vencidos<br/>P1, S1"]
        GS["Gestor de apagado suave<br/>drenaje por SIGTERM<br/>D1"]
        HC["Endpoints de salud<br/>liveness y readiness<br/>D1"]
        NI["Catálogos de mensajes del servidor<br/>notificaciones y correos<br/>M2"]
    end

    subgraph DOM["Capa de Dominio · puertos nuevos y heredados"]
        MC["Modelo canónico<br/>heredado"]
        PP{{"ProviderPort<br/>heredado, versionado OpenAPI"}}
        TQP{{"TaskQueuePort<br/>evoluciona TareaPort"}}
        PSP{{"PseudonymizerPort<br/>propuesto"}}
        TLP{{"TelemetryPort<br/>propuesto"}}
    end

    subgraph INF["Capa de Infraestructura e Integración · refinada"]
        TR["Repositorio de tareas<br/>tabla tasks particionada<br/>SKIP LOCKED y leases"]
        PGW["Acceso a PostgreSQL<br/>escritor y réplicas"]
        ADP["Adaptadores de proveedores<br/>heredados"]
        CB["Circuit breaker<br/>por instancia, heredado"]
        AV["Vistas analytics_views<br/>sobre réplica analítica<br/>P4"]
        HM["Seudonimizador HMAC-SHA256<br/>P4"]
        SM["Cliente del gestor de secretos<br/>pepper HMAC"]
        OT["Instrumentación OpenTelemetry<br/>OBS1"]
    end

    subgraph ENT["Entrega · contratos"]
        CON["Especificaciones OpenAPI<br/>contracts/provider-port y providers<br/>T1"]
    end

    I18N --> UIT
    WP --> TQP
    WP --> PP
    WP --> MC
    RP --> TQP
    GS --> WP
    GS --> TQP
    HC --> PGW
    NI --> I18N
    WP --> TLP

    TR -. "implementa" .-> TQP
    ADP -. "implementa" .-> PP
    HM -. "implementa" .-> PSP
    OT -. "implementa" .-> TLP

    TR --> PGW
    CB -->|"envuelve"| ADP
    AV --> HM
    HM --> SM
    CON -. "define el contrato de" .-> PP
    ADP -. "validado contra" .-> CON

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef nuevo fill:#e3f2fd,stroke:#1565c0,color:#000;
    classDef heredado fill:#f5f5f5,stroke:#777,color:#000;
    class PP,TQP,PSP,TLP puerto;
    class I18N,UIT,WP,RP,GS,HC,NI,TR,AV,HM,SM,OT,CON nuevo;
    class MC,ADP,CB,PGW heredado;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. La dependencia va hacia la capa inferior o hacia un puerto del dominio |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (inversión de dependencias, ADR-01 y ADR-02) |
| Flecha punteada con "define el contrato de" / "validado contra" | Relación entre la especificación OpenAPI, el puerto y los adaptadores que se prueban contra ella |
| Hexágono (fondo amarillo) | Puerto definido por el dominio |
| Fondo azul | Módulo nuevo o refinado en esta iteración |
| Fondo gris | Módulo heredado de las Iteraciones 1 a 3 |
| Etiquetas P1, S1, P4, D1, T1, M2, OBS1 | Driver que sostiene el módulo |

**Qué cambia respecto de la Iteración 3**

- `TareaPort` evoluciona a `TaskQueuePort`, con claim, lease, heartbeat y liberación explícita (ADR-16). Es el punto de salida hacia un broker si se cumplen los disparadores definidos.
- Se agregan el reaper, el gestor de apagado suave y los endpoints de salud (ADR-16, ADR-19).
- Se agrega el módulo de localización y los catálogos del servidor (ADR-20).
- Se agregan las vistas analíticas con seudonimización HMAC (ADR-17) y la instrumentación OpenTelemetry (ADR-21).
- **Puertos propuestos por mí:** `PseudonymizerPort` y `TelemetryPort` no figuran en el documento; los agregué para que Aplicación y Dominio no dependan de librerías concretas y se respete la regla de dependencias estricta. Se pueden sacar sin afectar al resto.

---

## Vista 2A · Componentes y conectores: datos multirregión, workers y analítica

```mermaid
---
title: Vista de componentes y conectores (runtime) · Datos multirregión, workers y analítica · Trotamundos · Iteración 4
---
flowchart LR
    USR["Usuarios web y móvil"]
    GLB["Balanceador global<br/>health checks, TTL de DNS ≤ 30 s"]
    FC["Controlador de failover<br/>promoción y fencing"]
    SEC["Gestor de secretos<br/>pepper HMAC y claves"]
    DAT["Equipo de datos"]
    PRO["Proveedores externos"]

    subgraph REA["Región A · escritora"]
        subgraph APA["Aplicación activa · sin estado"]
            APIA["API y casos de uso"]
            WA["Workers<br/>claim, heartbeat, reaper, bulkheads"]
            CBA["Circuit breaker + adaptadores"]
        end
        PRIM[("PostgreSQL primario<br/>Multi-AZ síncrono<br/>tabla tasks particionada")]
        REPA[("Réplica regional de lectura")]
        ANA[("Réplica analítica dedicada<br/>analytics_views")]
    end

    subgraph REB["Región B · en espera para escritura"]
        subgraph APB["Aplicación activa · sin estado"]
            APIB["API y casos de uso"]
            WB["Workers<br/>inactivos mientras la base no es escribible"]
        end
        REPB[("Réplica entre regiones<br/>de recuperación")]
        REPBL[("Réplica regional de lectura")]
    end

    OTEL["Colector OpenTelemetry<br/>y alertas por SLO"]

    USR -->|"HTTPS"| GLB
    GLB -->|"tráfico regional"| APIA
    GLB -->|"tráfico regional"| APIB
    GLB -. "health checks" .-> FC
    FC -. "promueve réplica y aplica fencing" .-> REPB
    FC -. "primario anterior: solo lectura y fuera del balanceador" .-> PRIM

    APIA -->|"lecturas"| REPA
    APIA -->|"escrituras"| PRIM
    APIB -->|"lecturas"| REPBL
    APIB -->|"escrituras de regiones secundarias"| PRIM

    WA <==>|"claim SKIP LOCKED<br/>heartbeat y cierre"| PRIM
    WB -. "consulta pg_is_in_recovery<br/>no reclama si es réplica" .-> REPB
    WA --> CBA
    CBA -->|"solicitud / respuesta"| PRO

    PRIM ==>|"WAL síncrono intra-región"| REPA
    PRIM ==>|"WAL asíncrono<br/>RPO ≤ 5 s"| REPB
    PRIM ==>|"WAL asíncrono<br/>atraso tolerado"| ANA
    REPB ==>|"replicación en cascada"| REPBL

    DAT -->|"SQL solo lectura<br/>data_analytics_user"| ANA
    SEC -->|"entrega pepper al seudonimizador"| ANA

    APIA -. "métricas, trazas, logs" .-> OTEL
    WA -. "trace_id propagado en la tabla de tareas" .-> OTEL
    APIB -. "métricas, trazas, logs" .-> OTEL
    GLB -. "sondas sintéticas multirregión" .-> OTEL

    classDef nuevo fill:#e8f5e9,stroke:#2e7d32,color:#000;
    classDef heredado fill:#f5f5f5,stroke:#777,color:#000;
    class FC,WA,WB,ANA,REPB,OTEL nuevo;
    class APIA,APIB,CBA,PRIM,REPA,REPBL,GLB,SEC,PRO heredado;
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha gruesa `==>` con "claim" | Intercambio transaccional a través de la tabla `tasks`, con lease |
| Flecha gruesa `==>` con "WAL" | Replicación de datos por streaming; se indica si es síncrona o asíncrona |
| Flecha punteada | Control, observación o ruta condicional (failover, telemetría, consulta de estado de la base) |
| Cilindro | Almacén de datos |
| Subgrafo "Región" | Unidad de falla total (A1) |
| Subgrafo "Aplicación" | Procesos sin estado que corren juntos en una región |
| Fondo verde | Elemento nuevo o refinado en esta iteración |
| Fondo gris | Elemento heredado de las Iteraciones 1 a 3 |

| Componente | Responsabilidad | Decisión |
|---|---|---|
| Controlador de failover | Promover la réplica de la región sana y evitar un doble escritor con fencing | ADR-15 |
| Workers con heartbeat y reaper | Reclamar tareas sin colisiones, extender el lease y recuperar tareas de workers caídos | ADR-16 |
| Réplica analítica dedicada | Aislar CPU e I/O de las consultas pesadas; esquema `analytics_views` seudonimizado | ADR-17 |
| Colector OpenTelemetry | Medir SLIs y alertar por consumo del presupuesto de error | ADR-21 |

**Notas**

- Los workers de la Región B corren pero no reclaman tareas hasta que la base local sea escribible, es decir, tras una promoción (ADR-15).
- El estado del circuit breaker sigue siendo por instancia (ADR-07, ADR-16); por eso solo se dibuja en la Región A y sus métricas se agregan en el colector.
- La réplica regional de lectura de la Región B se muestra en cascada desde la réplica entre regiones; el documento no define la topología exacta de esa réplica, es una suposición de este diagrama.

---

## Vista 2B · Componentes y conectores: entrega, contratos, Blue/Green, i18n y observabilidad

```mermaid
---
title: Vista de componentes y conectores (runtime y entrega) · Contratos, Blue/Green, i18n y observabilidad · Trotamundos · Iteración 4
---
flowchart LR
    DEV["Desarrollador"]

    subgraph CI["GitHub Actions"]
        PRJ["Jobs de Pull Request en paralelo<br/>lint del contrato, oasdiff,<br/>pruebas de contrato"]
        NIG["Job nocturno cron<br/>validación de drift"]
    end

    REPO["Repositorio<br/>contracts/ y ADRs"]
    MOCK["Mocks Prism<br/>y validación Schemathesis o Dredd"]
    SBX["Sandboxes o grabaciones<br/>de proveedores"]
    ISS["Issue y alerta de drift"]

    subgraph BG["Despliegue Blue/Green"]
        ORQ["Orquestador<br/>conmutación progresiva 5 → 50 → 100 %"]
        LB["Balanceador<br/>pesos por entorno"]
        subgraph BLU["Entorno Blue · versión actual"]
            APB["API y casos de uso"]
            WKB["Workers<br/>SIGTERM: dejan de reclamar,<br/>30 s de gracia, liberan tareas"]
        end
        subgraph GRE["Entorno Green · versión nueva"]
            APG["API y casos de uso<br/>probes liveness y readiness"]
            WKG["Workers<br/>retoman tareas liberadas"]
        end
    end

    DB[("PostgreSQL<br/>esquema Expand-Contract<br/>tabla tasks con leases")]

    subgraph I18["Localización"]
        CDN["CDN<br/>GET /i18n/locale.json versionado por hash"]
        CLI["Clientes web y móvil<br/>ICU, Intl, fallback"]
    end

    OTEL["Colector OpenTelemetry"]
    DASH["Tablero de SLIs y alertas por SLO"]

    DEV -->|"Pull Request"| REPO
    REPO -->|"dispara"| PRJ
    PRJ -->|"pruebas de contrato"| MOCK
    PRJ -. "contrato roto: bloquea el merge" .-> REPO
    NIG -->|"respuestas reales vs especificación"| SBX
    NIG -. "drift detectado" .-> ISS
    REPO -->|"merge aprobado"| ORQ

    ORQ -->|"ajusta pesos"| LB
    ORQ -->|"consulta readiness"| APG
    ORQ -. "rollback automático ≤ 5 min" .-> LB
    LB --> APB
    LB --> APG
    APB --> DB
    APG --> DB
    WKB <==>|"claim, lease y liberación"| DB
    WKG <==>|"claim, lease y liberación"| DB

    CLI -->|"HTTPS GET"| CDN
    CLI -->|"API"| LB

    APB -. "telemetría" .-> OTEL
    APG -. "telemetría" .-> OTEL
    WKB -. "telemetría" .-> OTEL
    WKG -. "telemetría" .-> OTEL
    OTEL --> DASH
    DASH -. "tasa de errores o readiness degradadas" .-> ORQ

    classDef nuevo fill:#e8f5e9,stroke:#2e7d32,color:#000;
    class PRJ,NIG,MOCK,SBX,ORQ,LB,WKB,WKG,APG,CDN,CLI,OTEL,DASH,ISS nuevo;
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada o flujo síncrono |
| Flecha gruesa `==>` | Intercambio transaccional con la tabla de tareas |
| Flecha punteada | Evento de control, alerta o ruta condicional (bloqueo de merge, drift, rollback, telemetría) |
| Cilindro | Almacén de datos |
| Subgrafo | Agrupación lógica: pipeline, estrategia de despliegue, entorno o mecanismo de localización |
| Fondo verde | Elemento nuevo en esta iteración |

| Componente | Responsabilidad | Decisión |
|---|---|---|
| Jobs de PR (lint, oasdiff, pruebas de contrato) | Detectar incompatibilidades en ≤ 10 min y bloquear el merge | ADR-18 (T1) |
| Job nocturno | Detectar drift de los proveedores contra su especificación | ADR-18 (T1) |
| Orquestador y balanceador Blue/Green | Conmutar tráfico gradualmente y revertir ante degradación | ADR-19 (D1) |
| Drenaje de workers por SIGTERM | Liberar tareas `PROCESSING → RETRY` para que Green las retome sin duplicar efectos | ADR-16, ADR-19 |
| CDN y módulo i18n del cliente | Servir recursos de idioma versionados y formatear con `Intl` | ADR-20 (M2) |
| Colector, tablero y alertas | Medir SLIs y alertar en ≤ 1 min; alimentar el rollback | ADR-21 (OBS1) |

---

## Vista 3 · Despliegue: multi-AZ, multirregión, analítica y entrega

```mermaid
---
title: Vista de despliegue (asignación) · Multirregión con escritor único y failover · Trotamundos · Iteración 4
---
flowchart TB
    USR["Usuarios<br/>navegador y app móvil"]
    DNS["DNS global con health checks<br/>TTL ≤ 30 s"]
    CDN["CDN<br/>estáticos y recursos i18n"]
    EXT["Proveedores, agencia<br/>y servicios de correo"]
    GHA["GitHub Actions<br/>CI y cron nocturno"]
    DATAT["Equipo de datos<br/>acceso por rol restringido"]

    subgraph REA["Región A · escritora"]
        LBA["Balanceador regional<br/>Blue/Green"]
        subgraph A1Z["Zona de disponibilidad 1"]
            NA1["Nodo de aplicación<br/>API, workers, breakers,<br/>agente OTel"]
            PGA1[("PostgreSQL primario<br/>puerto 5432")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            NA2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            PGA2[("Standby síncrono<br/>Multi-AZ")]
            RLA[("Réplica regional de lectura<br/>PgBouncer")]
        end
        ANA[("Réplica analítica<br/>puerto 5433<br/>max_standby_streaming_delay alto")]
        SMA["Gestor de secretos<br/>pepper y claves"]
        FCA["Controlador de failover<br/>con fencing"]
        OTA["Colector OpenTelemetry"]
    end

    subgraph REB["Región B · espera para escritura"]
        LBB["Balanceador regional<br/>Blue/Green"]
        subgraph B1Z["Zona de disponibilidad 1"]
            NB1["Nodo de aplicación<br/>workers inactivos hasta la promoción"]
            PGB1[("Réplica entre regiones<br/>candidata a primario")]
        end
        subgraph B2Z["Zona de disponibilidad 2"]
            NB2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            RLB[("Réplica regional de lectura<br/>PgBouncer")]
        end
        SMB["Gestor de secretos<br/>réplica de claves"]
        OTB["Colector OpenTelemetry"]
    end

    USR --> DNS
    USR -->|"estáticos"| CDN
    DNS --> LBA
    DNS -. "failover automático" .-> LBB
    LBA --> NA1
    LBA --> NA2
    LBB --> NB1
    LBB --> NB2

    NA1 -->|"escrituras y tareas"| PGA1
    NA2 -->|"escrituras y tareas"| PGA1
    NA1 -->|"lecturas"| RLA
    NA2 -->|"lecturas"| RLA
    NB1 -->|"escrituras de región secundaria"| PGA1
    NB2 -->|"escrituras de región secundaria"| PGA1
    NB1 -->|"lecturas"| RLB
    NB2 -->|"lecturas"| RLB

    PGA1 ==>|"replicación síncrona"| PGA2
    PGA2 ==> RLA
    PGA1 ==>|"replicación asíncrona<br/>RPO ≤ 5 s"| PGB1
    PGA1 ==>|"replicación asíncrona<br/>atraso tolerado"| ANA
    PGB1 ==> RLB

    DATAT -->|"SQL de solo lectura<br/>analytics_views"| ANA
    SMA -. "replica claves antes de activarlas" .-> SMB
    FCA -. "health checks y promoción" .-> PGB1
    FCA -. "fencing del primario anterior" .-> PGA1
    DNS -. "estado de región" .-> FCA

    NA1 <-->|"llamadas salientes"| EXT
    NB1 <-->|"llamadas salientes"| EXT
    GHA -->|"despliegue Blue/Green"| LBA
    GHA -->|"despliegue Blue/Green"| LBB
    GHA -. "contratos nocturnos" .-> EXT

    NA1 -. "telemetría" .-> OTA
    NB1 -. "telemetría" .-> OTB

    classDef nuevo fill:#e8f5e9,stroke:#2e7d32,color:#000;
    classDef heredado fill:#f5f5f5,stroke:#777,color:#000;
    class ANA,FCA,SMB,OTA,OTB,GHA,PGB1,PGA2 nuevo;
    class LBA,LBB,NA1,NA2,NB1,NB2,PGA1,RLA,RLB,SMA,DNS,CDN,EXT heredado;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Subgrafo "Región" | Unidad de falla total (A1) |
| Subgrafo "Zona de disponibilidad" | Unidad de falla parcial; la capa de aplicación se replica en al menos dos zonas |
| Flecha continua | Tráfico de solicitudes y de datos |
| Flecha gruesa `==>` | Replicación de datos (síncrona dentro de la región, asíncrona entre regiones y hacia analítica) |
| Flecha punteada | Control, failover, replicación de secretos, telemetría o canal que solo corre de noche |
| Cilindro | Nodo de almacenamiento |
| Fondo verde | Elemento nuevo o con refinamiento relevante en esta iteración |
| Fondo gris | Elemento heredado de las Iteraciones 1 a 3 |

**Cómo el despliegue cubre los drivers**

| Driver | Mecanismo en este diagrama |
|---|---|
| A1 · Caída de región | DNS con health checks y TTL ≤ 30 s; el controlador de failover promueve la réplica de la Región B y aplica fencing al primario anterior (RTO ≤ 3 min, RPO ≤ 5 s) |
| P1 / S1 · Ingesta | Workers en ambas regiones, activos solo donde la base es escribible; claim con lease sobre el primario |
| P4 · Analítica | Réplica dedicada con puerto propio, rol restringido y atraso tolerado; sin carga sobre el primario |
| D1 · Despliegue | Balanceadores regionales con Blue/Green y drenaje de workers |
| T1 · Contratos | GitHub Actions valida en cada PR y de noche contra sandboxes |
| OBS1 · Observabilidad | Colector por región con sondas sintéticas y alertas por SLO |

**Suposiciones de este diagrama**

- El controlador de failover y el gestor de secretos se dibujan en la Región A por claridad; en producción deberían tener presencia en ambas regiones, porque un controlador que vive solo en la región caída no puede promover nada. El documento no define su ubicación.
- La réplica analítica se ubica en la Región A porque replica desde el primario; el documento no fija su región.

---

## Vista de comportamiento · Failover de región con fencing

```mermaid
sequenceDiagram
    participant DNS as Balanceador global
    participant FC as Controlador de failover
    participant PA as Primario Región A
    participant PB as Réplica Región B
    participant WB as Workers Región B
    participant APP as Aplicación Región B

    DNS->>FC: health check fallido de Región A
    FC->>FC: confirma la falla con sondas sintéticas
    FC->>PA: fencing: solo lectura y fuera del balanceador
    Note over PA: Si la región no responde,<br/>el fencing se aplica al recuperarse
    FC->>PB: promover a primario
    PB-->>FC: promoción completada
    DNS->>APP: redirige el tráfico a Región B
    WB->>PB: pg_is_in_recovery() devuelve false
    WB->>PB: reclama tareas y retoma el trabajo
    Note over PB,WB: Datos de la ventana de RPO:<br/>reingesta idempotente y reenvío desde la base local móvil
```

**Leyenda:** las flechas continuas son llamadas o comandos; las flechas punteadas son respuestas. Las notas explican decisiones de ADR-15 (fencing, RPO) y ADR-13 y ADR-11 (recuperación de datos). El presupuesto objetivo de toda la secuencia es RTO ≤ 3 min.

---

## Vista de comportamiento · Ciclo de vida de una tarea con lease

```mermaid
stateDiagram-v2
    [*] --> PENDING: receptor o sondeo registra la tarea<br/>con idempotency_key
    PENDING --> PROCESSING: worker reclama con SKIP LOCKED<br/>lease de 60 s
    RETRY --> PROCESSING: worker reclama cuando next_run_at vence
    PROCESSING --> PROCESSING: heartbeat cada 10 s<br/>extiende el lease
    PROCESSING --> DONE: handler idempotente completado
    PROCESSING --> RETRY: error, lease vencido detectado<br/>por el reaper, o liberación por SIGTERM
    RETRY --> FAILED: se supera max_attempts<br/>dead-letter y alerta
    DONE --> [*]: purga a los 7 días
    FAILED --> [*]: intervención manual
```

**Leyenda:** cada recuadro es un estado de la columna `status` de la tabla `tasks`; las flechas son transiciones y el texto indica el evento que la dispara. Esta vista reemplaza el diagrama de estados de la Iteración 2, que no incluía `RETRY` ni lease.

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
[Ver documentacion ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-4)
