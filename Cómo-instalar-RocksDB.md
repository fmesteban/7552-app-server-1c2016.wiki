1. Hay que tener una versión de gcc mayor a 4.7 para que funcione el estándar c++11 (se puede verificar con `gcc --version`),
2. Instalar gflags: `sudo apt-get install libgflags-dev`,
3. Instalar snappy: `sudo apt-get install libsnappy-dev`,
4. Instalar bz2: `sudo apt-get install libbz2-dev`,
5. Descargar el .zip del proyecto github [RocksDB](https://github.com/facebook/rocksdb),
6. Copiar la carpeta en el directorio `third_party` y cambiarle el nombre por `rocksdb`,
7. Situarse en el directorio `rocksdb` y ejecutar `make static_lib`
8. Eliminar el contenido de `rocksdb` exceptuando la carpeta `include` y la lib `librocksdb.a`.