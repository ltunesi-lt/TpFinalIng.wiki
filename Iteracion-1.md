# ITERACIÓN 1: Arquitectura Global y Descomposición del Sistema

## 1. Objetivos de la Iteración
* Definir la **arquitectura global** del sistema "Trotamundos".
* **Descomponer el sistema en elementos** (módulos / servicios) delimitados de acuerdo a las responsabilidades del negocio.
* Establecer las tácticas arquitectónicas para dar soporte a los drivers de calidad prioritarios.

---

Architectural Drivers (Iteración 1)

| Atributo | Escenario (Driver) | Prioridad | Business Goal (BG) |
| :--- | :--- | :---: | :--- |
| **Disponibilidad** | **A1 · Caída de una región**<br>Caída total de una zona/región en el proveedor cloud. Se redirige el tráfico a una región sana manteniendo la persistencia. | **(H, H)** | **BG3 (Acceso global permanente):** Máximo de 5 minutos por mes de tiempo de inactividad no planificado ($\approx 99{,}988\%$). |
| **Escalabilidad** | **S1 · Pico por disrupción masiva**<br>Ráfaga simultánea de consultas y actualizaciones durante tormentas o cancelaciones masivas. | **(H, H)** | **BG4 (Resiliencia en momentos críticos):** La plataforma soporta picos dramáticos de tráfico ante eventos disruptivos masivos sin perder actualizaciones ni degradar SLAs. |
| **Modificabilidad** | **I1 / M1 · Nuevo proveedor con API estándar**<br>Integrar nuevos proveedores (aerolíneas, hoteles, rentadoras, trenes, buses) mediante contratos comunes. | **(H, M)** | **BG6 (Evolución y ecosistema):** Crecer sumando proveedores e integraciones de forma fluida y desacoplada. |

---
# Requerimientos y Arquitecturas Candidatas — Iteración 1

---

## 1. Requerimientos Funcionales que Abarca la Iteración

Los tres drivers (**A1**, **S1**, **I1/M1**) no tocan todos los requerimientos del enunciado con la misma fuerza. Esta es la clasificación:
| ID | Requerimiento | Driver que lo condiciona | Tratamiento en la Iteración 1 y subsiguientes |
| :--- | :--- | :--- | :--- |
| **RF-01** | Integración con terceros: detalles, actualizaciones y cancelaciones (aerolíneas, hoteles, rentadoras). | I1/M1, S1 | Núcleo de la iteración 1. Contrato común y un adaptador por proveedor. |
| **RF-02** | Procesamiento de correo: sondeo y escaneo para crear reservas. | S1, A1 | Núcleo de la iteración 1; se implementa asíncronamente en la **Iteración 2** (Task Table). |
| **RF-03** | Consulta del panel de viajes agrupado por viaje. | S1, A1 | Núcleo de la iteración 1; se optimiza y agiliza en la **Iteración 3** (columna JSON resumen). |
| **RF-04** | Gestión manual de reservas (alta, edición, baja). | A1 | Se ubica en las capas base, sin tácticas especiales. |
| **RF-05** | Ciclo de vida del viaje (archivado automático). | S1 | Se ubica en la capa de aplicación como proceso en segundo plano. |
| **RF-06** | Resolución de problemas con la agencia preferida. | I1/M1 | La agencia se modela como un proveedor más con el mismo contrato (refinado en **Iteración 3** con `U2`). |
| **RF-07** | Notificación de cambios al usuario (derivado de RF-01). | S1 | Se ubica en las capas; se complementa con el pipeline de ingesta (**Iteración 2**). |
| **RF-08** | Filtros y whitelists de correo. | — | Se asigna a la capa de dominio y se refina en la **Iteración 2** (junto al procesamiento de correo). |
| **RF-09** | Compartir itinerarios. | — | Refinado en la **Iteración 3** (Seguridad de accesos y enlaces compartidos `SEC2`). |
| **RF-10** | Analítica de datos. | — | Refinado en la **Iteración 4** (Aislamiento con réplica de lectura `P4`). |
---

## 2. Arquitecturas Candidatas Según los Atributos

| Estilo | Disponibilidad (A1) | Escalabilidad (S1) | Modificabilidad (I1/M1) | Comentario |
| :--- | :--- | :--- | :--- | :--- |
| **Capas (N-tier)** | **Media:** depende de replicar cada capa y de las tácticas | **Media:** escala horizontal por capa, no por función | **Media-Alta:** un proveedor nuevo toca solo la capa de integración | Simple, conocido y fácil de trazar con ADRs. |
| **Monolito modular** | Media | **Media-Baja:** escala todo junto | **Media-Alta** | Similar a capas, pero organizado por módulos de negocio. |
| **Microservicios** | **Alta:** aislamiento de fallos | **Alta:** escala por servicio | **Alta** | Mucha complejidad operativa para una startup. |
| **Orientada a eventos** | **Alta** | **Alta:** absorbe ráfagas | **Alta** | Consistencia eventual y más difícil de depurar. |
| **Hexagonal (Ports & Adapters)** | Neutra | Neutra | **Muy alta** | Es una regla de dependencias, se combina con otros estilos. |
| **Serverless** | **Alta** | **Alta** | Media | Dependencia del proveedor *cloud* y latencia en arranques en frío. |

---

## 3. Decisión: Arquitectura en Capas

Quedamos con **capas**. Para que cubra los tres drivers, se proponen **cuatro capas** con una regla de dependencias estricta (cada capa solo conoce a la inferior):

| Capa | Responsabilidad | Contenido en Trotamundos |
| :--- | :--- | :--- |
| **Presentación** | Interfaz y punto de entrada | Web, app móvil, API Gateway / BFF |
| **Aplicación** | Casos de uso y coordinación | Gestión de viajes, ingesta, notificaciones, archivado |
| **Dominio** | Reglas de negocio | Viaje, reserva, modelo canónico, whitelists |
| **Infraestructura e Integración** | Acceso a datos y sistemas externos | Persistencia, caché, cola, adaptadores de proveedores y de correo |

> **Clave de Modificabilidad:** El dominio define el puerto `ProviderPort` y los adaptadores de la capa de infraestructura lo implementan. Así, un proveedor nuevo es un adaptador nuevo y no cambia el dominio ni la aplicación (**I1/M1**).

### Tácticas por Driver

| Driver | Tácticas | Cómo se aplican con capas |
| :--- | :--- | :--- |
| **A1 · Caída de región** | Redundancia multi-AZ y multirregión, *health checks* con *failover* automático, capas sin estado, replicación de datos, despliegue *blue/green*. | Cada capa se replica; el tráfico se redirige a una región sana vía DNS global. |
| **S1 · Pico masivo** | Autoescalado horizontal por capa, caché distribuida y CDN, cola para absorber la ingesta, réplicas de lectura, *rate limiting* y *load shedding*. | La lectura (**RF-03**) se protege con caché; la ingesta (**RF-01** y **RF-02**) entra por una cola para no perder actualizaciones. |
| **I1/M1 · Nuevo proveedor** | Puerto común versionado (OpenAPI), adaptador por proveedor, modelo canónico, pruebas de contrato. | Todo el cambio queda en la capa de integración. |
## Vista de capas
<img width="2720" height="3120" alt="trotamundos_arquitectura_en_capas" src="https://github.com/user-attachments/assets/811fe5b7-bb8f-46c0-a2e4-10336c1d7f6b" />
## Vista de despliegue
<img width="2720" height="2360" alt="trotamundos_despliegue_capas_multi_az" src="https://github.com/user-attachments/assets/7b4f5db3-8bed-42d7-ab4f-757f33e1136e" />
