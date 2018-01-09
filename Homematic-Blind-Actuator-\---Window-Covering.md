To integrate the Homematic Blind Actuators (like HM-LC-Bl1PBU-FM), the following settings are needed:

* Add a service to a device
* Set Service Name to some name and service type to "WindowCovering". Service subtype could be left blank
* Enable and fill in the following characteristics:

|Characteristic Name|1: InOut Function <br> 2: Conversion Function|1: InOut Parameters <br> 2: Conversion Parameters|
|---|---|---|
|CurrentPosition| 1: ioBroker.State.OnlyACK<br>2: passthrough| 1: _\<path to homematic object\>_.1.LEVEL<br> 2: \<empty\>|
|PositionState  | 1: ioBroker.State.OnlyACK<br>2: HomematicDirectionToHomekitPositionState| 1: _\<path to homematic object\>_.1.DIRECTION<br> 2: \<empty\>|
|TargetPosition | 1: ioBroker.homematic.WindowCovering.TargetPosition<br>2: passthrough| 1: _\<path to homematic object\>_.1.LEVEL<br> 2: \<empty\>|

The value _\<path to homematic object\>_ needs to be replaced with the actual path to the device (e.g. hm-rpc.0.NEQ0012345)

For general Information about the Configuration Mask, see: TODO<br>
For more information about the Configuration, the InOut Functions and Conversion Functions, see: [Wiki](https://github.com/jensweigele/ioBroker.yahka/wiki/Configuration,-InOut-Functions-and-Conversion-Functions)