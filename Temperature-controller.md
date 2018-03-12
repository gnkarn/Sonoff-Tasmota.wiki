The controller is implemented in Home assistant
and this is how it looks : 
![](https://github.com/gnkarn/Sonoff-Tasmota/blob/hvac/fotos/AA-ctrl.jpg)

in this case , the AC is not in service, so temperature is indicating the normal ambient temp changes along time.

it has a control to turn on and off the AC ,
A Setpoint temperature control
and a mode , that is either off , or auto Cool.

With this chart in Grafana you can see how the on off control works , and the timings for cooling and "self heating"

![](https://github.com/gnkarn/Sonoff-Tasmota/blob/hvac/fotos/grafana-AA.jpg)