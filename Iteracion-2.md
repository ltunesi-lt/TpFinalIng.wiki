# Trotamundos · Iteración 2 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de cuatro drivers y de las entradas heredadas de la Iteración 1.

| RF | Requerimiento | Relación con la Iteración 2 |
| --- | --- | --- |
| RF-01 | Integración con terceros (detalles, actualizaciones, cancelaciones) | Núcleo: P1 y A2 |
| RF-02 | Procesamiento de correo para crear reservas | Núcleo: P5 y SEC1 |
| RF-03 | Consulta del panel de viajes | Condiciona A2 (lecturas servidas aunque caiga un proveedor) |
| RF-07 | Notificación de cambios | Se complementa con el pipeline de ingesta |
| RF-08 | Filtros y whitelists de correo | Asignado a esta iteración por la Iteración 1, no tratado |

Entradas heredadas: estilo en capas con dependencias estrictas, `ProviderPort` implementado como adaptador en infraestructura, y despliegue orientado a alta disponibilidad y tolerancia a fallos.

## Paso 2 · Elemento del sistema a descomponer

Se refinan dos elementos de la Iteración 1: la capa de **Aplicación** y la capa de **Infraestructura e Integración**. Las capas de Presentación y Dominio no cambian.

Objetivos de la iteración:

- Diseñar el pipeline de ingesta y propagación de actualizaciones de proveedores (P1 ≤ 5 min).
- Detectar y procesar automáticamente reservas por correo (P5 ≤ 15 min).
- Garantizar la resiliencia ante fallas o lentitud de proveedores externos (A2).
- Proteger las credenciales y el acceso a los buzones de correo (SEC1).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida |
| --- | --- | --- | --- |
| P1 | Propagación de un cambio externo | (H, H) | ≤ 5 min desde que la fuente lo genera |
| P5 | Reserva detectada por correo | (H, H) | Visible ≤ 15 min |
| A2 | Proveedor externo caído o lento | (H, M) | 100 % de las lecturas del panel siguen servidas |
| SEC1 | Seguridad y cifrado de credenciales de correo | (H, H) | 0 credenciales en texto plano; aislamiento de acceso |

## Paso 4 · Conceptos de diseño

Se tomaron tres decisiones, una por problema de diseño: tabla de tareas con workers locales (P1, P5), circuit breaker en memoria (A2) y cifrado simétrico de aplicación (SEC1).

### Decisión A · Pipeline de ingesta (P1, P5)

**Problema:** hay que recibir eventos de dos fuentes distintas, webhooks o consultas a APIs de proveedores (P1) y sondeo periódico de buzones (P5), procesarlos de forma asíncrona y normalizarlos al modelo canónico sin perder datos.

| Alternativa | Descripción | Cumple P1 y P5 | Tolerancia a fallas | Complejidad operativa |
| --- | --- | --- | --- | --- |
| Alt-A1. Ingesta síncrona directa | Cada fuente invoca el caso de uso y persiste de inmediato | Media | Baja (bloquea ante fallas externas) | Baja |
| Alt-A2. Broker externo (Kafka / RabbitMQ) | Cola distribuida con brokers dedicados | Alta | Alta | Alta |
| Alt-A3. Workers locales con cola en base de datos | Tabla de tareas con estados PENDING, PROCESSING, DONE y FAILED, procesada por hilos en segundo plano | Alta | Alta | Baja a Media |

**Decisión: Alt-A3.** Razones: usa el motor relacional existente, separa la recepción del evento de su procesamiento pesado y permite reintentos con backoff y manejo de errores mediante transacciones.

### Decisión B · Resiliencia ante proveedores (A2)

**Problema:** los terceros (aerolíneas, hoteles, proveedores de correo) pueden caerse o responder lento, y el panel debe seguir disponible.

| Alternativa | Descripción | Efecto ante proveedor lento | Complejidad |
| --- | --- | --- | --- |
| Alt-B1. Timeout y reintentos simples | Corte por tiempo límite con reintentos inmediatos | Alto consumo de recursos compartidos y bloqueos en cascada | Baja |
| Alt-B2. Circuit breaker en memoria con degradación controlada | Evalúa fallos consecutivos, corta temporalmente el tráfico al proveedor y sirve el último dato conocido | Aislamiento total; la lectura se sirve desde la base local | Media |

**Decisión: Alt-B2**, integrado en la capa de infraestructura. Aísla las fallas externas de los hilos de la aplicación y mantiene las consultas con la última versión sincronizada, marcando su antigüedad cuando corresponda.

### Decisión C · Protección de credenciales (SEC1)

**Problema:** el escaneo de buzones maneja credenciales o tokens de usuarios que hay que proteger frente a vulnerabilidades y accesos no autorizados.

| Alternativa | Descripción | Nivel de seguridad | Complejidad |
| --- | --- | --- | --- |
| Alt-C1. Texto plano | Credenciales directas en la base | Nulo | Baja |
| Alt-C2. Cifrado simétrico de aplicación (AES-256) | Clave maestra administrada con variables de entorno aisladas | Alto (protege ante exposición directa de la base) | Baja a Media |
| Alt-C3. Vault dedicado con KMS | Infraestructura externa para secretos y cifrado por sobre | Muy alto | Alta |

**Decisión: Alt-C2.** Los datos sensibles quedan cifrados en reposo sin sumar infraestructura externa innecesaria para el alcance del sistema.

## Paso 5 · Elementos instanciados y responsabilidades

Los nombres de los elementos son una propuesta mía a partir del texto de la iteración.

| Capa | Elemento | Responsabilidad | Decisión |
| --- | --- | --- | --- |
| Infraestructura e Integración | Receptor de webhooks y consultas a APIs de proveedores | Recibir eventos externos y registrarlos como tarea PENDING | A |
| Infraestructura e Integración | Sondeo periódico de buzones | Escanear buzones y registrar tareas para crear reservas | A |
| Infraestructura e Integración | Tabla de tareas | Guardar el estado de cada tarea: PENDING, PROCESSING, DONE, FAILED | A |
| Aplicación | Workers locales (hilos en segundo plano) | Tomar tareas, normalizar al modelo canónico, persistir y aplicar reintentos con backoff | A |
| Infraestructura e Integración | Circuit breaker por adaptador de proveedor | Cortar el tráfico tras fallos consecutivos y devolver el último dato conocido | B |
| Infraestructura e Integración | Cifrado de credenciales (AES-256) | Cifrar y descifrar credenciales de correo con la clave maestra del entorno | C |

## Paso 6 · Interfaces entre elementos

## Vista 1 · Módulos: capas refinadas con sus dependencias

```mermaid
---
title: Vista de módulos (capas y usos) · Trotamundos · Iteración 2
---
flowchart TB
    subgraph PRES["Capa de Presentación · sin cambios"]
        GW["API Gateway / BFF"]
    end

    subgraph APP["Capa de Aplicación · refinada"]
        GV["Gestión de viajes<br/>RF-03, RF-04"]
        NOT["Notificaciones<br/>RF-07"]
        WK["Workers de ingesta<br/>reclamo, normalización y reintentos<br/>P1, P5"]
    end

    subgraph DOM["Capa de Dominio · sin cambios, salvo el puerto nuevo"]
        MC["Modelo canónico"]
        PP{{"ProviderPort<br/>heredado"}}
        TP{{"TareaPort<br/>propuesto"}}
    end

    subgraph INF["Capa de Infraestructura e Integración · refinada"]
        REC["Receptor de webhooks y<br/>consultas a APIs de proveedores<br/>P1"]
        SON["Sondeo periódico de buzones<br/>P5"]
        TT["Repositorio de tareas<br/>tabla de tareas"]
        ADP["Adaptadores de proveedores<br/>y agencia preferida"]
        CB["Circuit breaker<br/>por adaptador · A2"]
        CIF["Cifrado de credenciales<br/>AES-256 · SEC1"]
        PER["Persistencia"]
    end

    GW --> GV
    GW --> NOT
    GV --> MC
    WK --> MC
    WK --> PP
    WK --> TP

    TT -. "implementa" .-> TP
    ADP -. "implementa" .-> PP
    CB -->|"envuelve"| ADP
    REC --> TT
    SON --> TT
    SON --> CIF
    TT --> PER
    CIF --> PER

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef nuevo fill:#e3f2fd,stroke:#1565c0,color:#000;
    class PP,TP puerto;
    class WK,REC,SON,TT,CB,CIF nuevo;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. La dependencia va hacia la capa inferior o hacia un puerto del dominio |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (inversión de dependencias, heredada de la Iteración 1) |
| Hexágono | Puerto definido por el dominio. `ProviderPort` es heredado; `TareaPort` es una propuesta |
| Fondo azul | Módulo nuevo o refinado en esta iteración |
| Etiquetas P1, P5, A2, SEC1 | Driver que sostiene el módulo |

**Qué cambió respecto de la Iteración 1**

- El módulo "Ingesta" de la capa de Aplicación se concreta en **Workers de ingesta**.
- La "Cola de ingesta" de la capa de Infraestructura se reemplaza por la **tabla de tareas** (Alt-A3), con su repositorio.
- Se agregan el circuit breaker, el cifrado y los dos receptores (webhooks y sondeo).
- `TareaPort` es una propuesta: sin él, los workers (Aplicación) tendrían que depender de la infraestructura y se rompería la regla de dependencias estricta. Se puede descartar si se prefiere otra solución.
- Se omiten los módulos que no cambian (Archivado, Viaje, Reserva, Whitelists).

---

## Vista 2 · Componentes y conectores: pipeline de ingesta y resiliencia en ejecución

```mermaid
---
title: Vista de componentes y conectores (runtime) · Trotamundos · Iteración 2
---
flowchart LR
    U["Navegador web / app móvil"]
    GW["API Gateway / BFF"]

    subgraph APPN["Proceso de aplicación · sin estado"]
        SV["Servicio de viajes<br/>consulta y gestión manual"]
        REC["Receptor de webhooks"]
        SON["Sondeo periódico<br/>de buzones"]
        W["Pool de workers locales<br/>hilos en segundo plano"]
        CIF["Módulo de cifrado<br/>AES-256"]
        subgraph ADG["Integración con proveedores"]
            CB["Circuit breaker<br/>en memoria"]
            AP["Adaptador de proveedor<br/>implementa ProviderPort"]
        end
    end

    ENV["Variables de entorno<br/>clave maestra"]
    DB[("Base de datos<br/>reservas, tabla de tareas,<br/>credenciales cifradas")]
    EXT["Proveedores externos<br/>aerolíneas, hoteles, etc."]
    MB["Buzones de correo"]

    U -->|"HTTPS"| GW
    GW -->|"solicitud / respuesta"| SV
    SV -->|"lectura y escritura"| DB

    EXT -->|"webhook"| REC
    REC ==>|"registra tarea PENDING"| DB
    SON -->|"escanea"| MB
    SON ==>|"registra tarea PENDING"| DB
    SON -->|"descifra al usar"| CIF
    CIF -->|"obtiene clave"| ENV

    W <==>|"reclama PROCESSING<br/>cierra DONE / FAILED"| DB
    W -->|"consulta de detalles"| CB
    CB -->|"llamada con corte"| AP
    AP -->|"solicitud / respuesta"| EXT
    CB -. "circuito abierto:<br/>último dato conocido" .-> DB
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha gruesa `==>` | Intercambio asíncrono a través de la tabla de tareas: quien escribe y quien procesa no se esperan entre sí |
| Flecha punteada | Ruta degradada: con el circuito abierto se sirve el último dato conocido desde la base local |
| Cilindro | Almacén de datos |
| Subgrafo | Agrupación de componentes que corren en el mismo proceso |

| Componente | Responsabilidad | Driver |
|---|---|---|
| Receptor de webhooks | Recibir eventos de proveedores y registrarlos como tarea PENDING sin procesarlos | P1 |
| Sondeo periódico de buzones | Escanear buzones y registrar tareas para crear reservas | P5 |
| Pool de workers locales | Reclamar tareas, normalizar al modelo canónico, persistir y reintentar con backoff | P1, P5 |
| Circuit breaker | Cortar el tráfico tras fallos consecutivos de un proveedor y devolver el último dato conocido | A2 |
| Módulo de cifrado | Cifrar y descifrar credenciales; en la base solo hay texto cifrado | SEC1 |

---

## Vista 3 · Despliegue: dónde corre cada elemento y qué queda pendiente en multirregión

```mermaid
---
title: Vista de despliegue (asignación) · Trotamundos · Iteración 2
---
flowchart TB
    DNS["DNS global con health checks<br/>failover automático"]
    EXT["Proveedores externos<br/>y buzones de correo"]

    subgraph REA["Región A · activa"]
        LBA["Balanceador regional"]
        subgraph A1Z["Zona de disponibilidad 1"]
            NA1["Nodo de aplicación<br/>API, receptor, sondeo, workers,<br/>circuit breakers y cifrado<br/>clave maestra en variables de entorno"]
            DBA[("Base de datos primaria<br/>reservas, tabla de tareas,<br/>credenciales cifradas")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            NA2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            DBA2[("Réplica de lectura")]
        end
    end

    subgraph REB["Región B · pendiente de definir"]
        LBB["Balanceador regional"]
        NB1["Nodo de aplicación<br/>mismo contenido, sin estado"]
        DBB[("Réplica entre regiones")]
    end

    EXT -->|"webhooks"| DNS
    DNS --> LBA
    DNS -. "failover" .-> LBB
    LBA --> NA1
    LBA --> NA2
    NA1 -->|"escritura y reclamo de tareas"| DBA
    NA2 -->|"escritura y reclamo de tareas"| DBA
    NA2 -->|"lecturas"| DBA2
    DBA ==>|"replicación síncrona"| DBA2
    DBA ==>|"replicación entre regiones"| DBB
    LBB --> NB1
    NB1 -.->|"tras promoción de la réplica"| DBB
    NA1 <-->|"llamadas salientes"| EXT
    NA2 <-->|"llamadas salientes"| EXT
    NB1 -. "llamadas salientes" .-> EXT
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Subgrafo "Región" | Unidad de falla total (A1) |
| Subgrafo "Zona de disponibilidad" | Unidad de falla parcial |
| Flecha continua | Tráfico de solicitudes y de datos |
| Flecha gruesa `==>` | Replicación de datos |
| Flecha punteada | Camino que solo se activa en failover o que todavía no está definido |
| Cilindro | Nodo de almacenamiento |

**Qué cambia respecto de la Iteración 1**

- No hay cola de ingesta por región: la cola vive en la base primaria como tabla de tareas.
- Los workers, el receptor, el sondeo, el circuit breaker y el cifrado corren dentro de cada nodo de aplicación; no se agregan nodos ni infraestructura externa.
- La clave maestra se inyecta por variables de entorno en cada nodo.
### Pipeline de ingesta (tabla de tareas)

```mermaid
flowchart LR
    subgraph Fuentes
        WH["Webhooks / APIs<br/>de proveedores"]
        MB["Buzones de correo"]
    end

    WH --> R["Receptor"]
    MB --> S["Sondeo periódico"]
    R -->|"registra PENDING"| T[("Tabla de tareas")]
    S -->|"registra PENDING"| T
    T -->|"reclama: PROCESSING"| W["Workers locales"]
    W --> N["Normalizar al<br/>modelo canónico"]
    N --> P[("Persistencia")]
    P --> OK["DONE"]
    W -->|"error"| F["FAILED"]
    F -->|"reintento con backoff"| T

    classDef meta fill:#eef,stroke:#88a;
    class T,P meta;
```

### Estados posibles de una tarea

```mermaid
stateDiagram-v2
    [*] --> PENDING: receptor / sondeo registra la tarea
    PENDING --> PROCESSING: un worker la reclama
    PROCESSING --> DONE: normalizada y persistida
    PROCESSING --> FAILED: error durante el procesamiento
    FAILED --> PENDING: reintento con backoff
    DONE --> [*]
```

> Nota: la transición FAILED → PENDING representa los reintentos con backoff mencionados en la Decisión A; el texto de la iteración no define un límite de reintentos.

### Circuit breaker

```mermaid
stateDiagram-v2
    [*] --> Cerrado
    Cerrado --> Abierto: fallos consecutivos
    Abierto --> SemiAbierto: pasa el tiempo de corte
    SemiAbierto --> Cerrado: llamada de prueba exitosa
    SemiAbierto --> Abierto: llamada de prueba fallida

    note right of Cerrado
        El tráfico llega al proveedor
    end note
    note right of Abierto
        Sin tráfico al proveedor.
        Se sirve el último dato conocido
        con su antigüedad.
    end note
```

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant CB as Circuit breaker
    participant P as Proveedor externo
    participant DB as Base local

    A->>CB: consulta
    alt circuito cerrado
        CB->>P: llamada
        P-->>CB: respuesta
        CB-->>A: dato actualizado
    else circuito abierto
        CB->>DB: último dato conocido
        DB-->>CB: dato + antigüedad
        CB-->>A: lectura degradada
    end
```

> Nota: el estado "Semi-abierto" es el patrón estándar de circuit breaker; la iteración solo describe "corta temporalmente".

### Protección de credenciales

```mermaid
sequenceDiagram
    participant U as Usuario
    participant APP as Aplicación
    participant ENC as Cifrado AES-256
    participant ENV as Variables de entorno<br/>(clave maestra)
    participant DB as Base de datos
    participant S as Sondeo de buzones
    participant MB as Buzón de correo

    U->>APP: entrega credencial / token
    APP->>ENC: cifrar
    ENC->>ENV: obtiene clave maestra
    ENV-->>ENC: clave
    ENC-->>APP: texto cifrado
    APP->>DB: guarda solo texto cifrado

    Note over S,DB: Cada ciclo de sondeo
    S->>DB: lee texto cifrado
    S->>ENC: descifrar al usarla
    ENC-->>S: credencial
    S->>MB: escanea el buzón
```

Las interfaces también son una opción, a partir de los estados y roles que describe el texto.

| Interfaz | Entre | Descripción |
| --- | --- | --- |
| `ProviderPort` (heredada) | Dominio ← Infraestructura | Contrato común; el circuit breaker envuelve las llamadas del adaptador sin cambiar el contrato |
| Tabla de tareas | Receptores y sondeo → Workers | Los receptores insertan tareas PENDING; los workers las reclaman (PROCESSING) y las cierran en DONE o FAILED |
| Lectura degradada | Circuit breaker → Aplicación | Con el circuito abierto, se devuelve el último dato conocido con su antigüedad |
| Cifrado de credenciales | Sondeo de buzones → Persistencia | El sondeo descifra la credencial al usarla; en la base solo hay texto cifrado |

## Paso 7 · Verificación y refinamiento

| Driver | Cómo lo cubre el diseño | Criterio de verificación |
| --- | --- | --- |
| P1 | Recepción desacoplada del procesamiento por tabla de tareas | Un cambio externo se refleja en ≤ 5 min |
| P5 | El sondeo de buzones crea tareas procesadas en segundo plano | Una reserva por correo es visible en ≤ 15 min |
| A2 | Circuit breaker y lectura desde la base local | Con un proveedor caído, el 100 % de las lecturas del panel se sirve |
| SEC1 | Cifrado AES-256 de credenciales con clave en variables de entorno | 0 credenciales en texto plano en la base |

Pendientes de la iteración:

- Resolver RF-08 y RF-07.
- Definir qué pasa con la tabla de tareas y el circuit breaker en multirregión, y la rotación de la clave maestra.
- RF-03 se optimiza en la Iteración 3 (columna JSON resumen).

---
[Ver documentacion ADRs](hhttps://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-2)