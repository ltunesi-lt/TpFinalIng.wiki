# Trotamundos · Iteración 2 (ADD)

## Paso 1 · Confirmar información de requerimientos

La iteración parte de cuatro drivers y de las entradas heredadas de la Iteración 1.

| RF | Requerimiento | Relación con la Iteración 2 |
| --- | --- | --- |
| RF-01 | Integración con terceros (detalles, actualizaciones, cancelaciones) | Núcleo: P1 y A2 |
| RF-02 | Procesamiento de correo para crear reservas | Núcleo: P5 y SEC1 |
| RF-03 | Consulta del panel de viajes | Condiciona A2 (lecturas servidas aunque caiga un proveedor) |
| RF-07 | Notificación de cambios | Se complementa con el pipeline de ingesta (ver observación 2) |
| RF-08 | Filtros y whitelists de correo | Asignado a esta iteración por la Iteración 1, no tratado (ver observación 1) |

Entradas heredadas: estilo en capas con dependencias estrictas, `ProviderPort` implementado como adaptador en infraestructura, y despliegue orientado a alta disponibilidad y tolerancia a fallos.

## Paso 2 · Elemento del sistema a descomponer

Se refinan dos elementos de la Iteración 1: la capa de **Aplicación** y la capa de **Infraestructura e Integración**. Las capas de Presentación y Dominio no cambian.

Objetivos de la iteración:

- Diseñar el pipeline de ingesta y propagación de actualizaciones de proveedores (P1 ≤ 5 min).
- Detectar y procesar automáticamente reservas por correo (P5 ≤ 15 min).
- Garantizar la resiliencia ante fallas o lentitud de proveedores externos (A2).
- Proteger las credenciales y el acceso a los buzones de correo (SEC1).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida |
| --- | --- | --- | --- |
| P1 | Propagación de un cambio externo | (H, H) | ≤ 5 min desde que la fuente lo genera |
| P5 | Reserva detectada por correo | (H, H) | Visible ≤ 15 min |
| A2 | Proveedor externo caído o lento | (H, M) | 100 % de las lecturas del panel siguen servidas |
| SEC1 | Seguridad y cifrado de credenciales de correo | (H, H) | 0 credenciales en texto plano; aislamiento de acceso |

## Paso 4 · Conceptos de diseño

Se tomaron tres decisiones, una por problema de diseño: tabla de tareas con workers locales (P1, P5), circuit breaker en memoria (A2) y cifrado simétrico de aplicación (SEC1).

### Decisión A · Pipeline de ingesta (P1, P5)

**Problema:** hay que recibir eventos de dos fuentes distintas, webhooks o consultas a APIs de proveedores (P1) y sondeo periódico de buzones (P5), procesarlos de forma asíncrona y normalizarlos al modelo canónico sin perder datos.

| Alternativa | Descripción | Cumple P1 y P5 | Tolerancia a fallas | Complejidad operativa |
| --- | --- | --- | --- | --- |
| Alt-A1. Ingesta síncrona directa | Cada fuente invoca el caso de uso y persiste de inmediato | Media | Baja (bloquea ante fallas externas) | Baja |
| Alt-A2. Broker externo (Kafka / RabbitMQ) | Cola distribuida con brokers dedicados | Alta | Alta | Alta |
| Alt-A3. Workers locales con cola en base de datos | Tabla de tareas con estados PENDING, PROCESSING, DONE y FAILED, procesada por hilos en segundo plano | Alta | Alta | Baja a Media |

**Decisión: Alt-A3.** Razones: usa el motor relacional existente, separa la recepción del evento de su procesamiento pesado y permite reintentos con backoff y manejo de errores mediante transacciones.

### Decisión B · Resiliencia ante proveedores (A2)

**Problema:** los terceros (aerolíneas, hoteles, proveedores de correo) pueden caerse o responder lento, y el panel debe seguir disponible.

| Alternativa | Descripción | Efecto ante proveedor lento | Complejidad |
| --- | --- | --- | --- |
| Alt-B1. Timeout y reintentos simples | Corte por tiempo límite con reintentos inmediatos | Alto consumo de recursos compartidos y bloqueos en cascada | Baja |
| Alt-B2. Circuit breaker en memoria con degradación controlada | Evalúa fallos consecutivos, corta temporalmente el tráfico al proveedor y sirve el último dato conocido | Aislamiento total; la lectura se sirve desde la base local | Media |

**Decisión: Alt-B2**, integrado en la capa de infraestructura. Aísla las fallas externas de los hilos de la aplicación y mantiene las consultas con la última versión sincronizada, marcando su antigüedad cuando corresponda.

### Decisión C · Protección de credenciales (SEC1)

**Problema:** el escaneo de buzones maneja credenciales o tokens de usuarios que hay que proteger frente a vulnerabilidades y accesos no autorizados.

| Alternativa | Descripción | Nivel de seguridad | Complejidad |
| --- | --- | --- | --- |
| Alt-C1. Texto plano | Credenciales directas en la base | Nulo | Baja |
| Alt-C2. Cifrado simétrico de aplicación (AES-256) | Clave maestra administrada con variables de entorno aisladas | Alto (protege ante exposición directa de la base) | Baja a Media |
| Alt-C3. Vault dedicado con KMS | Infraestructura externa para secretos y cifrado por sobre | Muy alto | Alta |

**Decisión: Alt-C2.** Los datos sensibles quedan cifrados en reposo sin sumar infraestructura externa innecesaria para el alcance del sistema.

## Paso 5 · Elementos instanciados y responsabilidades

Los nombres de los elementos son una propuesta mía a partir del texto de la iteración.

| Capa | Elemento | Responsabilidad | Decisión |
| --- | --- | --- | --- |
| Infraestructura e Integración | Receptor de webhooks y consultas a APIs de proveedores | Recibir eventos externos y registrarlos como tarea PENDING | A |
| Infraestructura e Integración | Sondeo periódico de buzones | Escanear buzones y registrar tareas para crear reservas | A |
| Infraestructura e Integración | Tabla de tareas | Guardar el estado de cada tarea: PENDING, PROCESSING, DONE, FAILED | A |
| Aplicación | Workers locales (hilos en segundo plano) | Tomar tareas, normalizar al modelo canónico, persistir y aplicar reintentos con backoff | A |
| Infraestructura e Integración | Circuit breaker por adaptador de proveedor | Cortar el tráfico tras fallos consecutivos y devolver el último dato conocido | B |
| Infraestructura e Integración | Cifrado de credenciales (AES-256) | Cifrar y descifrar credenciales de correo con la clave maestra del entorno | C |

## Paso 6 · Interfaces entre elementos

Las interfaces también son una propuesta mía, a partir de los estados y roles que describe el texto.

| Interfaz | Entre | Descripción |
| --- | --- | --- |
| `ProviderPort` (heredada) | Dominio ← Infraestructura | Contrato común; el circuit breaker envuelve las llamadas del adaptador sin cambiar el contrato |
| Tabla de tareas | Receptores y sondeo → Workers | Los receptores insertan tareas PENDING; los workers las reclaman (PROCESSING) y las cierran en DONE o FAILED |
| Lectura degradada | Circuit breaker → Aplicación | Con el circuito abierto, se devuelve el último dato conocido con su antigüedad |
| Cifrado de credenciales | Sondeo de buzones → Persistencia | El sondeo descifra la credencial al usarla; en la base solo hay texto cifrado |

## Paso 7 · Verificación y refinamiento

| Driver | Cómo lo cubre el diseño | Criterio de verificación |
| --- | --- | --- |
| P1 | Recepción desacoplada del procesamiento por tabla de tareas | Un cambio externo se refleja en ≤ 5 min |
| P5 | El sondeo de buzones crea tareas procesadas en segundo plano | Una reserva por correo es visible en ≤ 15 min |
| A2 | Circuit breaker y lectura desde la base local | Con un proveedor caído, el 100 % de las lecturas del panel se sirve |
| SEC1 | Cifrado AES-256 de credenciales con clave en variables de entorno | 0 credenciales en texto plano en la base |

Pendientes de la iteración:

- Resolver RF-08 y RF-07 (observaciones 1 y 2).
- Definir qué pasa con la tabla de tareas y el circuit breaker en multirregión, y la rotación de la clave maestra (observación 5).
- RF-03 se optimiza en la Iteración 3 (columna JSON resumen).

## ADRs de la Iteración 2

La numeración continúa la de la Iteración 1 (ADR-01 a ADR-05).

### ADR-06 · Pipeline de ingesta con tabla de tareas y workers locales

- **Estado:** Aceptada. Concreta la "cola de ingesta" del ADR-04.
- **Contexto:** P1 (≤ 5 min) y P5 (≤ 15 min) exigen procesar de forma asíncrona eventos de webhooks, APIs y buzones, sin perder datos.
- **Decisión:** tabla relacional de tareas con estados PENDING, PROCESSING, DONE y FAILED, procesada por workers locales en hilos de segundo plano.
- **Alternativas descartadas:** ingesta síncrona directa (se bloquea ante fallas externas) y broker externo como Kafka o RabbitMQ (alta complejidad operativa).
- **Consecuencias:** reutiliza el motor de base de datos existente, absorbe variaciones de carga y permite reintentos con backoff. Riesgo (observación mía): las tareas comparten motor con las lecturas del panel y, en multirregión, hay que evitar que dos workers tomen la misma tarea.

### ADR-07 · Circuit breaker en memoria con degradación controlada

- **Estado:** Aceptada. Se apoya en el `ProviderPort` del ADR-02.
- **Contexto:** A2 exige que el 100 % de las lecturas del panel se sigan sirviendo si un proveedor cae o responde lento.
- **Decisión:** circuit breaker en memoria dentro de la capa de infraestructura; ante fallos consecutivos corta el tráfico al proveedor y sirve el último dato conocido, marcando su antigüedad.
- **Alternativas descartadas:** timeout con reintentos simples (consumo de recursos compartidos y bloqueos en cascada).
- **Consecuencias:** las fallas externas no saturan los hilos de la aplicación y las consultas siguen operativas. Riesgo (observación mía): el estado del breaker es por instancia y no se comparte.

### ADR-08 · Cifrado simétrico de aplicación (AES-256) para credenciales de correo

- **Estado:** Aceptada.
- **Contexto:** SEC1 exige 0 credenciales en texto plano y aislamiento de acceso para el escaneo de buzones.
- **Decisión:** cifrar las credenciales con AES-256 desde la aplicación; la clave maestra se administra mediante variables de entorno aisladas.
- **Alternativas descartadas:** texto plano (seguridad nula) y Vault con KMS (alta complejidad para el alcance del sistema).
- **Consecuencias:** los datos quedan cifrados en reposo y se protege ante la exposición directa de la base, sin infraestructura externa. Riesgo (observación mía): la clave debe estar disponible en cada región y no hay rotación definida.
### Proteccion de credenciales:
<img width="1600" height="1152" alt="proteccion" src="https://github.com/user-attachments/assets/06f53211-095a-4251-929c-cd3657157300" />

### Circuit breaker:
<img width="1600" height="1105" alt="circuitBreaker" src="https://github.com/user-attachments/assets/29bef750-4809-4346-9b9b-eeacecd98c59" />

### Estados posibles de una tarea:
<img width="1600" height="776" alt="estadosPosibles" src="https://github.com/user-attachments/assets/304ce018-5fc1-4371-bb32-fb55e0cbd5eb" />

### Pipeline de tareas:
<img width="1600" height="1105" alt="pipeline tabla de tareas" src="https://github.com/user-attachments/assets/be07180d-e31c-46d4-85a9-8a0de9ba053c" />

### Capas refinadas:
<img width="1600" height="1152" alt="capasRefinadas" src="https://github.com/user-attachments/assets/2e0137fd-2306-485a-960c-9ee97def418a" />
