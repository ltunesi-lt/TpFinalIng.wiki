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

<img width="1000" height="820" alt="vista-de-capas-ult" src="https://github.com/user-attachments/assets/76b0db6f-6a81-4cc8-8832-ce416a7b6810" />

## Vista de despliegue

<img width="1120" height="725" alt="vista-de-despliegue-ult" src="https://github.com/user-attachments/assets/700f2006-4c11-4e92-8738-26a205fc9d2b" />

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
[Ver documentacion de ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-%E2%80%90-iteracion-1)