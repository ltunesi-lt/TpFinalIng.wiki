# Escenarios de Atributos de Calidad

---

## Rendimiento y Escalabilidad

### P1 · Propagación de un cambio externo
* **Fuente:** Sistema externo de una aerolínea (API o webhook).
* **Estímulo:** Publica un cambio de estado de vuelo (demora, cambio de puerta, cancelación).
* **Artefacto:** Sistema completo (flujo extremo a extremo, del conector del proveedor a la pantalla del usuario).
* **Ambiente:** Operación normal.
* **Respuesta:** El sistema recibe o detecta el cambio, lo normaliza, actualiza la reserva y la muestra al usuario.
* **Medida:** $\le 5\text{ min}$ desde que la fuente genera el cambio.

### P2 · Carga del panel en web
* **Fuente:** Viajero con la web abierta.
* **Estímulo:** Abre el panel con todos sus viajes.
* **Artefacto:** Itinerary Query Service (API de lectura del panel).
* **Ambiente:** Operación normal, carga semanal típica.
* **Respuesta:** Devuelve viajes y reservas agrupados por viaje.
* **Medida:** $\le 800\text{ ms}$.

### P3 · Primer render móvil
* **Fuente:** Viajero en su teléfono.
* **Estímulo:** Abre la app.
* **Artefacto:** App móvil (arranque y primer render del panel).
* **Ambiente:** Uso rutinario.
* **Respuesta:** Muestra el viaje activo desde caché local mientras refresca en segundo plano.
* **Medida:** First Contentful Paint $< 1{,}4\text{ s}$.

### P4 · Analítica pesada sin interferencia
* **Fuente:** Equipo de datos.
* **Estímulo:** Lanza consultas pesadas (tendencias, destinos, cancelaciones sobre todo el histórico).
* **Artefacto:** Plataforma analítica (almacén de datos separado del transaccional).
* **Ambiente:** Pico de tráfico operativo.
* **Respuesta:** Ejecuta en recursos aislados, sin quitar capacidad a la ruta transaccional.
* **Medida:** Degradación del p95 operativo $\le 5\%$; consulta típica $\le 15\text{ min}$.

### P5 · Reserva detectada por correo
* **Fuente:** Proveedor de correo de una cuenta vinculada.
* **Estímulo:** Llega una confirmación de viaje de un remitente en whitelist.
* **Artefacto:** Servicio de Procesamiento de Correo.
* **Ambiente:** Operación normal.
* **Respuesta:** La detecta en su ciclo