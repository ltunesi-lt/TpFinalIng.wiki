---

## Tabla Detallada del Árbol de Utilidad

| Atributo de Calidad | Sub-categoría | Escenario (Driver) | Prioridad (Negocio, Arquitectura) | Justificación y Business Goal (BG) / Requerimiento |
| :--- | :--- | :--- | :---: | :--- |
| **Performance** | **Latencia** | **P1: Propagación de un cambio externo** | **(H, H)** | **BG2:** Las actualizaciones de viaje deben llegar en $\le 5\text{ min}$ porque las disrupciones exigen decidir rápido $\rightarrow$ *"dentro de los 5 minutos posteriores a su generación"*. |
| | | **P2: Carga del panel en web** | **(H, M)** | **BG1:** El panel es el único punto de verdad y debe sentirse inmediato $\rightarrow$ *"el tiempo de respuesta desde la web debe ser de 800 ms"*. |
| | | **P3: Primer render móvil** | **(H, M)** | **BG9:** La interfaz debe ser rápida en movimiento $\rightarrow$ *"First-contentful paint... menos de 1.4 segundos"*. |
| | **Ingesta** | **P5: Reserva detectada por correo** | **(H, H)** | **BG1:** El itinerario se arma solo, sin cargar a mano $\rightarrow$ *"sondear y escanear el correo... para agregar automáticamente las reservas"*. |
| | **Aislamiento** | **P4: Analítica pesada sin interferencia** | **(M, H)** | **BG7:** Los datos se monetizan sin dañar el servicio $\rightarrow$ *"consultas analíticas pesadas"*. |
| **Escalabilidad** | **Elasticidad** | **S1: Pico por disrupción masiva** | **(H, H)** | **BG4:** La plataforma resiste los picos porque es cuando más se la usa $\rightarrow$ *"dramáticos picos de tráfico ante eventos disruptivos masivos"*. |
| **Disponibilidad** | **Fallas propias** | **A1: Caída de una región** | **(H, H)** | **BG3:** Acceso permanente por uso global $\rightarrow$ *"máximo de 5 minutos por mes de tiempo de inactividad no planificado"*. |
| | **Fallas de terceros** | **A2: Proveedor externo caído o lento** | **(H, M)** | **BG3 / BG1:** Los proveedores fallan seguido y el panel debe seguir sirviendo $\rightarrow$ *"integración con intercambios de aerolíneas, hoteles y arrendadoras"*. |
| **Seguridad** | **Confidencialidad** | **SEC1: Robo de credenciales de correo** | **(H, H)** | **BG5:** Acceso seguro a datos personales $\rightarrow$ *"acceso seguro y autorizado a los correos"*. |
| | **Autorización** | **SEC2: Acceso a un itinerario compartido** | **(H, M)** | **BG5:** Solo los designados ven el itinerario $\rightarrow$ *"solo personas específicas designadas puedan visualizarlos"*. |
| **Integrabilidad** | **Proveedores** | **I1: Nuevo proveedor con API estándar** | **(H, M)** | **BG6:** Crecer sumando proveedores $\rightarrow$ *"integración fluida con intercambios de aerolíneas, hoteles y arrendadoras"*. |
| **Modificabilidad** | **Transporte** | **M1: Nuevo medio de transporte** | **(M, M)** | **BG6:** Crecer a trenes y autobuses $\rightarrow$ *"integración futura de otros medios de transporte"*. |
| | **i18n / Región** | **M2: Lanzamiento en un mercado nuevo** | **(M, M)** | **BG6:** Operar en el mercado internacional (multirregión); la dificultad sube a **H** si exige residencia de datos $\rightarrow$ *"operar en el mercado internacional"*. |
| **Testeabilidad** | **Contratos** | **T1: Cambio de contrato verificado en CI** | **(M, M)** | **BG8:** Trazabilidad y evaluaciones futuras $\rightarrow$ *"ADRs y contratos (Spec-driven)"*. |
| **Desplegabilidad** | **Sin downtime** | **D1: Despliegue sin downtime** | **(H, M)** | **BG3:** Con 5 min/mes de margen, un deploy con corte no entra (prioridad derivada, validar) $\rightarrow$ *"máximo de 5 minutos por mes"*. |
| **Usabilidad** | **Movilidad** | **U1: Reserva correcta al llegar a destino** | **(M, M)** | **BG9:** Aprovechar el GPS del móvil $\rightarrow$ *"capacidades nativas como GPS en móviles"*. |
| | **Resolución** | **U2: Ayuda con la agencia ante un problema** | **(M, M)** | **BG10:** Resolver rápido con la agencia preferida; importancia limitada por medida vaga $\rightarrow$ *"facilitar una rápida resolución de problemas"*. |