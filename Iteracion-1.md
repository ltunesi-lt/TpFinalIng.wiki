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

## 2. Estilos Candidatos

| Estilo | DISP | ESC | MOD | Complejidad | Comentario |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Monolito en capas** | **Bajo:** un despliegue, falla todo junto | **Bajo:** se escala todo o nada | **Bajo:** cada proveedor toca el núcleo | Baja | **Descartado:** el pico de lectura arrastra a la ingesta. |
| **Monolito modular** | Medio | **Medio:** escala uniforme | **Medio-Alto:** módulos con interfaces | Baja-Media | Buen punto de partida, pero no aísla fallos ni escala por partes. |
| **SOA con ESB** | **Medio:** el bus es punto único de falla | Medio | Medio | Alta | **Descartado:** el ESB centralizado contradice DISP. |
| **Microservicios síncronos (REST/gRPC)** | **Medio:** fallas en cascada | Medio-Alto | Alto | Alta | Un proveedor lento arrastra a los demás. |
| **Arquitectura orientada a eventos (EDA)** | Alto | **Alto:** absorbe ráfagas con colas | Alto | Media-Alta | Desacopla productores y consumidores. |
| **Microservicios + EDA + CQRS** | Alto | **Muy alto** | **Muy alto** | Alta | Combina los beneficios y cubre los tres drivers. |
| **Hexagonal / Ports & Adapters (interna)** | N/A | N/A | **Muy alto** | Baja | Estilo interno de los servicios de integración. |
| **Arquitectura celular (por región)** | **Muy alto** | Alto | N/A | Alta | Se aborda en la Iteración 6; acá se deja la base. |

---

## 3. Decisión

> **Estilo elegido:** Microservicios por dominio con comunicación orientada a eventos (EDA) y CQRS en la lectura de viajes. Internamente, el servicio de integración usa arquitectura Hexagonal (Ports & Adapters).

### Justificación por Driver

* **DISP:** Servicios independientes y un *broker* replicado entre zonas de disponibilidad evitan que una falla se propague. El flujo asincrónico permite seguir recibiendo eventos aunque un consumidor esté caído.
* **ESC:** Colas que absorben ráfagas, y escalado independiente de la ingesta (escritura) y la consulta (lectura). CQRS permite que el lado de lectura, el más cargado en un pico, escale sin tocar la ingesta.
* **MOD:** Cada proveedor es un adaptador detrás de un puerto común. Un proveedor nuevo se agrega como un nuevo adaptador, sin modificar el núcleo.

### Riesgos y Trade-offs Aceptados

* **Consistencia eventual en la lectura:** Aceptable porque el requisito es $\le 5\text{ min}$.
* **Mayor complejidad operativa y de observabilidad:** Se mitiga con *tracing* distribuido y plataforma administrada.
* **Duplicados por reentrega de eventos:** Se mitigan con idempotencia.

---

## 4. Tácticas por Atributo de Calidad

### Disponibilidad

| Táctica | Categoría | Aplicación en Trotamundos |
| :--- | :--- | :--- |
| **Redundancia activa (multi-AZ)** | Recuperarse de fallas | Servicios y datos replicados en varias zonas. |
| **Failover automático / health checks** | Detección y recuperación | Balanceador con chequeo de salud y redirección de tráfico entre regiones. |
| **Circuit breaker** | Prevención de fallas | Aísla proveedores externos caídos. |
| **Timeouts y reintentos con backoff** | Prevención | En llamadas a APIs de terceros. |
| **Bulkhead** | Contención | Pools separados por proveedor y por función. |
| **Degradación elegante** | Recuperación | Mostrar el último dato válido con "última actualización" si falla la fuente. |
| **Despliegue sin downtime (blue/green, canary)** | Prevención | Elimina las caídas por despliegue. |
| **Estado fuera de los servicios (stateless)** | Prevención | Permite reemplazar instancias libremente. |

### Escalabilidad

| Táctica | Aplicación en Trotamundos |
| :--- | :--- |
| **Escalado horizontal con autoescalado** | Instancias por servicio según métricas (CPU, longitud de cola). |
| **Cola de mensajes para absorber ráfagas (load leveling)** | Los picos de eventos externos se encolan y se procesan al ritmo disponible. |
| **CQRS con read model precalculado** | La lectura del viaje no consulta el modelo transaccional. |
| **Caché distribuida y CDN** | Itinerarios más consultados y contenido estático. |
| **Particionado por userId** | Reparte la carga de datos entre nodos. |
| **Load shedding y límites de tasa (rate limiting)** | Protege las funciones críticas durante sobrecarga. |
| **Escalado independiente por servicio** | Ingesta y lectura crecen por separado. |

### Modificabilidad

| Táctica | Aplicación en Trotamundos |
| :--- | :--- |
| **Interfaz común / contrato de proveedor** | Puerto único `ProviderPort`, versionado con OpenAPI/AsyncAPI. |
| **Anti-corruption layer (adaptadores)** | Traduce el formato de cada proveedor al modelo canónico. |
| **Bajo acoplamiento por eventos** | Los servicios no se conocen entre sí, solo los eventos. |
| **Modelo canónico de reserva** | Tipo base más extensiones por transporte. |
| **Configuración externa de proveedores** | Alta de proveedor por configuración y registro, sin recompilar el núcleo. |
| **Pruebas de contrato (consumer-driven)** | Detectan incompatibilidades antes de desplegar. |

---

## 5. Descomposición en Elementos

| Elemento | Responsabilidad | Tipo | Drivers que atiende |
| :--- | :--- | :--- | :--- |
| **API Gateway / BFF (web y móvil)** | Punto de entrada, enrutamiento, autenticación, rate limiting. | Servicio de borde | ESC, DISP |
| **Identity Service** | Cuentas, sesiones y tokens. | Servicio | DISP |
| **Trip Service (write)** | Alta, edición y baja de viajes y reservas manuales. | Servicio (comando) | MOD |
| **Trip Query Service (read)** | Lectura de itinerarios desde el *read model*. | Servicio (consulta) | ESC |
| **Email Ingestion Service** | Sondeo, filtrado y parseo de correos. | Servicio asíncrono | ESC |
| **Provider Integration Service** | Adaptadores por proveedor tras un puerto común. | Servicio hexagonal | MOD, DISP |
| **Notification Service** | Push y avisos de cambios. | Servicio asíncrono | ESC |
| **Sharing Service** | Permisos de itinerarios compartidos. | Servicio | (Iteración 4) |
| **Analytics Pipeline** | Consumo de eventos hacia el almacén analítico. | Pipeline | (Iteración 5) |
| **Event Broker** | Bus de eventos replicado y particionado. | Infraestructura | DISP, ESC, MOD |
| **Read Store / Caché** | Read models y caché distribuida. | Datos | ESC |
| **Write Store** | Modelo transaccional de viajes y reservas. | Datos | DISP |

> **Flujo resumido:** Correo o proveedor $\rightarrow$ Servicio de Ingesta o Integración $\rightarrow$ Evento `BookingChanged` al Event Broker $\rightarrow$ Trip Service actualiza el modelo de escritura $\rightarrow$ Proyección al *read model* $\rightarrow$ Trip Query Service lo sirve $\rightarrow$ Notification Service avisa al usuario.

---

## 6. ADRs de la Iteración

* **ADR-001: Estilo arquitectónico.** Microservicios por dominio con EDA y CQRS.
  * *Alternativas:* Monolito modular, SOA/ESB, microservicios síncronos.
  * *Consecuencias:* $+$ aislamiento y escalado selectivo; $-$ complejidad operativa y consistencia eventual.
* **ADR-002: Comunicación asíncrona por broker.** Eventos para ingesta y propagación de cambios; sincrónico solo para consultas del usuario.
  * *Alternativas:* REST síncrono entre servicios.
  * *Consecuencias:* $+$ absorbe ráfagas; $-$ requiere idempotencia y manejo de orden.
* **ADR-003: CQRS en viajes.** Separar modelo de escritura y *read model*.
  * *Alternativas:* Un único modelo con réplicas de lectura.
  * *Consecuencias:* $+$ la lectura escala sola; $-$ retraso de proyección (aceptable dentro de 5 min).
* **ADR-004: Patrón Ports & Adapters para proveedores.** Un puerto común y un adaptador por proveedor.
  * *Alternativas:* Cliente *ad hoc* por proveedor en el núcleo.
  * *Consecuencias:* $+$ alta de proveedor sin tocar el núcleo; $-$ costo inicial de definir el contrato.
* **ADR-005: Despliegue multi-AZ con failover automático.** (Base para multirregión en la Iteración 6).
  * *Alternativas:* Una sola zona con backups.
  * *Consecuencias:* $+$ cumple el objetivo de 5 min/mes; $-$ mayor costo de infraestructura.

---

## 7. Estado de los Drivers al Cerrar la Iteración

| Driver | Estado | Pendiente |
| :--- | :--- | :--- |
| **DISP (Caída de región)** | Parcialmente abordado | Estrategia multirregión completa y datos replicados (Iteraciones 3 y 6). |
| **ESC (Pico masivo)** | Parcialmente abordado | Dimensionamiento de capacidad, caché y sharding (Iteración 3). |
| **MOD (Nuevo proveedor)** | Abordado en estructura | Detalle del contrato y adaptadores (Iteración 2). |

## 8. Diagramas 
 ## Diagrama con contenedores
<img width="2720" height="2480" alt="trotamundos_c4_contenedores" src="https://github.com/user-attachments/assets/6adf7372-db88-4dda-aa8f-41d576fbaac4" />
 ## Flujo CQRS y eventos
<img width="2720" height="1680" alt="trotamundos_flujo_cqrs_eventos" src="https://github.com/user-attachments/assets/acb775ce-cb91-46fa-8c3f-052ced3762ea" />
## Ports y Adapters
<img width="2720" height="1600" alt="trotamundos_ports_adapters_proveedores" src="https://github.com/user-attachments/assets/40b61b9a-4c91-4e64-b431-5718799edcd3" />
## Diagrama de despliegue
<img width="2720" height="2000" alt="trotamundos_despliegue_multi_az" src="https://github.com/user-attachments/assets/c7c31acc-edca-4766-a7cb-cbdc78a07a90" />

