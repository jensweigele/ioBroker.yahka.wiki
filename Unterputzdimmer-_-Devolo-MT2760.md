Im Beispiel handelte es sich um einen Devolo Unterputz-Dimmer (MT2760) welcher über den Z-Wave Adapter angebunden ist.

`Service-Typ: Lightbulb` 

```
Characteristic: Brightness
InOut: ioBroker.State.Defered
 State: zwave.0.NODE39.SWITCH_MULTILEVEL.Level_1
Conversion: passthrough
```

```
Characteristic: On
InOut: ioBroker.State.Defered
 State: zwave.0.NODE39.SWITCH_BINARY.Switch_1
Conversion: passthrough
```

![](https://nh.loggn.de/yahka-wiki/lightbulb-dimmer-devolo-01.png)