classDiagram
```mermaid
classDiagram

    %% Clases con atributos y métodos
    Cliente : -String nombre
    Cliente : -String email
    Cliente : +realizarPedido()
    Cliente : +getPedidos()

    Pedido : -Date fecha
    Pedido : -String estado
    Pedido : +agregarLinea()
    Pedido : +calcularTotal()

    LineaPedido : -int cantidad
    LineaPedido : +getSubtotal()

    Producto : -String nombre
    Producto : -double precio
    Producto : +getPrecio()

    %% Relaciones
    Cliente "1" o-- "0..*" Pedido : realiza >
    Pedido "1" *-- "1..*" LineaPedido : contiene >
    LineaPedido "1" -- "1" Producto : refiere >
    Producto "1" o-- "0..*" LineaPedido : aparece en >
```
