# Config file management module

*** 
`This wiki page is pending translation from its spanish original.`
***

En este módulo, implementado en el fichero _configFile.c_, se incluye la función _ini_config_file()_ y _free_config_file()_ encargadas de inicializar la estructura que guarda toda la información del fichero y de liberar correctamente la memoria reservada para ésta. En el módulo también se encuentran los _geters_ necesarios para extraer la información guardada en la estructura. Los parámetros parseados del fichero de configuración son los siguientes:

1. *server-root* : La ruta, relativa a la ubicacion del ejecutable, donde se almacenarán los objetos de la web. El servidor nunca devolverá objetos que se encuentren por encima de esta ruta.
2. *max-clients* : Numero máximo de clientes que se pueden conectar simultáneamente en un momento dado. Si se conectan más, la conexión se rechazará o se mantendrá en espera hasta que finalicen las existentes.
3. *listen-port* : Número de puerto en el que escuchará el servidor. Debe ser un puerto que no se encuentre en uso. Por defecto, será el 8080.
4. *server-signature* : Nombre del servidor que se incluirá en las cabeceras de respuesta.
5. *daemon-mode* : Determina si el servidor se ejecuta en la terminal (0) o como demonio (1). En cualquier caso, la salida se imprimirá en el _syslog_ del sistema.
6. *listen-queue* : Numero de conexiones entrantes que se mantendrán en espera en caso de que se haya alcanzado el valor _max-clients_. El resto se rechazarán.
7. *read-timeout* : Si una conexión con un cliente que ha sido aceptada no responde durante el número de segundos que se indican aquí, se devolverá una respuesta _408 request timeout_.

## La función ini_config_file()

Esta es la función principal del módulo: la encargada de crear la estructura que contiene los datos de configuración y de rellenar los datos de ésta. Si el parseo falla hemos decidido que el programa siga corriendo con unos por defecto. Esto es lo que realiza la función:

1. Se reserva memoria para la estructura.
2. Se inicializa a unos datos por defecto especificadados en la cabecera por si el parseo del fichero falla. Estos son los valores por defecto:
    * *server-root* : htmlfiles/
    * *max-clients* : 10
    * *listen-port* : 8080
    * *server-signature* : ServerRedes
    * *daemon-mode* : 1
    * *listen-queue* : 5
    * *read-timeout* : 10
3. Haciendo uso de la librería libconfuse se intenta parsear el fichero server.conf para rellenar los datos. Si alguno de estos datos no se consigue parsear o ni siquiera se encuentra el fichero server.conf no resulta en error ya que habrá unos datos rellenados por defecto.


[Página principal](home)