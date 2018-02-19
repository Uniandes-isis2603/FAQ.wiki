# Lista de Chequeo de la Implementación Persistencia


|  Elemento por revisar|   Descripción   |  Comentario |
:--------------------|:------------|:--------|
| **Cada Clase entidad XYZEntity debe:**| Heredar de BaseENtity o declarar el atributo `@Id Long id;` con su set, get y un método equals.| |
| **Cada Clase entidad XYZPersistence debe:**| | |
| - Estar anotada con `@Stateless` | Para indicar que es un EJB de sesión sin estado | | 
| - Declarar un EntityManager| Ejemplo: `private EntityManager em;` | |
| |- El EntityManager debe estar anotado con `@PersistenceUnit( unitName = "_nombredelaunidaddepersistencia_")` |
| |  donde "_nombredelaunidaddepersistencia_"  debe coincidir con el nombre definido en el archivo `persistence.xml` |
| | debe ser el mismo nombre en todas las clases de persistencia porque cada aplicación tiene una única base de datos|
