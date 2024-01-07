# Practise 1: BASIC VACUUM CLEANER

# Table of Contents
1. [Introduction](#introduction)
2. [Theory](#theory)
3. [Difficulties](#difficulties)
4. [Conclusions](#conclusions)

## Introduction
In this assignment we are going to use the platform Unibotics, which is a docker were we can experiment with our code without the need of downloading all the packages necessary for it to work. The practice script is [this one](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/vacuum_cleaner#illustrations). In summary, our task is to create a vacuum cleaner robot that behaves randomly to clean most of the house. We will achieve this through a Finite State Machine (FMS).

![unibotics logo](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/logo_unibotics_sinfondo.png)

## Theory
The practice script contains some theoretical concepts that introduce us to the use of coverage algorithms. The goal is to find a path that covers all accessible locations within its surroundings. There are two types of coverage:
* **Offline Coverage**: The enviroment is known in advance and uses fixed information.
* **Online Coverage**: Uses real-time measurements and decisions to cover the area.

Additionally, there are also two standard motions: spiral and boustrophedon (S-shaped pattern). I believe this provides the fundamental information required to approach this practice.

## Difficulties
In the script, we are given some hints on how to proceed towards the problem. For example:
* Generate a random angle for rotation.
* Increasing the linear speed to create a spiral motion.

Now, let's discuss some problems that I encountered during this assignment.

### Imports

To start the program, I needed to import the following library:
```python
import numpy as np
```
### Laser Data

For extracting laser data, I used the following functions. First, to obtain the information registered by the laser I used:
```python
def parse_laser_data(laser_data): # Gets laser data
    laser = []
    for i in range(180):
        dist = laser_data.values[i]
        angle = math.radians(i)
        laser += [(dist, angle)]
    return laser
```
And to get the distance of each dregree:
```python
def laser_comprobation(laser): # Gets distance
    for i in range(60):
      if laser[60+i][0] <= min_dist:
        return False
    return True
```
Then in the loop you must inlcude this in order to refresh the data in each iteration:
```python
laser_data = HAL.getLaserData()
laser = parse_laser_data(laser_data)
laser_dist_comprobation = laser_comprobation(laser)
```
### FMS
It was initially challenging for me to understand how to create the state machine since I come from a ROS background in C++, however, it turned out to be as simple as using conditional statements (ifs) and thinking about how each state should transition to the next.

![fms](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P1/fms.drawio.png)

### Sleeps
One important lesson learned is to avoid using sleep commands (time.sleep()) whenever possible, as they can lead to inefficient code execution and hinder responsiveness.

### Bumper
Although it was not compulsory, I decided to add bumper detection logic to the robot. This addition helped resolve some issues encountered during the spiral motion.

![bumper](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/bumper.gif)

The spiral motion testing:

![spiral-motion](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/spiral_fast.gif)

## Conclusions
In conclusion, this assignment provided valuable hands-on experience with mobile robot programming and coverage algorithms. Despite the challenges faced, I gained a deeper understanding of robotics concepts and their practical application.

Adjusting timings:

![turn-90-failed](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/turn_90_try.gif)

The final results!!

[![Video Thumbnail](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P1/Screenshot%20from%20prueba_buena.webm.png)](https://youtu.be/JaiT35U9ANg)