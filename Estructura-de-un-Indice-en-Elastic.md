
![image](https://github.com/SynchroTechnologies/wiki/assets/152504327/2f621c7e-082b-405f-b0b7-9c35daaffd40)


**Aliases** se pueden definir uno, muchas o ninguno, son las diferentes formas de llamar al índice en vez de utilizar el propio nombre del índice, básicamente es un alias

**Mappings** este contiene toda la estructura de los campos, adentro podemos encontrar el campo properties este contiene cada uno de los campos que tenemos en nuestro indice en este caso se separan en dos en el ejemplo Meal Name y Price cada campo está definido por su nombre y tiene un campo type que contiene el tipo de datos que ese campo contiene.

Si por ejemplo los datos dentro fueran de tipo Long, por ejemplo, no tendríamos la sección de campos adentro. pero en el tipo text  para poder realizar búsquedas palabra por palabra y búsquedas de texto completo, los mapeamos dos veces como texto y palabra clave, por lo tanto, obtenemos la sección de campos dentro de cada campo de texto.

**Importante:** se  puede colocar un documento dentro de un índice que no coincida con la asignación, elastic no nos va a tirra error alterará la asignación para que coincida con su nuevo documento y con los antiguos, se puede hacer que esto sea restrictivo agregándole “dynamic” o “strict” como parámetro.  

**Settings** contienen las configuraciones generales relacionadas con ese índice "provided_name" contiene el nombre del índice, "creation_date" guarda la fecha en que fue creado, "uuid" es el identificador predeterminado asignado automáticamente  por Elasticsearch, y "version" guarda el número de veces que el documento fue sobrescrito

