# Trotamundos · Iteración 6 (ADD) · Asistente conversacional (chatbot)

## Paso 1 · Confirmar información de requerimientos

Esta iteración incorpora el requerimiento avanzado **Opción B (Asistente Virtual)** de la consigna y resuelve la decisión que el ADR-27 había dejado propuesta (*superseded by ADR-28*). La numeración de ADRs continúa desde el ADR-27.

El alcance de la iteración tiene dos niveles, y conviene tenerlos presentes a lo largo del documento:

- **Diseño objetivo (ADR-28 a ADR-34):** menú numerado determinista, con estado del diálogo en el cliente, aislamiento en picos y autenticación en el gateway. Sigue vigente como arquitectura de destino.
- **Prototipo implementado (ADR-35):** un subconjunto operativo del diseño objetivo. Detecta intenciones por palabras clave, consulta datos reales mediante `TripUsecase`, responde en `es` y `en`, y marca con `escalated: true` los casos que corresponden a la agencia.

El prototipo es un subconjunto, no un reemplazo: no contradice la arquitectura de capas ni los puertos definidos en las iteraciones anteriores, y las diferencias con el diseño objetivo se listan de forma explícita en el Paso 4.

### Propósito, constraints y concerns

**Propósito.** Ofrecer un primer nivel de soporte interactivo, rápido y desacoplado, que resuelva consultas frecuentes de estado y detecte escenarios complejos para derivarlos a la agencia, sin modelos de lenguaje externos ni infraestructura nueva.

**Constraints**

| Constraint | Origen |
|---|---|
| Sin modelo de lenguaje ni proveedor externo en el camino del chat | ADR-28 |
| Capas con dependencias estrictas: `delivery`, `usecase` y `domain` se corresponden con Presentación, Aplicación y Dominio | ADR-01, ADR-02 |
| Sin infraestructura nueva: corre dentro de los nodos de aplicación existentes y expone `POST /api/chat` | ADR-03 |
| El prototipo no implementa interfaz gráfica: se ejercita con `curl` y con el script `make demo` | Alcance del prototipo |
| Respuestas localizadas en `es` y `en` según el parámetro `lang` | ADR-20 |

**Concerns**

| Concern | Tratamiento |
|---|---|
| Consistencia entre diseño y código | El prototipo se documenta como subconjunto operativo del diseño objetivo (ADR-35) |
| Privacidad del texto libre | El chat no registra el mensaje del usuario en los logs (ADR-32) |
| Autenticación de usuarios | Pendiente: el prototipo no valida sesión (ADR-34, propuesto) |
| Derivación a la agencia | En el prototipo es solo textual; la derivación real queda en el diseño objetivo (ADR-33) |

### Requerimientos y drivers

| ID | Requerimiento | Origen | Driver | Tratamiento en la Iteración 6 |
|---|---|---|---|---|
| Avanzado B | Asistente virtual como primer nivel de soporte | Consigna; ADR-27 | CHAT1, M2 | Prototipo por palabras clave (ADR-35) y diseño objetivo de menú numerado (ADR-28) |
| RF-03 | Consulta del panel de viajes | Iteraciones 1 y 3 | CHAT1, SEC4 | La consulta de estado reutiliza `TripUsecase` |
| RF-06 / U2 | Resolución de problemas con la agencia | Iteración 3 (ADR-12) | CHAT1 | Los casos complejos se marcan con `escalated: true`; la llamada real a `AgencySupportUseCase` queda como diseño objetivo |
| M2 | Internacionalización | Iteración 4 (ADR-20) | M2 | Respuestas en `es` y `en` |

**Entradas heredadas:** capas estrictas y puertos del dominio (ADR-01, ADR-02), casos de uso del panel (ADR-09), agencia con puerto propio (ADR-12), localización (ADR-20), observabilidad sin datos personales (ADR-21).

**Decisiones previas que esta iteración refina:** ADR-27 (se resuelve a favor de la Opción B) y ADR-28 (se mantiene como diseño objetivo; el prototipo implementa un subconjunto, ver ADR-35).

## Paso 2 · Elementos del sistema a refinar

| Capa | Elemento | Motivo y ajuste |
|---|---|---|
| Presentación (`delivery`) | `ChatHandler` (`internal/delivery/chat_handler.go`) | Expone `POST /api/chat`, deserializa el JSON de entrada y devuelve el código HTTP que corresponde |
| Aplicación (`usecase`) | `ChatUsecase` (`internal/usecase/chat_usecase.go`) | Evalúa palabras clave, consulta a `TripUsecase` ante pedidos de estado, extrae el destino del itinerario y arma la respuesta localizada y el indicador `escalated` |
| Dominio (`domain`) | `ChatRequest` y `ChatResponse` (`internal/domain/chat.go`) | Estructuras de datos del contrato del chat: `message`, `lang`, `reply`, `escalated` |
| Infraestructura / servidor | Servidor en memoria (`cmd/devserver/main.go`) | Levanta la API en `:8080` para pruebas locales y para `make run` y `make demo` |

**Objetivos de la iteración**

- Responder el chat en ≤ 300 ms (p95), consultando datos reales del dominio de viajes y sin llamadas a terceros (CHAT1).
- Responder en español o inglés según `lang` (M2).
- Marcar con `escalated: true` los mensajes que describen un problema o una cancelación.
- Contar con una corrida de demostración automatizada (`make run`, `make demo`).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
|---|---|---|---|
| CHAT1 | El usuario envía un mensaje de consulta o asistencia a `POST /api/chat` | (M, M) | Respuesta en ≤ 300 ms (p95) sin llamadas a servicios externos de IA |
| M2 | El usuario escribe en inglés (`lang: "en"`) o en español (`lang: "es"`) | (M, M) | La respuesta respeta el idioma pedido |
| SEC4 | El usuario consulta el estado de su viaje o reporta un problema | (H, M) | El chat obtiene los datos solo mediante `TripUsecase` y el texto libre no se registra en los logs |

## Paso 4 · Conceptos de diseño

### Decisión A · Mecanismo del asistente: subconjunto por palabras clave integrado con el dominio (CHAT1, M2, SEC4) → ADR-35

**Problema:** elegir cómo interpreta el chat lo que escribe el usuario, equilibrando el alcance de un prototipo con la separación en capas ya establecida.

| Alternativa | Descripción | Pros y contras |
|---|---|---|
| Alt-A1. Menú numerado completo con estado en el cliente | Diseño objetivo del ADR-28: opciones numeradas, pedido de parámetros paso a paso | Determinista y robusto; excede el alcance del prototipo (requiere `ChatState`, `ParamSpec` y registro de acciones) |
| Alt-A2. Modelo de lenguaje externo | Texto libre enviado a un modelo con llamado a funciones | Flexible, pero suma latencia, costo por mensaje, un proveedor que puede fallar y salida de datos personales; descartada en el ADR-28 |
| Alt-A3. Subconjunto por palabras clave con casos de uso reales | Analizador determinista que detecta intención (soporte o estado) y consulta a `TripUsecase` | **Elegida.** Valida de punta a punta la integración con el backend, el soporte `es`/`en` y la derivación, con costo nulo y sin dependencias externas |

**Decisión: Alt-A3.** El ADR-28 había descartado las palabras clave por sus falsos positivos y negativos en acciones con efecto (archivar, pedir ayuda). El prototipo evita ese riesgo porque **no ejecuta ninguna acción con efecto**: solo consulta el estado de un viaje y responde con un texto de derivación.

**Qué implementa el prototipo y qué queda del diseño objetivo**

| Aspecto | Prototipo (esta iteración) | Diseño objetivo |
|---|---|---|
| Interpretación del mensaje | Palabras clave (por ejemplo cancelar, problema, estado, viaje) | Menú numerado con pedido de parámetros (ADR-28) |
| Estado del diálogo | Sin estado: cada mensaje se resuelve solo | `state` devuelto al cliente y reenviado (ADR-30) |
| Acciones | Solo consulta de estado y derivación textual | Opciones 1 a 6 sobre `TripQueryUseCase`, `TripCommandUseCase`, `NotificationUseCase` y `AgencySupportUseCase` (ADR-29, ADR-33) |
| Derivación a la agencia | `escalated: true` con un texto de soporte; no invoca a la agencia | Opción 6 con `AgencySupportUseCase`, ticket provisional e idempotencia (ADR-12, ADR-33) |
| Endpoint | `POST /api/chat` con `{message, lang}` y respuesta `{reply, escalated}` | `POST /api/v1/chat` con `{message, lang, state}` y respuesta `{reply, options, state, escalated}` |
| Textos localizados | Resueltos dentro del caso de uso | Catálogos `es` y `en` del servidor (ADR-20) |
| Identidad del usuario | Sin validación de sesión; el prototipo trabaja con un viaje de demostración (`trip-123`) | Token validado en el gateway y `user_id` propagado (ADR-34, propuesto) |
| Aislamiento en picos | No aplicado | Rate limiting, load shedding y timeouts (ADR-31) |
| Privacidad | El texto del usuario no se registra en logs (ADR-32) | ADR-32 completo, incluidos gateway, APM y WAF |

**Camino de evolución:** `ChatUsecase` ya depende de `TripUsecase` y no de la infraestructura, de modo que reemplazar el analizador de palabras clave por el registro de acciones del ADR-29 no cambia el dominio ni los casos de uso existentes.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad |
|---|---|---|
| Presentación (`delivery`) | `ChatHandler` | Recibir el POST, decodificar el JSON y delegar en `ChatUsecase` |
| Aplicación (`usecase`) | `ChatUsecase` | Evaluar las palabras clave, consultar a `TripUsecase` ante pedidos de estado, parsear el itinerario y componer la respuesta multilingüe |
| Aplicación (`usecase`) | `TripUsecase` | Heredado: provee el resumen del itinerario |
| Dominio (`domain`) | `ChatRequest` y `ChatResponse` | Estructuras puras de datos del chat |
| Dominio (`domain`) | `TripRepository` (puerto) | Heredado: contrato de acceso a los viajes |
| Infraestructura / servidor | `DevServer` y repositorio en memoria | Levantar la API y proveer los datos del prototipo |

## Paso 6 · Interfaces entre elementos

### Contrato de `POST /api/chat`

**Request**

```json
{
  "message": "estado de mi viaje",
  "lang": "es"
}
```

**Response 200**

```json
{
  "reply": "Tu viaje a Brasil se encuentra activo y con los itinerarios al día en el sistema.",
  "escalated": false
}
```

| Campo | Descripción |
|---|---|
| `message` | Texto del usuario |
| `lang` | `es` o `en` |
| `reply` | Respuesta localizada |
| `escalated` | `true` cuando el mensaje describe un caso complejo que corresponde a la agencia |

La diferencia con el contrato del diseño objetivo (`/api/v1/chat`, con `state` y `options`) se detalla en el Paso 4.

## Vista 1 · Módulos: estructura del chat en capas

```mermaid
---
title: Vista de módulos (capas y usos) · Chat · Trotamundos · Iteración 6
---
flowchart TB
    subgraph DELIVERY["Capa de Presentación · delivery"]
        CH["ChatHandler<br/>internal/delivery/chat_handler.go"]
    end

    subgraph USECASE["Capa de Aplicación · usecase"]
        CU["ChatUsecase<br/>internal/usecase/chat_usecase.go"]
        TUC["TripUsecase<br/>heredado"]
    end

    subgraph DOMAIN["Capa de Dominio · domain"]
        DR["ChatRequest y ChatResponse<br/>internal/domain/chat.go"]
        TR{{"TripRepository<br/>puerto heredado"}}
    end

    subgraph INFRA["Capa de Infraestructura y servidor"]
        REPO["Repositorio en memoria<br/>implementa TripRepository"]
        DS["DevServer<br/>cmd/devserver/main.go"]
    end

    CH --> CU
    CU --> DR
    CU --> TUC
    TUC --> TR
    REPO -. "implementa" .-> TR
    DS -->|"cablea y arranca"| CH
    DS -->|"inyecta"| REPO

    classDef puerto fill:#fff3cd,stroke:#b8860b,color:#000;
    classDef nuevo fill:#e3f2fd,stroke:#1565c0,color:#000;
    classDef heredado fill:#f5f5f5,stroke:#777,color:#000;
    class TR puerto;
    class CH,CU,DR nuevo;
    class TUC,REPO,DS heredado;
```

**Leyenda**

| Símbolo | Significado |
|---|---|
| Flecha continua `A → B` | A usa a B. Las dependencias de código van hacia la capa inferior o hacia un puerto del dominio |
| Flecha punteada `A ⇢ B` con "implementa" | A implementa el contrato que B define (inversión de dependencias, ADR-01 y ADR-02) |
| Hexágono (fondo amarillo) | Puerto definido por el dominio |
| Fondo azul | Elemento nuevo en esta iteración |
| Fondo gris | Elemento heredado de las iteraciones anteriores o de soporte |

**Notas**

- `DevServer` es la raíz de composición: construye y conecta los objetos, por lo que sus flechas no representan dependencias de la lógica del chat.
- El nombre del repositorio en memoria es genérico; ajustarlo al nombre real del código.

## Vista 2 · Componentes y conectores: ejecución en runtime

```mermaid
---
title: Vista de componentes y conectores (runtime) · Chat · Trotamundos · Iteración 6
---
flowchart LR
    CLI["Cliente<br/>curl o make demo"]
    HDL["ChatHandler"]
    UCV["ChatUsecase"]
    COND{"Intención<br/>detectada"}
    ESC["Respuesta de soporte<br/>escalated: true"]
    TUC["TripUsecase<br/>GetItinerarySummary"]
    DEF["Respuesta de ayuda<br/>escalated: false"]
    REPO[("Repositorio de viajes<br/>en memoria")]

    CLI -->|"POST /api/chat<br/>message, lang"| HDL
    HDL -->|"HandleMessage"| UCV
    UCV -->|"evalúa palabras clave"| COND
    COND -->|"problema o cancelación"| ESC
    COND -->|"estado o viaje"| TUC
    COND -->|"otro mensaje"| DEF
    TUC -->|"consulta"| REPO
    REPO -->|"JSON del itinerario"| TUC
    TUC -->|"destino y estado"| UCV
    ESC --> UCV
    DEF --> UCV
    UCV -->|"reply, escalated"| HDL
    HDL -->|"200 OK<br/>JSON"| CLI
```

**Leyenda**

| Conector | Significado |
|---|---|
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Rombo | Decisión del analizador de palabras clave dentro de `ChatUsecase` |
| Cilindro | Almacén de datos |

| Componente | Responsabilidad | Driver |
|---|---|---|
| `ChatHandler` | Decodificar la solicitud y devolver el JSON | CHAT1 |
| `ChatUsecase` | Detectar la intención y componer la respuesta localizada | CHAT1, M2 |
| `TripUsecase` | Proveer los datos reales del viaje | SEC4 |

## Paso 7 · Verificación y refinamiento

| Driver / criterio | Método | Estado |
|---|---|---|
| CHAT1 · ejecución local sin llamadas externas | `make run` y pruebas con `curl` sobre `:8080` | Verificado |
| CHAT1 · ≤ 300 ms (p95) | Prueba de carga (k6) sobre `POST /api/chat` | Pendiente |
| Integración con `TripUsecase` | La consulta de estado extrae el destino desde el JSON del viaje (`trip-123`) | Verificado |
| M2 · soporte `es` y `en` | Envío de `lang: "es"` y `lang: "en"` comprobando la localización | Verificado |
| Automatización de pruebas | Ejecución de `make demo` con el script de demostración | Verificado |
| Derivación (`escalated`) | Mensajes de problema o cancelación devuelven `escalated: true`; el resto, `false` | Pendiente de confirmar con casos de prueba |
| SEC4 · texto libre sin registrar | Revisión de logs con mensajes que contienen datos personales de prueba | Pendiente |

**Trade-offs aceptados**

- Se priorizó el analizador por palabras clave frente a un menú con estado, lo que permitió cumplir el plazo del prototipo sin romper la arquitectura en capas ni la integración con los datos del dominio.
- El analizador interpreta texto libre y puede equivocarse; es aceptable porque el prototipo no ejecuta acciones con efecto.
- La derivación a la agencia es solo textual: el usuario recibe la indicación, pero no se crea una solicitud ni un ticket.
- Sin autenticación, el prototipo no puede garantizar que el viaje consultado pertenezca a quien pregunta; por eso solo debe usarse con datos de demostración.

**Supuestos a confirmar por el equipo**

- La cátedra acepta el prototipo como subconjunto del diseño objetivo, y que la derivación textual cubre la parte de delegación a la agencia de la consigna.
- Las palabras clave exactas de cada intención y el nombre real del repositorio en memoria se ajustan al código.

**Pendientes identificados**

- Confirmar el ADR-34 (autenticación) y conectar el chat a la sesión.
- Implementar el menú numerado (ADR-28 a ADR-30) y reemplazar el analizador por el registro de acciones.
- Conectar la derivación con `AgencySupportUseCase` (ADR-12, ADR-33).
- Mover los textos a los catálogos `es` y `en` (ADR-20).
- Medir latencia con k6 y validar los supuestos de carga del diseño objetivo.
- El recomendador (Opción A) permanece fuera del alcance.

---
[Ver documentacion ADRs](https://github.com/ltunesi-lt/TpFinalIng/wiki/ADRs-proyecto#adrs-iteracion-6)