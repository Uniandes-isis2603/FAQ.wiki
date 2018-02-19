| Al ejecutar Test File sobre una prueba de persistencia obtengo en la ventana de junit rojo y el mensaje:|
|---|
|_ArquillianServletRunner not found. Could not determine ContextRoot from ProtocolMetadata, please contact DeployableContainer developer._|
| Respuesta 1: |
|Debe ir a la ventana de **Output** e identificar la excepción inicial que está causando el problema|


|Al ejecutar Test File sobre una prueba de persistencia obtengo en la ventana **Output**|
|---|
|_java.lang.RuntimeException: Could not resolve a persistence unit corresponding to the persistence-context-ref-name [co.edu.uniandes.csw....persistence.XYZPersistence_|
|Respuesta:|
| Revise la clase XYZPersistence del mensaje y verifique que el nombre de la unidad de Persistencia es el nombre que se definió para su proyecto. |

|Al ejecutar Test File sobre una prueba de persistencia obtengo en la ventana **Output**|
|---|
|_Entity class [class co.edu.uniandes.csw....entities.XYZEntity] has no primary key specified. It should define either an @Id, @EmbeddedId or an @IdClass._|
|Respuesta:|
| Revise la clase XYZEntity del mensaje y verifique que si está extendiendo de BaseEntity no redefine `Long id` en la clase.  O extiende o lo redefine si lo redefine debe anotarlo con `@Id`|
