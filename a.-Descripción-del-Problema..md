<p align="center">
  <img width=75% src="https://res.cloudinary.com/dek4evg4t/image/upload/v1558890277/CE2103/MyInvincibleLibrary/imagotype.png">
</p>

## Descripción Detallada.

MyInvincibleLibrary corresponde al _Proyecto III_ para el curso de _Algoritmos y Estructuras de Datos II (CE2103)_, el mismo consiste en la implementación de una aplicación para **almacenamiento de galerías de imágenes en bases de datos no relacionales** con redundancia. El presente es un sistema cliente/servidor que permite el almacenamiento de galerías de imágenes con posibilidad de **reponerse a fallos**. El sistema desarrollado cuenta con: 

* **ServerLibrary**: Permite a múltiples clientes acceder a la información de MyInvincibleLibrary. Queda a criterio de cada grupo la implementación de este servidor. Pueden considerar hacerlo mediante _sockets, REST API o algún otro que considere oportuno_. 

* **RAID Library**: permite el almacenamiento de las galerías y brinda redundancia al sistema. Esta biblioteca permite implementar las funciones _Read, Write y Seek_. El controlador se encarga de gestionar los discos virtuales. Cada disco virtual es una única carpeta en el sistema de archivos donde se encuentran los bloques de cada archivo.El controlador debe mantener cualquier información adicional para poder encontrar cada uno de los bloques del archivo y para poder recuperar datos en caso de perder alguno de los discos virtuales.

* **Metadata DB**: base de datos NoSQL para el almacenamiento de la metadata de las imágenes. _La información debe almacenarse en archivos JSON o XML_. Se debe gestionar la información de cada archivo, como mínimo debe tener los siguientes puntos: _Nombre de la imagen, Autor, Año de creación, Tamaño y Descripción_. SE debe mplementar el algoritmo de compresión Huffman Code para el almacenamiento de la metadata de las imágenes

* **MyIDE**: permite a los múltiples clientes gestionar la metadata de las galerías de imágenes. Consiste en una aplicación que se instala en el cliente y sirve para acceder al servicio de MyInvincibleLibrary. Debe ser implementado en C++ y permite: _Agregar Metadata, Consultar Metadata, Eliminar Metadata y Modificar Metadata_. Además, se debe agregar una opción para abrir la imagen asociada a la metadata que se despliegue después de ejecutar la consulta. Adicionalmente el IDE debe proveer la posibilidad de agregar galerías o imágenes. Esta funcionalidad no debe ser implementada mediante scripts.

## Pruebas del sistema.

Se espera que el sistema permita realizar todas las operaciones (Agregar Metadata, Consultar Metadata, Eliminar Metadata y Modificar Metadata, y agregar y abrir galerias o imágenes) desde MyIDE y que en caso de realizar consultas se puedan abrir las imágenes asociadas a los resultados mostrados, aún cuando se pierda alguno de los discos virtuales que almacenan la imagen.



<p align="center">
  <img width=12% src="https://res.cloudinary.com/dek4evg4t/image/upload/v1558891921/CE2103/MyInvincibleLibrary/ic_launcher.png">
</p>