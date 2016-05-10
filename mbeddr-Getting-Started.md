# About mbeddr
From mbeddr.com:
> mbeddr is a set of integrated and extensible languages for embedded software engineering, plus an IDE. It supports implementation, testing, verification and process aspects. It integrates with command-line build tools and integration servers, as well as file-based version control systems.

mbeddr's features:
* Cleaned Up C99 [[Link](http://vimeo.com/78355549)]
* Reporting and Logging
* Testing
* Physical Units
* State Machines
* Interfaces and Components
* Requirements, Tracing and Docs
* Product Line Variability
* Formal Verification
* Execution and Debugging
* IDE Support
* Decision Tables
* Version Control

mbeddr download page: http://mbeddr.com/download.html

## Draft about external modules

### Manual Library Import

Right click on a module name you are working with, then click _New → com.mbeddr.core.modules → external_.
In this newly created External Module add the referenced artifact to `resources`. In case of Mosquitto, insert `header: <mosquitto.h>`.
Finally, add the created external module to imports.

### Mosquitto specific settings:
Add the `-lmosquitto` option to your compiler options under the BuildConfiguration of the solution. Other linked libraries should be added here as well in a similar manner.
