# Requisitos funcionales

Estos requisitos definen lo que la aplicación debe permitir hacer a los usuarios, restaurantes, repartidores y administradores para garantizar una experiencia completa en el servicio de pedidos de comida. Además, incluyen la función innovadora de entregas con drones, disponible según el tipo de suscripción del usuario.

- **Registro/Login:** mediante email, teléfono o autenticación OAuth (Google/Facebook).
- **Búsqueda de restaurantes:** por ubicación, categoría o platos específicos.
- **Menú dinámico:** opciones, extras, fotos y tiempos estimados de preparación.
- **Carrito de compras:** con promociones, cupones, y cálculo de impuestos y envío.
- **Notificaciones en tiempo real:** estados como aceptado, en preparación, asignado, en camino y entregado.
- **App repartidor:** aceptar rutas, navegación, confirmación de entrega, historial y ganancias.
- **Seguimiento en mapa:** usuario y restaurante ven la ubicación del repartidor en tiempo real.
- **Entregas con drones:** opción disponible para suscriptores premium, con seguimiento GPS.
- **Valoraciones y comentarios:** para pedidos, restaurantes y repartidores.
- **Soporte/Chat básico:** y gestión de reembolsos.
- **Reportes y analítica:** ventas, tiempos y satisfacción del cliente.

---

# Requisitos no funcionales

Estos requisitos aseguran que la aplicación sea confiable, rápida, segura y escalable para soportar el crecimiento y la experiencia de usuario.

- **Escalabilidad:** arquitectura modular basada en microservicios.
- **Disponibilidad:** 99.9% para servicios críticos (pedidos, pagos, notificaciones).
- **Latencia:** menor a 200 ms para endpoints críticos (carrito, confirmación de pedido).
- **Seguridad:** HTTPS y cifrado de datos sensibles.
- **Observabilidad:** métricas y trazabilidad.
- **Internacionalización:** soporte multi-idioma.
- **Accesibilidad:** alto contraste, texto escalable y navegación por teclado.
