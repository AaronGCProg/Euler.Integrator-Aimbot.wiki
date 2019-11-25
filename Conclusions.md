In order to evaluate our project, thus extracting our conclusions, we'll adress each objective individually.
Our objectives were:


## Main Objectives
### Propagate our objects 1D each frame, receiving adjustable inputs
This proved to be easily achieved. Our team managed to code a first draft in under two hours. We set the inputs in-code as hardcoded values, and the output was shown as console messages (Log function). As a first draft, it worked wonders. We used this "integrator" as a base model to improve in further iterations.

###  Provide as outputs: acceleration & velocity & position at current frame
This was added at the same time as point 1. We needed to calculate those values, so we just needed to LOG them. Again, no problems were found here.

###  Work with particle-physics
First iterations of our integrator worked with particles. Of course, this didn't generate any problems. It should be said that those first iterations worked only in 1D. 

###  Be fast enough to work in-game
The integrator started as a handful of code lines scrapped together, so of course it would be fast enough back then. With each iteration, code complexity (and volume) raised quickly. However, it never proved to be enough to noticeably diminish the CPU's performance. Therefore, no code optimization sessions were needed. The fact that we were displaying FPS and time windows at every point proved to be extremely usefull here, as it showed us beforehand wether or not something was too slow to be implemented.


## Bonus Objectives
###  Implement SDL library and graphically display our results
Here we faced some inconviniences, although nothing too drastic. Only problem was that the conversion from floating point numbers to pixels can be fatal if left unsupervised. Some easy and quick correction formulas and that was all the trouble this objective caused us.

###  Jump from 1D physics to 2D
We knew this one would be troublesome. It was written in the walls: the complexity gap between 1D and 2D is nothing to cough at (at some point in brainstorming we though of doing something in 3D. We know now that trying that would prove way too time-consuming for the scope of this project). At the start, we thought the main problem would be the integrator function itself. However, much to our dismay, collision detection and correction proved to be a nightmare.
Some of the problems we faced here were: 
- Objects unable to properly detect each other (we are working with squares, quite a more challenging shape than circles. While knowing when and where two spheres are colliding is trivial, doing the same with squares is not).
- Objects acquiring unreal amounts of speed. We decided that static objects should have mass 0. Surprise: having objects with no mass provides a hilarous experience once you are trying to conserve momentum in a collision. Once again, we had to implement extra checks, corrections and functions. (Most important one: objects with mass 0 in collision are assigned a "ghost mass" of 1.000.000. Once the collision is resolved, mass goes back to 0).
- Objects sinking into one another. Probably the most unexpected problem that we faced. We spent way too much time checking our code just to realize in the end it had nothing to do with us. Basically, it's all because "Floating point error IEEE754]." What does that mean? It means that if you have a floating point value with theorically infinite precision (in our case; speed, impulse, acceleration, etc.) your computer is going to store a "simplified", shorter version of it. From a theory standpoint, we knew it would happen from the start, that's why we store values in value types such as long doubles and floats. While we thought that would be enough, we were proven wrong. Each frame, this floating point error kept rising, ending up in messed up calculations of impulse and distorted positions (which caused the aforementioned sinking). Once again, checks and functions needed to be implemented (mainly, if a change is produced in an object with a delta inferior to a pre-defined threshhold value, our integrator takes it as zero).

###  Work with solid rigids (at least, one shape)
While the objective itself was not that hard to accomplish, we didn't account for the added difficulty in chosing the type of shape. All examples on-line we found were using circles, so we decided to try squares, and after that, rectangles. As explained before, this proved to be an extra layer of complication. Some math was required to figure out detections and positions of rectangles as a result.

###  Implement aerodynamic drag force
This proved to be way easier than expected. From both a physics and a coding standpoint, it amounted to a couple extra simple calculations. Due to time constrains, we were not able to implement lift. However, the realism of the simulation gets heavily improved by this extra step. In the end, it was 100% worth the little extra time.
 
###  Make gravity direction change on key-press
While not beign automatic, it didn't prove to be a bottleneck for the project. In the end, it all amounts to a re-definition of the gravity vector we use to integrate objects each frame. Should we have more time or expertise, maybe we could have defined the gravity vector as a console-input, thus enabling an infinite scope of possible gravity vectors (not just the 4 cardinal directions we have defined). We think this idea is not being explored with enough depth nowadays, so some experiments would prove benefitial to developing a creative idea.

###  Work with time units, not frames (so computing power does not change execution speed)
In the end, we knew this integrator didn't work in a vacuum: it was supposed to work in a game. Most (properly made) games do not work in frame units, but time units. This responds to the fact that, were it not the case, the strenght of your processor would raise the speed at which your game ran. That's not something you want in your game for obvious reasons, and thus, not something we wanted in our integrator. Transforming our code to work with time units proved slow and sluggish, altough not of high difficulty. In the end, it was worth it: both because of aforementioned reasons and because from a physics standpoint, its way easier to understand what the code does, as it uses time as...time, not frames.