**APODE** es un lanzador de aplicaciones construído siguiendo un modelo de [[programación orientada a datos estructurados|Programación-orientada-a-datos-estructurados]].

La aplicación consta de dos motores, uno de ejecución de programas y otro que actúa de manejador de vistas, este último permite la carga dinámica de controles gráficos. 

Para construir una aplicación ejecutable es necesario definir las siguientes entidades en objetos Json: programas, procesos, vistas y controles.

El código actual está escrito en c# .Net 4.5 y usa Json para almacenar toda la información. Transcribirlo a javascript bajo nodejs será un próximo hito.

## Objetivos de APODE

+ Non stop programming | programación en caliente
+ Compatibilidad JSON
+ Almacenamiento de datos en bases de datos de documentos (MongoDB) o sistemas de ficheros
+ Facilitar el paralelismo en el código
