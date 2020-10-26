![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-color-02-new.png)

Im Beispiel handelte es sich um eine _Philips Hue White & Color Ambiance E27 LED Lampe (LCT001)_ welcher über den [ZigBee Adapter](https://github.com/ioBroker/ioBroker.zigbee) angebunden ist.

***
🚨 Die Characteristics `Hue` **UND** `ColorTemperature` können aktuell nicht zusammen konfiguriert werden. Entweder man kann die Farbe steuern oder die Farbtemperatur, beides zusammen führt zu einem Anzeige Bug in HomeKit - die 6 gespeicherten Farben werden ständig überschrieben oder die Farben / Temperaturen werden nicht korrekt eingestellt. [Issue #76](https://github.com/jensweigele/ioBroker.yahka/issues/76#issuecomment-640898395)

***

Es müssen zwei Variablen / Objekte in ioBroker angelegt werden:

* varSchlafzimmerTischlampeHue
* varSchlafzimmerTischlampeSaturation

![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-color-10-vars.png)


***

`Service-Typ: Lightbulb`

```
Characteristic: On
InOut: ioBroker.State
 State: zigbee.0.0017880100d9b0aa.state
Conversion: passthrough
```

```
Characteristic: Brightness
InOut: ioBroker.State
 State: zigbee.0.0017880100d9b0aa.brightness
Conversion: passthrough
```

```
Characteristic: Hue
InOut: ioBroker.State
 State: 0_userdata.0.beleuchtung.varSchlafzimmerTischlampeHue
Conversion: passthrough
```

```
Characteristic: Hue
InOut: ioBroker.State
 State: 0_userdata.0.beleuchtung.varSchlafzimmerTischlampeSaturation
Conversion: passthrough
```

![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-color-01-new.png)