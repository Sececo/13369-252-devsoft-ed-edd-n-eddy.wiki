# 🚀 Flujos de Uso – Sistema de Pedido de Comida

## 🍽 **Actor Principal: Cliente**
1. **Inicia sesión** o se registra en el sistema.
2. **Explora el menú** de los restaurantes disponibles.
3. **Selecciona platillos** y los agrega al carrito.
4. **Confirma el pedido** y elige método de pago.
5. **Recibe notificaciones** del estado de su pedido.
6. **Recibe el pedido** y califica el servicio.

---

## 🏪 **Actor Secundario: Restaurante**
1. **Recibe la orden** del sistema.
2. **Prepara el pedido** según los requerimientos.
3. **Entrega el paquete** al repartidor asignado.
4. **Actualiza el estado** en el sistema.

---

## 🛵 **Actor Secundario: Repartidor**
1. **Recibe la asignación** del pedido.
2. **Recoge el pedido** en el restaurante.
3. **Realiza la entrega** al cliente.
4. **Marca como entregado** en el sistema.

---

## 💻 **Sistema**
- **Gestiona usuarios** (clientes, restaurantes, repartidores).
- **Administra pedidos** y estados en tiempo real.
- **Genera notificaciones** de cambios en el pedido.
- **Procesa pagos** y confirma transacciones.

---

## 🔄 **Flujo General**
```mermaid
sequenceDiagram
    participant Cliente
    participant Sistema
    participant Restaurante
    participant Repartidor

    Cliente->>Sistema: Inicia sesión / Registro
    Cliente->>Sistema: Selecciona platillos y confirma pedido
    Sistema->>Restaurante: Envía orden
    Restaurante->>Repartidor: Entrega pedido preparado
    Repartidor->>Cliente: Entrega física del pedido
    Cliente->>Sistema: Califica servicio
