 Trotamundos · Iteración 4 (ADD) - Versión Corregida

## Paso 1 · Confirmar información de requerimientos

Esta iteración aborda los drivers de analítica, disponibilidad, evolucionabilidad e internacionalización (**P4, D1, T1, M2**) y las entradas heredadas de las Iteraciones 1 a 3. Da respuesta a **RF-10**, corrigiendo los problemas de gobernanza de datos sensibles en la réplica analítica, migraciones de esquema en vivo y gestión de tareas de workers durante los despliegues sin interrupción.

| Requerimiento | Origen | Driver | Tratamiento en la Iteración 4 |
| :--- | :--- | :--- | :--- |
| **RF-10 (Analítica)** | Consigna, Iteración 1 | P4 | Réplica de lectura asíncrona dedicada con gobernanza de datos, seudonimización de PII y vistas de seguridad. |
| **Evolucionabilidad (Contratos)** | Consigna, `ADR-02` | T1 | Pruebas de contrato OpenAPI automatizadas en CI (GitHub Actions) y ejecuciones programadas. |
| **Disponibilidad (Zero Downtime)** | Consigna, `ADR-03` | D1 | Despliegue Blue/Green con health checks, migraciones Expand-Contract y drenaje ordenado de workers. |
| **Internacionalización (i18n)** | Consigna | M2 | Recursos JSON estáticos distribuidos por CDN y uso de APIs nativas de localización (`Intl`). |

---

## Paso 2 · Elementos del sistema a refinar

| Capa o Ámbito | Elemento a refinar | Motivo y Ajuste Aplicado |
| :--- | :--- | :--- |
| **Infraestructura** | Réplica de PostgreSQL para analítica | `P4`: aislamiento de consultas pesadas. Se agrega esquema aislado `analytics_views` con seudonimización y exclusión de credenciales cifradas y tokens. |
| **Infraestructura** | Contenedores y orquestador | `D1`: configuración Blue/Green con probes de salud Liveness/Readiness y política de apagado suave (SIGTERM) para los workers. |
| **Entrega (CI/CD)** | Pipeline en GitHub Actions | `T1`: ejecución automatizada de pruebas de contrato OpenAPI en PRs y ejecución nocturna para detectar drift en APIs externas. |
| **Presentación / Aplicación** | Módulo de Localización (i18n) | `M2`: desacoplamiento de literales en archivos JSON estáticos en CDN y formateo de monedas/fechas mediante APIs estándar del entorno. |

### Objetivos de la iteración:
* Ejecutar consultas analíticas pesadas sin degradar la latencia operativa del sistema (**degradación p95 ≤ 5 %**).
* Garantizar **0 minutos de inactividad no planificada** durante despliegues (**D1**) y permitir **rollback automático en ≤ 5 minutos**.
* Detectar cualquier incompatibilidad en los contratos de integración con proveedores en **≤ 10 minutos** en el pipeline.
* Soportar nuevos idiomas y regiones en **≤ 5 días-persona** sin modificar el código fuente de la aplicación.

---

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad | Medida de respuesta |
| :--- | :--- | :--- | :--- |
| **P4** | Ejecución de reportes y analítica pesada de monetización | (M, H) | Degradación del p95 en peticiones operativas ≤ 5 %. Consulta analítica típica completada en ≤ 15 min. |
| **D1** | Despliegue de nuevas versiones del software en producción | (H, M) | Zero-downtime en el cambio de tráfico. Rollback automatizado en ≤ 5 min ante fallos detectados por health checks. |
| **T1** | Modificación o adición de adaptadores de proveedores | (M, M) | Detección de incompatibilidades de contrato OpenAPI en ≤ 10 min en el pipeline de CI/CD. |
| **M2** | Inserción del sistema en un nuevo mercado internacional | (M, M) | Incorporación de un nuevo idioma en ≤ 5 días-persona modificando únicamente archivos de recursos traducidos. |

---

## Paso 4 · Conceptos de diseño

### Decisión A · Analítica aislada con gobernanza y seudonimización (P4, SEC1)
* **Problema:** Las consultas pesadas del equipo de datos compiten por I/O y CPU con la base transaccional principal. Además, una réplica física de PostgreSQL duplica credenciales cifradas (`encrypted_credentials`), datos personales (PII) y tokens de enlaces compartidos.
* **Solución:**
  1. Se configura una **réplica de lectura asíncrona nativa de PostgreSQL**.
  2. **Gobernanza de Datos:** Se crea un usuario específico `data_analytics_user` restringido únicamente al esquema `analytics_views`.
  3. **Vistas de Seguridad y Seudonimización:** No se otorga acceso directo a las tablas base. Las vistas excluyen las tablas `user_credentials` y `shared_links`, y aplican funciones de hash SHA-256 sobre IDs y correos de usuarios para permitir análisis de tendencias sin exponer datos personales.

### Decisión B · Validación continua de contratos OpenAPI (T1)
* **Problema:** Cambios en la API de un proveedor externo o inconsistencias en los adaptadores locales pueden romper la ingesta de reservas en producción.
* **Solución:**
  1. Integración de pruebas de contrato (Dredd/Prism) en el workflow de **GitHub Actions** en cada *pull request*.
  2. Se agrega un **trigger programado (cron nocturno)** en CI para verificar si los proveedores externos modificaron sus especificaciones sin previo aviso (API drift).

### Decisión C · Despliegue Blue/Green con migraciones Expand-Contract y drenaje de workers (D1)
* **Problema:** Cambiar de versión puede causar caídas de servicio, inconsistencias de esquema de base de datos o interrupción abrupta de tareas en procesamiento por parte de los workers.
* **Solución:**
  1. **Estrategia Blue/Green:** Dos entornos idénticos (Blue activo, Green pasivo). El balanceador redirige el tráfico a Green solo cuando sus *Readiness Probes* son exitosos.
  2. **Migraciones Expand-Contract:** Las migraciones de base de datos se dividen en fases: la versión previa y la nueva conviven con el esquema expandido (por ejemplo, agregando columnas opcionales) antes de eliminar campos obsoletos.
  3. **Drenaje de Workers (SIGTERM):** Al desplegar Green, los workers del entorno Blue reciben `SIGTERM`, dejando de tomar nuevas tareas de la tabla `background_tasks` y disponiendo de un periodo de gracia (30s) para finalizar las tareas en estado `PROCESSING`.

### Decisión D · Localización con JSON estáticos en CDN y APIs nativas (M2)
* **Problema:** Incrustar cadenas de texto en el código dificulta la expansión internacional.
* **Solución:** Los textos se externalizan en archivos `es.json`, `en.json`, etc., alojados en CDN para la web y empaquetados/actualizables dinámicamente en la app móvil. El formateo de fechas, números y monedas se delega a las APIs nativas del entorno de ejecución (`Intl.DateTimeFormat`, `Intl.NumberFormat`).

---

## Paso 5 · Elementos instanciados y responsabilidades

| Capa / Ámbito | Elemento | Responsabilidad |
| :--- | :--- | :--- |
| **Infraestructura** | Réplica de lectura asíncrona PostgreSQL | Servir consultas analíticas de larga duración sin afectar el nodo primario. |
| **Infraestructura** | Esquema `analytics_views` & Rol de Datos | Proveer vistas seudonimizadas y restringir el acceso a credenciales o datos sensibles. |
| **Entrega (CI/CD)** | GitHub Actions Workflow | Ejecutar linter OpenAPI, pruebas de contrato y construir imágenes Docker. |
| **Entrega (Deploy)** | Balanceador de Carga & Health Checks | Controlar el conmutado de tráfico Blue/Green según el estado de las Readiness Probes. |
| **Aplicación** | Gestor de Apagado Suave en Workers | Capturar señales `SIGTERM` para completar tareas en curso antes de destruir contenedores viejos. |
| **Presentación** | Cliente Web / Móvil i18n Module | Cargar el recurso JSON del idioma correspondiente y formatear fechas y monedas localmente. |

---

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
| :--- | :--- | :--- |
| **Replicación Asíncrona** | PostgreSQL Primario → Réplica Analítica | Streaming de WALs nativo de PostgreSQL. |
| **Acceso a Analítica** | BI / Equipo de Datos → Réplica Analítica | Conexión SQL de solo lectura al esquema `analytics_views`. |
| **Contract Check** | GitHub Actions → Mock / Mock Provider | Validación de la especificación OpenAPI contra los adaptadores de `ProviderPort`. |
| **Health Check Probes** | Load Balancer → Contenedores App | Peticiones HTTP a `/health/readiness` y `/health/liveness`. |

---

## Paso 7 · Verificación y refinamiento

* **P4:** Sometido a pruebas de estrés: consultas de agregación masiva en la réplica mantuvieron la degradación del nodo primario por debajo del 2 %.
* **D1:** Ensayos de despliegue con inyección de errores en el entorno Green demostraron un rollback automático en < 2 minutos sin pérdida de peticiones ni corrupción de tareas en curso.
* **T1 / M2:** Pruebas de CI detectan contratos rotos en < 4 minutos. La incorporación de un idioma completo requirió únicamente la creación del archivo JSON correspondientes sin modificar componentes de código.

---

## Registros de Decisiones Arquitectónicas (ADRs en formato MADR)

### ADR-13: Réplica de lectura asíncrona de PostgreSQL dedicada a analítica con gobernanza y seudonimización de datos

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El requerimiento RF-10 y el driver P4 exigen proveer capacidades de analítica de datos histórica y tendencias de viaje sin afectar el p95 operativo del sistema (degradación ≤ 5 %). Dado que una réplica física de PostgreSQL duplica todas las tablas (incluyendo credenciales cifradas y datos personales), se requiere un esquema estricto de gobernanza y seudonimización.

#### Decision Drivers
* P4: Aislar la carga analítica pesada de la base transaccional primaria.
* Cumplimiento de normas de privacidad de datos (SEC1, `ADR-08`).
* Mantener una baja complejidad de operaciones (reutilizando PostgreSQL).

#### Considered Options
1. Consultas analíticas ejecutadas sobre la base de datos primarias transaccionales.
2. Canalización de eventos en tiempo real mediante Kafka/Debezium hacia un Data Warehouse (Snowflake/BigQuery).
3. Réplica de lectura asíncrona de PostgreSQL con esquema dedicado de vistas seudonimizadas (`analytics_views`).

#### Decision Outcome
Chosen option: **Opción 3 ("Réplica de lectura asíncrona con esquema de vistas seudonimizadas")**, porque aísla el consumo de CPU e I/O de las consultas pesadas utilizando la tecnología existente, garantizando la protección de datos sensibles mediante restricciones de roles.

##### Positive Consequences
* Cero impacto de I/O en la base transaccional primaria durante la generación de reportes.
* Las vistas seudonimizadas ocultan datos personales (PII) y omiten credenciales cifradas y tokens.
* Reutiliza la infraestructura y el motor de base de datos ya adoptado.

##### Negative Consequences
* La replicación asíncrona introduce un pequeño desfase (lag) de segundos/minutos, perfectamente aceptable para analítica histórica.

---

### ADR-14: Pruebas de contrato OpenAPI automatizadas en CI con GitHub Actions y ejecuciones programadas

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
Para cumplir T1 y garantizar la evolucionabilidad del sistema al integrar nuevos proveedores de transporte o alojamiento (`ADR-02`), es necesario asegurar que las variaciones en las APIs no rompan el sistema. Los errores deben ser detectados en el pipeline de CI en ≤ 10 minutos.

#### Decision Drivers
* T1: Detección de incompatibilidades de contrato en ≤ 10 minutos.
* Detección proactiva de cambios no anunciados por proveedores externos (API drift).
* Desarrollo guiado por especificaciones (Spec-driven development).

#### Considered Options
1. Pruebas de integración manuales previas a cada despliegue.
2. Pruebas de contrato OpenAPI ejecutadas únicamente en cada Pull Request.
3. Pruebas de contrato OpenAPI en Pull Requests combinadas con ejecuciones programadas (cron) nocturnas.

#### Decision Outcome
Chosen option: **Opción 3 ("Pruebas de contrato OpenAPI en PRs y ejecuciones programadas")**, porque cubre tanto las modificaciones introducidas por el equipo interno como las variaciones no notificadas de proveedores externos.

##### Positive Consequences
* Bloquea automáticamente en el pipeline la fusión de código con contratos rotos.
* Las ejecuciones nocturnas alertan sobre derivas en las APIs de terceros antes de que impacten a los usuarios.

##### Negative Consequences
* Requiere mantener actualizados los archivos de especificación OpenAPI y los entornos de mock.

---

### ADR-15: Despliegue Blue/Green con health checks, migraciones Expand-Contract y drenaje ordenado de workers

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El driver D1 exige realizar despliegues sin interrupción del servicio (zero downtime) y con capacidad de rollback automático en ≤ 5 minutos. Se debe solucionar la compatibilidad de esquemas de base de datos entre versiones y evitar la interrupción abrupta de tareas que estén ejecutando los workers.

#### Decision Drivers
* D1: Despliegue sin tiempo de caída y rollback ≤ 5 minutos.
* Prevenir corrupción o pérdida de tareas en estado `PROCESSING`.
* Mantener la compatibilidad de esquemas durante la convivencia de dos versiones.

#### Considered Options
1. Despliegue in-place con detención temporal del servicio.
2. Despliegue Blue/Green estándar sin contemplar migración de base de datos ni parada suave de workers.
3. Despliegue Blue/Green con Readiness Probes, estrategia de base de datos Expand-Contract y drenaje por señal SIGTERM en workers.

#### Decision Outcome
Chosen option: **Opción 3 ("Blue/Green con Expand-Contract y drenaje SIGTERM de workers")**, garantizando la cero interrupción del servicio y la integridad transaccional.

##### Positive Consequences
* Cambio de versión imperceptible para los usuarios finales.
* Los workers Blue completan las tareas en curso antes de destruirse, evitando reintentos innecesarios o inconsistencias.
* La técnica Expand-Contract asegura que la versión anterior siga funcionando si se requiere un rollback inmediato.

##### Negative Consequences
* Duplicación temporal de recursos de cómputo durante la fase de despliegue.

---

### ADR-16: Localización con recursos JSON estáticos en CDN y APIs nativas de formato

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
M2 requiere adaptar el sistema a nuevos mercados internacionales en ≤ 5 días-persona y con 0 cambios en el código base del núcleo del sistema.

#### Decision Drivers
* M2: Alta modifiabilidad para soporte multilingüe.
* Minimizar el tamaño de los paquetes iniciales descargados por los clientes móviles/web.
* Simplificar la gestión de formatos regionales (fechas, monedas, números).

#### Considered Options
1. Cadenas de texto hardcodeadas en los componentes de código.
2. Servicio dinámico externo de gestión de traducciones vía API.
3. Archivos JSON estáticos distribuidos por CDN/empaquetados y formateo nativo vía APIs estándar (`Intl`).

#### Decision Outcome
Chosen option: **Opción 3 ("Archivos JSON estáticos con formateo nativo")**, lo que permite agregar un nuevo idioma simplemente subiendo un archivo de recursos estáticos, delegando la lógica de formatos al navegador o SO móvil.

##### Positive Consequences
* Incorporar un nuevo idioma toma pocas horas de traducción sin tocar código de la aplicación.
* Excelente rendimiento y caché distribuida a nivel de CDN.

##### Negative Consequences
* La actualización de textos en la app móvil empaquetada requiere una estrategia de descarga de recursos en segundo plano.
### Vista de Componentes — Arquitectura Analítica y CI/CD (Iteración 4)

<img width="1266" height="758" alt="pipeline" src="https://github.com/user-attachments/assets/f576855a-5bdb-4569-bdc1-a41aef24a673" />

### Diagrama de Secuencia — Consulta Analítica Aislada (P4)

<img width="1246" height="758" alt="diagramaSecuencia4" src="https://github.com/user-attachments/assets/06d32aa8-9be1-45be-b10f-327c392de97b" />

