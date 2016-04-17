Para instalar docker: sudo apt-get install docker.io

## Cómo correr el servidor en Docker

Desde el directorio base del repositorio, ingresar el comando:

`./build-docker.sh`

Que instalara todas las dependencias y paquetes necesarios (la primera vez va a tardar). Este script deberá ejecutarse cada vez que se modifique el Dockerfile.

Luego, cada vez que se quiera poner a correr el servidor, ingresar el comando:

`./run-server-docker.sh`

Y listo, el servidor estará corriendo en la imagen de Docker. Para terminarlo, cerrar la terminal o usar Ctrl+C en la misma.

