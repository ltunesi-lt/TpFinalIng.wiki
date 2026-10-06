Este es el diagrama de contexto de Trotamundos, armado a partir del enunciado. Las flechas con punta en un solo extremo indican el sentido principal del intercambio, y las de dos puntas, intercambio en ambos sentidos.
<img width="752" height="744" alt="imagen" src="https://github.com/user-attachments/assets/73e73e30-418d-49dc-914c-44937cb4dd68" />
 
Aca hay un diagrama mas simplificado: 
<img width="906" height="640" alt="imagen" src="https://github.com/user-attachments/assets/1b8bed82-7d76-4583-a8e2-48e1d6def3a8" />

- **Viajero:** gestiona sus reservas por web o móvil y recibe las actualizaciones.
- **Persona designada:** solo ve los itinerarios que le compartieron.
- **Equipo de datos:** consume la analítica de viajes para monetizarla.
- **Proveedores de viaje:** aerolíneas, hoteles y rentadoras. Trotamundos les pide detalles de las reservas y ellos le envían cambios y cancelaciones, por APIs estándar.
- **Servicios de correo:** Trotamundos lee los correos de viaje de los usuarios para crear reservas.
- **Redes sociales:** reciben los itinerarios que el usuario decide compartir.
- **Agencia preferida:** recibe el contexto del viaje para resolver problemas y responde al usuario.

<h2 dir="ltr">Interacciones</h2>

<h2 dir="ltr">Interacciones</h2>

<div dir="ltr">
**Interacciones**

- **Viajero** (Trotamundos ↔ Viajero): gestiona sus reservas (alta, edición, baja) y recibe actualizaciones.
- **Persona designada** (Trotamundos → Persona): ve únicamente los itinerarios que le compartieron.
- **Equipo de datos** (Trotamundos → Equipo): recibe datos analíticos de viajes (tendencias, destinos, cancelaciones).
- **Proveedores de viaje** (Trotamundos ↔ Proveedores): intercambian detalles de reservas, cambios y cancelaciones, por APIs estándar.
- **Servicios de correo** (Correo → Trotamundos): aportan los correos de viaje de los usuarios para crear reservas.
- **Redes sociales** (Trotamundos → Redes): reciben los itinerarios que el usuario decide compartir.
- **Agencia preferida** (Trotamundos ↔ Agencia): intercambian el contexto del viaje y la resolución de problemas.

<h2 dir="ltr" style=""></h2>
</div>

<h2 dir="ltr" style="">Supuestos</h2>

<ul dir="ltr" style="">
<li>El enunciado no menciona administradores, así que no figuran.</li>
<li>El intercambio exacto con la agencia no está especificado; se modeló en ambos sentidos.</li>
<li>Al elegir la Opción A o B se suman actores: el bot (B) atiende al viajero; en la Opción A el viajero da feedback sobre las sugerencias.</li></ul>