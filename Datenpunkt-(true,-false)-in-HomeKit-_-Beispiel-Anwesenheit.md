Wer Apple Home (HomeKit) als Steuerzentrale seines SmartHomes verwendet, möchte eventuell die Anwesenheit, welche HomeKit protokolliert, in ioBroker, in Skripten nutzen. Dazu einfach einen Datenpunkt (true/false) erzeugen und diesen im Yahka-Adapter als `Switch` konfigurieren.

![](https://nh.loggn.de/yahka-wiki/anwesenheit-01.png)

`Service-Typ: Switch`

```
Characteristic: On
InOut: ioBroker.State
 State: euren.Datenpunkt
Conversion: passthrough
```

In HomeKit dann zwei Automationen (Regeln) anlegen "Wenn die erste Person zu Hause ankommt" und "Wenn die letzte Person zu Hause verlässt".

![](https://nh.loggn.de/yahka-wiki/anwesenheit-02.png)
![](https://nh.loggn.de/yahka-wiki/anwesenheit-03.png)

Natürlich kann auch für jede Person, welche Zugriff auf das Apple Home hat, eine weitere Variable / ein weiteres Gerät und zwei Automationen angelegt werden.

![](https://nh.loggn.de/yahka-wiki/anwesenheit-04-new.png)

