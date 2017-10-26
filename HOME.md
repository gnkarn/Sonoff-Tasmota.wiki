Welcome to the Sonoff-Tasmota wiki!
Mis notas para configuración de los componentes : sonoff basic , node-red, home assistant .
WIKI original : [WIKI original](https://github.com/arendst/Sonoff-Tasmota/wiki)

NODE-RED
comandos : 
**Para cambio de estado**
topic cmnd/sonoff/power
payload : debe ser 1 para on y 0 para off

para toggle , se puede usar 
topic cmnd/sonoff/toggle

**Pedido de estado del sonoff**
cmnd/sonoff/status
cuyo input sera por ejemplo un boton, o un time stamp interval

[Como crear un grafico en el dashboard](https://github.com/gnkarn/Sonoff-Tasmota/wiki/Como-crear-un-grafico-en-el-dashboard)

     