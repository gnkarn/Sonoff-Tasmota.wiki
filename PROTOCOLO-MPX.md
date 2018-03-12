MPX es un protocolo de alarmas , en este caso se descodifica este protocolo para poder utilizar la red de sensores y así utilizarla para varios otros propósitos relacionados con la automatizacion del hogar.

## PROTOCOLO MPX
* numero de bits 16
* tipo asincrónico 
* código de bit , Mark and Space
* tiempo total de bit = tMark + Tspace = 4500us
* Codigo de bit 1 : mark largo = 3000 us
* coding de bit 0: mark corto = 1500 us

secuencia del frame space+mark x 16 , mas un space corto como footer al finalizar
Tiempo del frame completo ( 33 estados : 16x2 +1) = 76ms

La señal desde el sensor  es de aprox 6 a 8volts de pico , y por lo tanto se acondiciona a 3,3v , con un divisor resistivo, y en otro caso he usado un 4051 para obtener una mejor calidad de señal y también independizarme de posible variaciones en la señal cruda de la red de sensores.


![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/mpx_trama.jpg)

ESP antes de la modificacion
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/esp12-suelto.jpg)

ESp instalado en su "break out board" 
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/esp12-armado.jpg)
placa con fuente de alimentacion , y circuito para acondicionar la señal a 3.3v

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/placaEsp12-Front.jpg)

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/placaEsp12-back.jpg)

Sensor ya armado listo para montar:
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/sensoresp12-mpx.jpg)

Al detectar movimiento en cualquier zona , el ESP tambien lo indica con su led.

### Connexion de la salida MPX al decodificador ESP12F
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/pirMPX.jpg)
## Configuracion del modulo 

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/mpx-config.jpg)