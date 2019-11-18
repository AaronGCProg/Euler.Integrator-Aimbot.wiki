In this page we will describe how our Euler Integrator works. Throughout this section, we will explain each module of our code and what it tries to accomplish. 

## Module.h and Application

In these two items we create all the classes of the different modules we will use later on using a p2List<Module*>. Each module shares a series of functions such as Init(), Update(), CleanUp(), etc...

![Application Module](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/application.PNG)

## Main

In the main loop we create an enum main_states which we will use to call all the App functions in order with a switch. In case of error the state will automatically turn to MAIN_EXIT. 

![Enum_states](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/main.PNG)

## Globals

This item contains the general information and functions such as the mininum value, all the window settings, etc... 

![globals](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/globals.PNG)

## Window

