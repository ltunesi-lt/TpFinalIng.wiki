# Trotamundos · Iteración 3 (ADD)

---

## 1. Objetivos y alcance de la iteración

La *Iteración 3* se enfoca en resolver los requerimientos de *rendimiento de lectura* en web y dispositivos móviles, garantizar un *control de acceso seguro y revocable* para los itinerarios compartidos, y establecer la lógica de *usabilidad en movimiento y soporte con agencias preferidas*.

### 1.1 Entradas heredadas de la Iteración 2

* *Estilo global:* Arquitectura en capas con dependencias estrictas (Presentación → Aplicación → Dominio → Infraestructura e Integración).
* *Pipeline de ingesta:* Procesamiento asíncrono mediante la tabla de tareas (Task Table en PostgreSQL).
* *Resiliencia y seguridad:* Circuit Breakers en memoria para proveedores externos y cifrado AES-256 para credenciales de correo.

### 1.2 Objetivos de la iteración

1. Asegurar que la carga del panel web cumpla con $P2 \le 800\text{ ms}$ y el primer render móvil con $P3 < 1.4\text{ s}$ utilizando optimizaciones a nivel de base de datos relacional.
2. Garantizar que el $100\%$ de los accesos a itinerarios compartidos no autorizados sean bloqueados, logrando una revocación efectiva en $SEC2 \le 1\text{ min}$.
3. Facilitar la usabilidad del viajero al llegar a destino destacando la reserva más cercana mediante GPS en cliente ($U1$).
4. Proveer un canal estandarizado para enviar el contexto completo del viaje a la agencia preferida ante disrupciones ($U2$).

### 1.3 Drivers de la iteración

| Driver | Escenario | Prioridad (Negocio, Arquitectura) | Medida de Respuesta |
| :--- | :--- | :--- | :--- |
| *P2* | Carga del panel en web[cite: 3] | (H, H) | $\le 800\text{ ms}$ en operación normal. |
| *P3* | Primer render móvil (First Contentful Paint)[cite: 3] | (H, H) | $< 1.4\text{ s}$ usando datos locales mientras actualiza en segundo plano. |
| *SEC2* | Acceso a un itinerario compartido[cite: 3] | (H, H) | $100\%$ de accesos no autorizados bloqueados; revocación $\le 1\text{ min}$. |
| *U1* | Reserva correcta al llegar a destino (GPS)[cite: 3] | (M, M) | Destaca la reserva más cercana en $\le 2$ interacciones y $\le 5\text{ s}$. |
| *U2* | Ayuda con la agencia preferida ante un problema[cite: 3] | (M, M) | Contacto establecido $\le 2\text{ min}$ y $\le 3$ interacciones con contexto completo. |

---

## 2. Decisión A: Optimización de Lecturas mediante Resumen JSON en Base de Datos (P2, P3)

### 2.1 Problema de diseño

Armar el objeto completo del viaje agrupando múltiples tablas relacionales (vuelos, hoteles, autos, trenes) mediante joins dinámicos en cada petición genera latencia y pone en riesgo el cumplimiento de $P2 \le 800\text{ ms}$ y $P3 < 1.4\text{ s}$. Incorporar un motor de caché distribuido externo (como Redis) incrementa innecesariamente la complejidad operativa del prototipo.

### 2.2 Alternativas consideradas

| Alternativa | Descripción | Cumple P2 / P3 | Complejidad Operativa |
| :--- | :--- | :--- | :--- |
| *A1. Joins relacionales en tiempo real* | Ejecutar consultas SQL complejas uniendo tablas en cada solicitud de lectura. | No (degrada ante volumen o picos de tráfico). | Muy Baja |
| *A2. Caché distribuida externa (Redis)* | Almacenar vistas serializadas en un servidor de caché en memoria separado. | Sí | Alta (requiere gestionar otra infraestructura en Docker). |
| *A3. Columna JSON resumen en PostgreSQL + Caché local en aplicación* | Guardar una estructura JSON precalculada del itinerario en una columna dedicada de la tabla relacional, complementada con caché en memoria local del proceso backend. | Sí | *Baja* |

### 2.3 Decisión: A3, Columna JSON Resumen en PostgreSQL

Se selecciona la opción *A3* para mantener la simplicidad del prototipo:

* *Modelo de Datos:* La tabla principal de Trips incorpora una columna de tipo JSONB llamada itinerary_summary.
* *Actualización Atómica:* Cada vez que los workers procesan una reserva o el usuario realiza un cambio manual, se recalcula y actualiza dicho JSON en la misma transacción de base de datos.
* *Lectura Directa:* La API de consulta del panel ejecuta un simple SELECT itinerary_summary FROM trips WHERE id = ?, eliminando joins costosos y respondiendo de forma instantánea. Opcionalmente, se utiliza una librería ligera de caché en memoria dentro del proceso del servidor backend para evitar consultas repetidas a la base de datos en intervalos cortos.

---

## 3. Decisión B: Control de Acceso y Revocación mediante Tabla Relacional (SEC2)

### 3.1 Problema de diseño

El sistema debe permitir compartir itinerarios mediante enlaces seguros, asegurando que cualquier acceso no autorizado sea denegado y que la revocación del permiso tenga efecto inmediato ($\le 1\text{ min}$) sin recurrir a mecanismos complejos de listas negras en memoria externa.

### 3.2 Alternativas consideradas

| Alternativa | Descripción | Nivel de Seguridad | Cumplimiento Revocación ($\le 1\text{ min}$) | Complejidad de Implementación |
| :--- | :--- | :--- | :--- | :--- |
| *B1. Tokens JWT firmados sin estado* | El token codifica los permisos y expira por tiempo. | Media | No (el token sigue siendo válido hasta su expiración natural). | Baja |
| *B2. Tabla relacional de enlaces compartidos con flag de estado (shared_links)* | Tabla auxiliar en PostgreSQL que almacena identificadores únicos (token), el viaje asociado, fecha de expiración y un indicador booleano de estado (is_active). | Muy Alta | *Sí (Instantánea mediante un UPDATE)* | *Baja* |

### 3.3 Decisión: B2, Tabla Relacional shared_links

Se adopta *B2*:

* Cuando un usuario decide compartir un viaje, la aplicación genera un UUID único y crea un registro en la tabla shared_links con is_active = true.
* En cada solicitud de acceso a un enlace compartido, la API valida rápidamente el estado consultando: SELECT * FROM shared_links WHERE token = ? AND is_active = true AND expires_at > NOW().
* *Revocación Inmediata:* Si el propietario decide revocar el acceso, la aplicación ejecuta un sencillo UPDATE shared_links SET is_active = false WHERE token = ?, invalidando el enlace al instante en la misma base de datos relacional.

---

## 4. Decisión C: Usabilidad en Destino y Conexión con Agencia (U1, U2)

### 4.1 Problema de diseño

* *U1:* El viajero necesita identificar rápidamente la reserva más cercana a su ubicación actual al llegar a un aeropuerto u hotel.
* *U2:* Ante inconvenientes graves, se requiere transferir el contexto completo del viaje a la agencia preferida de forma rápida y confiable.

### 4.2 Decisión e Implementación

* *Para U1 (Geolocalización en Cliente):* La lógica de proximidad se ejecuta *100% en el dispositivo móvil*. La aplicación toma las coordenadas GPS del teléfono, cruza los datos con la lista de reservas descargadas localmente y posiciona automáticamente la reserva activa más próxima al inicio de la interfaz en menos de 2 interacciones, sin saturar al backend con peticiones de ubicación.
* *Para U2 (Adaptador de Agencia Preferida):* La capa de Aplicación implementa un puerto de salida (AgencyServicePort) que empaqueta los datos canónicos del viaje y los transmite mediante un cliente HTTP estándar al proveedor o agencia preferida, retornando el número de ticket generado para el usuario.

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

