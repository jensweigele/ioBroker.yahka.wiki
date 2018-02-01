## Prerequisites
Before you can install the Adapter, you have to some packages (for Linux):
```sudo apt-get install libavahi-compat-libdnssd-dev```

## Install the latest **Release**
Just hit the "+" button behind "Homekit yahka adapter" in the ioBroker Admin Panel on the "Adapter" page

## Install the latest **Beta**
If you want to be on the edge and test the latest beta, you could install the adapter via a github url.<br>
Contrary to other adapters it is not possible to install the adapter with the github url of the source code repository. <br>This is caused by the fact that the adapter is written in typescript and only the transpiled javascript should be installed to ioBroker.<br>
Currently the only way to install the beta versions of the adapter is to use a GitHub Url of a seperate repository:<br>
```https://github.com/jensweigele/iobroker.yahka-dist```<br>
(Sometimes an additional upload [f.e. iobroker upload yahka] and adapter restart is needed)

_If you have suggestions to improve the installation process of the beta versions, please fill in an [Issue](https://github.com/jensweigele/iobroker.yahka/issues)_<br>
<br>


## Troubleshooting:

### Not all new features are available:
If not all new feature are available after a yahka update, try a upload (f.e. iobrober yahka upload) and restart the adapter. 


### Missing Avahi daemon
If you are having the following error in the log:<br>
```
Error:	2016-07-26 18:57:17.989	error	at Error (native)
Error:	2016-07-26 18:57:17.989	error	dns service error: unknown
uncaught	2016-07-26 18:57:17.985	error	exception: dns service error: unknown
```

You have to do some additional steps:
* install avahi daemon:
```sudo apt-get install avahi-daemon -y```
* Edit avahi-daemon.conf
```sudo nano avahi-daemon.conf ```<br>
change the following variables:
```host-name=\<put in your hostname\>
domain-name=local
use-ipv4=yes
use-ipv6=yes
enable-dbus=yes
```

### Adapter does not start
If you are getting the following log output:<br>
```host.myhost	2017-12-08 21:13:57.138	error	startInstance yahka.0: cannot find start file!```<br>
You installed the adapter wrongly. Please refer to the instruction above.

