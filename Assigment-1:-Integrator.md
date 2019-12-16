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