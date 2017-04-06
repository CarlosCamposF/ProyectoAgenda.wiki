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