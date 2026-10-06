# User Stories: Sistema "Trotamundos"

---

## Épica 1: Ingesta de reservas por correo

### US-01: Conectar mi cuenta de correo
**Como** viajero,  
**quiero** vincular mi casilla de correo (Gmail, Outlook, etc.) mediante autorización delegada,  
**para que** Trotamundos encuentre mis reservas sin que yo las cargue.

* **Dado** que elijo mi proveedor, **cuando** autorizo el acceso, **entonces** el sistema usa OAuth 2.0 con permisos de solo lectura y nunca almacena mi contraseña.
* **Dado** que ya vinculé mi correo, **cuando** quiero revocar el acceso, **entonces** puedo desvincularlo desde mi perfil y el sistema deja de sondear de inmediato.
* **Dado** que se revoca el acceso, **entonces** los tokens se eliminan y se muestra la confirmación.

---

### US-02: Detección automática de reservas
**Como** viajero,  
**quiero** que el sistema escanee mis correos en busca de confirmaciones de vuelos, hoteles, autos, trenes y buses,  
**para** ver mis reservas en el panel sin esfuerzo.

* **Dado** un correo de confirmación nuevo, **cuando** el sistema lo procesa, **entonces** extrae proveedor, fechas, ubicaciones y código de reserva y crea el ítem.
* **Dado** un correo no relacionado con viajes, **cuando** se escanea, **entonces** se descarta y no se persiste su contenido.
* **Dado** un correo ambiguo o de formato desconocido, **entonces** se marca "pendiente de revisión" en lugar de crear un ítem erróneo.
* **Dado** un correo ya procesado, **cuando** llega un duplicado, **entonces** no se crea una reserva repetida.

---

### US-03: Agrupación automática por viaje
**Como** viajero,  
**quiero** que las reservas detectadas se asocien automáticamente a un viaje,  
**para** ver mi itinerario completo en un solo lugar.

* **Dado** que hay reservas con fechas y destino coincidentes, **cuando** se ingresan, **entonces** se agrupan en el mismo viaje.
* **Dado** que ninguna reserva encaja en un viaje existente, **entonces** se crea un viaje nuevo.
* **Dado** que la agrupación automática es incorrecta, **entonces** puedo mover la reserva a otro viaje manualmente.

---

## Épica 2: Filtros y whitelists

### US-04: Lista de remitentes seguros
**Como** viajero,  
**quiero** definir una whitelist de remitentes confiables,  
**para que** solo se procesen correos de proveedores que yo autorizo.

* **Dado** que agrego un remitente o dominio a la whitelist, **cuando** llega un correo suyo, **entonces** se procesa con prioridad.
* **Dado** que activo el "modo estricto", **cuando** llega un correo de un remitente no incluido, **entonces** se ignora.
* **Dado** que elimino un remitente, **entonces** sus futuros correos dejan de procesarse.

---

### US-05: Filtros de escaneo
**Como** viajero,  
**quiero** crear filtros por remitente, asunto o