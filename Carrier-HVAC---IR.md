use hvac1 branch to build special version of firmware for carrier IR control .

to control my old Surrey HVAC , that follows Carrier IR codes , this code was modified to accept mqtt commands.
The code is 32 bits long , first and second byte are address related ( byte 0 and 1) , in this case B335
byte2: high nible 9 = mode/fan/temp, A= power ON , D = power off , E= timer .
byte2: low nible  Temperature ( see table and coding below)
byte3: high nible = Mode ( see table)
byte3: low nible = Swing ( F = on , 2 = off ).

Address					
0	1	2		3	
H	L	SPECIAL	TEMP	MODE	SWING
See the list of commands included : 

he remote control has this identification: 42QG5A55970
the indoor unit can be 619EGX0090E0 or 619EGX0120E0 or 619EGX0180E0 or 619EGX0220E0

in case it would be useful here is additional information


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

thanks to crankyoldgit  for his support on the IR library to include Carrier protocol.

https://github.com/markszabo/IRremoteESP8266/issues/385