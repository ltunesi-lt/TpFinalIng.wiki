# Trotamundos · Iteración 1 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de 10 requerimientos funcionales, tres escenarios de calidad priorizados (A1, S1, I1/M1) y sus business goals. Los tres drivers condicionan a los RF con distinta fuerza.

| ID | Requerimiento | Driver que lo condiciona | Tratamiento |
| --- | --- | --- | --- |
| RF-01 | Integración con terceros: detalles, actualizaciones y cancelaciones | I1/M1, S1 | Núcleo de la iteración 1: contrato común y un adaptador por proveedor |
| RF-02 | Procesamiento de correo: sondeo y escaneo para crear reservas | S1, A1 | Núcleo; se implementa asíncronamente en la Iteración 2 (Task Table) |
| RF-03 | Consulta del panel de viajes agrupado por viaje | S1, A1 | Núcleo; se optimiza en la Iteración 3 (columna JSON resumen) |
| RF-04 | Gestión manual de reservas (alta, edición, baja) | A1 | Capas base, sin tácticas especiales |
| RF-05 | Ciclo de vida del viaje (archivado automático) | S1 | Capa de aplicación, proceso en segundo plano |
| RF-06 | Resolución de problemas con la agencia preferida | I1/M1 | La agencia es un proveedor más con el mismo contrato (se refina en Iteración 3 con U2) |
| RF-07 | Notificación de cambios al usuario (deriva de RF-01) | S1 | Capas; se complementa con el pipeline de ingesta (Iteración 2) |
| RF-08 | Filtros y whitelists de correo | — | Capa de dominio; se refina en la Iteración 2 |
| RF-09 | Compartir itinerarios | — | Se refina en la Iteración 3 (SEC2) |
| RF-10 | Analítica de datos | — | Se refina en la Iteración 4 (réplica de lectura, P4) |


## Paso 2 · Architectural drivers
Tres drivers guían la iteración: caída de región (A1), pico por disrupción masiva (S1) y nuevo proveedor con API estándar (I1/M1). Los dos primeros tienen prioridad (H, H).

| Atributo | Escenario | Prioridad | Business goal |
| --- | --- | --- | --- |
| Disponibilidad | A1 · Caída de una región: se redirige el tráfico a una región sana manteniendo la persistencia | (H, H) | BG3 Acceso global permanente: máximo 5 minutos por mes de inactividad no planificada (≈ 99,988 %) |
| Escalabilidad | S1 · Pico por disrupción masiva: ráfaga simultánea de consultas y actualizaciones durante tormentas o cancelaciones masivas | (H, H) | BG4 Resiliencia en momentos críticos: soportar picos dramáticos sin perder actualizaciones ni degradar SLAs |
| Modificabilidad | I1/M1 · Nuevo proveedor con API estándar: integrar aerolíneas, hoteles, rentadoras, trenes y buses mediante contratos comunes | (H, M) | BG6 Evolución y ecosistema: crecer sumando proveedores e integraciones de forma fluida y desacoplada |

## Paso 3 · Partes del sistema a refinar

Se descompone el sistema Trotamundos completo, porque es la primera iteración y todavía no existen elementos previos que refinar.

Objetivos de la iteración:

- Definir la arquitectura global del sistema.
- Descomponerlo en módulos o servicios delimitados según las responsabilidades del negocio.
- Establecer las tácticas arquitectónicas que den soporte a los drivers de calidad prioritarios.


## Paso 4 · Conceptos de diseño

Se elige arquitectura en capas, con tácticas específicas para cada driver. Los demás estilos se descartaron por complejidad operativa, consistencia eventual o dependencia del proveedor cloud.

### Estilos candidatos

| Estilo | Disponibilidad (A1) | Escalabilidad (S1) | Modificabilidad (I1/M1) | Comentario |
| --- | --- | --- | --- | --- |
| Capas (N-tier) | Media: depende de replicar cada capa y de las tácticas | Media: escala por capa, no por función | Media-Alta: un proveedor nuevo toca solo la capa de integración | Simple, conocido, fácil de trazar con ADRs |
| Monolito modular | Media | Media-Baja: escala todo junto | Media-Alta | Similar a capas, organizado por módulos de negocio |
| Microservicios | Alta: aislamiento de fallos | Alta: escala por servicio | Alta | Mucha complejidad operativa para una startup |
| Orientada a eventos | Alta | Alta: absorbe ráfagas | Alta | Consistencia eventual y más difícil de depurar |
| Hexagonal (Ports & Adapters) | Neutra | Neutra | Muy alta | Es una regla de dependencias; se combina con otros estilos |
| Serverless | Alta | Alta | Media | Dependencia del proveedor cloud y latencia en arranques en frío |

### Decisión

Capas con regla de dependencias estricta: cada capa solo conoce a la inferior. El dominio define el puerto `ProviderPort` y la infraestructura lo implementa, así que un proveedor nuevo es un adaptador nuevo y no toca dominio ni aplicación.

### Tácticas por driver

| Driver | Tácticas | Cómo se aplican con capas |
| --- | --- | --- |
| A1 · Caída de región | Redundancia multi-AZ y multirregión, health checks con failover automático, capas sin estado, replicación de datos, despliegue blue/green | Cada capa se replica; el tráfico se redirige a una región sana vía DNS global |
| S1 · Pico masivo | Autoescalado horizontal por capa, caché distribuida y CDN, cola para absorber la ingesta, réplicas de lectura, rate limiting y load shedding | La lectura (RF-03) se protege con caché; la ingesta (RF-01 y RF-02) entra por una cola para no perder actualizaciones |
| I1/M1 · Nuevo proveedor | Puerto común versionado (OpenAPI), adaptador por proveedor, modelo canónico, pruebas de contrato | Todo el cambio queda en la capa de integración |

## Paso 5 · Elementos instanciados y responsabilidades

El sistema se divide en cuatro capas, cada una con una responsabilidad única. El dominio no depende de nadie y la infraestructura depende del dominio a través de puertos (inversión de dependencias).

| Capa | Responsabilidad | Contenido en Trotamundos | RF principales |
| --- | --- | --- | --- |
| Presentación | Interfaz y punto de entrada | Web, app móvil, API Gateway / BFF | RF-03, RF-04 |
| Aplicación | Casos de uso y coordinación | Gestión de viajes, ingesta, notificaciones, archivado | RF-02, RF-03, RF-05, RF-07 |
| Dominio | Reglas de negocio | Viaje, reserva, modelo canónico, whitelists | RF-04, RF-08 |
| Infraestructura e Integración | Acceso a datos y sistemas externos | Persistencia, caché, cola, adaptadores de proveedores y de correo | RF-01, RF-06 |

## Paso 6 · Interfaces entre elementos


---

## Vista 1 · Módulos: estilo en capas con dependencias estrictas

```mermaid
---
title: Vista de módulos (capas) · Trotamundos · Iteración 1
---
flowchart TB
    subgraph PRES["Capa de Presentación"]
        WEB["Web"]
        MOB["App móvil"]
        GW["API Gateway / BFF"]
    end

    subgraph APP["Capa de Aplicación"]
        GV["Gestión de viajes<br/>RF-03, RF-04"]
        ING["Ingesta<br/>RF-01, RF-02"]
        NOT["Notificaciones<br/>RF-07"]
        ARC["Archivado<br/>RF-05"]
    end

    subgraph DOM["Capa de Dominio"]
        VIA["Viaje"]
        RES["Reserva"]
        MC["Modelo canónico"]
        WL["Whitelists y filtros<br/>RF-08"]
        PP{{"ProviderPort"}}
    end

    subgraph INF["Capa de Infraestructura e Integración"]
        PER["Persistencia"]
        CAC["Caché"]
        COL["Cola de ingesta"]
        ADP["Adaptadores de proveedores<br/>y agencia preferida"]
        ADC["Adaptadores de correo"]
    end

    WEB --> GW
    MOB --> GW
    GW --> GV
    GW --> NOT
    GV --> VIA
    GV --> RES
    ING --> MC
    ING --> WL
    NOT --> VIA
    ARC --> VIA

    PER -. "persiste" .-> VIA
    PER -. "persiste" .-> RES
    ADP -. "implementa" .-> PP
    ADC -. "alimenta" .-> ING
    GV --> CAC
    ING --> COL
    GV --> PER

    classDef capa fill:#f5f5f5,stroke:#555,color:#000;
    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    class PP puerto;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. La dependencia va solo hacia la capa inferior |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (inversión de dependencias) |
| Hexágono `ProviderPort` | Puerto definido por el dominio; es el punto de extensión para nuevos proveedores (I1/M1) |
| Módulos con RF | Requerimiento funcional principal que cubren |

El dominio no depende de nadie. La infraestructura depende del dominio a través de puertos, de modo que un proveedor nuevo es un adaptador nuevo y no toca dominio ni aplicación.

---

## Vista 2 · Componentes y conectores: ingesta y consulta en tiempo de ejecución

```mermaid
---
title: Vista de componentes y conectores (runtime) · Trotamundos · Iteración 1
---
flowchart LR
    subgraph CLI["Clientes"]
        WEBC["Navegador web"]
        MOBC["App móvil"]
    end

    CDN["CDN"]
    GW["API Gateway / BFF<br/>rate limiting y load shedding"]

    subgraph SVC["Servicios de aplicación · sin estado, autoescalado"]
        SV["Servicio de viajes<br/>consulta y gestión manual"]
        SI["Servicio de ingesta"]
        SN["Servicio de notificaciones"]
        SA["Proceso de archivado"]
    end

    subgraph DAT["Datos"]
        CACH[("Caché distribuida")]
        DBP[("Base de datos primaria")]
        DBR[("Réplica de lectura")]
        QUE[("Cola de ingesta")]
    end

    subgraph ADA["Adaptadores de integración"]
        AP["Adaptador por proveedor<br/>implementa ProviderPort"]
        AM["Adaptador de correo<br/>sondeo y escaneo"]
    end

    subgraph EXT["Sistemas externos"]
        PRO["Aerolíneas, hoteles,<br/>rentadoras, trenes y buses"]
        AGE["Agencia preferida"]
        COR["Servicios de correo"]
    end

    WEBC --> CDN --> GW
    MOBC --> GW
    GW -->|"solicitud / respuesta"| SV
    SV -->|"lectura"| CACH
    CACH -. "falla de caché" .-> DBR
    SV -->|"escritura"| DBP
    DBP == "replicación" ==> DBR

    PRO -->|"eventos y actualizaciones"| AP
    COR --> AM
    AP -. "publica" .-> QUE
    AM -. "publica" .-> QUE
    QUE -. "consume" .-> SI
    SI --> DBP
    SI -. "cambio relevante" .-> SN
    SN -->|"avisa"| GW
    SA --> DBP
    AP <-->|"detalles y cancelaciones"| AGE
    AP -->|"consulta de detalles"| PRO
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha punteada | Comunicación asíncrona: mensajes a través de la cola de ingesta |
| Flecha gruesa `==>` | Replicación de datos |
| Cilindro | Almacén de datos |

| Componente | Responsabilidad | Táctica que sostiene |
|---|---|---|
| API Gateway / BFF | Punto de entrada único, rate limiting y load shedding | S1 |
| Caché distribuida y réplica de lectura | Protegen la lectura del panel (RF-03) | S1 |
| Cola de ingesta | Absorbe ráfagas de actualizaciones sin perderlas | S1 |
| Adaptador por proveedor | Traduce cada API al modelo canónico vía `ProviderPort` | I1/M1 |
| Servicios de aplicación sin estado | Se replican y se autoescalan por capa | A1, S1 |

---

## Vista 3 · Despliegue: multi-AZ y multirregión con failover

```mermaid
---
title: Vista de despliegue multi-AZ y multirregión · Trotamundos · Iteración 1
---
flowchart TB
    USR["Usuarios web y móvil"]
    DNS["DNS global con health checks<br/>failover automático"]
    CDN["CDN"]

    subgraph REA["Región A"]
        LBA["Balanceador regional"]
        subgraph A1Z["Zona de disponibilidad 1"]
            APA1["Nodos Presentación y Aplicación<br/>sin estado, autoescalado"]
            CAA1["Nodo de caché"]
            DBA1[("Base de datos primaria")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            APA2["Nodos Presentación y Aplicación<br/>sin estado, autoescalado"]
            CAA2["Nodo de caché"]
            DBA2[("Réplica de lectura")]
        end
        QA[("Cola de ingesta")]
    end

    subgraph REB["Región B"]
        LBB["Balanceador regional"]
        subgraph B1Z["Zona de disponibilidad 1"]
            APB1["Nodos Presentación y Aplicación<br/>sin estado, autoescalado"]
            CAB1["Nodo de caché"]
            DBB1[("Réplica entre regiones")]
        end
        subgraph B2Z["Zona de disponibilidad 2"]
            APB2["Nodos Presentación y Aplicación<br/>sin estado, autoescalado"]
            CAB2["Nodo de caché"]
            DBB2[("Réplica de lectura")]
        end
        QB[("Cola de ingesta")]
    end

    EXT["Proveedores de viaje,<br/>agencia y correo"]

    USR --> DNS
    USR --> CDN
    DNS --> LBA
    DNS --> LBB
    LBA --> APA1
    LBA --> APA2
    LBB --> APB1
    LBB --> APB2
    APA1 --> CAA1
    APA2 --> CAA2
    APA1 --> DBA1
    APA2 --> DBA2
    APA1 --> QA
    APB1 --> DBB1
    APB2 --> DBB2
    APB1 --> QB
    DBA1 == "replicación síncrona" ==> DBA2
    DBA1 == "replicación entre regiones" ==> DBB1
    DBB1 == "replicación" ==> DBB2
    APA1 --> EXT
    APB1 --> EXT
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Subgrafo "Región" | Unidad de falla total (A1: caída de región) |
| Subgrafo "Zona de disponibilidad" | Unidad de falla parcial; cada capa se replica en al menos dos |
| Flecha continua | Tráfico de solicitudes |
| Flecha gruesa `==>` | Replicación de datos dentro y entre regiones |
| Cilindro | Nodo de almacenamiento |

**Cómo el despliegue cubre los drivers**

| Driver | Mecanismo en este diagrama |
|---|---|
| A1 · Caída de región | DNS global con health checks desvía el tráfico a la región sana; los datos ya están replicados |
| S1 · Pico masivo | Nodos sin estado con autoescalado, caché, réplicas de lectura, cola de ingesta y CDN |
| Cambios de versión | Despliegue blue/green sobre los nodos sin estado (ADR-03) |


## Paso 7 · Verificación y refinamiento

El diseño parcial cubre los tres drivers y deja los demás RF asignados a iteraciones posteriores. Las capas escalan por capa y no por función; eso es el principal trade-off aceptado.

| Driver | Cómo lo cubre el diseño | Criterio de verificación |
| --- | --- | --- |
| A1 | Multi-AZ y multirregión, failover por DNS global, capas sin estado, replicación | Simular la caída de una región: el tráfico pasa a otra y no hay pérdida de datos (≤ 5 min/mes de inactividad) |
| S1 | Autoescalado por capa, caché y CDN, cola de ingesta, réplicas de lectura, load shedding | Prueba de carga con ráfaga de consultas y actualizaciones: no se pierden actualizaciones ni se degradan los SLAs |
| I1/M1 | `ProviderPort`, adaptador por proveedor, modelo canónico, pruebas de contrato | Agregar un proveedor de prueba solo con un adaptador nuevo, sin cambios en dominio ni aplicación |

Refinamiento en las iteraciones siguientes:

- Iteración 2: RF-02 y RF-08 (procesamiento de correo asíncrono y whitelists).
- Iteración 3: RF-03 (resumen JSON), RF-06 (agencia, U2) y RF-09 (SEC2).
- Iteración 4: RF-10 (réplica de lectura, P4).


[Ver documentacion de ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-de-la-iteraci%C3%B3n-1)