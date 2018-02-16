# Errores API-REST
 
|Al ejecutar un servicio de un recurso, en glassfish obtengo:|
|--|
| "A message body writer for Java class java.util.ArrayList, and Java type class java.util.ArrayList, and MIME media type text/xml was not found"|
| **Respuesta 1. Revise que:**|
|1. Todas las clases (incluyendo las abstractas) DTO y DetailDTO deben tener un constructor sin parámetros (no importan que tengan otros constructores) y que invoque super()| 
|2. Los tipos de los atributos deben ser serializables:
| Long y no long|
| Integer y no int|
| Boolean y no boolean. etc.|
|3. Los atributos colecciones son de tipo List y no ArrayList. Lo mismo los valores de retorno y los tipos de los parámetros.| 
|4. Los servicios post, para poderlos probar, reciben un objeto y retornan el mismo objeto|
|5. Los servicios Get que devuelven una colección deben retornar  new ArrayList<>()|
| **Respuesta 2. Revise que:**|
| En la clase recurso tiene declarado: |
| @Consumes("application/json")|
| @Produces("application/json")|
| **Respuesta 3. Tenga en cuenta que:**|
| las colecciones vacías no es lo mismo que Null|
