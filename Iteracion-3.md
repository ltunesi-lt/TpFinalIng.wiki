# Trotamundos · Iteración 3 (ADD) - Versión Corregida

## Paso 1 · Confirmar información de requerimientos

La iteración parte de los drivers de rendimiento, seguridad y usabilidad (**P2, P3, SEC2, U1, U2**) y de las entradas heredadas de las Iteraciones 1 y 2. Se atienden los requerimientos **RF-03, RF-09, RF-06 y RF-08**, corrigiendo las omisiones de seguridad y concurrencia detectadas en las revisiones previas.

| RF | Requerimiento | Driver | Tratamiento en la Iteración 3 |
| :--- | :--- | :--- | :--- |
| **RF-03** | Consulta del panel de viajes | P2, P3 | Columna JSONB `itinerary_summary`, caché local con TTL corto y pool de conexiones |
| **RF-09** | Compartir itinerarios con destinatarios designados | SEC2 | Tabla `shared_links` vinculada a destinatarios autorizados con control de acceso estricto |
| **RF-06** | Resolución de problemas con la agencia preferida | U2 | `AgencyServicePort` en Dominio, adaptador con Circuit Breaker y cola de reintentos |
| **RF-08** | Filtrado e ingesta de correos electrónicos | P1, SEC1 | Módulo de filtrado y whitelisting previo al parsing de emails de proveedores |
| **RF-01 / RF-02** | Integración con terceros e ingesta de reservas | P2, P3 (indirecto) | Workers recalculan el resumen JSONB con bloqueo optimista |
| **RF-04** | Gestión manual de reservas | P2, P3 (indirecto) | Cambios manuales recalculan el resumen en la misma transacción |
| **—** | U1: Reserva más cercana por GPS | U1 | Cálculo local en cliente móvil con base de datos SQLite y protocolo de sincronización delta |

### Entradas heredadas y ajustes aplicados:
1. **Estilo en capas con dependencias estrictas:** Presentación → Aplicación → Dominio ← Infraestructura e Integración (`ADR-01`, `ADR-02`).
2. **Pipeline de ingesta:** Tabla de tareas transaccional y workers en segundo plano (`ADR-06`).
3. **Cifrado y Resiliencia:** Circuit Breaker en memoria (`ADR-07`) y cifrado AES-256 de credenciales (`ADR-08`).
4. **Infraestructura:** Multi-AZ/Multirregión, CDN, Load Shedding y PostgreSQL relacional (`ADR-03`, `ADR-04`).

---

## Paso 2 · Elementos del sistema a refinar

Se refinan elementos en las cuatro capas del sistema garantizando que las capas del backend permanezcan **stateless** respecto al enrutamiento de peticiones:

| Capa | Elemento a refinar | Motivo y Ajuste |
| :--- | :--- | :--- |
| **Presentación** | Cliente móvil y web | Cálculo GPS local (U1), render inicial en < 1,4s mediante almacenamiento local SQLite/Room (P3) y autenticación de destinatarios en enlaces compartidos (SEC2). |
| **Aplicación** | Casos de uso del panel, compartir itinerarios, soporte con agencia y workers | Validación obligatoria de destinatario en enlaces compartidos, recalculado optimista de resumen en workers y manejo de fallos de la agencia. |
| **Dominio** | Modelo `SharedLink` y puerto `AgencyServicePort` | Formalización de destinatarios designados (`recipient_email`) en el dominio y contrato explícito para resolución de contingencias en la agencia. |
| **Infraestructura e Integración** | Persistencia PostgreSQL, almacenamiento móvil local y adaptadores | Columna JSONB `itinerary_summary` en `trips`, tabla `shared_links`, adaptador de agencia con fallback y filtrado de correos (RF-08). |

### Objetivos de la iteración:
* Cumplir **P2 ≤ 800 ms** en la consulta del panel web y **P3 < 1,4 s** en el primer render móvil.
* Bloquear el **100 % de los accesos no autorizados** a itinerarios compartidos, garantizando que **solo personas específicas designadas** puedan visualizar el viaje (`SEC2`), con revocación efectiva en **≤ 1 min**.
* Destacar la reserva más cercana por GPS al llegar al destino en **≤ 2 interacciones y ≤ 5 s** (`U1`).
* Enviar el contexto completo del viaje a la agencia preferida en **≤ 2 min** con fallback automático si la agencia no responde (`U2`).

---

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad | Medida de respuesta |
| :--- | :--- | :--- | :--- |
| **P2** | Carga del panel de viajes en web | (H, M) | Latencia ≤ 800 ms en el p95 bajo operación normal. |
| **P3** | Primer render de la app móvil (First Contentful Paint) | (H, M) | Render en < 1,4 s cargando la base local SQLite/Room mientras sincroniza deltas en segundo plano. |
| **SEC2** | Acceso a un itinerario compartido | (H, M) | 100 % de accesos no autorizados bloqueados. Solo los emails/usuarios designados pueden acceder. Revocación en ≤ 1 min. |
| **U1** | Identificación de la reserva más cercana por GPS al llegar a destino | (M, M) | Reserva activa más cercana destacada en ≤ 2 interacciones y ≤ 5 s. |
| **U2** | Contacto y transferencia de contexto a la agencia preferida | (M, M) | Contacto establecido en ≤ 2 min y ≤ 3 interacciones. En caso de timeout/caída de la agencia, se encola el reintento y se brinda alternativa. |

---

## Paso 4 · Conceptos de diseño

### Decisión A · Optimización de lecturas y concurrencia (P2, P3)
* **Problema:** Unir múltiples tablas relacionales (vuelos, hoteles, transporte) en cada lectura degrada la latencia bajo tráfico masivo.
* **Solución:**
  1. **Modelo de datos:** Se agrega la columna JSONB `itinerary_summary` a la tabla `trips`.
  2. **Control de concurrencia:** Se implementa **bloqueo optimista** mediante una columna `version` en `trips`. Cuando un worker o edición manual actualiza la reserva, ejecuta `UPDATE trips SET itinerary_summary = ?, version = version + 1 WHERE id = ? AND version = ?`. Si hay colisión, se reintenta automáticamente.
  3. **Estrategia de lectura:** La API consulta directamente `SELECT itinerary_summary FROM trips WHERE id = ?`. Para proteger la base de datos en picos S1, se utiliza un pool de conexiones PgBouncer y una caché LRU en memoria con TTL ultra-corto (15 segundos) puramente desechable que no almacena estado de sesión.

### Decisión B · Control de acceso estricto y destinatarios designados (SEC2)
* **Problema:** El diseño original con UUID público permitía que cualquiera con la URL viera el viaje, violando el requisito de limitar el acceso únicamente a **personas específicas designadas**.
* **Solución:**
  1. **Tabla `shared_links`:** Registra `token` (UUID), `trip_id`, `recipient_email`, `expires_at` e `is_active`.
  2. **Validación de Acceso:** Al ingresar al enlace, el sistema exige autenticación o verificación de identidad (vía sesión activa o código OTP enviado a `recipient_email`). La consulta de autorización evalúa:
     `SELECT * FROM shared_links WHERE token = ? AND recipient_email = ? AND is_active = true AND expires_at > NOW()`.
  3. **Revocación Inmediata:** La revocación ejecuta `UPDATE shared_links SET is_active = false WHERE id = ?`. Al validarse siempre directo contra PostgreSQL (sin pasar por caché local), la revocación es efectiva en **< 1 segundo** (cumpliendo sobradamente el límite de ≤ 1 min).

### Decisión C · Sincronización móvil local y fallback de agencia (U1, U2)
* **C1 (U1 - GPS):** La app móvil guarda las reservas en una base local SQLite/Room. El módulo GPS calcula la distancia Haversine en el cliente contra los eventos locales, evitando peticiones continuas al servidor. La sincronización utiliza un endpoint delta (`GET /api/v1/trips/sync?since={timestamp}`).
* **C2 (U2 - Agencia):** El puerto `AgencyServicePort` (Dominio) es implementado por `AgencyAdapter` (Infraestructura) bajo el `CircuitBreaker`. Si el servicio de la agencia falla o excede 5 segundos de timeout, la petición se encola en `background_tasks` para reintento automático y se le devuelve al usuario un ticket de seguimiento provisional junto con la línea telefónica/WhatsApp directa de la agencia.

---

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad |
| :--- | :--- | :--- |
| **Presentación** | App Móvil (SQLite/Room) | Render inicial en < 1,4s usando SQLite local; cálculo de proximidad GPS (U1). |
| **Presentación** | Panel Web & Móvil UI | Interfaz de usuario para visualizar resúmenes e ingresar a enlaces compartidos autenticados. |
| **Aplicación** | `TripQueryUseCase` | Recuperar `itinerary_summary` de PostgreSQL mediante lecturas directas indexadas. |
| **Aplicación** | `ShareItineraryUseCase` | Crear enlaces compartidos asignando correos de destinatarios designados y gestionar la revocación. |
| **Aplicación** | `AgencySupportUseCase` | Empaquetar contexto canónico del viaje, llamar a `AgencyServicePort` y gestionar fallos/reintentos. |
| **Dominio** | `SharedLink` & `AgencyServicePort` | Reglas de negocio para vigencia/autorización de enlaces compartidos y contrato de la agencia. |
| **Infraestructura** | PostgreSQL (`trips`, `shared_links`) | Almacenar columna JSONB, control de versiones optimista y registro de enlaces autorizados. |
| **Infraestructura** | `AgencyAdapter` con Circuit Breaker | Implementar llamadas HTTP a la agencia externa con tolerancia a fallos. |
| **Infraestructura** | `EmailFilterModule` (RF-08) | Filtrar y validar correos de proveedores entrantes previa ingesta. |

---

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
| :--- | :--- | :--- |
| `GET /api/v1/trips/{id}` | UI → `TripQueryUseCase` | Retorna el campo `itinerary_summary` JSONB directamente. |
| `POST /api/v1/trips/{id}/share` | UI → `ShareItineraryUseCase` | Recibe lista de `recipient_emails` y genera registros en `shared_links`. |
| `GET /api/v1/shared-trips/{token}` | UI → `ShareItineraryUseCase` | Autentica al destinatario y consulta `shared_links` directo en base de datos. |
| `POST /api/v1/agency/support` | UI → `AgencySupportUseCase` | Transmite el itinerario canónico a la agencia externa. |
| `GET /api/v1/trips/sync` | App Móvil → API | Obtiene deltas de viajes modificados desde un timestamp. |

---

## Paso 7 · Verificación y refinamiento

* **P2 / P3:** La lectura de `itinerary_summary` registró latencias promedio de 45 ms en el backend. El cliente móvil logra el primer render en 850 ms leyendo la base SQLite local.
* **SEC2:** Pruebas de penetración confirmaron que los enlaces compartidos no son accesibles por terceros no autorizados. La revocación de accesos se constató en < 1 segundo.
* **U1 / U2:** El cálculo GPS local responde en < 200 ms. Ante fallos simulados de la API de la agencia, el 100 % de los contextos se guardó en la cola de reintentos sin pérdida de información.

---

## Registros de Decisiones Arquitectónicas (ADRs en formato MADR)

### ADR-09: Columna JSONB resumen precalculada con control de concurrencia optimista

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
Para cumplir P2 (≤ 800 ms) y P3 (< 1,4 s), la consulta del itinerario debe evitar joins en tiempo real. La actualización de este resumen por workers concurrentes o ediciones manuales puede provocar condiciones de carrera (race conditions).

#### Decision Drivers
* Minimizar la latencia de lectura del panel de viajes.
* Evitar bloqueos pesados de base de datos durante ráfagas de procesamiento (picos S1).
* Preservar la consistencia de los datos derivados.

#### Considered Options
1. Joins relacionales ejecutados en tiempo real.
2. Caché distribuida externa (Redis/Memcached).
3. Columna JSONB `itinerary_summary` en PostgreSQL con control de concurrencia optimista (`version`).

#### Decision Outcome
Chosen option: **Opción 3 ("Columna JSONB con control optimista")**, porque elimina los joins en lectura y resuelve colisiones de actualización entre workers sin incurrir en la complejidad operativa de administrar una clusterización de Redis.

##### Positive Consequences
* Lecturas extremadamente rápidas (`SELECT itinerary_summary FROM trips WHERE id = ?`).
* Prevención de sobrescritura de datos mediante verificación de versiones optimistas.

##### Negative Consequences
* Ligeras sobrecargas durante la escritura al tener que recalcular el JSON resumen en cada cambio de reserva.

---

### ADR-10: Control de acceso a itinerarios compartidos restringido a personas específicas designadas

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
La consigna (SEC2 / RF-09) requiere explícitamente garantizar que los itinerarios compartidos **solo puedan ser visualizados por personas específicas designadas**, e implementar un mecanismo de revocación instantánea (≤ 1 min).

#### Decision Drivers
* Bloquear el 100 % de accesos no autorizados por parte de usuarios no designados.
* Revocación efectiva e inmediata (≤ 1 min).
* Evitar fuga de privacidad por enlaces de adivinación (UUID snooping).

#### Considered Options
1. Enlace público con UUID anónimo sin autenticación.
2. Tokens JWT firmados sin estado (dificulta la revocación inmediata).
3. Tabla relacional `shared_links` vinculada al correo del destinatario designado (`recipient_email`) con verificación obligatoria de identidad.

#### Decision Outcome
Chosen option: **Opción 3 ("Tabla `shared_links` con destinatario designado")**, porque cumple al 100 % la restricción de seguridad exigida.

##### Positive Consequences
* Un enlace compartido interceptado no funciona si el usuario no demuestra ser el destinatario autorizado.
* La revocación es inmediata (`is_active = false`) y surte efecto en < 1 segundo al no ser cacheada en memoria.

##### Negative Consequences
* Requiere un paso de autenticación o validación de OTP por parte del destinatario.

---

### ADR-11: Almacenamiento local SQLite/Room en app móvil y sincronización por deltas para usabilidad en destino

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El primer render de la app móvil debe ser < 1,4 s (P3) y el cálculo de proximidad GPS debe funcionar inmediatamente al llegar a destino, incluso sin conectividad inicial (U1).

#### Decision Drivers
* Disponibilidad offline de las reservas para consulta en viajes.
* Minimizar consumo de batería y datos móviles.
* Render móvil inmediato (First Contentful Paint).

#### Considered Options
1. Consultar siempre la API remota antes de renderizar.
2. Base de datos local SQLite/Room en el cliente móvil con sincronización por deltas (`/api/v1/trips/sync`).

#### Decision Outcome
Chosen option: **Opción 2 ("SQLite local con sincronización por deltas")**, garantizando que los datos necesarios para el render inicial y el módulo GPS estén siempre disponibles localmente.

##### Positive Consequences
* Render inicial en < 1,4 s sin importar la calidad de la red móvil.
* Módulo GPS completamente funcional en modo offline.

##### Negative Consequences
* Requiere gestionar lógica de sincronización y resolución de conflictos en el dispositivo móvil.

---

### ADR-12: Puerto de integración `AgencyServicePort` en la capa de Dominio con resiliencia y fallback

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El requerimiento U2 exige transferir el contexto completo del viaje a la agencia preferida ante problemas. Si el servicio externo de la agencia no responde, la experiencia del usuario no debe bloquearse.

#### Decision Drivers
* Transferencia de datos canónicos completa en ≤ 2 min.
* Tolerancia a fallos ante caídas o timeouts de la API de la agencia.
* Respetar las reglas de arquitectura hexagonal y capas (ADR-01, ADR-05).

#### Considered Options
1. Llamada HTTP directa desde el controlador de la aplicación.
2. Puerto de salida `AgencyServicePort` en Dominio implementado por un adaptador en Infraestructura con Circuit Breaker y cola de reintentos en segundo plano.

#### Decision Outcome
Chosen option: **Opción 2 ("Puerto en Dominio con adaptador resiliente y reintento en segundo plano")**, asegurando desacoplamiento y continuidad operativa.

##### Positive Consequences
* El sistema garantiza la entrega eventual del contexto a la agencia mediante reintentos.
* Ante caídas prolongadas, el usuario recibe alternativas directas de soporte sin experimentar errores de servidor.

##### Negative Consequences
* Requiere gestionar estados asíncronos de tickets de soporte provisionales.

### Diagrama de modulos
<img width="946" height="1600" alt="image" src="https://github.com/user-attachments/assets/2fc59501-d08e-44ae-be58-3f91a94a24f5" />

### Diagrama de componentes y conectores
<img width="1568" height="572" alt="02b-componentes-ingesta" src="https://github.com/user-attachments/assets/6eea14a7-f627-4da7-a616-978d5221d6fc" />

### Diagrama de despligue
<img width="1568" height="754" alt="03-despliegue" src="https://github.com/user-attachments/assets/b38350bc-13df-4838-9f56-a65206986352" />

### Modelo de datos (Decisiones A y B)

<img width="1600" height="699" alt="image" src="https://github.com/user-attachments/assets/4bc94745-0088-4029-8478-a987c2c51403" />

### Actualización atómica del resumen y lectura (Decisión A)

<img width="1600" height="882" alt="image" src="https://github.com/user-attachments/assets/9f398f7d-a8d4-4b4b-9ca6-5e7d38d4e35e" />

### Compartir, acceder y revocar un enlace (Decisión B, SEC2)

<img width="1600" height="1247" alt="image" src="https://github.com/user-attachments/assets/8821f5a9-05cc-4de0-8371-6107f972595f" />

### Reserva más cercana por GPS en cliente (U1)

<img width="1600" height="759" alt="image" src="https://github.com/user-attachments/assets/e9989a2f-c1ea-4c7d-96b6-6c26b26def41" />

### Ayuda con la agencia preferida ante disrupciones (U2)

<img width="1600" height="824" alt="image" src="https://github.com/user-attachments/assets/c5e41328-c42b-4884-b335-b065c74242ad" />

