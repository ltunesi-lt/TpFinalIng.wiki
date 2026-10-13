# Trotamundos · Iteración 4 (ADD) - Versión Simplificada

## 1. Objetivos y Alcance de la Iteración

La Iteración 4 se enfoca en resolver los requerimientos analíticos sin impactar la base de datos transaccional, asegurar despliegues limpios y controlados, validar contratos en integración continua, y preparar la plataforma para la internacionalización mediante un enfoque sencillo y de baja complejidad operativa.

### 1.1 Entradas heredadas de la Iteración 3

* **Estilo global y persistencia:** Arquitectura en capas con dependencias estrictas, base de datos PostgreSQL utilizando columnas JSON resumen (`itinerary_summary`) y tablas relacionales para control de accesos (`shared_links`).
* **Ingesta asíncrona y resiliencia:** Procesamiento mediante `Task Table`, *Circuit Breakers* en memoria y cifrado de credenciales con AES-256.

### 1.2 Objetivos de la iteración

1. Ejecutar consultas analíticas pesadas sobre datos históricos sin degradar el rendimiento operativo del sistema ($p95$ de degradación $\le 5\%$, consultas $\le 15$ min).
2. Implementar un mecanismo de despliegue seguro con capacidad de *rollback* rápido y cero interrupciones imprevistas.
3. Automatizar la verificación de contratos de integración para detectar incompatibilidades en $\le 10$ min mediante integración continua.
4. Soportar internacionalización (i18n) externalizando textos, formatos y monedas a archivos de configuración estáticos.

### 1.3 Drivers de la iteración

* **P4 — Analítica pesada sin interferencia**
* **Prioridad (Negocio, Arquitectura):** (M, H)
* **Medida de Respuesta:** Degradación del $p95$ operativo $\le 5\%$; consulta típica $\le 15$ min.


* **D1 — Despliegue sin tiempo de inactividad**
* **Prioridad (Negocio, Arquitectura):** (H, M)
* **Medida de Respuesta:** Despliegue seguro con *rollback* $\le 5$ min y mínima fricción operativa.


* **T1 — Cambio de contrato verificado en CI**
* **Prioridad (Negocio, Arquitectura):** (M, M)
* **Medida de Respuesta:** Detección de errores en adaptadores $\le 10$ min en el *pipeline*.


* **M2 — Lanzamiento en mercado nuevo (i18n)**
* **Prioridad (Negocio, Arquitectura):** (M, M)
* **Medida de Respuesta:** $\le 5$ días-persona; $0$ líneas de código cambiadas fuera de los recursos de idioma.



---

## 2. Decisiones Arquitectónicas (Enfoque Simplificado)

### 2.1 Decisión A: Réplica de Lectura Dedicada para Analítica (P4)

* **Problema de diseño:** Las consultas masivas del equipo de datos sobre tendencias y cancelaciones compiten por los recursos de la base de datos principal, poniendo en riesgo la latencia transaccional.
* **Alternativa simple elegida:** En lugar de implementar flujos complejos de streaming en tiempo real (como Kafka o Debezium), se configura una **Réplica de Lectura Asíncrona nativa de PostgreSQL**. Las herramientas de análisis y reportes del equipo de datos se conectan exclusivamente a esta réplica, logrando un aislamiento total de la carga sin añadir infraestructura externa.

### 2.2 Decisión B: Pipeline Ligero de CI/CD y Validación de Contratos (T1, D1)

* **Problema de diseño:** Garantizar que los cambios en los adaptadores o esquemas de proveedores externos no rompan el sistema y asegurar despliegues estables.
* **Alternativa simple elegida:** Se utiliza un flujo estándar en **GitHub Actions** que ejecuta validaciones de esquemas y pruebas de contrato basadas en especificaciones **OpenAPI** en cada *pull request* (detectando fallas en $\le 10$ min). Para el despliegue (D1), se utilizan contenedores con *health checks* automáticos que permiten un *rollback* inmediato si una versión presenta fallos.

### 2.3 Decisión C: Módulo de Localización Estático - i18n (M2)

* **Problema de diseño:** Soportar múltiples idiomas, monedas y formatos regionales sin modificar la lógica central del software.
* **Alternativa simple elegida:** Se externalizan todos los literales de la interfaz a **archivos JSON estáticos** (por ejemplo, `es.json`, `en.json`) consumidos tanto por la web como por la aplicación móvil. Esto permite añadir nuevos mercados editando únicamente archivos de configuración, cumpliendo con modificar cero líneas de código en el núcleo.

---

## 3. Vistas Arquitectónicas y Diagramas

### 3.1 Vista de Componentes — Arquitectura Analítica y CI/CD (Iteración 4)

```text
+-------------------------------------------------------------------------+
|                        PIPELINE DE CI/CD (GitHub Actions)               |
|                                                                         |
|   [ Repositorio Git ] ---> [ Validación de Contratos OpenAPI (T1) ]     |
|                                    |                                    |
|                                    v                                    |
|                          [ Despliegue Contenedores ]                    |
+------------------------------------+------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                        CAPA TRANSACCIONAL & ANALÍTICA                   |
|                                                                         |
|   [ Aplicación Backend ] --------(Escrituras / Lecturas)------------+   |
|            |                                                        |   |
|            v                                                        v   |
|   [ PostgreSQL Primary ] ---(Réplica Asíncrona)---> [ PostgreSQL Replica ]
|   (Ruta Operativa Normal)                            (Equipos de Datos / P4)
+-------------------------------------------------------------------------+

```

### 3.2 Diagrama de Secuencia — Consulta Analítica Aislada (P4)

```text
Equipo de Datos          Réplica PostgreSQL          Base Principal (Primary)
       |                          |                             |
       |-- 1. Consulta Pesada --->|                             |
       |   (Tendencias/Históricos)|                             |
       |                          |-- 2. Ejecuta query local ---|
       |                          |    sin bloquear escritura   |
       |<-- 3. Retorna dataset ---|                             |
       |    (≤ 15 min, sin impactar la operación principal)     |

```

---

## Resumen de Cobertura de Drivers al Finalizar el Ciclo ADD

1. **Iteración 1:** Arquitectura global en capas, alta disponibilidad multi-AZ y puertos/adaptadores.
2. **Iteración 2:** Ingesta asíncrona mediante tabla de tareas (`Task Table`), *Circuit Breakers* y cifrado AES-256.
3. **Iteración 3:** Optimización de lectura mediante columnas JSON en PostgreSQL, tablas de enlaces compartidos (`shared_links`), lógica GPS en cliente y adaptadores de agencia.
4. **Iteración 4:** Réplica de lectura para analítica (P4), pipeline de CI/CD con pruebas de contrato (T1, D1) y archivos estáticos de internacionalización i18n (M2).