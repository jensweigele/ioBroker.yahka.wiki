![](https://nh.loggn.de/yahka-wiki/kamera-only-one-image-02-new.jpeg)

Wir haben hier in Münchberg zwei Webcam-Standbilder die nur einmal in der Minute aktualisiert werden. Diese möchte ich trotzdem in HomeKit anzeigen - auch ein Live-Video beim Klick darauf soll funktionieren, welches natürlich nicht Live ist. 🤣 

```
Quelle: URL-ZUM-BILD
Codec: libx264
Anzahl der Streams: 5
max Breite: BREITE-DES-BILDES
max Höhe: HOEHE-DES-BILDES
```

Soweit klar. Bei den erweiterten Eigenschaften müssen wir jetzt tricksen und das Bild in einem `loop` schicken.

Einzelbild:
```
[
  "-i",
  "${source}",
  "-t",
  "1",
  "-s",
  "${width}x${height}",
  "-f",
  "image2",
  "-"
]
```

Livestream:
```
[
  "-i",
  "${source}",
  "-t",
  "1",
  "-s",
  "${width}x${height}",
  "-f",
  "image2",
  "-"
]
```

![](https://nh.loggn.de/yahka-wiki/kamera-only-one-image-01.png)