```mermaid
classDiagram
    class Cliente {
        +realizarPedido()
    }
    class Restaurante {
        +recibirPedido()
        +prepararPedido()
    }
    class Repartidor {
        +recogerPedido()
        +entregarPedido()
    }
    class Sistema {
        +procesarPedido()
        +notificarEstado()
    }

    Cliente --> Sistema : hace pedido
    Sistema --> Restaurante : envía pedido
    Restaurante --> Repartidor : solicita entrega
    Repartidor --> Cliente : entrega pedido
