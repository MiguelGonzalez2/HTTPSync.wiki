# Socket library

***
`This wiki page is pending translation from its spanish original.`
***

La librería de sockets se ha implementado en el fichero _libsocket.c_. Ha sido diseñada para evitar tener que tratar con funciones de red (como _accept_ o _socket_) en el resto de módulos, dado que estas funciones conllevan incluir bastantes cabeceras y trabajar con tipos de datos propios de las mismas, lo cual oscurece el código. La idea es proveer una interfaz sencilla de usar para trabajar con los sockets. Esto se consigue con las siguientes primitivas:

1. **_socket_server_init()_**: A partir de una dirección IP, un puerto y el tamaño de la cola de _listen_, realiza todas las llamadas para abrir un servidor TCP en esa dirección y puerto, y devuelve el descriptor de fichero que usarán las demás funciones de la librería. Así, desde fuera, se consigue que el servidor sea simplemente un entero, y no hay que trabajar con estructuras ni realizar varias llamadas a distintas funciones.
2. **_socket_accept()_**: Recibe el descriptor del servidor, se bloquea hasta que alguien se conecte al mismo, y devuelve un descriptor que se asocia a la conexión entrante. Es simplemente una interfaz más sencilla para _accept()_. También permite obtener la IP y puerto del cliente que realiza la conexión, si se desea, como enteros.
3. **_socket_send()_** y **_socket_receive()_**: Permiten enviar o recibir una cantidad arbitraria de datos del socket. Hemos decidido que internamente estas funciones envíen o reciban en _chunks_ ("trozos") para evitar el llenado del buffer del socket, así como para evitar reservar grandes cantidades de memoria. El tamaño del trozo lo dictamina la macro CHUNK_SIZE.
4. **_socket_close()_** simplemente envuelve a la función _close()_. Su finalidad es ocultar la implementación de este módulo al exterior.

[Página principal](home)