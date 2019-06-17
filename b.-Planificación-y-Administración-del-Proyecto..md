# 1. Lista de features e historias de usuario identificados en la especificación.

## Historias de Usuario Generales
| Historia de Usuario | Descripción |
| --- | --- |
| 1 | Como usuario, deseo una aplicación para almacenamiento de galerías de imágenes en bases de datos no relacionales con redundancia. |
| 2 | Como usuario, deseo un sistema cliente/servidor. |
| 3 | Como usuario, deseo que el sistema cuente con los siguientes elementos: ServerLibrary, RAIDLibrary, MetadataDB y MyIDE. |

## Historias de Usuario ServerLibrary
| Historia de Usuario | Descripción |
| --- | --- |
| 1 | Como usuario, deseo que el sistema permita comunicación entre multiples clientes. |
| 2 | Como usuario, deseo que la comunicación se realice por medio de REST API. |


## Historias de Usuario RaidLibrary

| Historia de Usuario | Descripción |
| --- | --- |
| 1 | Como usuario, deseo que se implemente una biblioteca que funcione como controlador de RAID5 |
| 2 | Como usuario, deseo que la biblioteca tenga funciones de Read, Write y Seek |
| 3 | Como usuario, deseo gestionar los discos virtuales desde el controlador. |

## Historias de Usuario MetadataDB

| Historia de Usuario | Descripción |
| --- | --- |
| 1 | Como usuario, deseo que se implemente una base de datos NoSQL para la metadata |
| 2 | Como usuario, deseo que la información se almacene en archivos JSON o XML |
| 3 | Como usuario, deseo que se gestione la siguiente información Nombre de la imagen, Autor, Año de creación, Tamaño y Descripción |


## Historias de Usuario MyIDE

| Historia de Usuario | Descripción |
| --- | --- |
| 1 | Como usuario, deseo que se implemente una aplicación cliente en C++ para Linux |
| 2 | Como usuario, deseo que se permita Agregar, Consultar, Modificar y Eliminar Metadata |
| 3 | Como usuario, deseo que las interacciones sigan la sintaxis SQL (INSERT, SELECT, DELETE, UPDATE) |
| 4 | Como usuario, deseo que se permitan ver las galeríás de imágenes y sus respectivos directorios |

# 4. Descomposición de cada user story en tareas.

## Server Library
Configuración REST API (JAVA)

Configuración REST API (C++)

## Raid Library
Implementación biblioteca como controlador 

Aplicación de funciones de Read, Write y Seek a la biblioteca

Gestión de discos virtuales desde el controlador

Almacenamiento de galerías 

## Metadata DB
Creación de Base de Datos

Manejo de información en JSON

Gestión de información asociada a las imágenes

Manipulación de información (Agregar, Consultar, Eliminar y Modificar Metadata en formato SQL)

Implementación de algoritmo de Compresión para el almacenamiento de la metadata (Huffman Code)

## MyIDE
Gestión de metadata de las imágenes

Abrir y agregar imágenes y galerías

# 5. Asignación de tareas a cada miembro del equipo.
Para más información acerca de Asignación de tareas a cada miembro del equipo, diríjase a: [Administración de Tareas](https://github.com/ce-itcr/MyInvincibleLibrary/projects/1)

<p align="center">
  <img width=12% src="https://res.cloudinary.com/dek4evg4t/image/upload/v1558891921/CE2103/MyInvincibleLibrary/ic_launcher.png">
</p>