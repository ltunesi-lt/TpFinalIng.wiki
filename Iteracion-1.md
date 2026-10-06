# ITERACIÓN 1: Arquitectura Global y Descomposición del Sistema

## 1. Objetivos de la Iteración
* Definir la **arquitectura global** del sistema "Trotamundos".
* **Descomponer el sistema en elementos** (módulos / servicios) delimitados de acuerdo a las responsabilidades del negocio.
* Establecer las tácticas arquitectónicas para dar soporte a los drivers de calidad prioritarios.

---

## 2. Architectural Drivers (Iteración 1)

| Atributo | Escenario (Driver) | Prioridad | Business Goal (BG) |
| :--- | :--- | :---: | :--- |
| **Disponibilidad** | **A1 · Caída de una región**<br>Caída total de una zona/región en el proveedor cloud. Se redirige el tráfico a una región sana manteniendo la persistencia. | **(H, H)** | **BG3 (Acceso global permanente):** Máximo de 5 minutos por mes de tiempo de inactividad no planificado ($\approx 99{,}988\%$). |
| **Escalabilidad** | **S1 · Pico por disrupción masiva**<br>Ráfaga simultánea de consultas y actualizaciones durante tormentas o cancelaciones masivas. | **(H, H)** | **BG4 (Resiliencia en momentos críticos):** La plataforma soporta picos dramáticos de tráfico ante eventos disruptivos masivos sin perder actualizaciones ni degradar SLAs. |
| **Modificabilidad** | **I1 / M1 · Nuevo proveedor con API estándar**<br>Integrar nuevos proveedores (aerolíneas, hoteles, rentadoras, trenes, buses) mediante contratos comunes. | **(H, M)** | **BG6 (Evolución y ecosistema):** Crecer sumando proveedores e integraciones de forma fluida y desacoplada. |

---

## 3. Evaluando Estilos Arquitectónicos

### Opción A: Monolito / N-Tier Tradicional (Cliente-Servidor)
* **Ventajas:** Simple de desarrollar y desplegar; menor complejidad de red, trazabilidad directa en llamadas síncronas.
* **Contras:** Monolítico para escalar. Un pico de procesamiento en el escaneo/re-procesamiento de correos consume recursos de CPU/I-O e impacta directamente el tiempo de respuesta del panel de viajes. Hace casi imposible garantizar las latencias requeridas ($\le 800\text{ ms}$ en Web / $\text{FCP} < 1{,}4\text{ s}$ en Mobile) bajo alta carga.

### Opción B: Microservicios Orientados a Eventos (EDA) con N-Tier en el Borde
* **Ventajas:** Desacoplamiento total entre la ingesta pesada y asíncrona de correos/proveedores y la capa de lecturas del panel. Permite escalar de manera independiente y automática únicamente los *workers* de procesamiento durante disrupciones climáticas sin afectar la consulta del itinerario.
* **Contras:** Mayor complejidad operacional, necesidad de monitoreo distribuido (tracing) y gestión de consistencia eventual entre escrituras y lecturas.

---

## 4. Decisión de Arquitectura Global

> **Decisión:** Se adopta una **Arquitectura Orientada a Eventos (EDA - Event-Driven Architecture) con N-Tier en el Borde**, combinando una capa de presentación Cliente-Servidor (Web SPA y Mobile App contra un API Gateway) con un backend asíncrono basado en un bus de eventos (*Event Streams*) y el patrón **CQRS** (*Command Query Responsibility Segregation*).

### Justificación
1. **Aislamiento de Cargas (S1 / P4):** CQRS separa las operaciones de lectura (optimizadas y cacheadas para el panel de usuario) de las tuberías de escritura (ingesta masiva de mails y webhooks de proveedores).
2. **Auto-escalado Selectivo (S1):** Ante picos por tormentas, los *event streams* absorben la ráfaga de eventos como amortiguador (*buffer*), permitiendo que los *workers* de ingesta escalen horizontalmente sin degradar la API de lectura.
3. **Mantenibilidad y Modificabilidad (I1 / M1):** La capa de integración a través de adaptadores (*Anti-Corruption Layer*) permite sumar nuevos conectores de transporte sin modificar el dominio central del sistema.

---

## 5. Descomposición del Sistema en Elementos