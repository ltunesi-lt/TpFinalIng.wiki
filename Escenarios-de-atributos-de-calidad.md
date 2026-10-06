**Performance y escalabilidad**
P1 · Propagación de un cambio externo
Fuente: sistema externo de una aerolínea (API o webhook).
Estímulo: publica un cambio de estado de vuelo (demora, cambio de puerta, cancelación).
Artefacto: sistema completo (flujo extremo a extremo, del conector del proveedor a la pantalla del usuario).
Ambiente: operación normal.
Respuesta: el sistema recibe o detecta el cambio, lo normaliza, actualiza la reserva y la muestra al usuario.
Medida: ≤ 5 min desde que la fuente genera el cambio (dado) 
P2 · Carga del panel en web
Fuente: viajero con la web abierta.
Estímulo: abre el panel con todos sus viajes.
Artefacto: Itinerary Query Service (API de lectura del panel).
Ambiente: operación normal, carga semanal típica.
Respuesta: devuelve viajes y reservas agrupados por viaje.
Medida: 800 ms (dado)
P3 · Primer render móvil
Fuente: viajero en su teléfono.
Estímulo: abre la app.
Artefacto: App móvil (arranque y primer render del panel).
Ambiente: uso rutinario
Respuesta: muestra el viaje activo desde caché local mientras refresca en segundo plano.
Medida: First Contentful Paint < 1,4 s (dado)
P4 · Analítica pesada sin interferencia
Fuente: equipo de datos.
Estímulo: lanza consultas pesadas (tendencias, destinos, cancelaciones sobre todo el histórico).
Artefacto: Plataforma analítica (almacén de datos separado del transaccional).
Ambiente: pico de tráfico operativo.
Respuesta: ejecuta en recursos aislados, sin quitar capacidad a la ruta transaccional.
Medida: degradación del p95 operativo ≤ 5 %; consulta típica ≤ 15 min.
P5 · Reserva detectada por correo
Fuente: proveedor de correo de una cuenta vinculada.
Estímulo: llega una confirmación de viaje de un remitente en whitelist.
Artefacto: Servicio de Procesamiento de Correo.
Ambiente: operación normal.
Respuesta: la detecta en su ciclo de sondeo, extrae la reserva y la agrega al itinerario.
Medida:: reserva visible ≤ 15 min 
S1 · Pico por disrupción masiva
Fuente: millones de viajeros y proveedores durante una tormenta o cierre de espacio aéreo.
Estímulo: ráfaga simultánea de consultas y de cancelaciones o reprogramaciones.
Artefacto: sistema completo.
Ambiente: sobrecarga (pico).
Respuesta: escala horizontalmente, absorbe la ráfaga con colas, prioriza viajes próximos y suspende cargas no críticas (analítica, recomendaciones).
Medida: 0 actualizaciones perdidas y se sostienen los 800 ms y los 5 min. Base dada: 15 M cuentas, 2 M activos por semana.
**Disponibilidad**
A1 · Caída de una región
Fuente: infraestructura (falla de una zona o región del proveedor cloud).
Estímulo: omisión total de una región.
Artefacto: sistema completo (despliegue multirregión).
Ambiente: operación normal.
Respuesta: detecta la falla, redirige el tráfico a una región sana y conserva los datos ya confirmados.
Medida: ≤ 5 min/mes de inactividad no planificada (dado, ≈ 99,988 %) Hallazgo: un solo failover lento consume casi todo el presupuesto mensual.
A2 · Proveedor externo caído o lento
Fuente: sistema externo (API de aerolínea, hotel o proveedor de correo).
Estímulo: deja de responder o responde tarde.
Artefacto: Conector de proveedor (adaptador de integración de cada proveedor).
Ambiente: operación normal.
Respuesta: corta con circuit breaker, reintenta con backoff, muestra el último dato conocido marcado como "desactualizado" y reconcilia al recuperarse.
Medida: 100 % de las lecturas del panel siguen servidas.
**Seguridad**
SEC1 · Robo de credenciales de correo
Fuente: atacante externo, con token robado o sin credenciales.
Estímulo: intenta leer las credenciales de correo almacenadas o acceder al buzón de otro usuario.
Artefacto: Token Vault (almacén de credenciales de correo).
Ambiente: online.
Respuesta: autentica y autoriza cada acceso, mantiene los tokens cifrados con permisos mínimos de solo lectura, bloquea, registra en auditoría y permite revocar.
Medida: 0 tokens o correos expuestos. Detección ≤ 5 min, revocación ≤ 15 min.
SEC2 · Acceso a un itinerario compartido
Fuente: persona no designada, con enlace o sin invitación.
Estímulo: intenta ver un itinerario compartido.
Artefacto: Servicio de Compartición de itinerarios (control de acceso).
Ambiente: online, operación normal.
Respuesta: verifica que sea una persona designada, deniega y registra el intento; la revocación del permiso rige de inmediato.
Medida: 100 % de accesos no designados bloqueados. Revocación efectiva ≤ 1 min].
**Integrabilidad**
I1 · Nuevo proveedor con API estándar
Fuente: desarrollador o integrador.
Estímulo: debe integrar un proveedor nuevo (por ejemplo, otra rentadora de autos) que expone una API estándar.
Artefacto: Capa de integración de proveedores (contrato común de conectores).
Ambiente: tiempo de desarrollo e integración.
Respuesta: implementa un conector bajo el contrato existente, los contract tests pasan y no se modifica ningún componente ya integrado.
Medida: 0 defectos en producción en las primeras 2 semanas].
**Modificabilidad**
M1 · Nuevo medio de transporte
Fuente: product owner.
Estímulo: pide soportar trenes o autobuses.
Artefacto: Booking Service (modelo de dominio de reservas).
Ambiente: tiempo de desarrollo.
Respuesta: agrega el tipo de reserva extendiendo el modelo sin tocar vuelo, hotel ni auto; lo prueba y lo despliega.
Medida: ≤ 15 días-persona; 0 cambios en los tipos existentes; 0 regresiones en sus pruebas.
M2 · Lanzamiento en un mercado nuevo
Fuente: product owner.
Estímulo: lanzar en un mercado nuevo (idioma, moneda, formato de fecha, zona horaria).
Artefacto: Módulo de localización (i18n) compartido por web y móvil.
Ambiente: tiempo de despliegue (configuración).
Respuesta: agrega la configuración regional sin cambiar código y sin downtime.
Medida: ≤ 5 días-persona; 0 líneas de código cambiadas fuera de los recursos de idioma
**Testeabilidad**
T1 · Cambio de contrato verificado en CI
Fuente: pipeline de integración continua.
Estímulo: un desarrollador modifica un contrato de API o un conector.
Artefacto: Contratos de la capa de integración y sus conectores.
Ambiente: integración continua.
Respuesta: ejecuta contract tests contra simuladores de proveedores y bloquea el merge si hay incompatibilidad o falta el ADR del cambio.
Medida: detección ≤ 10 min; 100 % de las operaciones del contrato cubiertas; 0 cambios de contrato sin ADR
**Desplegabilidad**
D1 · Despliegue sin downtime
Fuente: pipeline de CI/CD.
Estímulo: se despliega una nueva versión de un servicio.
Artefacto: un servicio individual (por ejemplo, Itinerary Query Service).
Ambiente: producción global.
Respuesta: despliegue progresivo (canary), smoke tests y rollback automático si fallan.
Medida: 0 s de downtime rollback ≤ 5 min; ≥ 95 % de despliegues sin intervención manual.
**Usabilidad**
U1 · Reserva correcta al llegar a destino
Fuente: viajero en movimiento.
Estímulo: llega a un aeropuerto u hotel y necesita su reserva.
Artefacto: App móvil (vista del viaje activo).
Ambiente: uso rutinario en movimiento.
Respuesta: usa el GPS para destacar la reserva más cercana en tiempo y lugar, con mapa.
Medida reserva a ≤ 2 interacciones y ≤ 5 s; ≥ 90 % de éxito sin ayuda.
U2 · Ayuda con la agencia ante un problema
Fuente: viajero con un vuelo cancelado.
Estímulo: pide ayuda desde el panel.
Artefacto: Módulo de integración con la agencia preferida.
Ambiente: uso bajo estrés (disrupción).
Respuesta: envía a la agencia el contexto completo del viaje y confirma la recepción al usuario.
Medida: contacto establecido ≤ 2 min; ≤ 3 interacciones.
