# Daemon module

***
`This wiki page is pending translation from its spanish original.`
***

Este módulo, implementado en el fichero _daemon.c_, contiene una única función: daemonProcess que se encarga de todo el proceso de convertir el programa a modo demonio:

1. Fork haciendo que el padre se termine. Esto hace que _init_ adopte a nuestro proceso y que la shell crea que el proceso ejecutado ha terminado lo que nos consigue que el proceso se corra en segundo plano.
2. Iniciamos nueva sesion para que si se acaba la sesión anterior el proceso no muera. 
3. Volvemos a hacer fork y a terminar al proceso padre.
4. Normalmente se cambia al directorio raíz pero no lo hemos cambiado para que el servidor encuentre los ficheros de forma relativa y no absoluta.
5. Ponemos la máscara a cero para que ningún usuario (excepto root) tenga permisos del proceso.
6. Redirigimos stdin, stdout y stderr a /dev/null ya que un daemon no interactua _directamente_ con los usuarios.

[Página principal](home)