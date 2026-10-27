# Trotamundos · Iteración 3 (ADD)


## Paso 1 · Confirmar información de requerimientos

La iteración parte de cinco drivers (P2, P3, SEC2, U1, U2) y de las entradas heredadas de las Iteraciones 1 y 2. La Iteración 1 le asignó RF-03 (resumen JSON), RF-06 (agencia, U2) y RF-09 (SEC2).

| RF | Requerimiento | Driver | Tratamiento en la Iteración 3 |
| --- | --- | --- | --- |
| RF-03 | Consulta del panel de viajes | P2, P3 | Núcleo: columna JSONB resumen y caché local |
| RF-09 | Compartir itinerarios | SEC2 | Núcleo: tabla `shared_links` con flag de estado |
| RF-06 | Resolución de problemas con la agencia preferida | U2 | Núcleo: puerto de salida hacia la agencia (refina ADR-05) |
| RF-01 / RF-02 | Integración con terceros y procesamiento de correo | P2, P3 (indirecto) | Los workers recalculan el resumen en la misma transacción |
| RF-04 | Gestión manual de reservas | P2, P3 (indirecto) | Un cambio manual también recalcula el resumen |
| — | U1: reserva más cercana por GPS | U1 | Sin RF asignado en la Iteración 1; se trata como extensión de RF-03 (observación 9) |

Entradas heredadas:

- Estilo en capas con dependencias estrictas (Presentación → Aplicación → Dominio ← Infraestructura e Integración), con `ProviderPort` en el dominio (ADR-01, ADR-02).
- Pipeline de ingesta con tabla de tareas y workers locales (ADR-06).
- Circuit breaker en memoria y cifrado AES-256 de credenciales (ADR-07, ADR-08).
- Multi-AZ y multirregión, y absorción de picos con caché distribuida, CDN y réplicas de lectura (ADR-03, ADR-04).

Restricciones que menciona el texto: PostgreSQL como motor relacional, despliegue en Docker y alcance de prototipo (observación 10).

## Paso 2 · Elementos del sistema a refinar

Se refinan elementos de las cuatro capas, sin cambiar el estilo global.

| Capa | Elemento a refinar | Motivo |
| --- | --- | --- |
| Presentación | Cliente móvil y web | U1 (GPS en cliente) y P3 (primer render con datos locales) |
| Aplicación | Casos de uso de consulta del panel, compartir/revocar y soporte con agencia; workers | P2, P3, SEC2, U2 |
| Dominio | Enlace compartido y puerto de la agencia (ajuste mío) | SEC2, U2 |
| Infraestructura e Integración | Persistencia (PostgreSQL), caché local, adaptador de la agencia | P2, P3, SEC2, U2 |

Objetivos de la iteración:

- Cumplir P2 ≤ 800 ms en el panel web y P3 < 1,4 s en el primer render móvil.
- Bloquear el 100 % de los accesos no autorizados a itinerarios compartidos, con revocación efectiva en ≤ 1 min (SEC2).
- Destacar la reserva más cercana por GPS al llegar a destino (U1).
- Enviar el contexto completo del viaje a la agencia preferida ante disrupciones (U2).

## Paso 3 · Architectural drivers

| Driver | Escenario | Prioridad (negocio, arquitectura) | Medida de respuesta |
| --- | --- | --- | --- |
| P2 | Carga del panel en web | (H, M) | ≤ 800 ms en operación normal |
| P3 | Primer render móvil (First Contentful Paint) | (H, M) | < 1,4 s usando datos locales mientras actualiza en segundo plano |
| SEC2 | Acceso a un itinerario compartido | (H, M) | 100 % de accesos no autorizados bloqueados; revocación ≤ 1 min |
| U1 | Reserva correcta al llegar a destino (GPS) | (M, M) | Reserva más cercana destacada en ≤ 2 interacciones y ≤ 5 s |
| U2 | Ayuda con la agencia preferida ante un problema | (M, M) | Contacto establecido ≤ 2 min y ≤ 3 interacciones con contexto completo |

## Paso 4 · Conceptos de diseño

Se tomaron cuatro decisiones: columna JSON resumen con caché local (P2, P3), tabla relacional de enlaces compartidos (SEC2), proximidad por GPS en el cliente (U1) y puerto de salida hacia la agencia (U2). Se descartaron el cálculo con joins en tiempo real, la caché distribuida externa y los tokens JWT sin estado.

### Decisión A · Optimización de lecturas (P2, P3)

**Problema:** armar el viaje completo uniendo varias tablas (vuelos, hoteles, autos, trenes) con joins en cada petición genera latencia y pone en riesgo P2 y P3. Una caché distribuida externa suma complejidad operativa.

| Alternativa | Descripción | Cumple P2 / P3 | Complejidad operativa |
| --- | --- | --- | --- |
| A1. Joins relacionales en tiempo real | Consultas SQL que unen tablas en cada lectura | No (degrada con volumen o picos) | Muy baja |
| A2. Caché distribuida externa (Redis) | Vistas serializadas en un servidor de caché separado | Sí | Alta (otra infraestructura que operar) |
| A3. Columna JSONB resumen en PostgreSQL + caché local en el proceso | JSON del itinerario precalculado en la tabla de viajes, más caché en memoria del backend | Sí | Baja |

**Decisión: A3.** Detalle:

- **Modelo de datos:** la tabla `trips` incorpora la columna JSONB `itinerary_summary`.
- **Escritura:** cada vez que un worker procesa una reserva o el usuario hace un cambio manual, el JSON se recalcula y se actualiza en la misma transacción.
- **Lectura:** la API del panel ejecuta `SELECT itinerary_summary FROM trips WHERE id = ?`, sin joins. Opcionalmente, una caché ligera en memoria del backend evita consultas repetidas en intervalos cortos.

### Decisión B · Control de acceso y revocación (SEC2)

**Problema:** compartir itinerarios con enlaces seguros, denegar todo acceso no autorizado y revocar en ≤ 1 min sin listas negras en memoria externa.

| Alternativa | Descripción | Nivel de seguridad | Revocación ≤ 1 min | Complejidad |
| --- | --- | --- | --- | --- |
| B1. Tokens JWT firmados sin estado | El token codifica permisos y expira por tiempo | Media | No (sigue válido hasta expirar) | Baja |
| B2. Tabla relacional `shared_links` con flag de estado | Tabla en PostgreSQL con token, viaje, fecha de expiración e `is_active` | Muy alta | Sí (inmediata con un `UPDATE`) | Baja |

**Decisión: B2.** Detalle:

- **Alta:** al compartir, la aplicación genera un UUID único y crea el registro con `is_active = true`.
- **Acceso:** cada solicitud valida con `SELECT * FROM shared_links WHERE token = ? AND is_active = true AND expires_at > NOW()`.
- **Revocación:** `UPDATE shared_links SET is_active = false WHERE token = ?`, efectiva al instante.

### Decisión C · Usabilidad en destino y conexión con la agencia (U1, U2)

**C1 · U1, proximidad por GPS.** Problema: identificar rápido la reserva más cercana al llegar a un aeropuerto u hotel.

| Alternativa | Descripción | Efecto |
| --- | --- | --- |
| C1-a. Cálculo en el servidor | El dispositivo envía su ubicación al backend en cada consulta | Carga adicional de peticiones de ubicación sobre el backend |
| C1-b. Cálculo en el cliente | La app cruza el GPS del teléfono con las reservas descargadas localmente | Sin carga sobre el backend; depende de datos locales |

**Decisión: C1-b.** La lógica corre 100 % en el dispositivo y posiciona la reserva activa más próxima al inicio de la interfaz en ≤ 2 interacciones.

**C2 · U2, agencia preferida.** Problema: transferir el contexto completo del viaje a la agencia preferida de forma rápida y confiable.

| Alternativa | Descripción | Efecto |
| --- | --- | --- |
| C2-a. Módulo específico fuera del contrato común | Integración a medida para la agencia | Ya descartada en ADR-05 |
| C2-b. Puerto de salida con adaptador HTTP | Puerto que empaqueta los datos canónicos y un cliente HTTP estándar que los envía | Reutiliza el mecanismo de integración; devuelve el número de ticket |

**Decisión: C2-b.** El texto original ubica el puerto `AgencyServicePort` y el cliente HTTP en la capa de Aplicación. **(ajuste mío)** Se define el puerto en Dominio y lo implementa el adaptador de la agencia en Infraestructura, como el resto de los proveedores (ver observación 2).

## Paso 5 · Elementos instanciados y responsabilidades

| Capa | Elemento | Responsabilidad | Decisión |
| --- | --- | --- | --- |
| Presentación | Panel web y móvil | Mostrar el viaje a partir del resumen JSON; en móvil, render inicial con datos locales | A |
| Presentación | Módulo de proximidad GPS (cliente móvil) | Tomar coordenadas del teléfono, cruzarlas con las reservas locales y destacar la más cercana | C1 |
| Aplicación | Caso de uso de consulta del panel | Leer `itinerary_summary` y usar la caché local | A |
| Aplicación | Workers (heredados) y caso de uso de gestión manual | Recalcular `itinerary_summary` en la misma transacción que la reserva | A |
| Aplicación | Caso de uso de compartir, acceder y revocar | Generar el UUID, validar el acceso y revocar | B |
| Aplicación | Caso de uso de ayuda con la agencia | Armar el contexto del viaje y devolver el ticket al usuario | C2 |
| Dominio | Enlace compartido (token, viaje, expiración, estado) | Reglas de vigencia y estado del enlace (ajuste mío) | B |
| Dominio | `AgencyServicePort` | Contrato de salida hacia la agencia sobre el modelo canónico (ajuste mío) | C2 |
| Infraestructura e Integración | PostgreSQL: columna `trips.itinerary_summary` (JSONB) y tabla `shared_links` | Persistir el resumen y los enlaces compartidos | A, B |
| Infraestructura e Integración | Caché local en memoria del proceso | Evitar lecturas repetidas del resumen en intervalos cortos | A |
| Infraestructura e Integración | Adaptador HTTP de la agencia, con circuit breaker | Implementar `AgencyServicePort` y transmitir el contexto al proveedor | C2 |

## Paso 6 · Interfaces entre elementos

| Interfaz | Entre | Descripción |
| --- | --- | --- |
| Lectura del resumen | Aplicación → Infraestructura | `SELECT itinerary_summary FROM trips WHERE id = ?`, con caché local opcional |
| Actualización atómica | Workers y gestión manual → Persistencia | Reserva y `itinerary_summary` se escriben en la misma transacción |
| Validación de acceso | Aplicación → Infraestructura | Consulta a `shared_links` por token, activo y vigente; siempre contra la base (observación 4) |
| Revocación | Aplicación → Infraestructura | `UPDATE shared_links SET is_active = false WHERE token = ?` |
| Reservas locales | API → Cliente móvil | Descarga de reservas para render inicial y proximidad GPS; contrato por definir (observación 6) |
| `AgencyServicePort` | Dominio ← Infraestructura | Recibe los datos canónicos del viaje y devuelve el número de ticket |
| `ProviderPort` (heredada) | Dominio ← Infraestructura | El adaptador de la agencia sigue siendo un proveedor más (ADR-05) y queda bajo el circuit breaker del ADR-07 |

## Paso 7 · Verificación y refinamiento

| Driver | Cómo lo cubre el diseño | Criterio de verificación |
| --- | --- | --- |
| P2 | Resumen JSONB precalculado, lectura sin joins, caché local | Carga del panel ≤ 800 ms en operación normal |
| P3 | Render inicial con datos locales y actualización en segundo plano | Primer render móvil < 1,4 s |
| SEC2 | `shared_links` con `is_active` y expiración, validada en cada acceso | Acceso con token inexistente, expirado o revocado denegado en el 100 % de los casos; tras revocar, el enlace deja de funcionar en ≤ 1 min |
| U1 | Proximidad calculada en el dispositivo | Reserva más cercana destacada en ≤ 2 interacciones y ≤ 5 s |
| U2 | Puerto de agencia con contexto canónico completo | Contacto establecido en ≤ 2 min y ≤ 3 interacciones, con número de ticket |

Trade-offs aceptados:

- El resumen JSON es un dato derivado: duplica información y encarece la escritura a cambio de lecturas simples.
- La caché local es por instancia: puede mostrar datos levemente desactualizados hasta que expire.
- Cada acceso a un enlace compartido consulta la base, a cambio de revocación inmediata.

Pendientes de la iteración:

- Definir el almacenamiento local y la sincronización del cliente móvil para P3 (observación 6).
- Definir el comportamiento de U2 cuando la agencia no responde (observación 7).
- Resolver la concurrencia al actualizar el resumen (observación 5).
- Retomar los pendientes heredados: RF-08, RF-07, tabla de tareas y circuit breaker en multirregión, rotación de la clave maestra (observación 8).
- Iteración 4: RF-10 (réplica de lectura, P4).

## ADRs de la Iteración 3

La numeración continúa la de las Iteraciones 1 y 2 (ADR-01 a ADR-08).

### ADR-09 · Columna JSONB resumen con caché local en el proceso

- **Estado:** Aceptada. Reemplaza parcialmente el ADR-04: deja de usarse la caché distribuida; siguen vigentes CDN, réplicas de lectura, rate limiting y load shedding.
- **Contexto:** P2 ≤ 800 ms y P3 < 1,4 s no se sostienen si el viaje se arma con joins en cada lectura; una caché distribuida externa suma infraestructura que operar.
- **Decisión:** columna JSONB `itinerary_summary` en la tabla `trips`, recalculada en la misma transacción cuando un worker procesa una reserva o el usuario hace un cambio manual. La API lee con un `SELECT` directo y, opcionalmente, una caché en memoria del proceso evita consultas repetidas.
- **Alternativas descartadas:** joins relacionales en tiempo real (degradan con volumen o picos) y caché distribuida externa tipo Redis (alta complejidad operativa).
- **Consecuencias:** lecturas simples y rápidas, sin joins y sin infraestructura nueva; el resumen es un dato derivado que encarece la escritura. Riesgos: la caché por instancia puede devolver datos viejos y es estado en memoria en capas que el ADR-03 define sin estado; la lectura del resumen sigue yendo a la base ante un pico S1; los workers y los cambios manuales pueden competir por la misma fila.

### ADR-10 · Tabla relacional `shared_links` para acceso y revocación

- **Estado:** Aceptada.
- **Contexto:** RF-09 exige enlaces seguros, bloqueo del 100 % de accesos no autorizados y revocación en ≤ 1 min (SEC2), sin listas negras en memoria externa.
- **Decisión:** tabla `shared_links` en PostgreSQL con token UUID, viaje asociado, `expires_at` e `is_active`. Cada acceso se valida con `WHERE token = ? AND is_active = true AND expires_at > NOW()`; revocar es un `UPDATE` de `is_active`.
- **Alternativas descartadas:** tokens JWT firmados sin estado (el token sigue válido hasta expirar, lo que no cumple la revocación en ≤ 1 min).
- **Consecuencias:** revocación inmediata y seguridad muy alta con baja complejidad; cada acceso compartido consulta la base. Riesgo: la validación no debe pasar por la caché local del ADR-09, o debe tener un TTL muy inferior a 1 min.

### ADR-11 · Proximidad por GPS calculada en el cliente

- **Estado:** Aceptada.
- **Contexto:** U1 pide destacar la reserva más cercana al llegar a destino en ≤ 2 interacciones y ≤ 5 s.
- **Decisión:** la app toma las coordenadas del teléfono, las cruza con las reservas descargadas localmente y posiciona la reserva activa más próxima al inicio de la interfaz; todo el cálculo corre en el dispositivo.
- **Alternativas descartadas:** calcular en el servidor enviando la ubicación en cada consulta, que sobrecarga el backend con peticiones de ubicación.
- **Consecuencias:** sin carga extra sobre el backend y respuesta rápida. Depende de que el dispositivo tenga las reservas descargadas y actualizadas, cuyo contrato de sincronización no está definido.

### ADR-12 · Puerto de salida hacia la agencia preferida

- **Estado:** Aceptada. Refina el ADR-05, que modela la agencia como un proveedor más.
- **Contexto:** U2 exige establecer contacto con la agencia preferida en ≤ 2 min y ≤ 3 interacciones, con el contexto completo del viaje.
- **Decisión:** puerto de salida `AgencyServicePort` que empaqueta los datos canónicos del viaje, los transmite mediante un cliente HTTP estándar a la agencia y devuelve el número de ticket al usuario. El puerto se define en Dominio y lo implementa el adaptador de la agencia en Infraestructura, bajo el circuit breaker del ADR-07, en vez de implementarlo en la capa de Aplicación.
- **Alternativas descartadas:** módulo específico para la agencia fuera del contrato común (ya descartado en ADR-05) e implementar el cliente HTTP en Aplicación (rompe la regla de dependencias del ADR-01).
- **Consecuencias:** se reutiliza el mecanismo de integración y el modelo canónico, y el contexto viaja completo en una sola llamada. Riesgo: falta definir qué ocurre si la agencia no responde.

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

