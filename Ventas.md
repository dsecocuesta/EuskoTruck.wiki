# Ventas


Nos muestra ficha por ficha todas las ventas realizadas en la web ordenadas por fecha, mostrando la información relacionada con el cliente, el vehículo y precios.

En la primera cabecera tenemos diferentes formas de filtrar con la posibilidad de relacionarlas entre sí. Podemos elegir entre un rango de fechas, por el usuario que la creo o el cliente al que le pertenece la venta.

Al pulsar en las fechas nos mostrara un calendario mientras que el campo de usuarios y clientes nos abrirá un desplegable.

La segunda cabecera, repetida debajo de la ficha, muestra la posición de la ficha actual y el total, también nos da la posibilidad de ir a la primera venta, retroceder una, pasar a la siguiente o ir a la última.

Gracias al botón de '**PDF**' podemos generar un documento con los datos de la venta para imprimir directamente o guardarlo en disco duro.

[[image:|567x397px]]



Al pulsar en Modificar nos mostrar una ventana para cambiar datos que estén relacionados con la venta, no con los clientes, vehículos, etc.



Estas son las diferentes opciones a modificar:

* 'Fecha' de creación de la ficha mostrando un calendario.
* 'Estado' en que se encuentra la venta mediante desplegable.
* 'Descuento' que calcula automáticamente y muestra el resultado mediante '**JavaScript**'.
* 'Observaciones' guardadas en la ficha

Ningún campo es obligatorio por lo que al guardar mostrar el mensaje de datos modificados con éxito.



Al crear una nueva venta nos mostrara una ficha vacía que se irá rellenando mediante funciones en '**Ajax**'.

En primer lugar elegiremos la fecha correspondiente en el calendario y el estado de la venta en el desplegable.

Al elegir el cliente nos rellenara automáticamente los campos con los datos correspondientes.

Los siguientes 2 desplegables están relacionados entre sí  y corresponden al apartado de vehículos. Si elegimos una marca rellenara automáticamente el segundo desplegable con los modelos de dicha marca. De igual manera, al seleccionar un modelo concreto mostrara la marca de dicho vehículo en el primer desplegable.

Una vez elegido el vehículo podemos aplicarle un descuento que se calculará al precio base y nos mostrará el total de la venta.

Al guarda la ficha verificará que los campos estado, cliente y vehículo no estén vacíos. Si es correcto nos mostrara una ventana de confirmación, en caso contrario mostrara una alerta indicándonos el campo que nos falta. 
