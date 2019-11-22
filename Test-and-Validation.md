In this section we are going to test, validate and prove how our code works. In order to do this, we have recorded a little video that shows the main features of our project. 

# Video 1
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video.PNG)](https://www.youtube.com/watch?v=8hB-Ud9xCqk)

# Video 2
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video2.PNG)](https://www.youtube.com/watch?v=_KojSe_kBuI&feature=youtu.be)

# Video 3 - Mouse Joint
[![alt text](https://github.com/AaronGCProg/Euler.Integrator/blob/master/wiki/video2.PNG)](https://youtu.be/QEF8xZWShak)

## Explanation

The first thing shown in the first video is that every time the right mouse button is clicked, a red square appears at the position of the cursor. This is due to the SDL library, which let us display graphical results on the screen. 

As soon as we make a square appear, we can see that it automatically moves downwards due to the default gravity that we have established. 

When two red squares collide, both of them react because of the collision system. This reaction changes the position of each square and sets a new direction, velocity and acceleration for each of them. 

If two squares are created at the same spot at the same time, we can see clearly how they repel due to the forward propagation system in our code.

Finally, there is some information displayed at the top of the window that indicates the time between frames in milliseconds, the project's FPS (30 in this case), the average FPS, and the actual FPS running. 

In the second video, we can see how the squares collide, after a floor has been added. Now, this squares fall slower because we have set their sizes to 1 meter.

We can also see that the direction of the gravity changes with the W, A and D keys, and that its magnitude can be increased by pressing S. The value of the gravity can be reset with the spacebar key.

In the third video, we can see how the mouse joint works, after hitting right click when the mouse is within an object boundaries, the object becomes draggable and collides with the enviroment. As you can see, the vector that unifies the object with the mouse is blit in the window, giving the user a visual reference to move the object.

To stop dragging the object, just release the button. 
