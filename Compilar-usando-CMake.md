Para compilar usando cmake, hay que abrir una consola y ubicarse en la carpeta donde se desea generar el archivo Makefile (como sugerencia, usar `AppServer/build`, que está para eso).

Una vez situado en esa carpeta, correr el siguiente comando (con la ruta relativa a la carpeta src, donde se encuentra el `CMakeLists.txt` principal):
    $ cmake ../src

Luego de esto, se debe compilar el código ejecutano `$ make` en la misma carpeta donde se ejecutó el comando anterior.
El binario ejecutable que resulta de la compilación estará en dicha carpeta.
Para posteriores compilaciones, si no se modifica la estructura de directorios, no hace falta volver a ejecutar cmake.