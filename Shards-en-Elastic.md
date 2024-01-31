Son fragmentos de un índice que contienen parte de los documentos (o todos los documentos si se tiene un único shard)

La principal ventaja de dividir los índices en shards es que se pueden hacer búsquedas en paralelo sobre un menor número de documentos y, por lo tanto, cada una de esas búsquedas será más rápida que hacerla sobre el índice completo.

Sin embargo, tiene como contrapartida que los resultados de dichas búsquedas deben combinarse, lo cual supone un tiempo adicional de procesado.

Es por ello que, en caso de querer optimizar el rendimiento de las búsquedas, deben hacerse pruebas de rendimiento con diferentes valores para ver cuáles son los que hacen que, ese equilibrio entre búsquedas más rápidas y mayor tiempo de procesado, nos de mejores resultados.

Cuando almacenamos documentos dentro de un índice en un nodo podemos llegar a consumir toda la capacidad que tenemos de almacenamiento. Además almacenar muchos documentos dentro de un nodo puede llegar a sobrecargarlo.

Es por ellos que en Elasticsearch podemos hacer una distribución del índice por diferentes nodos mediante técnicas de sharding. De esta manera, cuando creamos un índice podemos indicarle la cantidad de divisiones (o shards) en que queremos dividirlo.

Esta división de los índices por los diferentes nodos nos va a proporcionar dos cosas, por un lado la posibilidad de tener una escalabilidad horizontal y por otro el poder paralelizar consultas por los diferentes nodos.

La distribución del shard por los diferentes nodos se realiza de forma automática por Elasticsearch.

Elasticsearch utiliza **shards**, **primarios y réplicas**, para distribuir la información por los **nodos del cluster** y conseguir alta disponibilidad.

- **Green**: es el estado normal de funcionamiento del cluster e indica que todos los shards están asignados.
- **Yellow**: todos los shards principales están asignados pero hay uno o más shards de réplica que no, en este caso el cluster funciona con normalidad, pero con el fallo de alguno de los nodos, parte de los shard podrían quedarse sin ninguna réplica disponible.
- **Red**: uno o más shards de primarios no están asignado, por lo tanto, siempre hay información no disponible en este estado y ciertas operaciones en el cluster no funcionarán correctamente.

Es habitual encontrar el cluster en estado yellow cuando, por ejemplo, se ha reiniciado uno de los nodos durante el proceso de arranque del mismo. Otra de las principales causas de un cluster en estado yellow, y que vamos a tratar en este artículo, es la ocupación de disco.