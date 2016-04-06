* http://mbeddr.com/download.html

# mbeddr


## Draft about external modules

### Manual Library Import

Right click on a module name, then click New --> c.m.core.modules --> external.
In this newly created External Module add for example `header: <mosquitto.h>` to resources.
In your internal module write the External Module name to imports.

(Mosquitto: In your BuildConfiguration add `-lmosquitto` to compiler options and other necessary things if you need.)
* http://mbeddr.com/download.html
