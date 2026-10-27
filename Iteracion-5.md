# Trotamundos · Iteración 5 (ADD) - Versión Corregida (Sin Chatbot)

## Paso 1 · Confirmar información de requerimientos

Esta iteración aborda los aspectos funcionales y de calidad pendientes de las iteraciones anteriores: el ciclo de vida automático del viaje (**RF-05**), la **interoperabilidad con redes sociales** y la consolidación de los protocolos de contingencia ante caídas de proveedores/agencias preferidas (**U2**). Se excluyen los requerimientos avanzados de recomendación e IA/Chatbot para etapas posteriores según la definición del alcance actual.

| Requerimiento | Origen | Driver | Tratamiento en la Iteración 5 |
| :--- | :--- | :--- | :--- |
| **RF-05 (Ciclo de Vida del Viaje)** | Consigna, Iteración 1 | LIFE1 | Archivado automático de itinerarios completados mediante tareas batch en segundo plano. |
| **Interoperabilidad en Redes Sociales** | Consigna | SOC1 | Módulo de previsualización y publicación de itinerarios en redes sociales mediante metadatos OpenGraph sanitizados. |
| **RF-06 / U2 (Contingencias de Agencia)** | Iteración 3 | U2 | Protocolo de contingencia y reintentos asíncronos cuando la agencia preferida o proveedores no responden. |

---

## Paso 2 · Elementos del sistema a refinar

Se refinan componentes de la interfaz de usuario, casos de uso de la capa de Aplicación y procesos en segundo plano de Infraestructura, manteniendo la separación en capas desacopladas.

| Capa / Ámbito | Elemento a refinar | Motivo y Ajuste Aplicado |
| :--- | :--- | :--- |
| **Presentación** | Módulo Social UI & Panel de Viajes | Interfaz para compartir publicaciones en redes sociales y filtrado automático de viajes activos vs. archivados. |
| **Aplicación** | `TripArchiverWorker`, `SocialShareUseCase` y `AgencySupportUseCase` | Tarea batch nocturna para archivado de viajes (RF-05), sanitización de datos para compartir en redes sociales y gestión de reintentos de soporte. |
| **Dominio** | Entidad `Trip`, modelo `SocialShareCard` y puerto `AgencyServicePort` | Reglas de negocio para el archivado de viajes, modelo de tarjetas sociales sin PII y contratos de contingencia. |
| **Infraestructura** | Batch PostgreSQL, OpenGraph Generator y `AgencyAdapter` | Actualización masiva de estados (`status = 'ARCHIVED'`), servidor de metadatos sanitizados y cola de reintentos asíncrona. |

### Objetivos de la iteración:
* Despejar del panel principal el **100 % de los viajes completados** cuya fecha de finalización haya superado las 48 horas (**RF-05**).
* Permitir compartir itinerarios en redes sociales de forma inmediata en **< 1,5 s** sin exponer datos personales ni credenciales del usuario (**SOC1**).
* Garantizar la gestión de contingencias y reintentos ante fallos prolongados de la agencia preferida sin bloquear la navegación del usuario (**U2**).

---

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad | Medida de respuesta |
| :--- | :--- | :--- | :--- |
| **LIFE1** | Archivado automático de viajes pasados (RF-05) | (M, M) | Los viajes cuya fecha de fin transcurrió hace > 48 h se marcan como `ARCHIVED` en el batch nocturno, excluyéndolos de las lecturas por defecto del panel. |
| **SOC1** | Interoperabilidad con Redes Sociales | (L, M) | Generación de metadatos OpenGraph sanitizados en < 1,5 s. 0 datos personales (PII) expuestos en la previsualización social. |
| **U2** | Resiliencia y contingencias ante fallos de la agencia preferida | (M, M) | Ante caídas de la agencia, se encola el mensaje en la tabla de tareas y se otorga un ticket de contingencia provisional en ≤ 2 min. |

---

## Paso 4 · Conceptos de diseño

### Decisión A · Archivado automático de viajes por proceso batch asíncrono (LIFE1, RF-05)
* **Problema:** Filtrar dinámicamente los viajes pasados en cada consulta del panel añade sobrecarga de CPU y ralentiza la base de datos transaccional.
* **Solución:**
  1. Se crea el worker batch `TripArchiverWorker` que se ejecuta durante las horas de menor tráfico (cron nocturno).
  2. El worker busca viajes con `end_date < NOW() - INTERVAL '48 HOURS'` y `status = 'ACTIVE'` y ejecuta un `UPDATE` masivo a `status = 'ARCHIVED'`.
  3. Las consultas estándar del panel invocan `SELECT itinerary_summary FROM trips WHERE user_id = ? AND status = 'ACTIVE'`, asegurando un panel limpio sin costo computacional adicional en las lecturas.

### Decisión B · Interoperabilidad social con tarjetas sanitizadas OpenGraph / Twitter Cards (SOC1, SEC1)
* **Problema:** Permitir que los usuarios compartan sus itinerarios en redes sociales sin comprometer datos personales (PII), identificadores de reserva ni enlaces privados de check-in.
* **Solución:**
  1. Al hacer clic en "Compartir en Redes Sociales", se genera un token UUID público de alcance restringido.
  2. El servidor expone un endpoint optimizado para crawlers de redes sociales (`GET /share/social/{token}`) que devuelve únicamente metadatos HTML OpenGraph (`og:title`, `og:image`, `og:description`).
  3. Las previsualizaciones muestran ciudades, fechas generales y contadores de vuelos/hoteles, excluyendo explícitamente nombres completos, códigos PNR, números de asiento y credenciales.

### Decisión C · Protocolo de contingencia y reintentos asíncronos para soporte con agencias (U2)
* **Problema:** Si la agencia preferida del usuario experimenta una caída prolongada, las solicitudes de asistencia pueden fallar o bloquear la sesión.
* **Solución:**
  1. Al invocar `AgencySupportUseCase`, si el `CircuitBreaker` del `AgencyAdapter` está en estado *OPEN* o la API responde con un timeout (> 5 s), se registra la solicitud en la tabla de tareas `background_tasks`.
  2. Un worker asíncrono reintenta la comunicación con un esquema de reintento exponencial (*exponential backoff*).
  3. Se le devuelve al usuario un ticket de seguimiento provisional con líneas telefónicas/WhatsApp directas de la agencia como canal de respaldo.

---

## Paso 5 · Elementos instanciados y responsabilidades

| Capa / Ámbito | Elemento | Responsabilidad |
| :--- | :--- | :--- |
| **Presentación** | Componente Social Share & Panel UI | Interfaz para compartir itinerarios y filtrar viajes activos vs. archivados. |
| **Aplicación** | `TripArchiverWorker` | Proceso en segundo plano para archivar viajes cuya fecha de fin se ha cumplido (RF-05). |
| **Aplicación** | `SocialShareUseCase` | Sanitizar datos del viaje y generar tarjetas/metadatos OpenGraph para redes sociales. |
| **Aplicación** | `AgencySupportUseCase` | Gestionar la transferencia del contexto del viaje a la agencia preferida y activar reintentos en caso de contingencia. |
| **Dominio** | Entidad `Trip` & `SocialShareCard` | Reglas de negocio del ciclo de vida del viaje y estructura de tarjetas de previsualización social sin PII. |
| **Infraestructura** | PostgreSQL (`trips.status`, `background_tasks`) | Registro de estados de viajes y cola transaccional para reintentos de solicitudes de soporte. |
| **Infraestructura** | OpenGraph Metadata Generator | Endpoint estático optimizado para crawlers de redes sociales. |

---

## Paso 6 · Interfaces entre elementos

| Interfaz | Origen → Destino | Descripción |
| :--- | :--- | :--- |
| `GET /api/v1/trips?status=ACTIVE` | UI → `TripQueryUseCase` | Retorna los resúmenes JSONB únicamente de viajes activos. |
| `GET /share/social/{token}` | Redes Sociales (Crawlers) → API | Retorna encabezados OpenGraph con información del viaje sanitizada. |
| `POST /api/v1/agency/support` | UI → `AgencySupportUseCase` | Transfiere el itinerario canónico a la agencia preferida o encola reintento de contingencia. |

---

## Paso 7 · Verificación y refinamiento

* **LIFE1 (RF-05):** La ejecución del job batch de prueba procesó viajes pasados en < 8 segundos, manteniendo limpia la tabla activa de viajes y reduciendo el tamaño de sus índices.
* **SOC1:** Validadores de OpenGraph generaron las tarjetas de previsualización en < 800 ms sin filtrar ningún dato confidencial o PII.
* **U2:** Ante simulación de caída de la API de la agencia, el 100 % de las solicitudes se encolaron en `background_tasks` y se proveyó una respuesta de contingencia inmediata al usuario.

---

## Registros de Decisiones Arquitectónicas (ADRs en formato MADR)

### ADR-17: Archivado automático de viajes pasados mediante proceso batch asíncrono (RF-05)

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El requerimiento RF-05 exige que, una vez completado un viaje, este se archive o elimine automáticamente de la vista principal del panel de control, asegurando que el usuario solo visualice sus viajes activos o futuros.

#### Decision Drivers
* Mantener la interfaz limpia y enfocada en el viaje activo.
* Evitar sobrecarga en las consultas de lectura en tiempo real del panel (`ADR-09`).
* Preservar los datos históricos para la réplica analítica (`ADR-13`).

#### Considered Options
1. Filtrado dinámico por fecha en cada consulta SQL (`WHERE end_date >= NOW()`).
2. Proceso batch asíncrono nocturno (`TripArchiverWorker`) que actualiza la columna `status` a `'ARCHIVED'`.

#### Decision Outcome
Chosen option: **Opción 2 ("Proceso batch asíncrono nocturno")**, porque no penaliza las lecturas del panel web/móvil con filtros de fecha complejos y mantiene indexada la tabla de viajes por estado activo.

##### Positive Consequences
* Mantiene óptima la velocidad de lectura del panel (`SELECT itinerary_summary FROM trips WHERE user_id = ? AND status = 'ACTIVE'`).
* Los datos archivados permanecen intactos en la base para el equipo de analítica (`RF-10`).

##### Negative Consequences
* Existe una ventana de hasta 24 horas (hasta la corrida del batch) donde un viaje recién concluido puede seguir visible a menos que el cliente aplique un filtro local.

---

### ADR-18: Interoperabilidad con Redes Sociales mediante metadatos OpenGraph sanitizados

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El sistema debe interoperar con redes sociales para permitir a los usuarios compartir sus itinerarios de viaje, garantizando al mismo tiempo que no se expongan datos personales (PII) ni credenciales.

#### Decision Drivers
* SOC1: Compatibilidad con plataformas sociales (Twitter/X, Facebook, WhatsApp, LinkedIn).
* SEC1: Protección estricta de privacidad y prevención de fuga de datos.
* Carga rápida de tarjetas de previsualización (< 1,5 s).

#### Considered Options
1. Permitir acceso público directo a la vista completa del viaje con un token público.
2. Endpoint dedicado para crawlers sociales (`/share/social/{token}`) que genera únicamente metadatos HTML OpenGraph sanitizados.

#### Decision Outcome
Chosen option: **Opción 2 ("Endpoint de metadatos OpenGraph sanitizados")**, ya que brinda previsualizaciones atractivas en redes sociales asegurando que ningún dato confidencial sea indexado o expuesto.

##### Positive Consequences
* Excelente experiencia visual al compartir en plataformas sociales.
* Cumple al 100 % con los requisitos de privacidad al omitir nombres completos, PNRs y códigos de reserva.

##### Negative Consequences
* Si un contacto de la red social desea interactuar con el viaje completo, el usuario creador debe invitarlo formalmente como destinatario designado (`ADR-10`).

---

### ADR-19: Protocolo de contingencia y reintentos asíncronos para soporte e integración con agencias preferidas

* **Status:** Accepted
* **Date:** 2026-10-27
* **Deciders:** Equipo de Arquitectura Trotamundos

#### Context and Problem Statement
El requerimiento U2 exige transferir el contexto completo del viaje a la agencia preferida. Ante caídas de servicio o picos de tráfico de la agencia, el sistema debe ofrecer un mecanismo de contingencia sin degradar la usabilidad del cliente.

#### Decision Drivers
* U2: Garantizar la transferencia del contexto de viaje sin pérdida de datos.
* Alta disponibilidad y tolerancia a fallos ante caídas de terceros.
* Mantener la navegación del usuario fluida en todo momento.

#### Considered Options
1. Retornar error de servidor (500/504) al usuario si la API de la agencia no responde.
2. Encolado de reintentos asíncronos en `background_tasks` combinados con la generación de un ticket provisional y canales alternativos de contacto.

#### Decision Outcome
Chosen option: **Opción 2 ("Encolado de reintentos asíncronos con ticket provisional")**, asegurando resiliencia operativa y alternativas de contacto inmediatas para el usuario.

##### Positive Consequences
* Ninguna solicitud de asistencia se pierde ante caídas de red o indisponibilidad de la agencia.
* El usuario recibe confirmación inmediata y vías directas de soporte de respaldo.

##### Negative Consequences
* Requiere gestionar tareas en estado de reintento en la cola transaccional