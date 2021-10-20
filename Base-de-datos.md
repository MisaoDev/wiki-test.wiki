# Base de datos del sistema

En esta página se encuentra la documentación de la base de datos del sistema web de ventas.

&nbsp;
## Diagramas
Los siguientes diagraman corresponden al modelo de datos:

<details>
  <summary>Modelo conceptual (ER)</summary>
  
  ![](https://github.com/MisaoDev/wiki-test/blob/main/png/conceptual-sm.png)
</details>

<details>
  <summary>Modelo lógico</summary>
  
  ![](https://github.com/MisaoDev/wiki-test/blob/main/png/lógico-sm.png)
</details>

<details>
  <summary>Modelo físico</summary>
  
  ![](https://github.com/MisaoDev/wiki-test/blob/main/png/físico-sm.png)
</details>

### Diferencias entre los modelos
Entre las diferencias que surgen a medida que se desarrollan los modelos, se puede apreciar la aparición de una tabla intermedia en el modelo lógico, la cual establece y concreta la relación entre producto y venta (por ser una relación muchos-a-muchos). También en el modelo físico se forman los tipos de datos específicos, propios del gestor de base de datos a utilizar (en este caso MySQL).

&nbsp;
## Tablas

| Tabla | Descripción |
|---|---|
| `categoría` | Categoría de productos. Los productos solo pertenecen a una categoría. |
| `detalle_venta` | Tabla intermedia entre `venta` y `producto`. |
| `método_pago` | Métodos de pago asociados a las ventas. |
| `producto` | Definición de los productos que también incluye inventario disponible. |
| `usuario` | Datos de usuario y personales. Pueden ser **clientes** o **administradores**. |
| `venta` | Información de cada venta realizada a un cliente. |

&nbsp;
## Aclaración de algunas columnas
| Tabla | Columna | Descripción |
|---|---|---|
| `detalle_venta` | `precio` | Valor unitario del producto en el momento de la venta. 
| `producto` | `descuento` | Porcentaje de descuento que aplica actualmente al producto. Número de 0 a 100.
| `producto` | `stock` | Unidades disponibles en inventario para este producto.
| `producto` | `eliminado` | Al marcar un producto como eliminado ya no es visible para los clientes ni se puede comprar.
| `usuario` | `password_hash` | Cadena de texto _hash_ de la contraseña del usuario. Encriptada mediante BCrypt.
| `usuario` | `verificado` | Indica si el usuario ha verificado su correo electrónico.
| `usuario` | `is_admin` | Indica si el usuario tiene permisos de administrador para editar los productos y el stock.
| `venta` | `total` | Cantidad previamente calculada del total neto de la venta al momento de pagar.


