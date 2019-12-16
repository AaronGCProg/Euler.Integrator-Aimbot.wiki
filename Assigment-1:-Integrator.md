# Welcome to the Euler Integrator Report!
# Index

1. [Home](https://github.com/AaronGCProg/Euler.Integrator/wiki)
2. [Objectives](https://github.com/AaronGCProg/Euler.Integrator/wiki/Objectives)
3. [Euler Integrator](https://github.com/AaronGCProg/Euler.Integrator/wiki/Euler-Integrator)
4. [Development and Features](https://github.com/AaronGCProg/Euler.Integrator/wiki/Development-and-Features)
5. [Conclusions](https://github.com/AaronGCProg/Euler.Integrator/wiki/Conclusions)

# Presentation

We are a group of students in 2nd year of Videogame Development degree, creating a basic Euler integrator for CITM's 2nd year Physics II subject, to improve our knowledge on the subject.


Download our project [here](https://github.com/AaronGCProg/Euler.Integrator/releases)

# Team members

### Jose Luis Redondo Tello:

* Programming
* [jose-tello](https://github.com/jose-tello)

### Adrià Serrano López:

* Project Lead & Coordinator
* [adriaserrano97](https://github.com/adriaserrano97)

### David Carrasquet Iniesta:

* Programming
* [davidcarrasquet](https://github.com/davidcarrasquet)

### Juan Hernández Almagro:

* Report Lead
* [juanha2](https://github.com/juanha2)

### Oscar Pérez Martín:

* Physics Programmer Lead
* [oscarpm5](https://github.com/oscarpm5)

### Aaron Guerrero Cruz:

* Programming
* [AaronGCProg](https://github.com/AaronGCProg)

### Ferran-Roger Basar i Bosch:

* Programming Lead
* [ferba93](https://github.com/ferba93)

### Xavier Trillo Lucero:

* Physics Programmer
* [xatrilu](https://github.com/xatrilu)

### Àlex Melenchón Maza:

* Physics Programmer
* [AlexMelenchon](https://github.com/AlexMelenchon)

> Mostly everything was done in cooperation. The statements above reflect who was the one to take responsability for the section, as well as supervision and final implementation.

# Objectives

Our main objective is to develop and implement a numerical integrator based on Euler Integration. 

In order to achieve this goal, we will program an integrator that will:

* Propagate our objects 1D each frame, receiving adjustable inputs
* Provide as outputs: acceleration & velocity & position at current frame
* Work with particle-physics
* Be fast enough to work in-game

Besides those main objectives, we have set our own group of extra objectives in order to improve our project; both making it better and more interesting. These extra goals include:

* Implement SDL library and graphically display our results
* Jump from 1D physics to 2D
* Work with solid rigids (at least, one shape)
* Implement aerodynamic drag force 
* Make gravity direction change on key-press
* Work with time units, not frames (so computing power does not change execution speed)
* Add a mouse joint to move the objects with a mouse

# Euler Integrator

![Euler](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/Euler1.jpg)

The Euler method is the most basic and simple process used to find approximate numerical solutions, to a first order first degree differential equation, as long as its initial condition is known. 

An ordinary differential equation is the equation that relates an unknown function of a single independent variable with its derivatives. If the major derivative that appears in the equation is of degree one, then we're refering to a first degree ordinary differential equation.

The main idea of Euler's method is to find a numerical solution to the differential equation in the interval between Xi and Xf.

At first, we divide this interval in xn points.  

> x0, x1, x2, x3…, xn

If we know the initial condition then we know the derivative at the beginning: 

> y’ (xo) = f (xo, yo).

This derivative represents the slope of the tangent line to the curve of the function y(x) precisely at the point:

> Ao = (xo, yo)

Then an approximate prediction of the value of the function y(x) is made in the following point: 
y (x1) ≈ y1

> y1 = yo +(x1– xo) f (xo, yo) = yo + h f (xo, yo)

We obtain this way the next approximate point of the solution that would correspond to:

> A1 = (x1, y1)

Then, we repeat this process to obtain the successives points:

> A2, A3…, xn

* In the figure shown up above, the blue curve represents the exact solution of the differential equation, and the red one represents all the successive points obtained by Euler's procedure.

# Development and Features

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

Inside Module Scene, we included a special feature that allows you to drag an object by simply clicking on it. When you are dragging the object, it becomes a rigid object and collides with the enviroment! In order to drag, just Left Click to one object and move the mouse without letting go of the button; when you stop clicking, the object stops being dragged.
![mouse](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/mouse.png)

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

# Test and Validation

In this section we are going to test, validate and prove how our code works. In order to do this, we have recorded a little video that shows the main features of our project. 

## Video 1
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video.PNG)](https://www.youtube.com/watch?v=8hB-Ud9xCqk)

## Video 2
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video2.PNG)](https://www.youtube.com/watch?v=_KojSe_kBuI&feature=youtu.be)

## Video 3 - Mouse Joint
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video2.PNG)](https://youtu.be/QEF8xZWShak)

## Explanation

The first thing shown in the first video is that every time the right mouse button is clicked, a red square appears at the position of the cursor. This is due to the SDL library, which let us display graphical results on the screen. 

As soon as we make a square appear, we can see that it automatically moves downwards due to the default gravity that we have established. 

When two red squares collide, both of them react because of the collision system. This reaction changes the position of each square and sets a new direction, velocity and acceleration for each of them. 

If two squares are created at the same spot at the same time, we can see clearly how they repel due to the forward propagation system in our code.

Finally, there is some information displayed at the top of the window that indicates the time between frames in milliseconds, the project's FPS (30 in this case), the average FPS, and the actual FPS running. 

In the second video, we can see how the squares collide, after a floor has been added. Now, this squares fall slower because we have set their sizes to 1 meter.

We can also see that the direction of the gravity changes with the W, A and D keys, and that its magnitude can be increased by pressing S. The value of the gravity can be reset with the spacebar key.

In the third video, we can see how the mouse joint works, after hitting left click when the mouse is within an object boundaries, the object becomes draggable and collides with the enviroment. As you can see, the vector that unifies the object with the mouse is blit in the window, giving the user a visual reference to move the object.

To stop dragging the object, just release the button. 
