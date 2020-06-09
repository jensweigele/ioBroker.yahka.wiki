Im Beispiel handelte es sich um einen Devolo Rauchmelder (MT2651) welcher über den Z-Wave Adapter angebunden ist.

`Service-Typ: LeakSensor`

```
Characteristic: LeakDetected
InOut: ioBroker.State
 State: zwave.0.NODE38.ALARM.Water_1
Conversion: passthrough
```

`Service-Typ: BatteryService`

```
Characteristic: BatteryLevel
InOut: ioBroker.State
 State: zwave.0.NODE38.BATTERY.Battery_Level_1
Conversion: passthrough
```

```
Characteristic: StatusLowBattery
InOut: ioBroker.State
 State: zwave.0.NODE38.BATTERY.Battery_Level_1
Conversion: script
 To HomeKit: return value <= 5;
 To IOBroker: 
```

![](https://nh.loggn.de/yahka-wiki/water-devolo-01.png)