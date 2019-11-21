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