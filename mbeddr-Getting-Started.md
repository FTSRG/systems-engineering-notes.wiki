* http://mbeddr.com/download.html

# mbeddr
* http://mbeddr.com/download.html

## Draft about external modules

### Manual Library Import

Right click on a module name you are working with, then click _New → com.mbeddr.core.modules → external_.
In this newly created External Module add the referenced artifact to `resources`. In case of Mosquitto, insert `header: <mosquitto.h>`.
Finally, add the created external module to imports.

### Mosquitto specific settings:
Add the `-lmosquitto` option to your compiler options under the BuildConfiguration of the solution. Other linked libraries should be added here as well in a similar manner.

