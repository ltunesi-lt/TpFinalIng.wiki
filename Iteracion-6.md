# Trotamundos · Iteración 6 (ADD)

## Paso 1 · Confirmar información de requerimientos

Esta iteración incorpora el requerimiento avanzado Opción B (Asistente Virtual) de la consigna y cierra la decisión que el ADR-27 había dejado propuesta (superseded by ADR-28). El diseño abarca tanto la arquitectura objetivo del asistente —un menú numerado determinista sin modelo de lenguaje externo— como la delimitación formal del prototipo implementado (ADR-35), el cual materializa un subconjunto operativo basado en atajos por palabras clave (en español e inglés) integrado con el caso de uso de viajes (`TripUsecase`), soporte bilingüe (es/en) y derivación textual (`escalated`).

La numeración de ADRs continúa desde el ADR-27 hasta el ADR-35.

### Propósito, constraints y concerns

**Propósito.** Ofrecer un primer nivel de soporte interactivo que resuelva consultas de estado y problemas menores sin costo variable por mensaje y sin que datos personales salgan a terceros, y que derive a la agencia los casos complejos, sosteniendo los picos por disrupción (S1) sin afectar al panel.

**Constraints**

| Constraint | Origen |
|---|---|
| Sin modelo de lenguaje ni proveedor externo en el camino del chat | Decisión del equipo (ADR-28) |
| Sin infraestructura nueva: el chat corre dentro de los nodos de aplicación existentes | Complejidad operativa de una startup; ADR-01, ADR-03 |
| El prototipo no implementa interfaz gráfica: se ejercita por `POST /api/chat` (diseño objetivo: `POST /api/v1/chat`) con scripts automatizados (`make demo`) y `curl` | Alcance acotado del prototipo (ADR-35) |
| Capas con dependencias estrictas (domain, usecase, delivery, infrastructure) y reutilización de casos de uso existentes | ADR-01, ADR-02 |
| Servidor sin estado de diálogo, multirregión con escritor único | ADR-03, ADR-15 |
| Textos localizados en es y en | ADR-20, ADR-35 |

**Concerns**

| Concern | Tratamiento |
|---|---|
| Consistencia entre documentación y prototipo: el diseño completo define un menú numerado con `state`, mientras el código ejecutado resuelve un subconjunto por palabras clave sin sesión | ADR-35 documenta explícitamente la frontera entre diseño objetivo y prototipo implementado |
| Autenticación de usuarios: ninguna iteración la diseñó y el chat completo depende de un `user_id` confiable | ADR-34 (propuesto); en el prototipo se consulta el viaje de prueba `trip-123` |
| Privacidad del texto libre que escribe el usuario | ADR-32 |
| Aislamiento en picos: el chat aparece cuando el sistema está más cargado | ADR-31 |
| Desvío respecto de la consigna: la Opción B menciona "reprogramaciones" y el chat las deriva a la agencia en lugar de ejecutarlas | ADR-33 |

### Requerimientos y drivers

| ID | Requerimiento | Origen | Driver | Tratamiento en la Iteración 6 |
|---|---|---|---|---|
| Avanzado B | Asistente virtual como primer nivel de soporte interactivo | Consigna; ADR-27 (propuesto) | CHAT1, CHAT2 | Menú numerado determinista como diseño objetivo (ADR-28) + prototipo operativo por palabras clave conectado a `TripUsecase` (ADR-35) |
| RF-03 | Consulta del panel de viajes | Iteraciones 1 y 3 | CHAT1, SEC4 | Diseño objetivo: acciones 1 a 3 reutilizan `TripQueryUseCase` (ADR-29). Prototipo: `ChatUsecase` invoca `TripUsecase.GetItinerarySummary` |
| RF-05 | Ciclo de vida del viaje | Iteración 5 (ADR-25) | SEC4 | Diseño objetivo: acción 4 reutiliza `TripCommandUseCase` (archivar y desarchivar) |
| RF-07 | Notificación de cambios | Iteración 5 (ADR-24) | — | Diseño objetivo: acción 5 solo consulta preferencias; el chat no envía notificaciones |
| RF-06 / U2 | Resolución de problemas con la agencia | Iteración 3 (ADR-12) | — | Diseño objetivo: acción 6 reutiliza `AgencySupportUseCase` (ADR-33). Prototipo: derivación textual (`escalated: true`) |
| M2 | Internacionalización | Iteración 4 (ADR-20) | CHAT2 | Diseño objetivo: catálogos es/en completos. Prototipo: soporte explícito es/en en `ChatUsecase` |
| S1 / A2 | Pico por disrupción y fallas de terceros | Iteraciones 1 y 2 | CHAT3 | Aislamiento del chat: rate limiting, load shedding prioritario y timeouts (ADR-31) |
| — | Autenticación de usuarios | Iteración 5 | SEC4 | Proveedor de identidad externo y tokens de vida corta validados en el gateway (ADR-34, propuesto) |

### Entradas heredadas

- Capas con dependencias estrictas y puertos definidos en el dominio (ADR-01, ADR-02).
- Casos de uso del panel, edición, compartir y agencia (ADR-09, ADR-12, ADR-13); archivado y notificaciones (ADR-24, ADR-25).
- Rate limiting y load shedding en el API Gateway (ADR-04); circuit breaker por instancia (ADR-07).
- Catálogos de mensajes localizados (ADR-20) y observabilidad con OpenTelemetry (ADR-21).
- Capas de aplicación sin estado y multirregión con escritor único (ADR-03, ADR-15).

### Decisiones previas que esta iteración refina

| Decisión previa | Refinamiento |
|---|---|
| ADR-27 (requerimientos avanzados diferidos, propuesto) | Se resuelve: se elige la Opción B y el ADR-27 pasa a superseded by ADR-28; la Opción A (recomendador) sigue fuera del alcance |
| ADR-04 (load shedding en el gateway) | El chat se agrega como la clase de tráfico de menor prioridad: se descarta primero ante un pico (ADR-31) |
| ADR-12 (agencia con puerto propio) | Se reutiliza sin cambios como acción 6 del menú objetivo (ADR-33) |
| ADR-20 (localización) | Menú y mensajes del bot usan los catálogos es y en (en el prototipo, resolución directa en `ChatUsecase`, sin pasar por el módulo i18n) |
| ADR-21 (observabilidad) | Se agregan métricas del chat sin datos personales (ADR-32) |

---

## Paso 2 · Elementos del sistema a refinar

| Capa | Elemento a refinar | Motivo y ajuste |
|---|---|---|
| Presentación / Delivery | Widget de chat web/móvil y API Gateway (objetivo) · `ChatHandler` en `internal/delivery/chat_handler.go` (prototipo) | En objetivo: muestra menú, envía opción/parámetros y valida token/rate limit. En prototipo: expone `POST /api/chat`, limita body con `MaxBytesReader`, decodifica JSON y delega en `ChatUsecase` sin loguear el contenido. |
| Aplicación / Usecase | `ChatUseCase` y registro de acciones (objetivo) · `ChatUsecase` en `internal/usecase/chat_usecase.go` (prototipo) | En objetivo: interpreta pasos del menú e invoca casos de uso vía registro declarativo. En prototipo: evalúa palabras clave (es/en), invoca `TripUsecase.GetItinerarySummary(ctx, "trip-123")` para extraer el destino real del JSON y resuelve es/en y `escalated`. |
| Dominio | `ChatAction`, `ChatState`, `ParamSpec` (objetivo) · `ChatRequest`, `ChatResponse` en `internal/domain/chat.go` (prototipo) | En objetivo: modelo del diálogo multi-paso y esquema de validación. En prototipo: estructuras puras `{Message, Lang}` y `{Reply, Escalated}`. |
| Infraestructura | Sin almacenes nuevos · `cmd/devserver/main.go` y repositorio en memoria (prototipo) | El chat no agrega bases ni colas. El servidor de desarrollo levanta en el puerto definido por la variable `PORT` (por defecto `:8080`) con el viaje de ejemplo `trip-123` precargado para validación automatizada (`make demo`). |

### Objetivos de la iteración

- Responder el menú y los pedidos de parámetros en ≤ 300 ms (p95) y ejecutar una acción de lectura en ≤ 800 ms (p95), sin llamadas a terceros en el camino (CHAT1).
- Agregar una opción nueva al menú en ≤ 1 día-persona, sin modificar el motor del chat ni los casos de uso existentes (CHAT2).
- Que la saturación o la caída del chat no degrade el panel (P2) en más de 5 % (CHAT3).
- Ejecutar el 100 % de las acciones con la identidad del usuario autenticado (diseño objetivo) y con 0 datos personales en los logs del chat (SEC4).
- Validar de extremo a extremo el subconjunto del prototipo mediante `scripts/demo_chat.sh` (`make demo`) verificando integración con `TripUsecase`, bilingüismo es/en y bandera `escalated` (ADR-35).

---

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| SEC4 | Un usuario usa el chat para consultar o modificar un viaje; otro intenta usar un identificador ajeno o un estado manipulado | (H, M) | 0 acciones sin sesión autenticada (objetivo); 0 accesos a recursos de otro usuario; 0 datos personales en logs y métricas |
| CHAT1 | El usuario abre el chat, elige una opción o envía una consulta de estado/soporte | (M, M) | Menú y pedido de parámetros ≤ 300 ms (p95); acción de lectura ≤ 800 ms (p95); acción completa en ≤ 3 interacciones |
| CHAT2 | El Product Owner pide una opción nueva en el menú | (M, M) | ≤ 1 día-persona; 0 cambios en `ChatUseCase` y en los casos de uso existentes |
| CHAT3 | Pico por disrupción masiva (S1) con ráfaga de mensajes al chat | (M, M) | Degradación del p95 del panel ≤ 5 % con el chat al 10× de su carga normal (≈ 670 req/s normales, ≈ 6 700 req/s en la prueba); el chat se descarta antes que cualquier otro tráfico |
| M2 (heredado) | Alta de un idioma nuevo o consulta en idioma soportado (es/en) | (M, M) | En objetivo: localizado solo con recursos de idioma. En prototipo: respuestas y palabras clave diferenciadas en es y en según `lang` / contenido del mensaje |

### Dimensionamiento del chat (supuestos a validar)

| Supuesto | Valor | Fuente |
|---|---|---|
| Usuarios activos por semana | 2 M | Consigna |
| Usuarios con el chat abierto en el pico de una disrupción | 5 % de 2 M = 100 000 | Supuesto del equipo |
| Mensajes por usuario con el chat abierto | 4 por minuto | Supuesto del equipo |
| Carga pico del chat | 100 000 × 4 = 400 000 msg/min ≈ 6 700 req/s | Cálculo |
| Tamaño máximo del `state` (diseño objetivo) | < 1 KB, con a lo sumo 10 viajes en las opciones | ADR-30 |
| Carga normal del chat | 6 700 / 10 ≈ 670 req/s | Cálculo (pico = 10× normal) |
| Carga sobre las réplicas en el pico | Solo el mensaje de resultado toca la base (1 de cada 3 mensajes) ≈ 2 200 req/s | Cálculo |

---

## Paso 4 · Conceptos de diseño

### Decisión A · Tipo de asistente: menú numerado determinista con atajos por palabras clave en el prototipo (CHAT1, SEC4, CHAT3) → ADR-28 y ADR-35

**Problema:** elegir cómo interpreta el asistente lo que pide el usuario, sosteniendo escala y privacidad, y conciliando el diseño objetivo con el alcance del prototipo ejecutado.

| Alternativa | Descripción | Latencia y costo a escala | Privacidad (SEC4) | Determinismo y pruebas | Complejidad |
|---|---|---|---|---|---|
| Alt-A1. Modelo de lenguaje externo (LLM) con llamado a funciones | El mensaje libre se envía al modelo, que elige la función y los parámetros | Latencia de segundos y costo por mensaje; suma un proveedor externo (A2) | Datos del viaje salen hacia un tercero; riesgo de prompt injection | No determinista | Alta |
| Alt-A2. Detección de intención solo por palabras clave (subconjunto prototipo) | Se buscan términos en texto libre, en español e inglés (p. ej. "estado"/"status", "viaje"/"trip", "cancelar"/"cancel", "problema"/"problem"), y se invocan casos de uso reales | Muy baja latencia y costo nulo | Sin salida de datos | Determinista, aunque con falsos positivos en texto libre (coincidencia por subcadena) | Baja |
| Alt-A3. Menú numerado con pedido de parámetros paso a paso (diseño objetivo) | El bot muestra opciones numeradas; el usuario elige un número y entrega parámetros | Muy baja latencia y costo nulo | Sin salida de datos | Totalmente determinista y verificable | Baja |

**Decisión:** Alt-A3 como diseño objetivo (ADR-28) y Alt-A2 como alcance implementado del prototipo (ADR-35). En el sistema completo, el menú numerado guía el flujo sin ambigüedades y las palabras clave operan únicamente como atajo/orientación cuando el usuario escribe fuera del menú. En el prototipo actual, para validar la integración vertical sin construir el motor de diálogo multi-paso ni la UI, `ChatUsecase` interpreta directamente palabras clave y consulta `TripUsecase`.

### Decisión B · Cómo el chat invoca la funcionalidad: registro de acciones sobre los casos de uso (CHAT2, SEC4) → ADR-29

- **Diseño objetivo:** registro declarativo `ChatAction` (id, etiqueta, `ParamSpec`, ejecutor) dentro del mismo proceso que invoca `TripQueryUseCase`, `TripCommandUseCase`, `NotificationUseCase` y `AgencySupportUseCase` propagando el `user_id` de sesión.
- **Prototipo:** `ChatUsecase` recibe inyectado `*TripUsecase` e invoca `GetItinerarySummary(ctx, "trip-123")`, deserializando el JSON del itinerario para extraer el campo `destination` real en lugar de devolver una respuesta estática.

**Catálogo objetivo de acciones**

| Opción | Acción | Endpoint equivalente | Caso de uso | Parámetros que pide el bot |
|---|---|---|---|---|
| 1 | Ver mis viajes activos | `GET /api/v1/trips?status=ACTIVE` | `TripQueryUseCase` | Ninguno |
| 2 | Ver el detalle de un viaje | `GET /api/v1/trips/{id}` | `TripQueryUseCase` | Número del viaje (de la lista numerada) |
| 3 | Ver mi historial de viajes archivados | `GET /api/v1/trips?status=ARCHIVED` | `TripQueryUseCase` | Ninguno |
| 4 | Archivar o desarchivar un viaje | `POST /api/v1/trips/{id}/archive` y `/unarchive` | `TripCommandUseCase` | Número del viaje y acción (archivar/desarchivar) |
| 5 | Ver mis preferencias de notificación | `GET /api/v1/notification-preferences` | `NotificationUseCase` | Ninguno |
| 6 | Pedir ayuda a la agencia | `POST /api/v1/agency/support` | `AgencySupportUseCase` | Número del viaje y mensaje breve |
| 0 | Volver al menú | — | — | — |

### Decisión C · Estado del diálogo: conservado por el cliente en objetivo; stateless de turno único en prototipo (CHAT3, A1) → ADR-30

- **Diseño objetivo:** el servidor es sin estado y devuelve `state` (`{v, step, action, params, opts:[{n, id}], tries}`, < 1 KB) que el cliente reenvía en cada turno. Cualquier instancia o región puede atender el mensaje tras un failover.
- **Prototipo:** cada request `POST /api/chat` es autocontenida (`{message, lang}`) y resuelve en un único turno sin `state`.

### Decisión D · Aislamiento del chat en picos (CHAT3) → ADR-31

- **Diseño objetivo:** rate limiting por usuario (20 msg/min) e IP (300 msg/min), prioridad más baja en el load shedding del gateway (responde 503 con código `chat.busy` y `Retry-After` antes de degradar el panel) y deadline de 2 s por acción (1,5 s síncrono en opción 6 antes de encolar `AGENCY_SUPPORT`).
- **Prototipo:** `ChatHandler` incorpora límite defensivo de tamaño de payload mediante `http.MaxBytesReader(w, r.Body, 1<<20)` (1 MB).

### Decisión E · Privacidad del texto libre: logs sin contenido y validación estricta (SEC4) → ADR-32

- **Diseño objetivo:** mensajes limitados a 500 caracteres; ni el gateway, ni el APM/WAF ni la aplicación registran el contenido del mensaje del usuario, usando únicamente `trace_id` e id de acción.
- **Prototipo:** `ChatHandler` y `ChatUsecase` no loguean `req.Message` y devuelven mensajes de error genéricos ("JSON inválido", "error interno del servidor") sin filtrar trazas internas al cliente.

### Decisión F · Alcance del catálogo y derivación de casos complejos a la agencia (Avanzado B) → ADR-33

- **Diseño objetivo:** el chat no ejecuta reprogramaciones ni ediciones de reservas; deriva esos casos complejos mediante la opción 6 llamando a `AgencySupportUseCase` con clave de idempotencia `agency:{user_id}:{trip_id}:{hash(mensaje)}:{ventana 10 min}` y límite de 3 solicitudes por viaje por hora.
- **Prototipo:** ante palabras clave críticas en español o inglés ("cancelar"/"cancel", "problema"/"problem", "urgente"/"urgent", "grave"/"serious"), `ChatUsecase` activa `escalated: true` e informa la derivación textual hacia la agencia asociada sin invocar aún el adaptador externo (ADR-35). La detección se evalúa antes que la consulta de estado, de modo que un mensaje que combina ambas ("tengo un problema con mi viaje") se deriva a la agencia.

### Decisión G · Autenticación de usuarios (SEC4) → ADR-34 (propuesto)

- **Diseño objetivo propuesto:** proveedor de identidad externo (OIDC) con tokens de vida corta firmados, validados sin estado en el gateway mediante claves públicas cacheadas por región (JWKS), propagando `user_id` (`sub`) y email a los casos de uso.
- **Prototipo:** omitido; utiliza el identificador fijo `"trip-123"` precargado en el servidor de desarrollo en memoria.

---

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad | Decisión | Estado |
|---|---|---|---|---|
| Presentación | Widget de chat web/móvil y API Gateway | Mostrar menú, conservar `state`, validar JWT OIDC, rate limiting y shedding 503 `chat.busy` | A, C, D, G | Diseño objetivo |
| Presentación (delivery) | `ChatHandler` (`internal/delivery/chat_handler.go`) | Exponer `POST /api/chat`, limitar body (1 MB), decodificar JSON, invocar `ChatUsecase` y serializar respuesta sin loguear texto del usuario | A, D, E | Implementado |
| Aplicación (usecase) | `ChatUsecase` (`internal/usecase/chat_usecase.go`) | Evaluar palabras clave (es/en), invocar `TripUsecase.GetItinerarySummary`, extraer destino real del JSON y componer respuesta localizada (es/en) con `escalated` | A, B, F | Implementado |
| Aplicación | Registro de `ChatAction` y casos de uso heredados (`TripQueryUseCase`, `TripCommandUseCase`, `NotificationUseCase`, `AgencySupportUseCase`) | Catálogo de 6 acciones autorizadas por `user_id` de sesión | B, F | Diseño objetivo (`TripUsecase` integrado en prototipo) |
| Dominio (domain) | `ChatRequest`, `ChatResponse` (`internal/domain/chat.go`) · `ChatAction`, `ParamSpec`, `ChatState` (objetivo) | Estructuras puras de intercambio y modelo de diálogo | A, B, C | Implementado (`ChatRequest`/`ChatResponse`) |
| Infraestructura | `cmd/devserver/main.go` y repositorio en memoria | Levantar el servidor HTTP local (puerto `PORT`, por defecto `:8080`) con viaje de ejemplo `trip-123` y ejecutar `scripts/demo_chat.sh` (`make demo`) | — | Implementado |

---

## Paso 6 · Interfaces entre elementos

### Contrato del prototipo implementado (`POST /api/chat`)

**Request:** `POST /api/chat` (`Content-Type: application/json`)

```json
{
  "message": "quiero ver el estado de mi viaje",
  "lang": "es"
}
```

**Response `200 OK`:**

```json
{
  "reply": "Tu viaje a Buenos Aires se encuentra activo y con los itinerarios al día en el sistema.",
  "escalated": false
}
```

**Códigos HTTP:**

| Código | Estado | Detalle |
|---|---|---|
| 200 | Implementado | Respuesta procesada |
| 400 | Implementado | JSON inválido o body > 1 MB (se mantiene 400 por decisión del prototipo; 413 sería más preciso y queda como mejora) |
| 500 | Previsto, no alcanzable con la lógica actual | Error interno genérico; `HandleMessage` hoy nunca devuelve error |

**Limitaciones conocidas del prototipo:**

- El handler no valida el método HTTP: cualquier verbo llega a la lógica, y un `GET` sin body devuelve 400 en lugar de 405.
- Las respuestas de error (`http.Error`) usan `text/plain`, mientras que las respuestas exitosas son JSON.
- `lang` distinto de `"en"` (incluido vacío) se resuelve como español.

### Contrato del diseño objetivo (`POST /api/v1/chat`)

- **Request:** `Authorization: Bearer …` y `{message ≤ 500, lang, state | null}`.
- **Response `200 OK`:** `{reply, options:[{n,label}], state, escalated}`.
- **Códigos HTTP objetivo:** 200 (incluye opción inválida o `state` nulo/vencido devolviendo menú), 400 (`message` > 500 caracteres), 401 (token inválido), 429 (rate limit), 503 (`chat.busy` por load shedding en gateway).

---

## Vistas

### Vista 1 · Módulos: arquitectura objetivo y prototipo implementado

```mermaid
---
title: Vista de módulos (capas y usos) · Trotamundos · Iteración 6
---
flowchart TB
    subgraph PRES["Capa de Presentación / Delivery"]
        CW["Widget de chat web y móvil<br/>menú y estado · diseño objetivo"]
        GW["API Gateway / BFF<br/>JWT, rate limit, shedding · diseño objetivo"]
        CH["ChatHandler<br/>POST /api/chat · implementado"]
    end

    subgraph APP["Capa de Aplicación (Usecase)"]
        CU["ChatUsecase<br/>palabras clave, i18n es/en · implementado<br/>motor menú · objetivo"]
        REG["Registro de acciones (1..6)<br/>diseño objetivo"]
        TUC["TripUsecase<br/>GetItinerarySummary · integrado"]
        TC["TripCommandUseCase / NotificationUseCase / AgencySupportUseCase<br/>diseño objetivo"]
    end

    subgraph DOM["Capa de Dominio"]
        CDOM["ChatRequest / ChatResponse · implementado<br/>ChatAction / ParamSpec / ChatState · objetivo"]
        TRP{{"TripRepository (Puerto)"}}
        ASP{{"AgencyServicePort · heredado"}}
    end

    subgraph INF["Capa de Infraestructura"]
        DS["DevServer en memoria (:8080)<br/>viaje ejemplo trip-123 · implementado"]
        REPO["Repositorios PostgreSQL / Memoria"]
        AGA["AgencyAdapter con circuit breaker"]
    end

    CW --> GW --> CU
    DS --> CH --> CU
    CU --> CDOM
    CU --> TUC
    CU --> REG
    REG --> TUC
    REG --> TC
    TUC --> TRP
    TC --> ASP
    REPO -. "implementa" .-> TRP
    AGA -. "implementa" .-> ASP

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef impl fill:#d4edda,stroke:#2e7d32,color:#000;
    classDef obj fill:#e3f2fd,stroke:#1565c0,color:#000;
    class TRP,ASP puerto;
    class CH,CU,TUC,CDOM,DS impl;
    class CW,GW,REG,TC obj;
```

**Leyenda:** verde = componentes implementados y verificados en el prototipo (ADR-35); azul = componentes del diseño objetivo (ADR-28 a ADR-34); amarillo = puertos del dominio.

Leyenda: verde = componentes implementados y verificados en el prototipo (ADR-35); azul = componentes del diseño objetivo (ADR-28 a ADR-34); amarillo = puertos del dominio.

### Vista 2 · Componentes y conectores: runtime del prototipo y evolución objetivo

```mermaid
---
title: Vista de componentes y conectores (runtime) · Chat · Trotamundos · Iteración 6
---
flowchart LR
    CLI["Script demo_chat.sh / curl<br/>(Objetivo: Widget web/móvil + Gateway)"]

    subgraph NODO["Proceso Go · Trotamundos"]
        HDL["ChatHandler<br/>MaxBytesReader + JSON"]
        UCV["ChatUsecase<br/>palabras clave + i18n (es/en)"]
        TUC["TripUsecase<br/>GetItinerarySummary('trip-123')"]
    end

    REPO[("Repositorio en memoria<br/>(Objetivo: Réplica lectura + Primario)")]

    CLI -->|"POST /api/chat<br/>{message, lang}"| HDL
    HDL -->|"HandleMessage(ctx, req)"| UCV
    UCV -->|"si 'estado'/'viaje':<br/>consulta itinerario"| TUC
    TUC -->|"GetSummaryByID"| REPO
    REPO -->|"JSON itinerario"| TUC
    TUC -->|"extrae destination"| UCV
    UCV -->|"{reply, escalated}"| HDL
    HDL -->|"200 OK JSON"| CLI
```

### Vista 3 · Despliegue: sin nodos nuevos

```mermaid
---
title: Vista de despliegue (asignación) · Chat · Trotamundos · Iteración 6
---
flowchart TB
    USR["Usuarios web y móvil / Clientes HTTP"]
    DNS["DNS global con health checks"]

    subgraph REA["Región A · escritora"]
        LBA["Balanceador regional<br/>rate limiting y load shedding"]
        subgraph A1Z["Zona de disponibilidad 1"]
            NA1["Nodo de aplicación<br/>API, workers, breakers, agente OTel<br/>incluye ChatUsecase"]
            PGA1[("PostgreSQL escritor")]
        end
        subgraph A2Z["Zona de disponibilidad 2"]
            NA2["Nodo de aplicación<br/>mismo contenido, sin estado"]
            RLA[("Réplica regional de lectura")]
        end
    end

    subgraph REB["Región B · en espera para escritura"]
        LBB["Balanceador regional"]
        NB1["Nodo de aplicación<br/>incluye ChatUsecase, sin estado"]
        RLB[("Réplica regional de lectura")]
    end

    USR --> DNS
    DNS --> LBA
    DNS -. "failover" .-> LBB
    LBA --> NA1
    LBA --> NA2
    LBB --> NB1
    NA1 -->|"lecturas"| RLA
    NA2 -->|"lecturas"| RLA
    NB1 -->|"lecturas"| RLB
    NA1 -->|"escrituras de acciones 4 y 6"| PGA1
    NB1 -->|"escrituras de región secundaria"| PGA1
```


---

## Paso 7 · Verificación y refinamiento

### Estado de verificación

| Driver / Criterio | Cómo lo cubre el diseño | Criterio de verificación | Método | Estado |
|---|---|---|---|---|
| CHAT1 (prototipo) | `POST /api/chat` local sin dependencias externas de IA | Respuesta HTTP 200 inmediata en entorno local | Ejecución de `make run` y `scripts/demo_chat.sh` (`make demo`) | Verificado funcionalmente (latencia p95 no medida en carga masiva) |
| Integración con `TripUsecase` | `ChatUsecase` invoca `GetItinerarySummary(ctx, "trip-123")` y parsea el JSON | La respuesta de consulta de estado incluye el destino real del viaje precargado ("Buenos Aires") | `scripts/demo_chat.sh` (caso 2: validación semántica de `reply`) | Verificado |
| M2 (bilingüismo es/en) | Resolución localizada en `ChatUsecase` según campo `lang`; palabras clave en ambos idiomas | Peticiones con `lang: "en"` devuelven respuesta en inglés y `lang: "es"` en español; la consulta de estado en inglés ("What is my trip status?") se detecta | `scripts/demo_chat.sh` (casos 1, 2 y 4) | Verificado |
| Avanzado B (derivación `escalated`) | Detección de palabras clave críticas (cancelar/cancel, problema/problem, urgente/urgent, grave/serious) | Devuelve `"escalated": true` e informa derivación a la agencia | `scripts/demo_chat.sh` (caso 3, en español) | Verificado (subconjunto textual; las palabras clave en inglés no tienen caso automatizado) |
| SEC4 (privacidad en handler) | `ChatHandler` no loguea el body ni filtra `err.Error()` al cliente | 0 apariciones de mensajes de usuario en logs del handler; error genérico ante JSON inválido | Revisión de `internal/delivery/chat_handler.go` | Verificado (nivel handler) |
| SEC4 (autorización y state) | Token OIDC en gateway (ADR-34) y `state` no confiable (ADR-30) | 0 acciones sin sesión; 0 accesos a viajes ajenos con `state` manipulado | Tests de autorización sobre acciones 1 a 6 | Pendiente (diseño objetivo) |
| CHAT2 (modificabilidad) | Registro declarativo de `ChatAction` (ADR-29) | Alta de opción nueva en ≤ 1 día-persona con 0 cambios en `ChatUseCase` | Alta cronometrada de opción de prueba | Pendiente (diseño objetivo) |
| CHAT3 (aislamiento en picos) | Rate limiting, shedding 503 `chat.busy` y deadlines (ADR-31) | Degradación p95 del panel ≤ 5 % con chat al 10× más ráfaga S1 | Prueba de carga combinada (k6) | Pendiente (diseño objetivo) |
| U2 / ADR-33 (agencia real) | Invocación a `AgencySupportUseCase` con `idempotency_key` y fallback a cola | Agencia caída: 100 % encolado y ticket provisional ≤ 2 s | Fault injection sobre mock de agencia | Pendiente (diseño objetivo) |

### Trade-offs aceptados

- **Prototipo acotado (ADR-35) vs. diseño objetivo completo (ADR-28..34):** se priorizó entregar un endpoint compilable, sin bugs de cabeceras HTTP, integrado con `TripUsecase` real y validado automáticamente con `make demo`, dejando fuera del prototipo la UI gráfica, la gestión de sesiones OIDC, el menú numerado multi-paso y el encolamiento real hacia `AgencySupportUseCase`.
- **Menú numerado vs. LLM:** el menú numerado objetivo es más rígido que un modelo de lenguaje, pero elimina latencia externa, costos por token y riesgos de fuga de datos personales.
- **State en el cliente:** mantener el `state` en el cliente evita escrituras en PostgreSQL por cada mensaje durante picos S1, a cambio de validar todos los parámetros en el servidor en cada turno.
- **Falsos positivos de la detección por palabras clave (prototipo):** la coincidencia es por subcadena sobre el mensaje en minúsculas, por lo que "no hay problema, quiero ver el estado de mi viaje" se deriva a la agencia en lugar de mostrar el estado, y términos como "trip" pueden coincidir dentro de otras palabras (p. ej. "strip"). Se acepta para el prototipo; en el diseño objetivo el menú numerado elimina esta ambigüedad y las palabras clave quedan solo como atajo.

[Ver documentacion ADRS](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-6)
