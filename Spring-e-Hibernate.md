## Spring
Spring es un framework para el desarrollo de aplicaciones y contenedor de inversión de control, de código abierto para java.  
## Hibernate
Hibernate es una herramienta de mapeo objeto-relacional para java que facilita el mapeo de atributos entre una [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos) relacional y el modelo de objetos de una aplicación, mediante archivos xml o anotaciones en los beans de las entidades que permiten establecer estas relacioens.  
En nustro proyecto utilizaremos anotaciones en los beans.  
***
En el proyecto java se crearon las siguientes carpetas:  
### Beans  
Las clases de esta categoría se crearon mediante Hibernate.
* Categoría
* Departamento
* Direccion
* Empleado
* Persona
* Telefono 
Estos beans están relacionados con las tablas de la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos) con el mismo nombre y tienen atributos que se corresponden con los campos de cada una de las tablas. Cada uno de estos beans incluye también sus constructores así como métodos _get_ y _set_.  
 
### Config
Esta carpeta contiene dos clases:
* ApplicationContextConfig: Esta clase es la encargada de establecer una conexión con la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos), también establece las propiedades de Hibernate y la dirección donde se guardan los archivos jsp y especifica qué clases tienen anotaciones.
* SpringWebAppInitializer: Esta clase implementa la anterior y configura el ServletContext.

### Controllers
Esta carpeta contiene una única calse llamada PersonaControllers, esta clase establece la respuesta a cada una de las peticiones que se realicen desde la web (crear un contacto, borrarlo, modificarlo, mostrar una lista de contactos o un contacto concreto).

### DAOs
Las interfaces DAO creadas por Hibernate fueron:
* CategoríaDAO
* DepartamentoDAO
* DireccionDAO
* EmpleadoDAO
* PersonaDAO
* TelefonoDAO

Como se puede comprobar, por cada una de las clases definidas en el apartado anterior se creó un DAO. cada uno de estos DAOs hereda de una interfaz llamada gestorDAO, en la que se crean los métodos para obtener registros de la [base de datos](https://github.com/CarlosCamposF/ProyectoAgenda/wiki/Base-de-datos), crearlos, actualizarlos y borrarlos.  
En nustro proyecto solo incluimos métodos propios en algunos de estos DAOs (EmpeadoDAO y PersonaDAO), dejando los demas vacíos pero con posibilidad de crear métodos en ellos en un futuro.  
Por cada uno de estos DAOs se creó también una clase que implementa los métodos definidos en ellos:  
* CategoríaDAOimpl
* DepartamentoDAOimpl
* DireccionDAOimpl
* EmpleadoDAOimpl
* PersonaDAOimpl
* TelefonoDAOimpl

### Servicios  
En esta carpeta se crea una interfaz llamada Service, que define los métodos para mostrar campos de la base de datos, crearlos, modificarlos y borrarlos.  
Después se crean diferentes interfaces, una por cada uno de los beans enumerados anteriormente, que heredan de la interfaz Service, y por último se crean clases que implementan estas interfaces. Por tanto, las clases e interfaces de esta carpeta son:
* Interfaces:
  * Service
  * CategoriaService
  * DepartamentoService
  * DireccionService
  * EmpleadoService
  * PersonaService
  * TelefonoService
* Clases:
  * CategoriaServiceImpl
  * DepartamentoServiceImpl
  * DireccionServiceImpl
  * EmpleadoServiceImpl
  * PersonaServiceImpl
  * TelefonoServiceImpl

Estas clases implementan los métodos de las interfaces, en los que llaman a los DAOs correspondientes.