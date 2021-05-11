# Obstacle Avoidnace in VSWRM

for demonstrational purposes you can follow this slideshow together with the documentation: https://docs.google.com/presentation/d/1jtPXv9wrG1xSOWCqOj0aJgMOEydGR8kWerXbJUWIDdc/edit?usp=sharing

The relevant slide numbers are noted in the text. 

## Introduction
It can (and will) happen, that during the experiments the agents reach the borders
of the given experimental arena or space. We have to handle these border conditions and
make the agents return towards the available arena.

Static obstacle detection and avoidance is a basic feature in all single or multi-agent autonomeous system to keep the experimental setup and the agents  intact during the experiments.

## Braitenberg algorithm

One of the simplest obstacle avoidance algorithm is the so called Braitenberg algorithm that translates sensor values of the agents into motor velocity values directly. Either if the implemented algorithm uses nested logic or a translation matrix to calculate the motor velcoities from the sensor values, this algorithm is widely used in basic robotics due to it's simplicity and robustness[[1]](http://correll.cs.colorado.edu/?p=974). According to the used translational matrix/used logic/sensor-motor wiring (i.e. which motor's velocity and how is affected by a given sensor value) can lead to different robot behaviors from obstacle avoidance to phototaxic behavior[[2]](https://web2.qatar.cmu.edu/~gdicaro/16311-Fall17/slides/16311-13-Behaviors-Navigation.pdf).

In our case the main goal is to tailor this simple algorithm so that the agent behaves similarly to those in the simulations. A particle-like movement is preferred where the agent is "reflected" from the obstacles/walls with a given alignemnt angle. Therefore we have to slightly change this simple algorithm accordingly.

## Modifications in the algorithm

The Braitenberg algorithm without further changes would lead to turning of a given agent when an obstacle is detected but the angle with which the agent is repelled by the obstacle would not be explicitly controllable. In our case this alignment angle is explicitly controllable and kept irrespectively of what is the angle of collision is in the simplest possible case. Furthermore, we simply omit values from back sensors as we suppose that the agents preferred movement direction is forward movement.

![image](https://user-images.githubusercontent.com/38374698/117778168-a40d0d00-b23d-11eb-8d0a-4adcd080247d.png)

# Implementation
## Sentinel Process
A parllely running sentinel process is pulling the horizontal proximity sensor values of the robot with a preconfigured frequency that is 10Hz as a maximum as this is the Thymio's inner refresh rate for these values. If any of the 5 frontal sensor's value is higher than a given threshold (i.e. an obstacle is close enough) the sentinel process will report the emergency status (True) and the proximity values that triggered this status in a centrally available stream that is consumed by the main controller stream of the stack.

For demonstration please see the attached presentation, **slide 2-6**

## Obstacle Avoidance
Upon positive emergency status all currently running movement regime is ignored and an emergency regime (obstacle avoidance) is activated with the reported horizontal sensor values. According to these values the robot is turned by X degrees either to the left or to the right. During this initiated turning process the sentinel process continues running and reporting in the background and according to it's continuesly reported sensor values and emergency status to robot keeps turning. This is achieved by recursive function calls of this turning method according to the reported emergency status on the frontal sensor values. 

The result is that the robot can independently "decide" how much it will need to turn to avoid an obstacle, and from the last report of the sentinel process (i.e. the last timepoint when the frontal sensors still detected a close object) it will turn the preconfigured X alignment angle.

In the practice this will look like as follows:
1. The robot **arrives to an obstacle** (slide 7)
2. The **sentinel process** catches the large frontal sensor values and **reports** these (together with the emergency status) into a centrally available stream (slide 8)
3. the **main controller process** consumes this streams and **notices** the positive emergency status, so the **obstacle avoidance system is initiated** (all other movement regimes are ignored)
4. according to the initial horizontal sensor values it is decided if the robot starts moving **left or right** (slide 9)
5. The **turning movement is initiated** with continous monitoring of the horizontal sensor values.
  - if the horizontal sensor values **detecting a close object the turning regime is recursively called** with these updated sensor values (slide 10)
  - if the frontal sensor values are **clear the turning movement is finished** (i.e. the robot continues turning X degrees) (slide 11)
6. Once the **turning maneuver is finished** the robot moves a preconfigured distance **forward** to be sure that that the path ahead of the robot is clear. During this forward movement the proximity values are continously monitored and if an obstacle is detected the avoidance regime is started from the beginning (second level of recursion). (slide 12)
7. The **obstacle avoidance is finished**, possibly accumulated values from all streams are cleared and the controller **returns to the movement regime** that was active before the obstacle avoidance has started. (slide 13)


## Pendulum Trap (slide 14-26)
The mentioned implementation makes the agent susceptible to obstacles that are:
- symmetric around the agent
- and has a hole in the middle

such as 2 poles or 2 individual objects on the 2 sides of the robot. These scenarios will make the robot first turn into one direction then to the other back and forth like a pendulum in an infinite recursion loop.

In our case this case will be rare (as we only have walls as static obstacles) and only happen when the robot reaches a sharp corner in a collision angle that makes the walls of the corner symmetric around the robot.

To overcome this situation, when the frontal sensor values are symmetric with low value on the central sensor, the robot will turn 90 degrees blindly (no recursion during the turn). This gives the possibility for the agent to change the obstacle scenario (sensor values) significantly before acting according to them again. 

## Noise in the alignment angle in practise (slide 27-33)
In practise the alignemnt/reflection angle (i.e. the angle between the robot's forward axis and the given obstacle after a successful avoidance) will vary due to the following reasons:
- the sentinel process has a predefined reporting frequency, therefore the obstacle avoidance will never start exactly when the sensor values reach a threshold, but later, according to this reporting frequency.
- this frequency also determines when the turning method can be resursively called.
- according to the temporal delay between changes in the sensor values and the discrete time recursion the angle of the robot and the obstacle at the timepoint of the last recursion step will vary. This variation will give rise to a variation in the final turning angle as this turning angle will be the angle between the robot forward axis at the last recursion time and the robot forward axis at athe end of the maneuver.
- the final alignment angle is therefore the turning angle minus a small varying number in degrees.
- a practical remark: We could see that the reporting frequency will introduce variance in the alignment angle. The higher this frequency is (max 10Hz) the lower the variation is. On the other hand this is a tradeoff with rescources as the higher this frequency is the deeper our recursion tree is and the more rescources we use. For a pi4 and the current implementation this should be fine even for the maximal frequency.

## DEMO GIF
You can find a demonstartional gif on slide 34 of the main presentation.

#Other Rescources

https://mitpress.mit.edu/books/vehicles

https://en.wikipedia.org/wiki/Braitenberg_vehicle

https://www.youtube.com/watch?v=MXiJbRZ7j-c&ab_channel=AndreDre

https://people.cs.uchicago.edu/~wiseman/vehicles/

http://kovan.ceng.metu.edu.tr/software/Braitenberg/BraitenbergEN/Vehicles.html

https://www.frontiersin.org/articles/10.3389/fbioe.2020.565963/full

http://users.sussex.ac.uk/~christ/crs/kr-ist/lecx1a.html
