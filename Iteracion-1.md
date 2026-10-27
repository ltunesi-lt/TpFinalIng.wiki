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

## Vista de capas
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="820" viewBox="0 0 1000 820" font-family="Helvetica, Arial, sans-serif"><defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#444"/></marker></defs><rect width="1000" height="820" fill="#fff"/><rect x="430" y="12" width="140" height="34" rx="17.0" fill="#f4f4f5" stroke="#8a8a8f" stroke-width="1.5" stroke-dasharray="5 4"/><text x="500.0" y="34.0" font-size="13" text-anchor="middle" fill="#333333" font-weight="400">Usuario</text><line x1="500" y1="46" x2="500" y2="84" stroke="#444" stroke-width="1.6" marker-end="url(#a)"/><rect x="30" y="84" width="940" height="96" rx="10" fill="#eef4ff" fill-opacity=".45" stroke="#3b6fd4" stroke-width="1.5"/><text x="44" y="106" font-size="14" font-weight="700" fill="#12326b">1 · Presentación</text><rect x="150" y="118" width="170" height="48" rx="6" fill="#eef4ff" stroke="#3b6fd4" stroke-width="1.5"/><text x="235.0" y="147.0" font-size="13" text-anchor="middle" fill="#12326b" font-weight="400">Web</text><rect x="360" y="118" width="170" height="48" rx="6" fill="#eef4ff" stroke="#3b6fd4" stroke-width="1.5"/><text x="445.0" y="147.0" font-size="13" text-anchor="middle" fill="#12326b" font-weight="400">App móvil</text><rect x="570" y="118" width="260" height="48" rx="6" fill="#eef4ff" stroke="#3b6fd4" stroke-width="1.5"/><text x="700.0" y="138.5" font-size="13" text-anchor="middle" fill="#12326b" font-weight="700">API Gateway / BFF</text><text x="700.0" y="155.5" font-size="13" text-anchor="middle" fill="#12326b" font-weight="400">rate limiting · load shedding</text><rect x="30" y="226" width="940" height="96" rx="10" fill="#f1ecff" fill-opacity=".45" stroke="#6c4fd1" stroke-width="1.5"/><text x="44" y="248" font-size="14" font-weight="700" fill="#2c1a73">2 · Aplicación</text><rect x="70" y="260" width="190" height="48" rx="6" fill="#f1ecff" stroke="#6c4fd1" stroke-width="1.5"/><text x="165.0" y="289.0" font-size="13" text-anchor="middle" fill="#2c1a73" font-weight="400">Gestión de viajes</text><rect x="285" y="260" width="190" height="48" rx="6" fill="#f1ecff" stroke="#6c4fd1" stroke-width="1.5"/><text x="380.0" y="289.0" font-size="13" text-anchor="middle" fill="#2c1a73" font-weight="400">Ingesta</text><rect x="500" y="260" width="190" height="48" rx="6" fill="#f1ecff" stroke="#6c4fd1" stroke-width="1.5"/><text x="595.0" y="289.0" font-size="13" text-anchor="middle" fill="#2c1a73" font-weight="400">Notificaciones</text><rect x="715" y="260" width="190" height="48" rx="6" fill="#f1ecff" stroke="#6c4fd1" stroke-width="1.5"/><text x="810.0" y="289.0" font-size="13" text-anchor="middle" fill="#2c1a73" font-weight="400">Archivado</text><rect x="30" y="368" width="940" height="96" rx="10" fill="#fff4e0" fill-opacity=".45" stroke="#d98a00" stroke-width="1.5"/><text x="44" y="390" font-size="14" font-weight="700" fill="#5c3b00">3 · Dominio</text><rect x="70" y="402" width="260" height="48" rx="6" fill="#fff4e0" stroke="#d98a00" stroke-width="1.5"/><text x="200.0" y="431.0" font-size="13" text-anchor="middle" fill="#5c3b00" font-weight="400">Viaje · Reserva · Whitelists</text><rect x="370" y="402" width="200" height="48" rx="6" fill="#fff4e0" stroke="#d98a00" stroke-width="1.5"/><text x="470.0" y="431.0" font-size="13" text-anchor="middle" fill="#5c3b00" font-weight="400">Modelo canónico</text><rect x="610" y="402" width="330" height="48" rx="6" fill="#fff4e0" stroke="#d98a00" stroke-width="1.5"/><text x="775.0" y="422.5" font-size="13" text-anchor="middle" fill="#5c3b00" font-weight="700">ProviderPort</text><text x="775.0" y="439.5" font-size="13" text-anchor="middle" fill="#5c3b00" font-weight="400">contrato OpenAPI versionado</text><rect x="30" y="510" width="940" height="96" rx="10" fill="#eaf7ee" fill-opacity=".45" stroke="#2f9e57" stroke-width="1.5"/><text x="44" y="532" font-size="14" font-weight="700" fill="#0f4524">4 · Infraestructura e Integración</text><rect x="70" y="544" width="190" height="48" rx="6" fill="#eaf7ee" stroke="#2f9e57" stroke-width="1.5"/><text x="165.0" y="573.0" font-size="13" text-anchor="middle" fill="#0f4524" font-weight="400">Persistencia</text><rect x="285" y="544" width="190" height="48" rx="6" fill="#eaf7ee" stroke="#2f9e57" stroke-width="1.5"/><text x="380.0" y="573.0" font-size="13" text-anchor="middle" fill="#0f4524" font-weight="400">Caché distribuida</text><rect x="500" y="544" width="190" height="48" rx="6" fill="#eaf7ee" stroke="#2f9e57" stroke-width="1.5"/><text x="595.0" y="573.0" font-size="13" text-anchor="middle" fill="#0f4524" font-weight="400">Cola de ingesta</text><rect x="715" y="544" width="190" height="48" rx="6" fill="#eaf7ee" stroke="#2f9e57" stroke-width="1.5"/><text x="810.0" y="564.5" font-size="13" text-anchor="middle" fill="#0f4524" font-weight="700">Adaptadores de proveedores</text><text x="810.0" y="581.5" font-size="13" text-anchor="middle" fill="#0f4524" font-weight="400">y de correo</text><line x1="300" y1="180" x2="300" y2="226" stroke="#444" stroke-width="1.6" marker-end="url(#a)"/><text x="312" y="206" font-size="12" text-anchor="start" fill="#333" font-style="italic" paint-order="stroke" stroke="#fff" stroke-width="4">usa</text><line x1="300" y1="322" x2="300" y2="368" stroke="#444" stroke-width="1.6" marker-end="url(#a)"/><text x="312" y="348" font-size="12" text-anchor="start" fill="#333" font-style="italic" paint-order="stroke" stroke="#fff" stroke-width="4">usa</text><line x1="700" y1="510" x2="700" y2="464" stroke="#444" stroke-width="1.6" stroke-dasharray="6 4" marker-end="url(#a)"/><text x="712" y="491" font-size="12" text-anchor="start" fill="#333" font-style="italic" paint-order="stroke" stroke="#fff" stroke-width="4">implementa los puertos (inversión de dependencias)</text><rect x="240" y="704" width="520" height="70" rx="35.0" fill="#f4f4f5" stroke="#8a8a8f" stroke-width="1.5" stroke-dasharray="5 4"/><text x="500.0" y="735.5" font-size="13" text-anchor="middle" fill="#333333" font-weight="700">Proveedores externos</text><text x="500.0" y="752.5" font-size="13" text-anchor="middle" fill="#333333" font-weight="400">aerolíneas · hoteles · rentadoras · trenes · buses · agencia preferida</text><line x1="500" y1="606" x2="500" y2="704" stroke="#444" stroke-width="1.6" marker-end="url(#a)" marker-start="url(#a)"/></svg>

## Vista de despliegue

<img width="1700" height="1510" alt="iteracion1_despliegue_multi_az_nueva" src="https://github.com/user-attachments/assets/c391154f-5c91-4ee8-b0bb-0e8215f90548" />

La interfaz clave es `ProviderPort`: la define el dominio y la implementa un adaptador por proveedor. Entre capas, cada una expone sus servicios solo a la capa superior.

| Interfaz | Entre | Descripción |
| --- | --- | --- |
| `ProviderPort` | Dominio ← Infraestructura | Contrato común versionado (OpenAPI) sobre el modelo canónico; un adaptador por aerolínea, hotel, rentadora, tren, bus y agencia preferida |
| API Gateway / BFF | Presentación → Aplicación | Punto de entrada de web y app móvil; aplica rate limiting y load shedding |
| Casos de uso | Aplicación → Dominio | Gestión de viajes, ingesta, notificaciones y archivado operan sobre viaje, reserva y whitelists |
| Cola de ingesta | Infraestructura (entrada de RF-01 y RF-02) | Absorbe ráfagas para no perder actualizaciones |
| Caché y persistencia | Aplicación → Infraestructura | Caché distribuida protege la lectura (RF-03); réplicas de lectura y replicación de datos entre regiones |
| DNS global y health checks | Infraestructura (despliegue) | Redirige el tráfico a una región sana ante una caída |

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

## ADRs de la Iteración 1

Cinco decisiones arquitectónicas salen de esta iteración. Todas figuran como aceptadas.

### ADR-01 · Arquitectura en capas con dependencias estrictas

**Estado:** Aceptada

#### Contexto y planteamiento del problema

Hay que cubrir los escenarios de calidad A1 (caída de región), S1 (pico por disrupción masiva) e I1/M1 (nuevo proveedor con API estándar) con un equipo de startup. Se necesita un estilo arquitectónico simple y trazable. ¿Qué estilo adoptamos para Trotamundos?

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

**Estado:** Aceptada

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

**Estado:** Aceptada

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

**Estado:** Aceptada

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

**Estado:** Aceptada

#### Contexto y planteamiento del problema

El requerimiento RF-06 pide resolver problemas con la agencia preferida del usuario. ¿Modelamos la agencia como un caso especial o como un proveedor más?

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