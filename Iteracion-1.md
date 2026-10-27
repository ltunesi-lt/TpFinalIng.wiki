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

Restricciones técnicas y de negocio: completar desde el enunciado, el documento fuente de la iteración no las lista.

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
<img width="1700" height="1510" alt="iteracion1_vista_capas_nueva" src="https://github.com/user-attachments/assets/d511d8ed-1c83-428b-8caa-61540a6d7306" />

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

- **Estado:** Aceptada
- **Contexto:** hay que cubrir A1, S1 e I1/M1 con un equipo de startup; se necesita un estilo simple y trazable.
- **Decisión:** cuatro capas (Presentación, Aplicación, Dominio, Infraestructura e Integración); cada capa solo conoce a la inferior.
- **Alternativas descartadas:** monolito modular (escala todo junto), microservicios (mucha complejidad operativa), orientada a eventos (consistencia eventual, difícil de depurar), serverless (dependencia del proveedor y arranques en frío). Hexagonal no es excluyente: se aplica como regla de dependencias en ADR-02.
- **Consecuencias:** se gana simplicidad y trazabilidad; la escalabilidad es por capa, no por función, y se compensa con las tácticas de ADR-03 y ADR-04.

### ADR-02 · Puerto `ProviderPort` con adaptadores y modelo canónico

- **Estado:** Aceptada
- **Contexto:** I1/M1 exige integrar proveedores nuevos de forma desacoplada (BG6).
- **Decisión:** el dominio define `ProviderPort` sobre un modelo canónico, con contrato versionado (OpenAPI); la infraestructura implementa un adaptador por proveedor y se validan con pruebas de contrato.
- **Alternativas descartadas:** integrar cada proveedor directamente en la capa de aplicación.
- **Consecuencias:** un proveedor nuevo es un adaptador nuevo y no cambia dominio ni aplicación; hay que mantener el modelo canónico y las pruebas de contrato.

### ADR-03 · Multi-AZ y multirregión con failover automático

- **Estado:** Aceptada
- **Contexto:** A1 exige redirigir el tráfico a una región sana manteniendo la persistencia, con un máximo de 5 minutos por mes de inactividad (BG3).
- **Decisión:** redundancia multi-AZ y multirregión, capas sin estado, replicación de datos, health checks con failover vía DNS global y despliegue blue/green.
- **Alternativas descartadas:** una sola región con varias zonas, que no cubre la caída total de una región.
- **Consecuencias:** cumple A1; aumenta el costo y la complejidad de replicar datos entre regiones.

### ADR-04 · Absorción de picos con autoescalado, caché y cola de ingesta

- **Estado:** Aceptada
- **Contexto:** S1 exige soportar ráfagas de consultas y actualizaciones sin perder datos ni degradar SLAs (BG4).
- **Decisión:** autoescalado horizontal por capa, caché distribuida y CDN para la lectura (RF-03), cola para la ingesta (RF-01 y RF-02), réplicas de lectura, rate limiting y load shedding.
- **Alternativas descartadas:** escalar solo verticalmente o procesar la ingesta de forma síncrona.
- **Consecuencias:** no se pierden actualizaciones en un pico; aparece cierta latencia en la ingesta y se suma la operación de la cola y la caché (se detalla en las Iteraciones 2 y 3).

### ADR-05 · La agencia preferida como un proveedor más

- **Estado:** Aceptada
- **Contexto:** RF-06 pide resolver problemas con la agencia preferida del usuario.
- **Decisión:** modelar la agencia como un proveedor con el mismo contrato `ProviderPort`.
- **Alternativas descartadas:** un módulo específico para la agencia fuera del contrato común.
- **Consecuencias:** se reutiliza el mecanismo de integración; el refinamiento queda para la Iteración 3 (U2).


