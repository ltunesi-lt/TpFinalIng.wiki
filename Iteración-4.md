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

### Vista de despliegue multirregión

```mermaid
flowchart TB
  U["Usuarios web y móvil"] --> GLB["Balanceador global con health checks (TTL DNS 30 s)"]
  GLB --> A_LB
  GLB --> B_LB
  subgraph RA["Región A (escritora)"]
    A_LB["Entrada regional"] --> A_APP["Capas sin estado (autoscaling, multi-AZ)"]
    A_APP --> A_PGB["PgBouncer"]
    A_PGB --> A_DB[("PostgreSQL escritor, Multi-AZ síncrono")]
    A_WK["Workers"] --> A_DB
    A_DB --> A_AN[("Réplica analítica")]
  end
  subgraph RB["Región B (recuperación y lecturas)"]
    B_LB["Entrada regional"] --> B_APP["Capas sin estado (autoscaling, multi-AZ)"]
    B_APP --> B_DB[("Réplica entre regiones")]
    B_WK["Workers en espera"] -.-> B_DB
  end
  A_DB == "WAL asíncrono, RPO objetivo menor a 5 s" ==> B_DB
  CTL["Controlador de failover con fencing"] -.-> A_DB
  CTL -.-> B_DB
```

### Vista de secuencia: despliegue Blue/Green con drenaje de workers

```mermaid
sequenceDiagram
  participant CI as Pipeline
  participant LB as Balanceador
  participant G as Entorno Green
  participant B as Entorno Blue
  participant T as Tabla de tareas
  CI->>G: despliega nueva versión (esquema expandido)
  G-->>LB: readiness OK
  LB->>G: desvía tráfico gradualmente
  CI->>B: envía SIGTERM a workers
  B->>T: deja de reclamar tareas
  B->>T: termina tareas en curso (hasta 30 s)
  B->>T: libera tareas no terminadas a RETRY
  G->>T: reclama y reprocesa de forma idempotente
  alt errores o readiness degradada
    LB->>B: rollback automático de tráfico
  end
```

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

**Pendientes que pasan a la Iteración 5:** autenticación y acceso a buzones por OAuth, gestión y rotación de claves, notificaciones (RF-07), archivado y redes sociales.

---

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