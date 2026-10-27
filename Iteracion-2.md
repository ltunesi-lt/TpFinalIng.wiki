# Trotamundos · Iteración 2 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de cuatro drivers y de las entradas heredadas de la Iteración 1.

| RF | Requerimiento | Relación con la Iteración 2 |
| --- | --- | --- |
| RF-01 | Integración con terceros (detalles, actualizaciones, cancelaciones) | Núcleo: P1 y A2 |
| RF-02 | Procesamiento de correo para crear reservas | Núcleo: P5 y SEC1 |
| RF-03 | Consulta del panel de viajes | Condiciona A2 (lecturas servidas aunque caiga un proveedor) |
| RF-07 | Notificación de cambios | Se complementa con el pipeline de ingesta (ver observación 2) |
| RF-08 | Filtros y whitelists de correo | Asignado a esta iteración por la Iteración 1, no tratado (ver observación 1) |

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
# Trotamundos · Iteración 2 · Diagramas

## Capas refinadas

```mermaid
flowchart TB
    subgraph PRES["Presentación (sin cambios)"]
        UI["Panel de viajes"]
    end

    subgraph APP["Aplicación (refinada)"]
        W["Workers locales<br/>hilos en segundo plano"]
    end

    subgraph DOM["Dominio (sin cambios)"]
        PP["ProviderPort"]
    end

    subgraph INF["Infraestructura e Integración (refinada)"]
        R["Receptor de webhooks y<br/>consultas a APIs de proveedores"]
        S["Sondeo periódico de buzones"]
        T[("Tabla de tareas")]
        CB["Circuit breaker<br/>por adaptador de proveedor"]
        C["Cifrado de credenciales<br/>AES-256"]
        DB[("Base de datos")]
    end

    UI --> APP
    APP --> DOM
    INF -. implementa .-> PP
    R -->|"inserta PENDING"| T
    S -->|"inserta PENDING"| T
    T -->|"reclama tareas"| W
    W -->|"normaliza y persiste"| DB
    CB -->|"envuelve llamadas"| EXT["Proveedores externos"]
    S --> C
    C --> DB
```

## Pipeline de ingesta (tabla de tareas)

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

## Estados posibles de una tarea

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

## Circuit breaker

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

> Nota: el estado "Semi-abierto" es el patrón estándar de circuit breaker; la iteración solo describe "corta temporalmente", así que ajustalo si tu diseño no lo prevé.

## Protección de credenciales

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

Las interfaces también son una propuesta mía, a partir de los estados y roles que describe el texto.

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

- Resolver RF-08 y RF-07 (observaciones 1 y 2).
- Definir qué pasa con la tabla de tareas y el circuit breaker en multirregión, y la rotación de la clave maestra (observación 5).
- RF-03 se optimiza en la Iteración 3 (columna JSON resumen).

# ADRs · Trotamundos · Iteración 2

---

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