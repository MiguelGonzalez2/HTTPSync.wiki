# Main server module

***
`This wiki page is pending translation from its spanish original.`
***

En este módulo, implementado en el fichero _server.c_, se incluye la función _main()_ del servidor, que se encarga de usar los demás módulos para hacer funcionar el programa, y la función _thread_work()_, que es la función principal de cada hilo, y también se vale del resto de componentes del programa para dar la funcionalidad deseada.

## La función main()

El código de esta función da una buena idea del funcionamiento del servidor a muy alto nivel, dado que simplemente se invocan los procedimientos de otros módulos. Esto es lo que realiza:

1. Se parsea el fichero de configuración para obtener los valores de los parámetros configurables que se usarán durante la ejecución.
2. Se pasa el servidor a modo demonio, si así se ha configurado.
3. Se enmascara la señal de cierre, SIGINT. Esto se hace para que los hilos que vamos a abrir a continuación no puedan capturarla en lugar del programa principal. También se le asocia un manejador que simplemente activa una variable global que representa el cierre del programa.
4. Se abre el servidor con una llamada a [server_init()](libsocket).
5. Se abre el _pool_ de hilos con una llamada a [pool_th_ini()](libpoolthread).
6. Con _sigsuspend()_, se bloquea el hilo principal, desenmascarando SIGINT. El servidor ya está ejecutándose, y lo hará hasta la recepción de esta señal.
7. Tras recibir la señal, se ordena a los hilos que paren y se espera a su cierre y limpieza correctos. Los hilos terminarán de procesar peticiones, así que el cierre puede no ser inmediato (como máximo, tanto como indiquen los timeouts).
8. Se liberan los recursos y se sale.

## La función thread_work()

Esta es la función que realizan los hilos continuamente. Hace lo siguiente:

1. Se acepta una conexión. Una vez aceptada, el hilo pasa a ser _no cancelable_, y por tanto el servidor no puede cerrarse hasta que termine la gestión de esa conexión (esto lo hacemos así porque al haber temporizadores en todos los procesos susceptibles de bloqueo, podemos asegurarnos de que acabará "pronto").
2. Se ajusta el temporizador para la conexión.
3. Se lee una petición de la conexión.
4. Si la petición se ha podido leer, se procesa y se envía la respuesta. A continuación, se vuelve al paso 3, a no ser que la petición entrante contuviese la cabecera _Connection: close_, como indica el estándar. En este último caso se cierra la conexión y se vuelve al paso 1.
5. Si la petición no se ha podido leer (por un error interno, no es el flujo normal), se cierra la conexión y se vuelve al paso 1.
6. Si saltó el temporizador de lectura (el otro extremo no responde), se informa al cliente de que se va a cerrar la conexión, mediante un paquete _Request Timeout_ con la cabecera _Connection: close_, como indica el estándar, y se cierra la conexión, volviendo al paso 1.

[Página principal](home)