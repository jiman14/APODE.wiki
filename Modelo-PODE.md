## Nociones básicas

Cada aplicación consta de dos partes: 
- La carpeta \AppData: que contiene las descripciones  de las entidades APODE.
- El fichero \APODE_Core\Logic\CLogic.cs: Que contiene todo el código de la aplicación, concretamente el código está dentro de la función: **execute_process***.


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
    1) carga del control principal de la vista (cuyo nombre coincide con el de la vista) 
    2) carga de los controles hijos contenidos en la propiedad “controls*” de cada control, de sus propiedades y sus eventos**

*Los controles que no se cargan al inicio porque no tienen un padre asociado (en “controls”), se pueden cargar dinámicamente usando la funcionalidad proporcionada por la clase CView.

**Los eventos se relacionan internamente con el programa que ejecutarán y cuando se lanzan de pasan dinámicamente los argumentos del evento al programa ejecutado.


## Programas y procesos en APODE

El programa descrito en JSON contiene la lista de procesos / programas a ejecutar 

Para alterar el flujo del código no existen condicionales ni bucles, todo se puede resolver con llamando usando tres opciones de sistema:


El programa  “call” permite lanzar un programa dentro de otro. La funcionalidad está accesible dentro de CLogic.cs y permite un modificador, el sufijo: “&” que encola la ejecución del programa al final del que está en curso.
El método “sys.ForceExit” dentro de algún proceso, fuerza la detención de un programa al finalizar la ejecución del proceso actual. Si se ejecutarán los programas ya encolados.
El programa “cron”: ejecuta un programa cada n milisegundos. 
