La **P**rogramación **O**rientada a **D**atos **E**structurados **PODE** es un modelo que plantea un cambio radical con la filosofía de la POO (programación orientada a objetos). No se trata de un modelo de programación dirigida por datos o "Data-driven programming". 

Los objetos en la POO tienen la intención de representar objetos en el mundo real, por lo que un objeto se entiende como "n conjunto de propiedades o atributos (datos) y de comportamiento o funcionalidad (métodos), los mismos que consecuentemente reaccionan a eventos" [[(ref 1).|Programación-Orientada-a-Datos-Estructurados#referencias]]
Sin embargo en el modelo PODE los objetos están orientados sólo a los datos.

Los métodos en PODE están aislados de los datos y se organizan en una estructura aparte de manera jerarquizada, esto que a priori podría no ser lógico, tiene muchas ventajas:

* Está enfocado al uso de base de datos de documentos **NoSQL** [[(ref 2).|Programación-Orientada-a-Datos-Estructurados#referencias]]
* Facilita la comunicación entre aplicaciones
* Permite la programación Non-Stop o (en caliente)

## SQL vs NoSQL

Las bbdd NoSQL como **[[MongoDB|https://www.mongodb.com/es]]** aportan grandes ventajas tanto a proyectos pequeños como a los más grandes. La simplicidad de uso e integración y la escalabilidad son dos de sus bazas fundamentales. A continuación se exponen algunas de las ventajas con respecto las bbbdd SQL [[(ref 3)|Programación-Orientada-a-Datos-Estructurados#referencias]].

### Librerías de acceso a datos
Los sistemas basados en bbdd SQL necesitan el mantenimiento de dos sistemas en paralelo, el modelo de datos relacional y el modelo de datos lógico. Existen librerías de acceso a datos que facilitan esta tarea, pero no están exentas de complejidad, además una vez construido el modelo la modificación de éste no es trivial.

Los sistemas basados en bbdd NoSQL no son tan dependientes de las librerías de acceso a datos y estas no son tan complejas. La serialización / de-serialización de **Json** [[(ref 4)|Programación-Orientada-a-Datos-Estructurados#referencias]] es suficiente para importar la información de forma estructurada.

### Eficiencia y redundancia
Las bbdd SQL se han demostrado no tan eficientes cuando se trata de grandes volúmenes de información debido a su arquitectura compleja, gigantes de internet como Google, Facebook, etc. usan bbdd NoSQL, las bbdd orientadas a documentos. La ventaja radica en la simplicidad de la arquitectura y como consecuencia, son más ágiles a la hora de recuperar información, los mecanismos de replicación de datos son más sencillos y facilita la escalabilidad del sistema.

###Lenguaje SQL vs NoSQL
Para lograr una mayor eficiencia es común usar usar procedimientos almacenados y funciones en las bbdd SQL y esto tiene consecuencias:
* Mantener la lógica de negocio en la bbdd dificulta la depuración y la trazabilidad de la aplicación.
* El código SQL que se ejecuta en la bbdd es más restrictivo, está aislado en la bbdd y no admite parámetros complejos. 

En las bbdd NoSQL no hay código, tampoco soporta transacciones ACID o de múltiples documentos, pero normalmente se resuelve definiendo un modelo donde el documento contenga toda la información necesaria para no necesitar bloquear más que el documento en cuestión.

## Comunicación entre aplicaciones

Realmente ya se está produciendo un cambio de modelo, las bbdd NoSQL, javascript, nodejs y Json, son los principales causantes de este cambio. 

La necesidad de comunicar datos entre distintos sistemas nos ha llevado desde de los complejos sistemas de objetos distribuidos como **Corba** [[(ref 5)|Programación-Orientada-a-Datos-Estructurados#referencias]], a los servicios webs con sus esquemas xml (más accesibles) y finalmente el entorno de la web ha llevado la simplificación al extremo con los servicios REST [[(ref 6)|Programación-Orientada-a-Datos-Estructurados#referencias]].

La serialización de JSON se está imponiendo como método de transferencia de información gracias a Javascript y a librerías como la de **[[Newtonsoft|http://www.newtonsoft.com/json]]** en .Net usada en este proyecto.

En la programación orientada a objetos (POO) la serialización de los objetos se complica porque no solo están compuestos de datos. Y las librerías que facilitan la comunicación con los proveedores de datos también tienen sus inconvenientes como se expone en el punto anterior. 

En el modelo PODE se aísla la información en objetos Json, la ventaja de estos objetos es que pueden contener información jerarquizada que no es necesario cargar en complicadas estructuras de clases ya que el propio deserializador ofrece dinámicamente al proceso un objeto con los datos cargados. Por lo que el aumento de la complejidad del modelo de datos es transparente para el proceso de serialización.

## Programación Non-Stop (en caliente)

Las funciones anónimas y las expresiones LAMBDA [[(ref 6)|Programación-Orientada-a-Datos-Estructurados#referencias]] suelen ser complicadas de entender y requieren un esfuerzo adicional aumentando el coste del mantenimiento, por lo que el reto en APODE ha sido conseguir el mismo efecto sin incurrir en el coste que, a largo plazo, tiene el código excesivamente complejo.

Para ello se utiliza la potencia de **[[Visual Studio|https://www.visualstudio.com/]]** que posee un gran depurador, un buen inspector de variables y un versátil módulo de ejecución en tiempo real desde línea de comandos, entre otros, para agilizar la programación.

La habilidad de “**editar y continuar**” de Visual Studio ha sido la clave para conseguir programar en caliene. ¿Cómo? Eliminando la “necesidad” de crear funciones. Cada proceso tiene asociado un ID por lo que se pueden crear procesos dinámicamente y escribir su código (sin volver a compilar) utilizando “cases” en lugar de funciones.


## Referencias en Wikipedia

1. [[Programación orientada a objetos|https://es.wikipedia.org/wiki/Programaci%C3%B3n_orientada_a_objetos]].
2. [[NoSQL|https://es.wikipedia.org/wiki/NoSQL]]
3. [[SQL|https://es.wikipedia.org/wiki/SQL]]
4. [[JSON|https://es.wikipedia.org/wiki/JSON]]
5. [[Corba|https://es.wikipedia.org/wiki/CORBA]]
6. [[Servicios REST|https://es.wikipedia.org/wiki/Representational_State_Transfer]]
7. [[funciones anónimas (Lambda)|https://en.wikipedia.org/wiki/Anonymous_function]]