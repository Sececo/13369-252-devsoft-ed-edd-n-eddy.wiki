## Historias de Usuario - MVP

### 1. Pedido de comida
**Como** usuario registrado,  
**quiero** poder pedir comida desde la aplicación web,  
**para** recibir mi pedido en la dirección que indique.

**Criterios de aceptación:**
- El usuario puede seleccionar productos del menú.
- El sistema muestra el total del pedido antes de confirmar.
- Se puede elegir pago en línea o contra entrega.

---

### 2. Rastreo de pedido
**Como** usuario,  
**quiero** visualizar el estado de mi pedido en tiempo real,  
**para** saber cuándo llegará.

**Criterios de aceptación:**
- El sistema actualiza el estado automáticamente (preparación, en camino, entregado).
- Muestra el tiempo estimado de llegada.

---

### 3. Entrega según suscripción
**Como** usuario con suscripción activa,  
**quiero** recibir mi pedido con entrega estándar o por dron según mi plan,  
**para** obtener el servicio que corresponde a mi suscripción.

**Criterios de aceptación:**
- Si el plan incluye dron, el sistema asigna entrega aérea si está disponible en la zona.
- Si el plan es estándar, el pedido se envía por repartidor convencional.
- El método de entrega se muestra antes de confirmar el pedido.

---

### 4. Historial de pedidos
**Como** usuario registrado,  
**quiero** ver mi historial de pedidos,  
**para** repetir fácilmente compras anteriores.

**Criterios de aceptación:**
- El historial muestra fecha, productos y precio de cada pedido.
- Permite volver a pedir un pedido anterior con un clic.

---

### 5. Gestión de suscripción
**Como** usuario,  
**quiero** ver y modificar mi suscripción,  
**para** actualizar mi plan según mis necesidades.

**Criterios de aceptación:**
- Permite cambiar de plan desde la aplicación web.
- Muestra los beneficios de cada plan (incluyendo si incluye entrega por dron).
