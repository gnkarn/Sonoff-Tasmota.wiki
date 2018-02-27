-![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/tasmota-flow.jpg)

De mayor a menor , el código comienza su ejecución en el file sonoff.ino
Aqui corre el Loop() donde se llama a la función StateLoop() , responsable de ejecutar procesos con distinta frecuencia.

En loop que se ejecuta 10 veces por segundo se llama a la función que verifica si ha llegado un frame para decodificar y en caso que el mismo se corresponda con un "formato" de protocolo MPX, entonces continua su descodificación y finalmente el envío del mensaje Mqtt indicando cual es la Zona ( código) detectado.

