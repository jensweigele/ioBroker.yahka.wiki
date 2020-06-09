![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-white-02.png)

Im Beispiel handelte es sich um eine Philips Hue White E14 LED Lampe (LTW012) welcher über den [ZigBee Adapter](https://github.com/ioBroker/ioBroker.zigbee) angebunden ist.

`Service-Typ: Lightbulb`

```
Characteristic: On
InOut: ioBroker.State
 State: zigbee.0.00178801039f2fba.state
Conversion: passthrough
```

```
Characteristic: Brightness
InOut: ioBroker.State
 State: zigbee.0.00178801039f2fba.brightness
Conversion: passthrough
```

```
Characteristic: ColorTemperature
InOut: ioBroker.State
 State: zigbee.0.00178801039f2fba.colortemp
Conversion: passthrough
```

![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-white-01.png)