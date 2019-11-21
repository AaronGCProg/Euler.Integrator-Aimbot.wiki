In this page we will describe how our Euler Integrator works. We will divide it in 2 parts. First part will be a description of the different code elements that we use while part 2 explains how do those elements interact to make our integrator work.

# First part: the elemments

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

This module creates the window using SDL functions

![window](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/window.PNG)
## Render

The main function of this module is to print every frame and manage the camera position. It has several print functions too such as DrawLine() or DrawCircle().

![Render](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/render.PNG)
## Input 

This module gets the user's input (via keyboard and mouse) in order to execute different functionalities. 

![input](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/input.PNG)
## Physics

This module creates the main world, its objects and calculates the position, speed and acceleration of the respective objects via Euler Integration.

### Struct Object

In this struct we define the properties of the object (mass, name, position, etc...) using constructors and we establish the CheckCollisions method.

![object_properties](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_properties.PNG)

To make Object managment as easy and efficient as possible, we added multiple ways to create them. Since these are the main players in our Integrator, we want them to be as easy to work with them as possible.
![object_constructors](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_constructors.PNG)

A method of our objects which detects when do two instances of objects interact.
![checkcollision](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_checkcollisions.PNG)

### Struct World

In this struct we set our gravity, the name of the world and the list (array) of all the objects that are contained in it.  
![world](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/world.PNG)

### Integrate method
Here we have it, the integrator itself. This function is called each frame, traversing the array of objects in the world and appliying itself to each of them. Takes the object's properties and returns the position, velocity and acceleration of the object in the next iteration.
![integrator](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/integrator.PNG)

## Collisions

In this module we check the collisions between all the objects in Update(). We have implemented the ForwardPropagation mehtod which consists of checking in every frame if there is a collision and then set the new speed and position of the two objects colliding (we add "artificial" forces to the objects involved in order to achieve so).  

![Forward Propagation](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/forward_propagation.PNG)

# Second part: the workflow
![Workflow diagram](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/Untitled%20Diagram.png)