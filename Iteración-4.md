# Trotamundos · Iteración 4 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de cuatro drivers (P4, D1, T1, M2) y de las entradas heredadas de las Iteraciones 1 a 3. La Iteración 1 le asignó RF-10 (analítica, réplica de lectura, P4); el resto de los drivers responden a atributos de calidad de la consigna.

| Requerimiento | Origen | Driver | Tratamiento en la Iteración 4 |
| --- | --- | --- | --- |
| RF-10 Analítica de datos: consultas analíticas pesadas para monetización por el equipo de datos | Consigna, Iteración 1 | P4 | Núcleo: réplica de lectura asíncrona dedicada |
| Evolucionabilidad: integración futura de otros medios de transporte, con contratos (spec-driven) y trazabilidad | Consigna, ADR-02 | T1 | Núcleo: validación de contratos OpenAPI en CI |
| Disponibilidad: máximo 5 min/mes de inactividad no planificada | Consigna, ADR-03 | D1 | Núcleo: despliegue sin interrupciones y rollback rápido |
| Usabilidad e internacionalización: operar en el mercado internacional | Consigna | M2 | Núcleo: recursos de idioma externalizados |

Entradas heredadas:

- Estilo en capas con dependencias estrictas, con `ProviderPort` y modelo canónico (ADR-01, ADR-02).
- Multi-AZ, multirregión y despliegue blue/green como tácticas de disponibilidad (ADR-03).
- Persistencia en PostgreSQL con `itinerary_summary` (JSONB) y `shared_links`; caché local en el proceso (ADR-09, ADR-10).
- Tabla de tareas con workers, circuit breaker en memoria y cifrado AES-256 de credenciales (ADR-06, ADR-07, ADR-08).
- Puerto de la agencia definido en Dominio e implementado en Infraestructura (ADR-12).

Restricciones de la consigna que condicionan la iteración: 15 millones de cuentas y 2 millones de usuarios activos por semana, picos fuertes ante disrupciones, datos personales y sistema global (multirregión). El diagrama de contexto suma un actor externo: el equipo de datos.

## Paso 2 · Elementos del sistema a refinar

Se refinan elementos de Infraestructura y de Presentación, y se agrega un elemento transversal de entrega (pipeline de CI/CD). No cambia el estilo global.

| Capa o ámbito | Elemento a refinar | Motivo |
| --- | --- | --- |
| Infraestructura e Integración | Persistencia PostgreSQL: réplica de lectura de analítica | P4 |
| Infraestructura e Integración | Adaptadores de proveedores y sus contratos | T1 |
| Entrega (transversal) | Pipeline de CI/CD y despliegue de contenedores | T1, D1 |
| Presentación (web y móvil) | Recursos de idioma y módulo de localización | M2 |
| Aplicación | Textos generados en el servidor, como las notificaciones de RF-07 (ajuste mío) | M2 |

Objetivos de la iteración:

- Ejecutar consultas analíticas pesadas sobre datos históricos sin degradar el rendimiento operativo.
- Desplegar con rollback rápido y sin interrupciones imprevistas.
- Detectar incompatibilidades de contratos de integración en el pipeline, en ≤ 10 min.
- Soportar internacionalización externalizando textos, formatos y monedas a recursos estáticos.

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
| --- | --- | --- | --- |
| P4 | Analítica pesada sin interferencia con la operación | (M, H) | Degradación del p95 operativo ≤ 5 %; consulta típica ≤ 15 min |
| D1 | Despliegue sin tiempo de inactividad | (H, M) | Rollback ≤ 5 min; mínima fricción operativa |
| T1 | Cambio de contrato verificado en CI | (M, M) | Error en adaptadores detectado en ≤ 10 min en el pipeline |
| M2 | Lanzamiento en mercado nuevo (i18n) | (M, M) | ≤ 5 días-persona; 0 líneas de código cambiadas fuera de los recursos de idioma |


## Paso 4 · Conceptos de diseño


### Decisión A · Analítica sin interferencia (P4)

**Problema:** las consultas masivas del equipo de datos sobre tendencias, destinos y cancelaciones compiten por los recursos de la base principal y ponen en riesgo la latencia transaccional.

| Alternativa | Descripción | Aislamiento de la carga | Complejidad operativa |
| --- | --- | --- | --- |
| A1. Consultas sobre la base principal | El equipo de datos consulta la base transaccional | Nulo | Muy baja |
| A2. Streaming hacia un almacén analítico (Kafka, Debezium) | Captura de cambios y flujo en tiempo real a un almacén separado | Total | Alta |
| A3. Réplica de lectura asíncrona nativa de PostgreSQL | Las herramientas de análisis se conectan solo a la réplica | Total | Baja |

**Decisión: A3.** Aísla la carga sin infraestructura externa nueva. Hay que acotar el acceso de datos a la réplica con un rol de solo lectura y sin las tablas sensibles (observación 4).

### Decisión B · Validación de contratos en CI (T1)

**Problema:** los cambios en adaptadores o en esquemas de proveedores externos no deben romper el sistema sin ser detectados.

| Alternativa | Descripción | Detección | Complejidad |
| --- | --- | --- | --- |
| B1. Validación manual antes de cada release (propuesta mía) | Revisión de contratos por una persona | Lenta e irregular | Baja |
| B2. Pruebas de contrato OpenAPI en GitHub Actions | Validación de esquemas y pruebas de contrato en cada pull request | ≤ 10 min en cada cambio propio | Baja |

**Decisión: B2**, más una ejecución programada del mismo conjunto de pruebas, porque un cambio del proveedor externo ocurre sin pull request

### Decisión C · Despliegue seguro (D1)

**Problema:** publicar versiones nuevas sin interrumpir el servicio, con vuelta atrás rápida si una versión falla.

| Alternativa | Descripción | Interrupción | Rollback | Complejidad |
| --- | --- | --- | --- | --- |
| C1. Reemplazo directo (propuesta mía) | Se detiene la versión vieja y se levanta la nueva | Sí | Lento | Muy baja |
| C2. Contenedores con health checks y blue/green | La versión nueva corre junto a la vieja; el tráfico pasa solo si los health checks son correctos | No | Inmediato (volver al entorno anterior) | Baja a media |

**Decisión: C2.** El texto original habla de contenedores con health checks y rollback inmediato; se explicita la estrategia blue/green que ya figuraba en el ADR-03. Quedan por definir las migraciones de esquema y el comportamiento de los workers durante el despliegue.

### Decisión D · Localización estática (M2)

**Problema:** soportar varios idiomas, monedas y formatos regionales sin tocar la lógica central.

| Alternativa | Descripción | Cumple M2 | Complejidad |
| --- | --- | --- | --- |
| D1. Literales en el código (propuesta mía) | Textos dentro de la interfaz | No | Muy baja |
| D2. Archivos JSON estáticos por idioma | `es.json`, `en.json`, consumidos por web y móvil | Sí | Baja |
| D3. Servicio externo de traducciones (propuesta mía) | Gestor de traducciones que sirve los textos en línea | Sí | Alta |

**Decisión: D2** para los literales. Los formatos de fecha, número y moneda se resuelven con las APIs de localización del propio entorno en vez de reglas en el JSON.

## Paso 5 · Elementos instanciados y responsabilidades

| Capa o ámbito | Elemento | Responsabilidad | Decisión |
| --- | --- | --- | --- |
| Infraestructura e Integración | Réplica de lectura asíncrona de PostgreSQL | Mantener una copia de la base principal para consultas analíticas | A |
| Infraestructura e Integración | Rol de solo lectura del equipo de datos y esquema de vistas analíticas | Limitar el acceso a datos no sensibles (ajuste mío) | A |
| Actor externo | Herramientas de análisis y reportes del equipo de datos | Ejecutar consultas pesadas, conectadas solo a la réplica | A |
| Entrega | Workflow de GitHub Actions | Validar esquemas y ejecutar pruebas de contrato OpenAPI en cada pull request | B |
| Entrega | Ejecución programada de pruebas de contrato | Detectar cambios de proveedores sin pull request (ajuste mío) | B |
| Entrega | Imágenes de contenedor, health checks y entornos blue/green | Desplegar sin interrupción y volver atrás | C |
| Presentación | Recursos de idioma (`es.json`, `en.json`) y módulo de localización en web y móvil | Resolver textos por idioma, con idioma de respaldo | D |
| Aplicación | Textos de notificaciones por idioma (ajuste mío) | Localizar los mensajes de RF-07 generados en el servidor | D |

## Paso 6 · Interfaces entre elementos

### Vista de Componentes — Arquitectura Analítica y CI/CD (Iteración 4)

<img width="1266" height="758" alt="pipeline" src="https://github.com/user-attachments/assets/f576855a-5bdb-4569-bdc1-a41aef24a673" />


### Diagrama de Secuencia — Consulta Analítica Aislada (P4)

<img width="1246" height="758" alt="diagramaSecuencia4" src="https://github.com/user-attachments/assets/06d32aa8-9be1-45be-b10f-327c392de97b" />

| Interfaz | Entre | Descripción |
| --- | --- | --- |
| Replicación asíncrona | PostgreSQL principal → réplica | Flujo de cambios nativo; la réplica puede ir con retraso |
| Acceso analítico | Herramientas de datos → réplica | Conexión SQL de solo lectura; el equipo de datos no accede a la base principal |
| Especificaciones OpenAPI | Repositorio → pipeline de CI | Contratos de `ProviderPort` y de cada adaptador (ADR-02) contra los que corren las pruebas |
| Resultado del pipeline | GitHub Actions → pull request | Un contrato roto bloquea la integración del cambio |
| Health checks | Contenedores → balanceador y orquestación | Solo recibe tráfico la versión que pasa los chequeos; si falla, se vuelve a la anterior |
| Recursos de idioma | Web y móvil → archivos JSON por idioma | Claves de texto compartidas por ambos clientes |

## Paso 7 · Verificación y refinamiento

| Driver | Cómo lo cubre el diseño | Criterio de verificación |
| --- | --- | --- |
| P4 | Réplica asíncrona aislada de la base principal | Prueba de carga con consultas analíticas pesadas en paralelo: el p95 operativo no degrada más de 5 % y la consulta típica termina en ≤ 15 min |
| D1 | Contenedores con health checks y blue/green | Desplegar una versión con fallo inducido: el tráfico no pasa a ella y el rollback se completa en ≤ 5 min, sin interrupción |
| T1 | Pruebas de contrato OpenAPI en cada pull request y de forma programada | Un contrato roto en un adaptador de prueba se detecta en el pipeline en ≤ 10 min |
| M2 | Recursos de idioma externalizados | Agregar un idioma de prueba con ≤ 5 días-persona y 0 líneas de código modificadas fuera de los recursos |

Trade-offs aceptados:

- La réplica puede mostrar datos con retraso, aceptable para analítica histórica.
- La réplica se dedica a analítica: las lecturas operativas del panel siguen en la base principal.
- Las pruebas de contrato validan lo que está especificado; un proveedor que cambie su API sin actualizar su especificación no se detecta.
- Blue/green duplica temporalmente los recursos durante un despliegue.

Pendientes de la iteración:

- Definir réplicas operativas para S1, ubicación de la réplica en multirregión y despliegue con migraciones y workers
- Retomar lo heredado sin cerrar: RF-08, RF-07, RF-05, redes sociales y destinatarios designados en los enlaces compartidos

## Diagramas de la iteración

| Diagrama | Qué incluir |
| --- | --- |
| Diagrama de contexto (nuevo o actualizado) | Usuarios, proveedores, proveedores de correo, redes sociales, agencia y equipo de datos |
| Vista de módulos | Módulo de localización y recursos de idioma |
| Componentes y conectores | Réplica analítica, rol de solo lectura y flujo de replicación |
| Despliegue | Entornos blue/green, health checks, réplica y regiones (ADR-03) |
| Secuencia: validación de contrato en CI | Pull request, workflow, resultado; y ejecución programada |
| Secuencia: despliegue y rollback | Versión nueva, health checks, cambio de tráfico y vuelta atrás |
| Secuencia: carga de idioma | Selección de idioma, carga del recurso y respaldo |

## ADRs de la Iteración 4


### ADR-13 · Réplica de lectura asíncrona de PostgreSQL dedicada a analítica

```markdown
---
status: "accepted"
date: 2026-10-27
decision-makers: equipo Trotamundos
---

# ADR-13: Réplica de lectura asíncrona de PostgreSQL dedicada a analítica

## Context and Problem Statement

RF-10 pide recopilar datos analíticos de viajes (tendencias, destinos, cancelaciones) para su monetización por el equipo de datos, con consultas pesadas. Si esas consultas corren sobre la base principal compiten con la carga transaccional y ponen en riesgo la latencia del panel (P2, P3) y la ingesta (P1). El driver P4 pide una degradación del p95 operativo ≤ 5 % y consultas típicas ≤ 15 min.

## Decision Drivers

* P4: aislar la analítica de la operación, con prioridad (M, H).
* Baja complejidad operativa para una startup, en línea con ADR-06 y ADR-09.
* Seguridad y privacidad de datos personales y credenciales (SEC1, ADR-08).
* Reutilizar PostgreSQL, el motor ya elegido.

## Considered Options

* Consultas analíticas sobre la base principal
* Streaming hacia un almacén analítico (Kafka, Debezium)
* Réplica de lectura asíncrona nativa de PostgreSQL

## Decision Outcome

Chosen option: "Réplica de lectura asíncrona nativa de PostgreSQL", because aísla por completo la carga analítica sin sumar infraestructura externa. Las herramientas del equipo de datos se conectan solo a la réplica, con un rol de solo lectura y vistas que excluyen credenciales cifradas y tokens de enlaces compartidos

### Consequences

* Good, because la base principal no recibe consultas analíticas y P4 se puede cumplir.
* Good, because reutiliza PostgreSQL y no agrega servicios que operar.
* Bad, because la réplica puede ir con retraso respecto de la base principal, aceptable para datos históricos.
* Bad, because una réplica física es una copia completa: hay que restringir el acceso con roles y vistas.
* Bad, because las consultas muy largas en una réplica pueden cancelarse por conflictos con la replicación; hay que ajustar los parámetros de standby y medir el retraso.
* Bad, because la réplica no alivia las lecturas del panel ante picos S1; el ADR-04 las contemplaba, y siguen yendo a la base principal.

### Confirmation

Prueba de carga con consultas analíticas pesadas en paralelo con tráfico operativo: el p95 operativo no degrada más de 5 % y la consulta típica termina en ≤ 15 min. Revisar que el rol del equipo de datos no pueda leer las tablas sensibles.

## Pros and Cons of the Options

### Consultas analíticas sobre la base principal

* Good, because no requiere ninguna infraestructura adicional.
* Bad, because compite con la carga transaccional y no cumple P4.

### Streaming hacia un almacén analítico (Kafka, Debezium)

* Good, because aísla la carga y permite analítica casi en tiempo real.
* Bad, because suma varios servicios y una complejidad operativa alta para el alcance del sistema.

### Réplica de lectura asíncrona nativa de PostgreSQL

* Good, because aísla la carga con una función nativa del motor.
* Bad, because tiene retraso de replicación y exige gobernar el acceso a una copia completa.

## More Information

Reemplaza parcialmente el ADR-04 en lo que respecta a las réplicas de lectura: aquí se usan solo para analítica. Se relaciona con ADR-03 (replicación entre regiones), ADR-08 (credenciales cifradas) y ADR-09.
```

### ADR-14 · Pruebas de contrato OpenAPI en CI con GitHub Actions

```markdown
---
status: "accepted"
date: 2026-10-27
decision-makers: equipo Trotamundos
---

# ADR-14: Pruebas de contrato OpenAPI en CI con GitHub Actions

## Context and Problem Statement

La evolucionabilidad (BG6) exige sumar proveedores y modificar adaptadores sin romper la integración. El ADR-02 definió un contrato versionado con OpenAPI y pruebas de contrato, pero no dónde ni cuándo se ejecutan. El driver T1 pide detectar errores en adaptadores en ≤ 10 min en el pipeline.

## Decision Drivers

* T1: detección en ≤ 10 min.
* Spec-driven development: el código debe respetar las especificaciones contractuales.
* Baja complejidad operativa.
* Los proveedores externos pueden cambiar su API sin aviso.

## Considered Options

* Validación manual de contratos antes de cada release
* Pruebas de contrato en GitHub Actions en cada pull request
* Pruebas en cada pull request más una ejecución programada

## Decision Outcome

Chosen option: "Pruebas en cada pull request más una ejecución programada", because el workflow de GitHub Actions valida esquemas y contratos OpenAPI de los adaptadores en cada cambio propio, y la ejecución programada detecta los cambios de proveedores que no pasan por un pull request

### Consequences

* Good, because una incompatibilidad se detecta en el pipeline y bloquea la integración del cambio.
* Good, because el contrato OpenAPI queda como especificación ejecutable y trazable.
* Bad, because un proveedor que cambie su API sin actualizar su especificación no se detecta.
* Bad, because hay que mantener las especificaciones y los datos de prueba de cada proveedor.

### Confirmation

Introducir un contrato roto en un adaptador de prueba: el pipeline falla en ≤ 10 min. Agregar un proveedor de prueba solo con un adaptador nuevo, validado por el mismo pipeline.

## Pros and Cons of the Options

### Validación manual de contratos antes de cada release

* Good, because no requiere automatización.
* Bad, because es lenta e irregular y no cumple T1.

### Pruebas de contrato en GitHub Actions en cada pull request

* Good, because es el flujo estándar del repositorio y detecta fallas en cada cambio propio.
* Bad, because no cubre cambios externos que ocurren sin pull request.

### Pruebas en cada pull request más una ejecución programada

* Good, because cubre cambios propios y externos.
* Bad, because una ejecución programada consume tiempo de CI y exige atender sus alertas.

## More Information

Concreta la verificación por pruebas de contrato del ADR-02.
```

### ADR-15 · Despliegue blue/green con contenedores y health checks

```markdown
---
status: "accepted"
date: 2026-10-27
decision-makers: equipo Trotamundos
---

# ADR-15: Despliegue blue/green con contenedores y health checks

## Context and Problem Statement

El sistema es global y tolera como máximo 5 minutos por mes de inactividad no planificada (BG3, ADR-03). Un despliegue defectuoso consume ese margen. El driver D1 pide publicar sin interrupciones y volver atrás en ≤ 5 min con poca fricción operativa.

## Decision Drivers

* D1: rollback ≤ 5 min y sin interrupción.
* Disponibilidad de 5 min/mes (A1, ADR-03).
* Baja complejidad operativa.
* Coherencia con la táctica de despliegue blue/green del ADR-03.

## Considered Options

* Reemplazo directo de la versión
* Contenedores con health checks y despliegue blue/green

## Decision Outcome

Chosen option: "Contenedores con health checks y despliegue blue/green", because la versión nueva corre junto a la anterior y recibe tráfico solo si pasa los health checks; si falla, el tráfico sigue en la anterior y el rollback es inmediato.

### Consequences

* Good, because se publica sin interrupción y el rollback es inmediato.
* Good, because es coherente con el ADR-03 y se automatiza en el pipeline de CI/CD.
* Bad, because se duplican recursos durante el despliegue.
* Bad, because quedan por definir las migraciones de esquema compatibles con dos versiones a la vez y el cierre ordenado de workers con tareas en PROCESSING (ADR-06); el estado del circuit breaker (ADR-07) se pierde en cada reemplazo.

### Confirmation

Desplegar una versión con fallo inducido: no recibe tráfico y el rollback se completa en ≤ 5 min. Verificar que, durante un despliegue, no se pierden tareas de la tabla de tareas.

## Pros and Cons of the Options

### Reemplazo directo de la versión

* Good, because es el más simple.
* Bad, because interrumpe el servicio y el rollback es lento.

### Contenedores con health checks y despliegue blue/green

* Good, because evita la interrupción y permite volver atrás de inmediato.
* Bad, because exige duplicar entornos y cuidar migraciones y tareas en curso.

## More Information

Concreta la táctica de despliegue blue/green del ADR-03. 
```

### ADR-16 · Localización con recursos JSON estáticos por idioma

```markdown
---
status: "accepted"
date: 2026-10-27
decision-makers: equipo Trotamundos
---

# ADR-16: Localización con recursos JSON estáticos por idioma

## Context and Problem Statement

El sistema debe poder operar en mercados internacionales (consigna, M2). Entrar a un mercado nuevo no debería requerir cambios de código en el núcleo: M2 pide ≤ 5 días-persona y 0 líneas modificadas fuera de los recursos de idioma.

## Decision Drivers

* M2: nuevo idioma sin tocar código.
* Interfaz rica en web y móvil, con primer render móvil < 1,4 s (P3).
* Baja complejidad operativa.

## Considered Options

* Literales en el código
* Archivos JSON estáticos por idioma
* Servicio externo de traducciones

## Decision Outcome

Chosen option: "Archivos JSON estáticos por idioma", because los textos viven en `es.json`, `en.json` y similares, consumidos por web y móvil, y un mercado nuevo se agrega editando solo esos archivos. Los formatos de fecha, número y moneda se resuelven con las APIs de localización del entorno, con el idioma como parámetro, y los textos generados en el servidor (notificaciones de RF-07) usan los mismos recursos.

### Consequences

* Good, because agregar un idioma no modifica la lógica central.
* Good, because web y móvil comparten las mismas claves de texto.
* Bad, because en la app móvil los archivos empaquetados exigen publicar una versión nueva; hay que decidir si se descargan desde el backend o una CDN.
* Bad, because cargar todos los idiomas pesa en el primer render (P3); se carga solo el idioma activo, con idioma de respaldo.
* Bad, because la conversión de monedas con tipos de cambio queda fuera de esta decisión.

### Confirmation

Agregar un idioma de prueba con ≤ 5 días-persona y sin cambiar líneas fuera de los recursos de idioma; verificar el primer render móvil con el idioma cargado.

## Pros and Cons of the Options

### Literales en el código

* Good, because es lo más simple al inicio.
* Bad, because cada mercado nuevo exige cambiar código.

### Archivos JSON estáticos por idioma

* Good, because desacopla los textos del código con muy baja complejidad.
* Bad, because cualquier cambio de texto requiere publicar los recursos, y en móvil puede requerir una versión de la app.

### Servicio externo de traducciones

* Good, because permite cambiar textos sin publicar.
* Bad, because suma una dependencia externa y complejidad operativa.

## More Information

Se relaciona con ADR-03 (operación multirregión) y con RF-07.
```
