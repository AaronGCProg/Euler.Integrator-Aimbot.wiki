In this page we will describe how our Euler Integrator works. We will divide it in 2 parts. The first part will be a description of the different code elements that we use, while the second part explains how these elements interact to make our integrator work.

# First part: the elemments

## Module.h and Application

In these two items we create all the classes of the different modules we will use later on using a p2List<Module*>. Each module shares a series of functions such as Init(), Update(), CleanUp(), etc...

![Application Module](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/application.PNG)

## Main

In the main loop we create an enum main_states which we will use to call all the App functions in order with a switch. In case of error the state will automatically turn to MAIN_EXIT. 

![Enum_states](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/main.PNG)

## Globals

This item contains the general information and functions such as the minimum value, all the window settings, etc... 

![globals](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/globals.PNG)

## Window

This module creates the window using SDL functions

![window](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/window.PNG)
## Render

The main function of this module is to print every frame and manage the camera position. It has several print functions too, such as DrawLine() or DrawCircle().

![Render](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/render.PNG)
## Input 

This module gets the user's input (via keyboard and mouse) in order to execute different functionalities. 

![input](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/input.PNG)
## Physics

This module creates the main world, its objects and calculates the position, speed and acceleration of the respective objects via Euler Integration.

### Struct Object

In this struct we define the properties of the object (mass, name, position, etc...) initialized with constructors, and we establish the CheckCollisions method.

![object_properties](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_properties.PNG)

To make Object management as easy and efficient as possible, we added multiple ways to create them. Since these are the main entities in our Integrator, we want them to be as easy to work with as possible.
![object_constructors](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_constructors.PNG)

A method of the objects that detects if two objects interact.
![checkcollision](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/objects_checkcollisions.PNG)

### Struct World

In this struct we set our gravity, the name of the world and the list (array) of all the objects that are contained in it.  
![world](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/world.PNG)

### Integrate method
Here we have it, the integrator itself. This function is called each frame, traversing the array of objects in the world and moving them all. It takes the object's properties and returns the position, velocity and acceleration of the object in the next iteration.
![integrator](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/Integrator.png)

## Collisions

In this module we check the collisions between all the objects in Update(). We have implemented the ForwardPropagation mehtod which consists of checking in every frame if there is a collision and then set the new speed and position of the two objects colliding (we add "artificial" forces to the objects involved in order to achieve so).  

![Forward Propagatiom](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/forward_propagation.PNG)


## Mouse Joint

Inside Module Scene, we included a special feature that allows you to drag an object by simply clicking on it. When you are dragging the object, it becomes a rigid object and collides with the enviroment! In order to drag, just Right Click to one object and move the mouse without letting go of the button; when you stop clicking, the object stops being dragged.
![mouse](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/mouse.PNG)

# Second part: the workflow
![Workflow diagram](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/Untitled%20Diagram.png)

We hope a quick glance on the diagram above should be enough to understand how our code operates. Just to be safe, we'll provide a written step-by-step explanation.

Our integrator works as many games do: it consists of an infinite main() loop that only breaks on user command (ESC keyboard press) or if the code returns a false state in any of the steps. This loop checks the state of several modules, each of those with their own methods. Those modules do different things in our code, all working together to create our integrator. So... what happens once we execute our integrator?

### First: App Birth
App module is created in main, immediately followed by the call to construction of all modules, keeping a pointer to each of them. This step is mandatory, since the only way modules have of passing information to each other is through App.

### Preparations
Once that is down, Init() of all modules is called. in Init(), we assign base values to all needed variables, as well as calling some basic SDL functions. Following that, we proceed to Start() the modules. From a conceptual standpoint, Start() corresponds to the first frame in which our code is actually simulating the game. Therefore, we define all starting conditions of our world in Start(). Refer to the diagram to look up what module does exactly what.

Should any Init() or Start() fail to execute, we immediately print the error in a LOG and close the App. Just a routinely defense mechanism against memory overloading or even worst: memory corruption.

### Main() Loop
Once everything is set up, we enter the main loop. From here, we call the Update() method of each module, checking if anything needs to change depending on external inputs (user interaction via keyboard or mouse) or internal inputs (integration of objects each frame, or collision resolving). From here on out, the loop should repeat itself indefinitely until the player quits (or a fatal error occurs, which it should not). This leads to the finish state.

### Finish State
We prepare our code to close itself. Clean Up method of each module is called, deleting all instances of every object, directing every pointer to null... We also quit all subsystems (mainly, SDL).

### End
Once we're left with nothing but main() and App(), we destroy them. We're out!
