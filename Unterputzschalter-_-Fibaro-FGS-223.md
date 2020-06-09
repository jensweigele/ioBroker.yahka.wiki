Im Beispiel handelte es sich um einen Fibaro Double Switch 2 (Fibaro FGS-223) welcher über den Z-Wave Adapter angebunden ist. Gleichen Vorgehen bei einen Devolo UP-Switch (MT2759) - nur einen anderen Datenpunkt. 😉

`Service-Typ: Outlet` oder `Service-Typ: Lightbulb` 

```
Characteristic: On
InOut: ioBroker.State.Defered
 State: zwave.0.NODE7.SWITCH_BINARY.Instance_1:_Switch_1
Conversion: passthrough
```

![](https://nh.loggn.de/yahka-wiki/lightbulb-fibaro-01.png)