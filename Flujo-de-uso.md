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
flowchart TD
    %% Cliente
    A1[Cliente inicia sesión o se registra]
    A2[Explora menú y selecciona platillos]
    A3[Confirma pedido y método de pago]
    
    %% Sistema
    B1[Sistema confirma pedido]
    B2[Sistema envía orden al restaurante]
    B3[Sistema notifica estados al cliente]

    %% Restaurante
    C1[Restaurante recibe orden]
    C2[Prepara el pedido]
    C3[Entrega pedido al repartidor]

    %% Repartidor
    D1[Repartidor acepta pedido]
    D2[Repartidor marca 'En camino']
    D3[Entrega pedido al cliente]
    D4[Marca pedido como entregado]

    %% Cierre
    E1[Sistema confirma entrega]
    E2[Cliente califica servicio]

    %% Conexiones
    A1 --> A2 --> A3 --> B1 --> B2 --> C1
    C1 --> C2 --> C3 --> D1
    D1 --> D2 --> D3 --> D4 --> E1 --> E2
    B1 --> B3
    C2 --> B3
    D2 --> B3
    D4 --> B3
