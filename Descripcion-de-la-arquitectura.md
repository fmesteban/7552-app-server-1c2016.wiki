# Descripcion

Aplicacion programada en C++. Basicamente contiene:

* jsoncpp: librería externa que se encarga de manejar el parseo en formato JSON. Se utiliza tanto para la comunicación con los clientes (aplicaciones móviles) como para el shared server.
* rocksdb: librería externa que se encarga de manejar la interacción con la base de datos NoSQL de tipo clave-valor. Esta base de datos es propia y local al app-server. En la misma, se persisten:
    * Suggestions: para persistir aun ante reinicios del servidor informacion de que usuario fue recomendado a qué otro usuario. Las mismas se guardan de la siguiente forma:  
`        key: "suggestions"`  
        `value: JSON generado de la lista de suggestions`  
    * Matches: para persistir aun ante reinicios del servidor informacion de que usuario tiene match y conversaciones con que usuarios. Los mismos se guardan de la siguiente forma:  
`        key: "matches"`  
        `value: JSON generado de la lista de matches`  
* mongoose: librería externa que se encarga de manejar la comunicación de red con los clientes y el shared server mediante el protocolo HTTP.

# Modelo

![](http://fotos.subefotos.com/1c5e9633f56df48312a6caaa5fef11f4o.png)