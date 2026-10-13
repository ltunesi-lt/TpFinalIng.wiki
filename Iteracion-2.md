ITERACION 2:
# Trotamundos · Iteración 2 (ADD)
---

## 1. Objetivos y alcance de la iteración

La Iteración 2 refina la capa de Aplicación y la capa de Infraestructura e Integración, enfocándose en asegurar que el procesamiento de cambios externos y el escaneo de correo electrónico cumplan con los umbrales de latencia establecidos, manteniendo la resiliencia del sistema y la seguridad de las credenciales de acceso.

### 1.1 Entradas heredadas de la Iteración 1
- **Estilo global:** Arquitectura en capas con dependencias estrictas hacia abajo (`Presentación → Aplicación → Dominio → Infraestructura e Integración`).
- El dominio define el contrato `ProviderPort`, implementado como un adaptador en la capa de Infraestructura.
- Despliegue orientado a alta disponibilidad y tolerancia a fallos.

### 1.2 Objetivos de la iteración
1. Diseñar el pipeline de ingesta y propagación para actualizaciones de proveedores ($P1 \le 5\text{ min}$).
2. Implementar la detección y procesamiento automático de reservas a través de correo electrónico ($P5 \le 15\text{ min}$).
3. Garantizar la resiliencia del sistema ante fallas o lentitud de proveedores externos ($A2$).
4. Proteger de manera segura las credenciales y el acceso a los buzones de correo ($SEC1$).

### 1.3 Drivers de la iteración

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida |
| :--- | :--- | :--- | :--- |
| **P1** | Propagación de un cambio externo | (H, H) | $\le 5\text{ min}$ desde que la fuente lo genera |
| **P5** | Reserva detectada por correo | (H, H) | Visible $\le 15\text{ min}$ |
| **A2** | Proveedor externo caído o lento | (H, M) | 100% de las lecturas del panel siguen servidas |
| **SEC1** | Seguridad y cifrado de credenciales de correo | (H, H) | 0 credenciales en texto plano; aislamiento de acceso |

---

## 2. Decisión A: Pipeline de ingesta y procesamiento mediante tabla de tareas (`P1, P5`)

### 2.1 Problema de diseño
Se requiere gestionar la llegada de eventos desde dos fuentes con características distintas: webhooks o consultas a APIs de proveedores ($P1$) y sondeo periódico de buzones de correo ($P5$). El sistema debe procesar estas entradas de manera asíncrona para evitar bloqueos operativos y asegurar la normalización al modelo canónico sin pérdida de datos.

### 2.2 Alternativas consideradas

| Alternativa | Descripción | Cumple P1 y P5 | Tolerancia a fallas | Complejidad operativa |
| :--- | :--- | :--- | :--- | :--- |
| **A1. Ingesta síncrona directa** | Cada fuente invoca el caso de uso y persiste de inmediato en la base de datos. | Media | Baja (bloquea ante fallas externas) | Baja |
| **A2. Broker de mensajes externo (Kafka / RabbitMQ)** | Uso de una cola de mensajes distribuida y brokers dedicados. | Alta | Alta | Alta |
| **A3. Workers locales con cola basada en base de datos (Task Table)** | Tabla relacional auxiliar que almacena estados de tareas (`PENDING`, `PROCESSING`, `DONE`, `FAILED`) procesadas por hilos en segundo plano. | Alta | Alta | Baja a Media |

### 2.3 Decisión: A3, Workers locales con cola en base de datos
Se selecciona la alternativa A3 por las siguientes razones:
- **Simplicidad y Coherencia:** Utiliza el mismo motor de base de datos relacional existente, evitando la sobrecarga de operar infraestructura de mensajería distribuida compleja.
- **Desacoplamiento:** Permite separar la recepción del evento ( webhook o sondeo) de su procesamiento pesado (normalización y persistencia), absorbiendo variaciones de carga.
- **Control de Estado:** Facilita la implementación de políticas de reintento (*backoff*) y gestión de errores directamente mediante transacciones de base de datos.

---

## 3. Decisión B: Resiliencia ante proveedores caídos o lentos ($A2$)

### 3.1 Problema de diseño
Los sistemas de terceros (aerolíneas, hoteles, proveedores de correo) son propensos a interrupciones o latencias elevadas. El panel de usuario debe garantizar la disponibilidad permanente de la información sin verse afectado por caídas externas.

### 3.2 Alternativas consideradas

| Alternativa | Descripción | Efecto ante proveedor lento | Complejidad |
| :--- | :--- | :--- | :--- |
| **B1. Timeout y reintentos simples** | Cortes de conexión por tiempo límite con reintentos inmediatos. | Alto consumo de recursos compartidos y bloqueos en cascada. | Baja |
| **B2. Circuit Breaker en memoria con degradación controlada** | Patrón de diseño local que evalúa fallos consecutivos, interrumpiendo temporalmente el tráfico al proveedor y sirviendo el último dato conocido o estado degradado. | Aislamiento total; la lectura se sirve desde la base de datos local. | Media |

### 3.3 Decisión: B2, Circuit Breaker en memoria
Se adopta B2 integrado en la capa de infraestructura. 
- **Aislamiento:** Evita que fallas de un proveedor externo saturen los hilos de ejecución de la aplicación.
- **Continuidad de Servicio:** Garantiza que las consultas de los usuarios sigan operativas utilizando la última versión sincronizada de los datos, marcando la antigüedad de la información cuando corresponda.

---

## 4. Decisión C: Protección de credenciales y acceso a buzones ($SEC1$)

### 4.1 Problema de diseño
El escaneo de buzones de correo implica el manejo de credenciales o tokens de acceso de usuarios que deben protegerse rigurosamente frente a vulnerabilidades o accesos no autorizados.

### 4.2 Alternativas consideradas

| Alternativa | Descripción | Nivel de Seguridad | Complejidad de Implementación |
| :--- | :--- | :--- | :--- |
| **C1. Almacenamiento en texto plano** | Guardar credenciales directas en la base de datos. | Nulo | Baja |
| **C2. Cifrado simétrico de aplicación (AES-256)** | Cifrado de credenciales utilizando una clave maestra segura administrada mediante variables de entorno aisladas. | Alto (protege ante exposición directa de base de datos) | Baja a Media |
| **C3. Servicio de Vault dedicado con KMS** | Infraestructura externa independiente para gestión de secretos y cifrado por sobre. | Muy Alto | Alta |

### 4.3 Decisión: C2, Cifrado simétrico de aplicación (AES-256)
Se selecciona C2 para asegurar que los datos sensibles almacenados permanezcan cifrados en reposo, cumpliendo con los estándares de privacidad requeridos sin añadir complejidad de infraestructura externa innecesaria para el alcance del sistema.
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
