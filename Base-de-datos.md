# Base de datos
La base de datos se utiliza para guardar los datos de los contactos que se creen en la agenda digital. Las tablas que se incluyen y sus correspondientes campos se muestran a continuación:

* Tabla categorías:
  * idcategorias
  * nombre
  * descripcion
* Tabla departamentos:
  * iddeparatamento
  * nombre
* Tabla direcciones:
  * iddirecciones
  * direccion
  * codPostal
  * localidad
  * provincia
  * idpersona
* Tabla empleados:
  * idempleados
  * codEmpleado
  * salario
  * fechaAlta
  * idDepartamento
  * idCategoria
* Tabla personas:
  * idpersonas
  * nombre
  * apellido1
  * apellido2
  * dni
  * fechaNacimiento
  * idEmpleado
* Tabla telefonos:
  * idtelefonos
  * telefono
  * idPersona  
Cada una de estas tablas tiene un campo, denominado id(nombre de la tabla), que se utilizará como primary key. A suvez, algunas tablas incluyen campos usados como foreign key, por comodiad etos campos se llaman igual que las primary keys de las tablas con que se relacionan.