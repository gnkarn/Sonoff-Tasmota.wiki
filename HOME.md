Welcome to the Sonoff-Tasmota wiki!
Mis notas para configuración de los componentes : sonoff basic , node-red, home assistant .
WIKI original : [WIKI original](https://github.com/arendst/Sonoff-Tasmota/wiki)

MPX es un protocolo de alarmas , en este caso se descodifica este protocolo para poder utilizar la red de sensores y así utilizarla para varios otros propósitos relacionados con la automatizacion del hogar.

## PROTOCOLO MPX
numero de bits 16
tipo asincrónico 
código de bit , Mark and Space
tiempo total de bit = tMark + Tspace = 4500us
Codigo de bit 1 : mark largo = 3000 us
coding de bit 0: mark corto = 1500 us

secuencia del frame space+mark x 16 , mas un space corto como footer al finalizar
