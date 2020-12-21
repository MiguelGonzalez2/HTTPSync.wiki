# HTTP Reply module

***
`This wiki page is pending translation from its spanish original.`
***

En este módulo se utilizan los datos provenientes del [módulo de peticiones HTTP](http-request) para construir y enviar una respuesta. Consta de una función principal _http_reply_send()_ que encapsula todo el procedimiento, y multitud de funciones auxiliares que se llaman durante la ejecución de la principal.

## La función http_reply_send()

Esta función es la única que se provee en la interfaz del módulo, y sirve para, dada una conexión y una estructura con datos de la petición, componer y enviar por la conexión una respuesta, de acuerdo a la petición. Esto es lo que realiza a alto nivel:

1. Se comprueba usando la fecha de If-Modified-Since y la última modificación si es necesario reenviar el recurso solicitado.
2. Añade a la cabecera la línea de estado. Para ello, coloca la versión _HTTP/1.1_, y un código de respuesta que puede ser:
    * 501 Not implemented si el método no está entre los disponibles.
    * 200 OK si existe el recurso solicitado o bien si se trata de una petición OPTIONS al servidor completo (que puede hacerse indicando un asterisco en el recurso, como se indica en el estándar).
    * 404 Not Found si no existe el recurso.
    * 400 Bad Request si el módulo de parseo de peticiones reportó un error.
    * 408 Request Timeout si el módulo de parseo reportó un timeout.
    * 500 Internal Server Error como respuesta por defecto en caso de que no ocurra nada de lo anterior (bajo circunstancias normales, no debe ocurrir).
    * 304 Not Modified, en caso de que el recurso no se haya modificado desde la fecha indicada en la petición.
3. Añade a la cabecera el campo _Date_ con la fecha actual en formato HTTP.
4. Añade a la cabecera el campo _Server_ con el nombre del servidor que se haya configurado.

Los pasos a continuación se realizan únicamente si el fichero existía, no se da un 304 Not Modified y la petición se refería a un recurso (es decir, no era del tipo OPTIONS a todo el servidor)

5. Se añade la fecha de última modificación en formato HTTP.
6. Se añade el tipo de contenido analizando la extensión del fichero. En este paso se detecta también si el fichero es un script, para su ejecución posterior.
7. Si se trata de un script, se ejecuta y se almacena su salida. Si no, este paso se salta.

Estos pasos se realizan siempre:

8. Se añade el campo _Content-Length:_ indicando cuanto ocupará el cuerpo de la respuesta. El valor es el tamaño del fichero o, si es un script ejecutable, el tamaño de la salida. En caso de que sea una petición OPTIONS, no se enviará cuerpo, luego vale cero. Si la petición no era correcta (estado distinto de OK), se pone a cero.
9. Se añade un CRLF final para indicar que acaba la cabecera y se envía por la conexión.
10. En caso de que hubiese que mandar un recurso, se envía.
11. En caso de que se haya ejecutado un script, se envía su salida.

Se puede indicar también, mediante un argumento de la función, si añadir la cabecera _Connection: close_. Así se puede cerrar la conexión del lado del servidor cuando suceda algún imprevisto. La cabecera _Connection: keep-alive_ no se añade nunca, dado que en el estándar de HTTP 1.1 se indica que el modo por defecto es este (esta cabecera se reserva para 1.0).

### La función exec_script()

En el caso de que el recurso solicitado sea un script, se invoca a esta función para ejecutarlo y obtener su salida. Como es una función algo más compleja, vamos a indicar por encima su funcionamiento:

1. Se abren dos _pipes_, uno destinado a enviar datos al script y otro destinado a recibir datos del script. No usaremos _popen()_ porque es unidireccional.
2. Se crea un proceso hijo con _fork()_.
3. En el proceso hijo, se utiliza _dup2()_ para redirigir la entrada y la salida del proceso a los pipes que se han creado, para que podamos comunicarnos directamente con el script. Usamos _prctl()_ para matar al proceso hijo en caso de que el servidor se cierre de manera imprevista. Finalmente, se llama a _exec()_ para reemplazar al proceso por el intérprete de _python3_ o _php_, que ejecutará el script. Aquí finaliza nuestro control sobre el proceso hijo.
4. Se envían los argumentos de entrada (parámetros GET o POST) al hijo mediante el _pipe_ que estaba redirigido a la entrada estándar.
5. Se lee el resultado del hijo por el _pipe_ que estaba redirigido a la salida. Esto se hace de manera iterativa (por si el _script_ no vuelca toda su salida de golpe), y con dos límites:
    * Temporizador impuesto por _select()_, para evitar que el hilo se bloquee si el script no responde o si su respuesta no termina por CRLF como se ha especificado.
    * Límite de tamaño de la salida, impuesto por MAX_SCRIPT_OUTPUT, para evitar que el script saque una resultado de tamaño excesivo y consuma demasiados recursos del servidor al hacer el envío. (Por ejemplo, si el script imprime un mensaje en un bucle infinito, no está bloqueando el pipe porque escribe continuamente, pero la descomunal salida colapsaría el hilo al hacer el envío de la respuesta).
6. Cuando el script saca un CRLF, se mata el proceso hijo y se limpian los recursos, finalizando la función.

[Página principal](home)