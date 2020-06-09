Im Beispiel handelte es sich um einen Devolo Luftfeuchtemelder (MT2755) welcher über den Z-Wave Adapter angebunden ist.

`Service-Typ: HumiditySensor`

```
Characteristic: CurrentRelativeHumidity
InOut: ioBroker.State
 State: zwave.0.NODE30.SENSOR_MULTILEVEL.Humidity_1
Conversion: passthrough
```

`Service-Typ: TemperatureSensor`

```
Characteristic: CurrentTemperature
InOut: ioBroker.State
 State: zwave.0.NODE30.SENSOR_MULTILEVEL.Air_Temperature_1
Conversion: passthrough
```

`Service-Typ: BatteryService`

```
Characteristic: BatteryLevel
InOut: ioBroker.State
 State: zwave.0.NODE30.BATTERY.Battery_Level_1
Conversion: passthrough
```

```
Characteristic: StatusLowBattery
InOut: ioBroker.State
 State: zwave.0.NODE30.BATTERY.Battery_Level_1
Conversion: script
 To HomeKit: return value <= 5;
 To IOBroker: 
```

![](https://nh.loggn.de/yahka-wiki/humidity-devolo-01.png)