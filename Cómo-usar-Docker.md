Para instalar docker: sudo apt-get install docker.io

Para ejecutar el build y preparar la imagen: ./build.sh 

(Esto lo que hace es ejecutar el build.sh que a su vez crea la imagen sobre la que vamos a trabajar. La primera vez que la corran van a ver que se instalan varios paquetes; al crear la imagen las siguientes veces, solo se van a instalar los paquetes nuevos que se agreguen, o sea que si ya lo corrieron una vez y no tocaron nada más, las siguientes veces que lo corran no será necesario instalar nada, ya estará lista la imagen para trabajar).

Para empezar a trabajar sobre la imagen: ./run.sh

Después de ejecutar el "run", ya van a estar en el ambiente de la imagen y van a trabajar como si estuvieran en una terminal de ubuntu.

Si necesitan habilitar los permisos para el "build" o el "run" que a veces se necesita: sudo chmod +x run.sh