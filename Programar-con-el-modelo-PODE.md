
Para programar aplicaciones en APODE hay que realizar dos tareas bien diferenciadas: 
- Describir la aplicación
- Escribir el código necesario para nuestra aplicación 

## Describir la aplicación

En el modelo PODE se diferencia claramente los datos de la lógica de la aplicación. Los datos se almacenan en documentos Json y la lógica de la aplicación también se define en este formato.

La carpeta del proyecto "AppData" incluye varias carpetas:
 - Data: guarda los documentos de datos (si no se usa una bbdd orientada a documentos como MongoDB)
 - Debug: guarda las trazas del manejador de depuración.
 - Errors: guarda las excepciones producidas por los programas y por el manejador de vistas
 - Processes: Almacena jerarquicamente los procesos
 - Programs: Almacena jerárquicamente los programas siguiendo la estructura lógica de la aplicación
 - Schemas: guarda los esquemas Json de validación de las entidades usadas
 - Temp: almacenamiento temporal (opcional)
 - Views: Almacena las jerárquicacmente las vistas siguiendo la estructura lógica de la interfaz de usuario

En el apartado [[Entidades de APODE|Programar-con-el-modelo-PODE#entidades-de-apode]]
 
## Lógica de la aplicación

Todo el código de la aplicación se encuentra en la función “execute_process” del fichero “CLogic.cs”

Un “switch case” se encarga de ejecutar el código del proceso activo. Esto es así para aprovechar la funcionalidad “**editar y continuar**” de Visual Studio. Pues esta funcionalidad no permite alterar la estructura de clases ni las funciones en tiempo de depuración. 

Para facilitar la programación de los procesos se proporciona acceso a los siguientes objetos:

1. **sys** (CSystem): proporciona acceso a 
    * las variables globales de la aplicación (CGlobals), también accesible desde el objeto **Globals**
    * el manejador de mensajes de excepciones (TErrors), también acesible desde el objeto  **errors**
    * el manejador log de depuración (TDebug), también accesible desde el objeto **debug**
2. **vm** (CViewsManager): gestor de vistas, facilita la creación y destrucción de vistas.
3. **prc** (TProcess): acceso al descriptor de proceso en ejecución
4. **view** (CView): proporciona funcionalidad para gestionar controles:
    * Gestión de controles, propiedades y eventos. Acceso por nombre y guid.
    * Acceso al diccionario de variables de la vista
5. **event_desc** (CEventDesc): acceso a la información del evento:
    * información de la vista que lanzó el evento
    * información del control: nombre y 
6. **fireCtrl** (object): control que lanza el evento
7. **args** (object[]): objetos resultantes de lanzar el evento del control gráfico.
8. **mainCtrl** (Control); Control principal (Main form ó User control) de la vista que lanzó el evento.
9. **fireCtrl** (Control); Control que lanza el evento (equivalente a event_desc.fireCtrl)
10. **args** (object[]); objetos resultantes de lanzar el evento del control gráfico (equivalente a event_desc.args).


## Vistas en APODE

Una aplicación en APODE tiene un único punto de entrada proporcionado por la vista “MainView”. Esta vista normalmente debería mantenerse en memoria mientras la aplicación está activa. Y da soporte a las variables globales que se necesiten mantener en la aplicación.

Las vistas hijas creadas tienen a su vez un diccionario de variables que facilita la interacción entre los programas que se ejecutan dentro en esta vista, cuando la vista hija se cierra se elimina el diccionario de variables.

Cada vista está definida en un fichero JSON que contiene la descripción de los controles de usuario que se podrán cargar en ella. El proceso de carga de la vista es el siguiente:
+ carga del control principal de la vista (cuyo nombre coincide con el de la vista) 
+ carga de los controles hijos contenidos en la propiedad “controls*” de cada control, de sus propiedades y sus eventos**

*Los controles que no se cargan al inicio porque no tienen un padre asociado (en “controls”), se pueden cargar dinámicamente usando la funcionalidad proporcionada por la clase CView.

**Los eventos se relacionan internamente con el programa que ejecutarán y cuando se lanzan de pasan dinámicamente los argumentos del evento al programa ejecutado.


## Programas y procesos en APODE

El programa descrito en JSON contiene la lista de procesos / programas a ejecutar 

Para alterar el flujo del código no existen condicionales ni bucles, todo se puede resolver con llamando usando tres opciones de sistema:


+ El programa  “call” permite lanzar un programa dentro de otro. La funcionalidad está accesible dentro de CLogic.cs y permite un modificador, el sufijo: “&” que encola la ejecución del programa al final del que está en curso.
+ El método “sys.ForceExit” dentro de algún proceso, fuerza la detención de un programa al finalizar la ejecución del proceso actual. Si se ejecutarán los programas ya encolados.
+ El programa “cron”: ejecuta un programa cada n milisegundos. 


## Entidades de APODE

Permitir aportar información a determinadas entidades ayuda a enriquecer el sistema, facilitando por ejemplo tareas transversales como la trazabilidad, el control de excepciones, los análisis previos a la ejecución y las analíticas para la eficiencia del código entre otros.

Los descriptores de las entidades se deben jerarquizar siguiendo el esquema desarrollado en el análisis funcional inicial. De manera que el resultado de dicho análisis se materialice en el germen de la aplicación.


### Programas

Se usa para describir la lógica de la aplicación a alto nivel, la organización jerárquica es libre. Un posible esquema sería el siguiente:

- Nombre del módulo
  - Nombre de la funcionalidad
    - Nombre del programa
      - Nombre de la sub-funcionalidad
    - Nombre del programa


Toda la información añadida a esta estructura será accesible desde cada proceso:
```
{
  "$schema": "..\\Schemas\\Schema_base_program.json",
  "Name": "program name",
  "Parallel_execution": false,
  "Description": "description",
  "Variables": [ “var1”, “var2”, ... ],
  "Configuration": { “parametro1”: “valor1”,... },
  "Logic": [
    {
      "Namespace": "",     
      "Guid": "",
      "Configuration": { },
      "Inputs": { },
      "Outputs": { "result" }
    }
  ]
}
```

El campo “Variables” es un diccionario que facilita la comunicación entre los procesos. Y “Logic” mantiene una lista de procesos que se ejecutarán en el orden establecido. 


### Procesos

El proceso es la unidad básica y estará asociada a su código por el Guid.

La descripción de las entradas y salidas permite realizar análisis previos para evitar inconsistencia de datos. En este caso el sufijo “-” en una variable indicará la obligatoriedad de la existencia de la misma.
```
{
  "$schema": "..\\Schemas\\Schema_base_process.json",
  "description": "",
  "processes": [
    {
      "Guid": "unique id",
      "Name": "name of process",
      "Description": "description of process",
      "Version": "1.0",
      "Configuration": [ ],
      "Default_Configuration": [ ],
      "Inputs": [ ],
      "Outputs": [ ]
    }
  ]
}
```


### Vistas

Se usan para describir la estructura de la interfaz de usuario. La organización jerárquica es libre. Un posible esquema sería el siguiente:

- Nombre del módulo
    - Nombre de la ventana principal
      - Nombre de la vista
      - Ventana hija
        - Nombre de la vista

El proceso puede acceder en todo momento a la vista activa, sus variables y controles. También puede acceder al resto de vistas cargadas.
```
{
  "$schema": "..\\Schemas\\Schema_base_control.json",
  "description": "view description",
  "Variables": [ “var1”, ...  ],
  "Controls": [ “guid_control_1”, ... ]
}
```
Las vistas proporcionan un diccionario de variables accesible a todos los programas que facilita la interacción entre los mismos.


### Controles

El motor de la interfaz de usuario carga dinámicamente los controles, por lo que una vez cargados para ganar en velocidad es aconsejable no eliminarlos sino ocultarlos y recargar su contenido si es necesario.
El tipo del control puede hacer referencia a librerías externas que se cargarán dinámicamente.
Las propiedades de los controles están mapeadas dinámicamente, por lo que cualquier propiedad existente en el control se puede indicar y se aplicará en la creación del control.
```
{
  "Guid": "Control_guid",
  "Type": "Form",
  "Description": "description text",
  "Version": "1.0",
  "Configuration": {        
    "MinimumSize": {
      "Width": 45,
      "Height": 280
    },
    "FormBorderStyle": 0,
    "TopMost": false // Show over all
  },
  "Controls": [ child_controls_guids ],
  "Events": {      
    "Load": "MainApp.LoadApp",
  }
}
```

