Descripción modelo relacional V1

Local Market es un sitio web donde existen comunidades, los administradores del sitio web que tienen como atributos: id, nombre, correo y contraseña, podrán añadir, modificar o borrar estas comunidades, las cuales van a tener como atributos: id, nombre, ubicación, foto, cantidad de usuarios y de productos.

A su vez cada comunidad tiene asociado usuarios, los usuarios pueden ser compradores o vendedores. En general un usuario tiene como atributos: id, nombre, contraseña, correo, teléfono, opiniones sobre productos y un carrito de compras, donde pueden añadir o eliminar productos publicados en la misma o en una comunidad diferente.

Si el usuario es vendedor además tendrá asociado un permiso de venta, redes sociales, ubicación, lista de pedidos y una galería de productos asociado donde los vendedores podrán añadir, modificar o eliminar un producto, esta galería será la que se les muestre a los usuarios que hagan parte de una comunidad, un usuario puede estar en una o varias comunidades a la vez.

Los productos de cada comunidad tienen un id, nombre, precio, foto, descripción, calificación y galería de productos asociado.

Las transacciones no se hacen directamente dentro del sitio, el sitio solo sirve como puente de comunicación entre el vendedor y el comprador, por lo general las transacciones se harán directa y físicamente entre los vendedores y compradores.
