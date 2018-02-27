Welcome to the Sonoff-Tasmota wiki!
Mis notas para configuración de los componentes : sonoff basic , node-red, home assistant .
WIKI original : [WIKI original](https://github.com/arendst/Sonoff-Tasmota/wiki)

La libreria de IR , ha sido modificada para acomodar el protocolo de un antiguo split Surrey que tiene electronica de Carrier , y también otra version  desarrollada para descodificar un protocolo digital que no proviene de infrarrojo, sino directamente una señal via cable ( par trenzado ) , y dado que esta libertaria esta pensada para descodificar señales midiendo los intervalos de tiempo entre estados bajos y altos , especificando el formato que tiene el frame donde se insertan los bits de datos , es que me pareció la mejor herramienta ( que yo conozco ) , para poder hacerlo . Y el otro motivo es que esta libertaria es considerada en las dos implementaciones que mas me han interesado para instalar en dispositivos finales de automación basados en ESP8266 ( Tasmota y Spurna) .

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/mpx_trama.jpg)

ESP antes de la modificacion
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/esp12-suelto.jpg)

ESp instalado en su "break out board" 
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/esp12-armado.jpg)
placa con fuente de alimentacion , y circuito para acondicionar la señal a 3.3v

https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/placaEsp12-Front.jpg

https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/placaEsp12-back.jpg

Sensor ya armado listo para montar:
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/sensoresp12-mpx.jpg)

Aldetectar movimiento en cualquier zona , el ESP tambien lo indica con su led.
