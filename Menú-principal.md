# Menú principal


Al acceder al menú guardamos en una variable de sesión la id del usuario.

Si en cualquier momento se borra o pierde la id nos mostrara un error y nos obligara a volver a ingresar mediante el login (<nowiki>inc_ses.ph</nowiki>p).

Dependiendo de los permisos que tenga el usuario estarán disponible los diferentes apartados (Usuarios, clientes, ventas y vehículos) de la web, en el caso de no tener el permiso no podremos acceder y se mostrara el botón de color gris.

El diseño de las páginas sigue como patrón: 

* Header (<nowiki>inc_head.ph</nowiki>p): Muestra el logo de la web (haciendo clic en él volveremos al menú principal), el usuario con el que accedemos y la posibilidad de cerrar sesión.
* Body (webBody): Todo el contenido de la página actual.
* Footer (<nowiki>inc_foot.ph</nowiki>p): Pie de página con el nombre de la empresa.

Al realizar cualquier acción como puede ser entrar al menú principal, crear un nuevo cliente o generar un PDF se irán añadiendo registros en la tabla log con la acción realizada, el usuario que la realizo y la fecha actual.
