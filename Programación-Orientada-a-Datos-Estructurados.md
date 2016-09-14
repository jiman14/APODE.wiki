La **P**rogramación **O**rientada a **D**atos **E**structurados **PODE** es un modelo que plantea un cambio radical con la filosofía de la POO (programación orientada a objetos). No se trata de un modelo de programación dirigida por datos o "Data-driven programming". 

Los objetos en la POO tienen la intención de representar objetos en el mundo real, por lo que un objeto se entiende como "n conjunto de propiedades o atributos (datos) y de comportamiento o funcionalidad (métodos), los mismos que consecuentemente reaccionan a eventos" [[(ref 1).|Programación-orientada-a-estructuras-de-datos#referencias-bibliogr%C3%A1ficas]]
Sin embargo en el modelo PODE los objetos están orientados sólo a los datos.

Los métodos en PODE están aislados de los datos y se organizan en una estructura aparte de manera jerarquizada, esto que a priori podría no ser lógico, tiene muchas ventajas:

* Está enfocado al uso de base de datos de documentos
* Facilita la comunicación entre aplicaciones
* Permite la programación en caliente (sin detener el depurador)

## BBDD transaccionales vs bbdd orientadas a documentos

Los sistemas basados en bases de datos transaccionales necesitan el mantenimiento de dos sistemas en paralelo, el modelo de datos relacional y el modelo de datos lógico. Grandes librerías de acceso a datos facilitan esta tarea, pero no están exentas de complejidad, además una vez construido el modelo la modificación de éste no es trivial.

Los sistemas basados en bbdd orientadas a documentos no necesitan grandes librerías de acceso a datos, la serialización / de-serialización de **Json** [[(ref 2)|Programación-orientada-a-estructuras-de-datos#referencias-bibliogr%C3%A1ficas]] es suficiente para importar la información de forma estructurada.

Las bbdd transaccionales se han demostrado no tan eficientes cuando se trata de grandes cantidades de información y las grandes plataformas como Google, Facebook, etc. usan bases de datos sencillas y rápidas, las bbdd orientadas a objetos como **[[MongoDB|https://www.mongodb.com/es]]** son más ágiles a la hora de recuperar información, además de facilitar la escalabilidad.

Para lograr una mayor eficiencia es común usar usar procedimientos almacenados y funciones en las bbdd transacionales, y esto tiene consecuencias:
* Mantener la lógica de negocio en la bbdd dificulta la depuración y la trazabilidad de la aplicación.
* El código **SQL** [[(ref 3)|Programación-orientada-a-estructuras-de-datos#referencias-bibliogr%C3%A1ficas]] que se ejecuta en la bbdd es más restrictivo, está aislado en la bbdd y no admite parámetros complejos. 

## Comunicación entre aplicaciones

Realmente ya se está produciendo un cambio silencioso de modelo, las bases de datos orientadas a documentos, javascript, nodejs y Json, tienen buena parte de la culpa. 

La necesidad de comunicar datos entre distintos sistemas nos ha llevado desde de los complejos sistemas de objetos distribuidos como **Corba** [[(ref 4)|Programación-orientada-a-estructuras-de-datos#referencias-bibliogr%C3%A1ficas]], a los servicios webs con sus esquemas xml (más accesibles) y finalmente el entorno de la web ha llevado la simplificación al extremo con los servicios REST.

La serialización de JSON se está imponiendo como método de transferencia de información gracias a Javascript y a librerías como la de **[[Newtonsoft|http://www.newtonsoft.com/json]]** en .Net usada en este proyecto.

En la programación orientada a objetos (POO) la serialización de los objetos se complica porque no solo están compuestos de datos. Y las librerías que facilitan la comunicación con los proveedores de datos también tienen sus inconvenientes como se expone en el punto anterior. 

En el modelo PODE se aísla la información en objetos Json, la ventaja de estos objetos es que pueden contener información jerarquizada que no es necesario cargar en complicadas estructuras de clases ya que el propio deserializador ofrece dinámicamente al proceso un objeto con los datos cargados. Por lo que el aumento de la complejidad del modelo de datos es transparente para el proceso de serialización.

## Programación en caliente

Las expresiones LAMBDA suelen ser complicadas de entender y requieren un esfuerzo adicional aumentando el coste del mantenimiento, por lo que el reto en APODE ha sido conseguir el mismo efecto sin modificar la lógica de programación.

Para ello se utiliza la potencia de **[[Visual Studio|https://www.visualstudio.com/]]** que posee un gran depurador, un buen inspector de variables y un versátil módulo de ejecución en tiempo real desde línea de comandos, entre otros, para agilizar la programación.

La habilidad de “**editar y continuar**” de VS ha sido la clave para conseguir programar en caliene. ¿Cómo? Eliminando la “necesidad” de crear funciones. Cada proceso tiene asociado un ID por lo que se pueden crear procesos dinámicamente y escribir su código (sin volver a compilar) utilizando “cases” en lugar de funciones.


## Referencias

1. [[Wikipedia: Programación orientada a objetos|https://es.wikipedia.org/wiki/Programaci%C3%B3n_orientada_a_objetos]].
2. [[Wikipedia: JSON|https://es.wikipedia.org/wiki/JSON]]
3. [[SQL|https://es.wikipedia.org/wiki/SQL]]
4. [[Wikipedia: Corba|https://es.wikipedia.org/wiki/CORBA]]