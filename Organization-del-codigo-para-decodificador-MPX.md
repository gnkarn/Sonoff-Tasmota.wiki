-![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/tasmota-flow.jpg)

De mayor a menor , el código comienza su ejecución en el file sonoff.ino

primero corre la función para inicializar el sistema , **setup()**

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/setup-flow.jpg)

El decodificador MPX se relaciona con el descodificador IR , solo porque he decidido utilizar su lógica , ya que esta muy bien integrado en el firmware de tasmota , y esto facilita el poder utilizar el resto de las capacidades ya desarrolladas en el mismo.

se inicializa la funcion para **generar una interrupción** al detectar un cambio de estado ( CHANGE) , y llamar a la rutina de interrupción .
En esta rutina se miden los tiempos de  los estados en alto y bajo , para guardarlos en un buffer que luego sera el analizara el decodificador .

Luego corre el **Loop()** donde se llama a la función **StateLoop()** , responsable de ejecutar procesos con distinta frecuencia.

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/loop-flow.jpg)


En el loop que se ejecuta 10 veces por segundo se llama a la función que verifica si ha llegado un frame para decodificar y en caso que el mismo se corresponda con un "formato" de protocolo MPX, entonces continua su decodificación y finalmente el envío del mensaje Mqtt indicando cual es la Zona ( código) detectado.

Para detectar si el código recibido se corresponde con el protocolo MPX es que la función **MatchData** compara los tiempos de la secuencia en el buffer, con los tiempos std de un uno, un cero, y el Footer ( no hay header)  y el formato de un frame MPX .

Los codigos de zona se definen en IRrecvMpx.ino

`uint8_t DetectAlarmZone(uint64_t zone){`

        if (zone == 0x9665) return 6; // dormitorio
        if (zone == 0x9653) return 5; // escritorio
        if (zone == 0x1640) return 4; // habitation ppal
        if (zone == 0x9630) return 3; // liv/coc
        if (zone == 0x9653) return 2; // patio
        if (zone == 0x1615) return 1; // entrada
        if (zone == 0x17F5) return 31; // despensa
        return 0;
}

## Formato del mensaje generado mensaje generado 

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/mpx-mqtt.jpg)

En este caso mientras todos los sensores están inactivos, la respuesta es "0" , y luego al activarse , el numero de la zona va al Dato del mensaje JSON .