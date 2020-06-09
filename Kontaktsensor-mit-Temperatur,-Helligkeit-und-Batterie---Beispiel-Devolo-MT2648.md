Im Beispiel handelte es sich um einen Devolo Tür-/Fensterkontakt (MT2648) welcher über den Z-Wave Adapter angebunden ist.

`Service-Typ: ContactSensor`

```
Characteristic: MotionDetected
InOut: ioBroker.State
 State: zwave.0.NODE9.SENSOR_BINARY.Sensor_1
Conversion: passthrough
```

`Service-Typ: LightSensor`

```
Characteristic: CurrentAmbientLightLevel
InOut: ioBroker.State
 State: zwave.0.NODE9.SENSOR_MULTILEVEL.Illuminance_1
Conversion: script
 To HomeKit: return value / 100 * 500;
 To IOBroker: 
```

`Service-Typ: TemperatureSensor`

```
Characteristic: CurrentTemperature
InOut: ioBroker.State
 State: zwave.0.NODE9.SENSOR_MULTILEVEL.Air_Temperature_1
Conversion: passthrough
```

`Service-Typ: BatteryService`

```
Characteristic: BatteryLevel
InOut: ioBroker.State
 State: zwave.0.NODE9.BATTERY.Battery_Level_1
Conversion: passthrough
```

```
Characteristic: StatusLowBattery
InOut: ioBroker.State
 State: zwave.0.NODE9.BATTERY.Battery_Level_1
Conversion: script
 To HomeKit: return value <= 5;
 To IOBroker: 
```

![](https://nh.loggn.de/yahka-wiki/contact-devolo-01.png)