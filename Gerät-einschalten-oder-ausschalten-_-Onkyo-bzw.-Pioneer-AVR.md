Theoretisch kann man jedes Gerät, es muss nicht Z-Wave oder ZigBee sein über HomeKit gesteuert werden. Als kleines Beispiel, schalte ich hiermit meinen Pioneer AVR VSX-520 an oder aus.

`Service-Typ: Outlet`

```
Characteristic: On
InOut: ioBroker.State
 State: onkyo.0.Zone1.Power
Conversion: passthrough
```

![](https://nh.loggn.de/yahka-wiki/avr-onkyo-01.png)