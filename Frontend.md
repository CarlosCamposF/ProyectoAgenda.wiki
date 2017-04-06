# Frontend
Dentro del [proyecto java](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Spring-e-Hibernate) en una carpeta llamada webapp, diferenciada de la carpeta que contiene los archivos java, se encuentran los archivos que configuran la web de la agenda.  
Para elegir el aspecto que tendría la agenda, buscamos en internet un template adecuado para una genda de contactos, el template elgido contiene archivos css e imagenes. Una vez elegido el template, comenzamos a crear las diferentes páginas que componen la web, a continuación se explica cada una de ellas.
### Index
Es la página de inicio, tiene una barra de navegación que se repite en todas las demas páginas y que incluye un botón para volver al inicio, un botón para mostrar todos los contactos, un botón para crear un nuevo contacto y una barra de búsqueda. Además, el index tiene una imagen con un botón que muestra la lista de contactos.
### Listado
Esta página muestra una tabla con todos los contactos y algunos detalles de ellos. Muestra también un link para cada contacto que lleva a otra página donde se muestran todos los detalles de ese contacto concreto.  
Para montar la tabla, la página recorre todos lo registros de la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos) y construye una nueva fila por cada registro que recorre.
### Detalle_contacto
En esta página se muestran todos los datos que contenga la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos) para un contacto concreto, así como un botón para modificar ese contacto y otro para borrarlo.
### Crear
Esta página muestra un formulario con todos los campos que un contacto nuevo puede tener, una vez rellenos estos campos, el botón de submit incluye este nuevo contacto en la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos).  
Puesto que algunos de estos campos están configurados como not null, el formulario no se podrá enviar hasta que estén rellenos (atributo required), evitando así posibles errores.
### Modificar
Muestra el mismo formulario que la página Crear con la diferencia de que el botón submit no crea un contacto nuevo en la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos), si no que actualiza uno ya existente.