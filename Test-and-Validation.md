In this section we are going to test, validate and prove how our code works. In order to do this, we have recorded a little video that shows the main features of our proyect. 

# Video 1
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video.PNG)](https://www.youtube.com/watch?v=8hB-Ud9xCqk)

# Video 2
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video2.PNG)](https://www.youtube.com/watch?v=_KojSe_kBuI&feature=youtu.be)

## Explanation

The first thing shown in the first video is that every time the right mouse button is clicked, a red square appears at the position of mouse cursor. This is due to the SDL library, which let us display graphical results on the screen. 

As soon as we make a square appear, we can see that it automatically moves downwards due to the default gravity that we have established. 

When two red squares collide, both of them react because of the collision. This reaction changes the position of each square and sets a new direction, velocity and acceleration for each of them. 

If two squares are created at the same spot at the same time, we can see clearly how they repel due to the forward propagation system in our code.

Finally, there is some information displayed at the top of the window that indicates the time between frmaes in miliseconds, the target FPS (30 in this case), the average FPS, and the actual FPS running. 

In the video num 2, we can see how the squares collide with the floor added. Now, this squares fall slower because we have set their sizes to 1m. 

As well, we can see in this video that the direction of the gravity changes with the WASD keys (with the value of the gravity in the direction increasing as long as these keys are pressed) and that the value of the gravity resets with the spacebar.