use hvac1 branch to build special version of firmware for carrier IR control .

to control my old Surrey HVAC , that follows Carrier IR codes , this code was modified to accept mqtt commands.

> The code is 32 bits long , first and second byte are address related ( byte 0 and 1) , in this case B335
* > byte2: high nible 9 = mode/fan/temp, A= power ON , D = power off , E= timer .
* > byte2: low nible  Temperature ( see table and coding below)
* > byte3: high nible = Mode ( see table)
* > byte3: low nible = Swing ( F = on , 2 = off ).

Address	byte 0 and 1 : HL address
	2 : Special , TEMP
 	3 : MODE , SWING	

See the list of commands included : 

the remote control has this identification: 42QG5A55970
the indoor unit can be 619EGX0090E0 or 619EGX0120E0 or 619EGX0180E0 or 619EGX0220E0

## IR Frame definition 
it is not exacly a NEC code but is very similar , where  mark is 560 ms , Header is 16 x marks = 8960 ms and 8 x space = 4230 ms, then 32 bits , a mark , and a 20088 ms space a new header ,32 Bits with inverted data , mark .

DAta timings are aproximately : 
1 = 628, -1312 ms
0 = 628 ,-528

## IR Command codes 
code were decoded with by using the long_ir.ino arduino sketch .
see: http://www.analysir.com/blog/2014/03/19/air-conditioners-problems-recording-long-infrared-remote-control-signals-arduino/

mode | temp | fan | swing | code
-- | -- | -- | -- | --
RECIRC |   | MAX | ON | B335992F
RECIRC |   | 4 | ON | B33599CF
RECIRC |   | 2 | ON | B335994F
RECIRC | 19 | A | OFF | B3359982
RECIRC |   | MAX | OFF | B3359922
RECIRC |   | 4 | OFF | B33599C2
RECIRC |   | 2 | OFF | B3359942
FRIO | 19 | A | ON | B335946F
FRIO |   | MAX | ON | B335949F
FRIO |   | 4 | ON | B335941F
FRIO |   | 2 | ON | B33594EF
FRIO |   | A | OFF | B3359462
FRIO |   | MAX | OFF | B3359492
FRIO |   | 4 | OFF | B3359412
FRIO |   | 2 | OFF | B33594E2
HUMEDAD |   | 2 | ON | B33594AF
HUMEDAD |   |   | OFF | B33594A2
VENT |   | MAX | ON | B3359932
VENT |   | 4 | ON | B33599DF
VENT |   | 2 | ON | B335995F
VENT |   | MAX | OFF | B3359932
VENT |   | 4 | OFF | B33599D2
VENT |   | 2 | OFF | B3359952
CALOR |   | A | ON | B33594BF
CALOR |   | MAX | ON | B335940F
CALOR |   | 4 | ON | B33594FF
CALOR |   | 2 | ON | B335947F
CALOR |   | A | OFF | B33594B2
CALOR |   | MAX | OFF | B3359402
CALOR |   | 4 | OFF | B33594F2
CALOR |   | 2 | OFF | B3359472

	
Fast cool	B335929F
Fast heat	B335950F
timer on 1	B335E93F
timer off 1	B335E49F

* Temperature digit :
* 9X9F	X =	TEMP
* 	4	19
* 	C	20
* 	2	21
* 	A	22
* 	6	23
* 	E	24
* 	1	25
* 	9	26
* 	5	27
* 	D	28
* 	3	29
* 	B	30
*   temp is coded in LSB first

* ``> 19C is 0x2 / 0b0010 (LSB)  or  0x4 / 0b0100 (MSB)``
* ``> 20C is 0x3 / 0b0011 (LSB)  or  0xC / 0b1100 (MSB)``
* ``> 21C is 0x4 / 0b0100 (LSB)  or  0x2 / 0b0010 (MSB)``
* ``> 22C is 0x5 / 0b0101 (LSB)  or  0xA / 0b1010 (MSB)``
* ``> 23C is 0x6 / 0b0110 (LSB)  or  0x6 / 0b0110 (MSB)``
* ``> 24C is 0x7 / 0b0111 (LSB)  or  0xE / 0b1110 (MSB)``
* ``> 25C is 0x8 / 0b1000 (LSB)  or  0x1 / 0b0001 (MSB)``
* ``> 26C is 0x9 / 0b1001 (LSB)  or  0x9 / 0b1001 (MSB)``
* ``> 27C is 0xA / 0b1010 (LSB)  or  0x5 / 0b0101 (MSB)``
* ``> 28C is 0xB / 0b1011 (LSB)  or  0xD / 0b1101 (MSB)``
* ``> 29C is 0xC / 0b1100 (LSB)  or  0x3 / 0b0011 (MSB)``
* ``> and``
* ``> 30C should be 0xD / 0b1101 (LSB)  or  0xB / 0b1011 (MSB)``

files changed: 
* IRremote
* xdrv.irremote.ino
* irremoteEsp8266.h 

carrier is code 37 ,
it is very important that enum ( order ) on IRremoteEsp8266.h ( enum decode type )and xdr_irremote.ino (KirRemoteProtocols[]) are exacly with the same order , otherwise codes will not match.
IRsend.cpp , added protocol 15 = CARRIR_AC

## HASS configuration 
 i used HVAC platform and Climate component , but in the end i found much more practical to make use of the generic_thermostat platform, as it implement a controller that i can use to trigger cooling on and off automatically based on the actual temp and the set point.

The control uses an enable command : send ON+ventilation command
disable : sends OFF command
The automatic generic thermostat , configured as HVAC , will send a cool to 17c ( it can be any temp cool enough to guarantee cooling), and will send a ventilation ( no cooling) when it is over the set point .
The hysteresis or dead band is adjustable at the component level.

Still, to configure on HASS, is how to modify swing , and ventilation sets  while keeping everithing else unchanged ( as the hvac will send the complete desired state each time, so this would require reading the last sent command , performing some masking and recomposing the code .

# MQTT commands
the ON command will look : cmnd/hvac_1/Irsend {"Protocol": "CARRIER_AC","Bits":32,"data":3006638418} 

***
| POWER | MODO    | mqtt | VENT | decimal    | c1   |
|-------|---------|------|------|------------|------|
| mode  | heat    |      | 2    | 3006633074 | 9472 |
|       |         |      |      | 3006633087 | 947F |
|       |         |      | 4    | 3006633202 | 94F2 |
|       |         |      |      | 3006633215 | 94FF |
|       |         |      | A    | 3006633138 | 94B2 |
|       |         |      |      | 3006633151 | 94BF |
|       |         |      | MAX  | 3006632962 | 9402 |
|       |         |      |      | 3006632975 | 940F |
|       | cold    | 1    | A    | 3006633071 | 946F |
|       |         |      | 2    | 3006633186 | 94E2 |
|       |         |      |      | 3006633199 | 94EF |
|       |         |      | 4    | 3006632978 | 9412 |
|       |         |      |      | 3006632991 | 941F |
|       |         |      | A    | 3006633058 | 9462 |
|       |         |      | MAX  | 3006633106 | 9492 |
|       |         |      |      | 3006633119 | 949F |
|       | HUMEDAD |      | 2    | 3006633135 | 94AF |
|       | RECIRC  |      | 2    | 3006634306 | 9942 |
|       |         |      |      | 3006634319 | 994F |
|       |         |      | 4    | 3006634434 | 99C2 |
|       |         |      |      | 3006634447 | 99CF |
|       |         |      | A    | 3006634370 | 9982 |
|       |         |      | MAX  | 3006634274 | 9922 |
|       |         |      |      | 3006634287 | 992F |
|       | VENT    | 1    | 4    | 3006634463 | 99DF |
|       |         |      | 2    | 3006634322 | 9952 |
|       |         |      |      | 3006634335 | 995F |
|       |         |      | 4    | 3006634450 | 99D2 |
|       |         |      | MAX  | 3006634290 | 9932 |
| off   | RECIRC  | 1    | A    | 3006650767 | D98F |
| ON    | RECIRC  | 1    | A    | 3006638418 | A952 |

thanks to crankyoldgit  for his support on the IR library to include Carrier protocol.
https://github.com/markszabo/IRremoteESP8266/issues/385