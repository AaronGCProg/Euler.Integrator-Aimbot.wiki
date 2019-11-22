In order to evaluate our project, thus extracting our conclusions, we'll adress each objective individually.
Our objectives were:


## Main Objectives
### Propagate our objects 1D each frame, receiving adjustable inputs
This proved to be easily achieved. Our team managed to code a first draft in under two hours. We set the inputs in-code as hardcoded values, and the output was shown as console messages (Log function). As a first draft, it worked wonders. We used this "integrator" as a base model to improve in further iterations.

###  Provide as outputs: acceleration & velocity & position at current frame
This was added at the same time as point 1. We needed to calculate those values, so we just needed to LOG them. Again, no problems were found here.

###  Work with particle-physics
First iterations of our integrator worked with particles. Of course, this didn't generate any problems. It should be said that those first iterations workd only in 1D. 

###  Be fast enough to work in-game
The integrator started as a small fistful of code lines. Of course, it was fast enough back then. With each iteration, code complexity (and volume) raised quickly. However, it never proved to be high enough to be considered "too slow". Therefore, no code optimization sessions were needed. The fact that we were displaying FPS and time windows at every point proved to be extremely usefull here, as it showed us at a quick glance wether or not something was too slow to be implemented per se.


## Bonus Objectives
###  Implement SDL library and graphically display our results
Here we faced some inconviniences, although nothing too drastic. Only problem was that the conversion from floating point numbers to pixels can be fatal if left unsupervised. Some easy and quick correction formulas and that was all the trouble this objective caused us.

###  Jump from 1D physics to 2D

###  Work with solid rigids (at least, one shape)
###  Implement aerodynamic drag force 
###  Make gravity direction change on key-press
###  Work with time units, not frames (so computing power does not change execution speed)

