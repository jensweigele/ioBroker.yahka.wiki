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
  "-re",
  "-loop",
  "1",
  "-i",
  "${source}",
  "-threads",
  "0",
  "-vcodec",
  "${codec}",
  "-an",
  "-pix_fmt",
  "yuv420p",
  "-r",
  "${fps}",
  "-f",
  "rawvideo",
  "-tune",
  "zerolatency",
  "-vf",
  "scale=${width}:${height}",
  "-b:v",
  "${bitrate}k",
  "-bufsize",
  "${bitrate}k",
  "-payload_type",
  "99",
  "-ssrc",
  "1",
  "-f",
  "rtp",
  "-srtp_out_suite",
  "AES_CM_128_HMAC_SHA1_80",
  "-srtp_out_params",
  "${videokey}",
  "srtp://${targetAddress}:${targetVideoPort}?rtcpport=${targetVideoPort}&localrtcpport=${targetVideoPort}&pkt_size=1378"
]
```

![](https://nh.loggn.de/yahka-wiki/kamera-only-one-image-01.png)