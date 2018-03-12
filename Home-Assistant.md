# Configuration en home assistant

El decodificador utiliza el código de tasmota para generar un mensaje mqtt cada vez que recibe un código valido, ese código es filtrado para reaccionar solo a aquellos generados por la detección de movimiento de cualquiera de los PIR.
Esta es la parte que no coincidira con la rama principal de tasmota , dado que es especifica del decodificador MPX .

En primer lugar se configura cada sensor de movimiento como un sensor binario en HASS

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/hass-pirBinary.jpg)

luego implementamos contadores que nos indican la cantidad de veces que se activo cada sensor durante este dia .

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/mpx/fotos/hass-pirZonas.jpg)