ioBroker.yahka kann problemlos auf ein anderes System umgezogen werden. Leider reicht die übliche `iobroker backup` und `iobroker restore` Funktionalität nicht. Es muss **ZUSÄTZLICH** noch der Ordner `yahka.X.hapdata` unter `/opt/iobroker/iobroker-data/` gesichert und kopiert werden - nach dem Kopieren ggf. an Zugriffsrechte auf Dateisystemebene denken.

`chown -R iobroker:iobroker /opt/iobroker/iobroker-data/yahka.0.hapdata`

--

```
root@frida ~ # ls -lsa /opt/iobroker/iobroker-data/yahka.0.hapdata
total 120K
4.0K drwxrwxr-x+  2 iobroker iobroker 4.0K Jun  5 15:17 .
4.0K drwxrwxr-x+ 12 iobroker iobroker 4.0K Jun  8 20:46 ..
4.0K -rw-rw-r--+  1 iobroker iobroker  521 Jun  5 14:03 AccessoryInfo.79B6FF67XXXX.json
4.0K -rw-rw-r--+  1 iobroker iobroker  732 Jun  9 12:23 AccessoryInfo.E98DB71EXXXX.json
4.0K -rw-rw-r--+  1 iobroker iobroker  742 Jun  9 12:23 AccessoryInfo.F39E49F8XXXX.json
4.0K -rw-rw-r--+  1 iobroker iobroker  743 Jun  9 12:23 AccessoryInfo.F39E49F8XXXX.json
4.0K -rw-rw-r--+  1 iobroker iobroker 2.5K Jun  5 14:03 IdentifierCache.79B6FF67XXXX.json
 76K -rw-rw-r--+  1 iobroker iobroker  75K Jun  8 20:24 IdentifierCache.E98DB71EXXXX.json
8.0K -rw-rw-r--+  1 iobroker iobroker 4.8K Jun  5 12:45 IdentifierCache.F39E49F8XXXX.json
8.0K -rw-rw-r--+  1 iobroker iobroker 4.8K Jun  5 15:17 IdentifierCache.F39E49F8XXXX.json
```