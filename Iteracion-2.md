<html><head></head><body><h1>Trotamundos · Iteración 2 (ADD)</h1>
<p>27/10/2026</p>
<p>La Iteración 2 refina la capa de Aplicación y la de Infraestructura e Integración para cumplir los umbrales de latencia de ingesta (P1, P5), la resiliencia ante proveedores externos (A2) y la seguridad de credenciales de correo (SEC1).</p>
<h2>Consistencia con la Iteración 1</h2>
<p>Las tres decisiones (A3, B2, C2) son compatibles con lo decidido en la Iteración 1. Hay cinco puntos para corregir o aclarar, indicados abajo.</p>
<h3>Lo que condice</h3>

Tema | Iteración 1 | Iteración 2 | Veredicto
-- | -- | -- | --
Estilo | Capas con dependencias estrictas (ADR-01) | Lo hereda como entrada | Condice
Contrato con proveedores | ProviderPort en el dominio, un adaptador por proveedor (ADR-02) | Lo hereda; el circuit breaker se integra en la capa de infraestructura | Condice
Cola de ingesta | "Cola para absorber la ingesta" (ADR-04); RF-02 anticipa "Task Table" en la Iteración 2 | A3 concreta la cola como tabla de tareas en la base relacional | Condice
Alcance por capa | RF-01 y RF-02 viven en Aplicación e Infraestructura | Refina esas dos capas | Condice
Disponibilidad de lectura | A1: el panel sigue sirviendo ante fallas | A2: 100 % de las lecturas servidas desde datos locales | Condice


<p>Pendientes de la iteración:</p>
<ul>
<li>Resolver RF-08 y RF-07 (observaciones 1 y 2).</li>
<li>Definir qué pasa con la tabla de tareas y el circuit breaker en multirregión, y la rotación de la clave maestra (observación 5).</li>
<li>RF-03 se optimiza en la Iteración 3 (columna JSON resumen).</li>
</ul>
<h2>ADRs de la Iteración 2</h2>
<p>La numeración continúa la de la Iteración 1 (ADR-01 a ADR-05).</p>
<h3>ADR-06 · Pipeline de ingesta con tabla de tareas y workers locales</h3>
<ul>
<li><strong>Estado:</strong> Aceptada. Concreta la "cola de ingesta" del ADR-04.</li>
<li><strong>Contexto:</strong> P1 (≤ 5 min) y P5 (≤ 15 min) exigen procesar de forma asíncrona eventos de webhooks, APIs y buzones, sin perder datos.</li>
<li><strong>Decisión:</strong> tabla relacional de tareas con estados PENDING, PROCESSING, DONE y FAILED, procesada por workers locales en hilos de segundo plano.</li>
<li><strong>Alternativas descartadas:</strong> ingesta síncrona directa (se bloquea ante fallas externas) y broker externo como Kafka o RabbitMQ (alta complejidad operativa).</li>
<li><strong>Consecuencias:</strong> reutiliza el motor de base de datos existente, absorbe variaciones de carga y permite reintentos con backoff. Riesgo (observación mía): las tareas comparten motor con las lecturas del panel y, en multirregión, hay que evitar que dos workers tomen la misma tarea.</li>
</ul>
<h3>ADR-07 · Circuit breaker en memoria con degradación controlada</h3>
<ul>
<li><strong>Estado:</strong> Aceptada. Se apoya en el <code>ProviderPort</code> del ADR-02.</li>
<li><strong>Contexto:</strong> A2 exige que el 100 % de las lecturas del panel se sigan sirviendo si un proveedor cae o responde lento.</li>
<li><strong>Decisión:</strong> circuit breaker en memoria dentro de la capa de infraestructura; ante fallos consecutivos corta el tráfico al proveedor y sirve el último dato conocido, marcando su antigüedad.</li>
<li><strong>Alternativas descartadas:</strong> timeout con reintentos simples (consumo de recursos compartidos y bloqueos en cascada).</li>
<li><strong>Consecuencias:</strong> las fallas externas no saturan los hilos de la aplicación y las consultas siguen operativas. Riesgo (observación mía): el estado del breaker es por instancia y no se comparte.</li>
</ul>
<h3>ADR-08 · Cifrado simétrico de aplicación (AES-256) para credenciales de correo</h3>
<ul>
<li><strong>Estado:</strong> Aceptada.</li>
<li><strong>Contexto:</strong> SEC1 exige 0 credenciales en texto plano y aislamiento de acceso para el escaneo de buzones.</li>
<li><strong>Decisión:</strong> cifrar las credenciales con AES-256 desde la aplicación; la clave maestra se administra mediante variables de entorno aisladas.</li>
<li><strong>Alternativas descartadas:</strong> texto plano (seguridad nula) y Vault con KMS (alta complejidad para el alcance del sistema).</li>
<li><strong>Consecuencias:</strong> los datos quedan cifrados en reposo y se protege ante la exposición directa de la base, sin infraestructura externa. Riesgo (observación mía): la clave debe estar disponible en cada región y no hay rotación definida.</li>
</ul></body></html>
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
