![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-color-02-new.png)

Im Beispiel handelte es sich um eine _Philips Hue White & Color Ambiance E27 LED Lampe (LCT001)_ welcher über den [ZigBee Adapter](https://github.com/ioBroker/ioBroker.zigbee) angebunden ist.

***
🚨 Die Characteristics `Hue` **UND** `ColorTemperature` können aktuell nicht zusammen konfiguriert werden. Entweder man kann die Farbe steuern oder die Farbtemperatur, beides zusammen führt zu einem Anzeige Bug in HomeKit - die 6 gespeicherten Farben werden ständig überschrieben oder die Farben / Temperaturen werden nicht korrekt eingestellt. [Issue #76](https://github.com/jensweigele/ioBroker.yahka/issues/76#issuecomment-640898395)

***

`Service-Typ: Lightbulb`

```
Characteristic: On
InOut: ioBroker.State
 State: zigbee.0.0017880100d9b0aa.state
Conversion: passthrough
```

```
Characteristic: Brightness
InOut: ioBroker.State
 State: zigbee.0.0017880100d9b0aa.brightness
Conversion: passthrough
```

```
Characteristic: Hue
InOut: ioBroker.State
 State: zigbee.0.0017880100d9b0aa.color
Conversion: script
```

To HomeKit:
```
hex = value;
r = hex.toString().substring(1,3);
g = hex.toString().substring(3,5);
b = hex.toString().substring(5,7);
r = parseInt(r, 16);
g = parseInt(g, 16);
b = parseInt(b, 16);
if( r=="" ) r=0;
if( g=="" ) g=0;
if( b=="" ) b=0;
r = parseFloat(r);
g = parseFloat(g);
b = parseFloat(b);
if( r<0 ) r=0;
if( g<0 ) g=0;
if( b<0 ) b=0;
if( r>255 ) r=255;
if( g>255 ) g=255;
if( b>255 ) b=255;
hex = r*65536+g*256+b;
hex = hex.toString(16,6);
len = hex.length;
if( len<6 )
    for(i=0; i<6-len; i++)
        hex = '0'+hex;
r/=255;
g/=255;
b/=255;
M = Math.max(r,g,b);
m = Math.min(r,g,b);
C = M-m;
if( C==0 ) h=0;
else if( M==r ) h=((g-b)/C)%6;
else if( M==g ) h=(b-r)/C+2;
else h=(r-g)/C+4;
h*=60;
if( h<0 ) h+=360;
v = M;
if( v==0 )
    s = 0;
else
    s = C/v;
s*=100;
v*=100;
return h.toFixed(0);
```

To IOBroker:

```
h = value;
s = 100;
v = 100;
if( h=="" ) h=0;
if( s=="" ) s=0;
if( v=="" ) v=0;
h = parseFloat(h);
s = parseFloat(s);
v = parseFloat(v);
if( h<0 ) h=0;
if( s<0 ) s=0;
if( v<0 ) v=0;
if( h>=360 ) h=359;
if( s>100 ) s=100;
if( v>100 ) v=100;
s/=100.0;
v/=100.0;
C = v*s;
hh = h/60.0;
X = C*(1.0-Math.abs((hh%2)-1.0));
r = g = b = 0;
if( hh>=0 && hh<1 )
{
    r = C;
    g = X;
}
else if( hh>=1 && hh<2 )
{
    r = X;
    g = C;
}
else if( hh>=2 && hh<3 )
{
    g = C;
    b = X;
}
else if( hh>=3 && hh<4 )
{
    g = X;
    b = C;
}
else if( hh>=4 && hh<5 )
{
    r = X;
    b = C;
}
else
{
    r = C;
    b = X;
}
m = v-C;
r += m;
g += m;
b += m;
r *= 255.0;
g *= 255.0;
b *= 255.0;
r = Math.round(r);
g = Math.round(g);
b = Math.round(b);
hex = r*65536+g*256+b;
hex = hex.toString(16,6);
len = hex.length;
if( len<6 )
    for(i=0; i<6-len; i++)
        hex = '0'+hex;
return "#" + hex; // Hier noch die Raute zum HEX Wert
```

![](https://nh.loggn.de/yahka-wiki/lightbulb-philips-color-01.png)