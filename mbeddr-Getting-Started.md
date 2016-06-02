# Introduction to mbeddr

## About mbeddr
From [mbeddr.com](http://mbeddr.com):
> mbeddr is a set of integrated and extensible languages for embedded software engineering, plus an IDE. It supports implementation, testing, verification and process aspects. It integrates with command-line build tools and integration servers, as well as file-based version control systems.

mbeddr's features:
* [Cleaned Up C99](http://vimeo.com/78355549)
* [Reporting and Logging](http://vimeo.com/78356462)
* [Testing](http://vimeo.com/78359909)
* [Physical Units](http://vimeo.com/78411489)
* [State Machines](http://vimeo.com/78412221)
* [Interfaces and Components](http://vimeo.com/78414498)
* [Requirements, Tracing and Docs](http://vimeo.com/78415217)
* [Product Line Variability](http://vimeo.com/78416925)
* [Formal Verification](http://vimeo.com/78422792)
* [Execution and Debugging](http://vimeo.com/78523151)
* [IDE Support](http://vimeo.com/78401971)
* [Decision Tables](https://www.youtube.com/watch?v=Pe34U9QuhXA)
* [Version Control](http://vimeo.com/78402528)

mbeddr download page: http://mbeddr.com/download.html

## Prerequisites
http://mbeddr.com/download.html#RequiredToolsAndVersions

## Used versions
I used these old versions because of compatibility issues.

**JetBrains MPS**

Version 3.2.3: https://confluence.jetbrains.com/display/MPS/JetBrains+MPS+3.2+Download+Page

**mbeddr**

Version 1.0 RC1: https://github.com/mbeddr/mbeddr.core/releases/tag/1.0-RC1

**Operating system**

Ubuntu 15.10: http://releases.ubuntu.com/15.10/

## Step-by-step

### Create your first project
Create a New Project by _File → New Project..._ then select _Solution Project_ and add a name to your project and your solution name too.

![New Project](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/new_project.png)

Add a new model to the solution by right clicking on the solution name and choose _New → Model_.

![New Model](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/new_model.png)

Add a name to your model:

![Model Name](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/model_name.png)

After that on the _Used Languages_ tab add the _com.mbeddr.core_ devkit.

![Add DevKit](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/add_devkit.png)

Finally generate a simple _Hello World_ by _Code → Wizards → Create Hello World_.

![Hello World](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/create_hello_world_from_wizard.png)

### How to use decision tables

[ExampleProject](https://github.com/FTSRG/systems-engineering-notes/tree/master/bea-balazs/ExampleProject)

In this example I use a simplified darts game and the previous project.

![Darts](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/darts.png)

Simplified dartboard for the sample project


To run the application right click on main and choose _Run_. See the image below.

![Run dectab application](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/run_dectab.png)

The result:

![Dectab result](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/decision_table_application_result.png)

To add a decision table to an Implementation Module simply type `dectab` in a function. It gives you an empty decision table with two columns and two rows.

![empty decision table](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/empty_decision_table.png)

Decision table's return value depends on which column and row expression is true. If none of them is, then it returns with the value defined on the otherwise branch.

### How to use state machines

[ExampleProject](https://github.com/FTSRG/systems-engineering-notes/tree/master/dusik-mate/Statemachines)

This time we'll have a look at a state machine. For this, create a new HelloWorld project using the wizard shown above. In this project we have to use the _com.mbeddr.statemachines_ devkit with the _com.mbeddr.core_ devkit. To add a devkit to an existing solution, rightclick on it in the logical view, and select _Model Properties_. Then the familiar window will pop up that you saw at the begining of this tutorial. On the _Used Languages_ tab add the _com.mbeddr.statemachines_ devkit.

After you have your solution with the devkits selected, type `statemachine` outside of any function, and the mbeddr creates a skeleton for you:

![State machine skeleton](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_initial.png)

The diagram of the state machine I created looks like this:

![My state machine diagram](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_diagram3.png)

This diagram is created by mbeddr. You can do this with your own state machine by clicking on it's name (selecting it) and after a right click you select _Visualize... → statechart_.

Here is the code of my state machine:

![My state machine code](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_code2.png)

My state machine is called _Process_, and it's supposed to simulate the life of a process inside an operating system. It is not a complicated state machine. From the second row you can see our events. These are _in_ events since the state machine receives them. We can write _out_ events, so the state machine can trigger them. After the events we can see a local variable - in this case it's a counter that counts the switches between states. The rest of the code is the list of the states, and their behaviour.

Inside a state we can write _entry_ points, _exit_ points, and we can handle the events (the lines starting with `on`). Inside the square brackets we can write boolean expressions that can use the state machine's local variables, global variables or the variables passed as a parameter for the event. If this expression is true, the state machine changes it's state to the one given after the arrow. The braces after the state are optional, we can write further things inside those like calling a function (like _entry_ points or _exit_ points).

Let's have a look at our main function now:

![My main function](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_main2.png)

First of all we create an instance of our state machine, and in the second row we initialize it. The other rows just trigger the different events.

Thanks to the projectional editor, we can view our state machine in different forms. On the top toolbar click _Projection_, and then you can select if you'd like to see your state machine textually, as table or graphically. While writing this tutorial, I'm using [MPS 3.3.4](https://confluence.jetbrains.com/display/MPS/JetBrains+MPS+3.3+Download+Page) (currently the 3.3.5 version is available as far as I can tell) and the [71st nightly build of mbeddr](https://github.com/mbeddr/mbeddr.core/releases) (com.mbeddr.allInOne.zip). If you use a different version of mbeddr, you may not find this _Projection_ menu or you may find it as _View_ menu.

![Projection](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_projection.png)

Here is my state machine graphically:

![My state machine graphically](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_graphical2.png)

And as a table:

![My state machine as table](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_table2.png)

After running the program (rightclick on _main_ and select _Run_), we get the output we expect:

![Statemachine program output](https://raw.githubusercontent.com/FTSRG/systems-engineering-notes/master/img/mbeddr/statemachine_output.png)

_This tutorial about state machines will probably be extended later on._

## About external modules

### Manual Library Import

Right click on a module name you are working with, then click _New → com.mbeddr.core.modules → external_.
In this newly created External Module add the referenced artifact to `resources`. In case of Mosquitto, insert `header: <mosquitto.h>`.
Finally, add the created external module to imports.

### Mosquitto specific settings:
Add the `-lmosquitto` option to your compiler options under the BuildConfiguration of the solution. Other linked libraries should be added here as well in a similar manner.

mbeddr does not generate the compiler command in the right order, so you need to compile your project by hand in a terminal.