**APODE** es un lanzador de aplicaciones construído siguiendo un modelo de [[programación orientada a datos estructurados|Programación-orientada-a-datos-estructurados]].

La aplicación consta de dos motores, uno de ejecución de programas y otro que actúa de manejador de vistas, este último permite la carga dinámica de controles gráficos. 

Para construir una aplicación ejecutable es necesario definir las siguientes entidades en objetos Json: programas, procesos, vistas y controles.

El código actual está escrito en c# .Net 4.5 y usa Json para almacenar toda la información. Transcribirlo a javascript bajo nodejs será un próximo hito.

## Objetivos de APODE

+ Non stop programming | **programación Non-Stop (en caliente)**: 
    Ahorrar tiempo de programación evitando tener que compilar cada vez que se realiza un cambio. No solo permite cambiar detalles de diseño sino añadir funcionalidad: métodos, eventos y pantallas sobre la marcha.
+ **Compatibilidad JSON**: 
    Facilitar el acceso a la información, ayudar en la depuración y en la integración con otros sistemas.
+ Almacenamiento de datos en **bases de datos orientadas a documentos NoSQL** o sistemas de ficheros:
    Disminuir la complejidad de la capa de acceso a datos y proveer de un sistema con alta escalabilidad como MongoDB.
+ Facilitar el **paralelismo en el código**: 
    Un sistema de alto nivel para gestionar programas ayuda a entender el funcionamiento general y a marcar las tareas que se pueden ejecutar en paralelo. 
