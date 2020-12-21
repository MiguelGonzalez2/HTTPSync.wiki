# HTTP Request module

***
`This wiki page is pending translation from its spanish original.`
***

Este módulo es el encargado de leer las requests, parsear la información, incluirla en la estructura request_t y pasarle la información al módulo http_reply, encargado de enviar la respuesta. Consta de una función principal _http_get_request()_ que encapsula todo el procedimiento, _http_req_destroy()_ encargada de liberar los recursos utilizados y un getter para cada elemento de la request.

## La función http_get_request()

Esta función es el núcleo principal del módulo, encargada de recibir la request usando la librería de sockets, parsear la información usando picohttparser y rellenar la estructura. La función recibe el descriptor de fichero del socket del cuál va a recibir la información y el fichero raíz del servidor. La estructura contiene los siguientes parametros:
  * _method_: Contiene el método que está usando la request con la llamada a _socket_receive_.
  * _path_: Contiene el path del fichero que solicita o null si no se solicite ningún recurso.
  * _args_: Contiene los argumentos que se pasan en la url del GET o en body del POST.
  * _ifModifiedSince_: Si está el header _If-Modified-Since_ contiene la última fecha en la que recibió el recurso que esta volviendo a solicitar.
  * _errorType_: Puede contener los siguientes valores:
    * _OK_: Si todo se procesa correctamente.
    * _RequestTooLong_: Si la request supera el tamaño máximo que hemos permitido (2048 bytes).
    * _BadRequest_: Si surge cualquier otro error al intentar parsear la request.
    * _NotModified_: Si no es necesario enviar el recurso solicitado porque no ha sido modificado.
  * _connection_: Puede contener los siguientes valores:
    * _Open_: Si piden seguir manteniendo la conexión.
    * _Close_: Si indican que se quiere cerrar la conexión
    * _TimedOut_: Si se sobrepasa el timpo máximo.

1. Se reserva memoria para la estructura request_t.
2. Usando la librería de sockets obtenemos la request. 
3. Si esta es muy larga ponemos errorType a RequestTooLong.
4. Usamos la librería picohttpparser (especificamente la función phr_parse_request) para obtener los datos de la request.
5. Si el método es POST o GET extraemos los argumentos (si hay) de manera distinta y los retiramos de path en el caso del método GET.
6. Añadimos a la estructura el path y el método.
7. Buscamos _Connection: close_ en los headers y si lo encontramos lo metemos _connection_ y si no metemos Open.
8. Buscamos _If-Modified-Since_ en los headers y si lo encontramos añadimos la fecha a la estructura.
9. Si todo sale bien metemos en _errorType_ el valor OK.

[Página principal](home)