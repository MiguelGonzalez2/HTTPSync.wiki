# Thread pool library

*** 
`This wiki page is pending translation from its spanish original.` 
***

La librería de hilos se ha implementado en el fichero _libPoolThreads.c_. Ésta se ha desarrollado para abstraer todo el trabajo de threads (evitando llamadas directas al SO) y permitir tener inicializada una pool de threads desde el principio de la ejecución. Esto se consigue con las siguientes primitivas:

1. **_pool_th_ini()_**: Esta función se encarga de inicializar la estructura que contiene los hilos recibiendo como argumentos el número de threads a inicializar, la función que van a ejecutar dichos threads y el descriptor de fichero del server. Dicha estructura de la pool tiene los argumentos recibidos y cuantos hilos están siendo usados, lo cual no usamos pero está implementado por si en el futuro se desea expander la funcionalidad del server.
2. **_pool_th_destroy()_**: Cierra y libera la memoria de la estructura creada. Para poder liberar la memoria correctamente y que valgrind no de ningún warning hacemos uso de las funciones pthread_cleanup_push y pthread_cleanup_pop.
3. **_pool_th_stop()_**: Indica a los hilos que dejen de procesar más llamadas.
4. **_pool_th_wait()_**: Espera a que todos los hilos finalicen su ejecución. Esta función usada junto con stop permite cerrar los hilos sin interrumpir drasticamente la función que están ejecutando.
5. **_pool_th_cancel_state()_**: Deshabilita el cancel mientras están procesando para no ser interrumpidas. 

[Página principal](home)