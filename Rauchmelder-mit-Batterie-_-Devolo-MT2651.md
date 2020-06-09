Im Beispiel handelte es sich um einen Devolo Rauchmelder (MT2651) welcher über den Z-Wave Adapter angebunden ist.

`Service-Typ: SmokeSensor`

```
Characteristic: SmokeDetected
InOut: ioBroker.State
 State: zwave.0.NODE41.SENSOR_BINARY.Sensor_1
Conversion: passthrough
```

`Service-Typ: BatteryService`

```
Characteristic: BatteryLevel
InOut: ioBroker.State
 State: zwave.0.NODE41.BATTERY.Battery_Level_1
Conversion: passthrough
```

```
Characteristic: StatusLowBattery
InOut: ioBroker.State
 State: zwave.0.NODE41.BATTERY.Battery_Level_1
Conversion: script
 To HomeKit: return value <= 5;
 To IOBroker: 
```

![](https://nh.loggn.de/yahka-wiki/smoke-devolo-01.png)