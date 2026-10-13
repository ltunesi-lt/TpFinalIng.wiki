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
* **Respuesta:** La detecta en su ciclo de sondeo, extrae la reserva y la agrega al itinerario.
* **Medida:** Reserva visible $\le 15\text{ min}$.

---

### S1 · Pico por disrupción masiva
* **Fuente:** Millones de viajeros y proveedores durante una tormenta o cierre de espacio aéreo.
* **Estímulo:** Ráfaga simultánea de consultas y de cancelaciones o reprogramaciones.
* **Artefacto:** Sistema completo.
* **Ambiente:** Sobrecarga (pico). Base dada: 15 M de cuentas, 2 M de usuarios activos por semana.
* **Respuesta:** Escala horizontalmente, absorbe la ráfaga con colas, prioriza viajes próximos y suspende cargas no críticas (analítica, recomendaciones).
* **Medida:** $0$ actualizaciones perdidas y se sostienen los $800\text{ ms}$ y los $5\text{ min}$.

---

## Disponibilidad

### A1 · Caída de una región
* **Fuente:** Infraestructura (falla de una zona o región del proveedor cloud).
* **Estímulo:** Omisión total de una región.
* **Artefacto:** Sistema completo (despliegue multirregión).
* **Ambiente:** Operación normal.
* **Respuesta:** Detecta la falla, redirige el tráfico a una región sana y conserva los datos ya confirmados.
* **Medida:** $\le 5\text{ min/mes}$ de inactividad no planificada ($\approx 99{,}988\%$).  
  > **Hallazgo:** Un solo failover lento consume casi todo el presupuesto mensual.

### A2 · Proveedor externo caído o lento
* **Fuente:** Sistema externo (API de aerolínea, hotel o proveedor de correo).
* **Estímulo:** Deja de responder o responde tarde.
* **Artefacto:** Conector de proveedor (adaptador de integración de cada proveedor).
* **Ambiente:** Operación normal.
* **Respuesta:** Corta con circuit breaker, reintenta con backoff, muestra el último dato conocido marcado como "desactualizado" y reconcilia al recuperarse.
* **Medida:** $100\%$ de las lecturas del panel siguen servidas.

---

## Seguridad

### SEC1 · Robo de credenciales de correo
* **Fuente:** Atacante externo, con token robado o sin credenciales.
* **Estímulo:** Intenta leer las credenciales de correo almacenadas o acceder al buzón de otro usuario.
* **Artefacto:** Token Vault (almacén de credenciales de correo).
* **Ambiente:** Online.
* **Respuesta:** Autentica y autoriza cada acceso, mantiene los tokens cifrados con permisos mínimos de solo lectura, bloquea, registra en auditoría y permite revocar.
* **Medida:** $0$ tokens o correos expuestos. Detección $\le 5\text{ min}$, revocación $\le 15\text{ min}$.

### SEC2 · Acceso a un itinerario compartido
* **Fuente:** Persona no designada, con enlace o sin invitación.
* **Estímulo:** Intenta ver un itinerario compartido.
* **Artefacto:** Servicio de Compartición de Itinerarios (control de acceso).
* **Ambiente:** Online, operación normal.
* **Respuesta:** Verifica que sea una persona designada, deniega y registra el intento; la revocación del permiso rige de inmediato.
* **Medida:** $100\%$ de accesos no designados bloqueados. Revocación efectiva $\le 1\text{ min}$.

---
## Integrabilidad

### I1 · Nuevo proveedor con API estándar
* **Fuente:** Desarrollador o integrador.
* **Estímulo:** Debe integrar un proveedor nuevo (por ejemplo, otra rentadora de autos) que expone una API estándar.
* **Artefacto:** Capa de integración de proveedores (contrato común de conectores).
* **Ambiente:** Tiempo de desarrollo e integración.
* **Respuesta:** Implementa un conector bajo el contrato existente, los contract tests pasan y no se modifica ningún componente ya integrado.
* **Medida:** $0$ defectos en producción en las primeras 2 semanas.

---

## Modificabilidad

### M1 · Nuevo medio de transporte
* **Fuente:** Product Owner.
* **Estímulo:** Pide soportar trenes o autobuses.
* **Artefacto:** Booking Service (modelo de dominio de reservas).
* **Ambiente:** Tiempo de desarrollo.
* **Respuesta:** Agrega el tipo de reserva extendiendo el modelo sin tocar vuelo, hotel ni auto; lo prueba y lo despliega.
* **Medida:** $\le 15\text{ días-persona}$; $0$ cambios en los tipos existentes; $0$ regresiones en sus pruebas.

### M2 · Lanzamiento en un mercado nuevo
* **Fuente:** Product Owner.
* **Estímulo:** Lanzar en un mercado nuevo (idioma, moneda, formato de fecha, zona horaria).
* **Artefacto:** Módulo de localización (i18n) compartido por web y móvil.
* **Ambiente:** Tiempo de despliegue (configuración).
* **Respuesta:** Agrega la configuración regional sin cambiar código y sin downtime.
* **Medida:** $\le 5\text{ días-persona}$; $0$ líneas de código cambiadas fuera de los recursos de idioma.

---

## Testeabilidad

### T1 · Cambio de contrato verificado en CI
* **Fuente:** Pipeline de integración continua.
* **Estímulo:** Un desarrollador modifica un contrato de API o un conector.
* **Artefacto:** Contratos de la capa de integración y sus conectores.
* **Ambiente:** Integración continua.
* **Respuesta:** Ejecuta contract tests contra simuladores de proveedores y bloquea el merge si hay incompatibilidad o falta el ADR del cambio.
* **Medida:** Detección $\le 10\text{ min}$; $100\%$ de las operaciones del contrato cubiertas; $0$ cambios de contrato sin ADR.

---

## Desplegabilidad

### D1 · Despliegue sin downtime
* **Fuente:** Pipeline de CI/CD.
* **Estímulo:** Se despliega una nueva versión de un servicio.
* **Artefacto:** Un servicio individual (por ejemplo, Itinerary Query Service).
* **Ambiente:** Producción global.
* **Respuesta:** Despliegue progresivo (canary), smoke tests y rollback automático si fallan.
* **Medida:** $0\text{ s}$ de downtime; rollback $\le 5\text{ min}$; $\ge 95\%$ de despliegues sin intervención manual.

---

## Usabilidad

### U1 · Reserva correcta al llegar a destino
* **Fuente:** Viajero en movimiento.
* **Estímulo:** Llega a un aeropuerto u hotel y necesita su reserva.
* **Artefacto:** App móvil (vista del viaje activo).
* **Ambiente:** Uso rutinario en movimiento.
* **Respuesta:** Usa el GPS para destacar la reserva más cercana en tiempo y lugar, con mapa.
* **Medida:** Reserva a $\le 2$ interacciones y $\le 5\text{ s}$; $\ge 90\%$ de éxito sin ayuda.

### U2 · Ayuda con la agencia ante un problema
* **Fuente:** Viajero con un vuelo cancelado.
* **Estímulo:** Pide ayuda desde el panel.
* **Artefacto:** Módulo de integración con la agencia preferida.
* **Ambiente:** Uso bajo estrés (disrupción).
* **Respuesta:** Envía a la agencia el contexto completo del viaje y confirma la recepción al usuario.
* **Medida:** Contacto establecido $\le 2\text{ min}$; $\le 3$ interacciones.