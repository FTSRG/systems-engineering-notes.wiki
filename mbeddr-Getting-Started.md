# About mbeddr
From mbeddr.com:
> mbeddr is a set of integrated and extensible languages for embedded software engineering, plus an IDE. It supports implementation, testing, verification and process aspects. It integrates with command-line build tools and integration servers, as well as file-based version control systems.

mbeddr's features:
* Cleaned Up C99 [[Link](http://vimeo.com/78355549)]
* Reporting and Logging [[Link](http://vimeo.com/78356462)]
* Testing [[Link](http://vimeo.com/78359909)]
* Physical Units [[Link](http://vimeo.com/78411489)]
* State Machines [[Link](http://vimeo.com/78412221)]
* Interfaces and Components [[Link](http://vimeo.com/78414498)]
* Requirements, Tracing and Docs [[Link](http://vimeo.com/78415217)]
* Product Line Variability [[Link](http://vimeo.com/78416925)]
* Formal Verification [[Link](http://vimeo.com/78422792)]
* Execution and Debugging [[Link](http://vimeo.com/78523151)]
* IDE Support [[Link](http://vimeo.com/78401971)]
* Decision Tables [[Link](https://www.youtube.com/watch?v=Pe34U9QuhXA)]
* Version Control [[Link](http://vimeo.com/78402528)]

mbeddr download page: http://mbeddr.com/download.html

## Draft about external modules

### Manual Library Import

Right click on a module name you are working with, then click _New → com.mbeddr.core.modules → external_.
In this newly created External Module add the referenced artifact to `resources`. In case of Mosquitto, insert `header: <mosquitto.h>`.
Finally, add the created external module to imports.

### Mosquitto specific settings:
Add the `-lmosquitto` option to your compiler options under the BuildConfiguration of the solution. Other linked libraries should be added here as well in a similar manner.