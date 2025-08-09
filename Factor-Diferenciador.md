# 💡 Factor Innovador

- **Entrega inteligente**: según la suscripción, el cliente puede recibir su pedido por **dron** o **transporte tradicional**.  
- **Seguimiento en tiempo real** con mapa interactivo en la app.  
- **Ahorro de tiempo** y reducción de tráfico en entregas urbanas.  
- **Cambio automático** a transporte terrestre si el clima no es seguro para el dron.  

---

## 🚀 Flujo Principal – Entrega de Pedido

```mermaid
flowchart TD
    A[🛒 Cliente realiza pedido] --> B{¿Tiene suscripción Premium?}
    B -- Sí --> C[🚁 Asignar entrega por dron]
    B -- No --> D[🚚 Asignar entrega convencional]
    C --> E[📍 Verificar dirección y disponibilidad del dron]
    D --> E
    E --> F[📦 Preparar pedido]
    F --> G[📲 Notificar al cliente estado de envío]
    G --> H[✅ Entregar pedido]

