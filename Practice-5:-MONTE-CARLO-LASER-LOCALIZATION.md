![particle localization steps](https://www.lancaster.ac.uk/stor-i-student-sites/martin-dimitrov/wp-content/uploads/sites/31/2021/05/sampling.png)

We were given the option to not use the plataform that was use previously, so in this case I will not be using unibotics, insted I will use a python program that our professor has provided us.

# Table of Contents
1. [Introduction](#introduction)
2. [Theory](#theory)
3. [Difficulties](#difficulties)
4. [Conclusions](#conclusions)

## Introduction
In [this assigment](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/montecarlo_visual_loc) we must locate our robot using the particle filter, further in the blog i will get into more detail. There are some steps that we must follow in order to achive this.

To do so we were given code from our teacher that facilitated the aproach to this practice such us how to computhe the particle weighth, resample particles or update the particle pose among others. So I will simply resume how the particle filter works without gettiing into detail about code. 

## Theory
The particle filter, also known as a sequential Monte Carlo (SMC) method, is a filter commonly used for state estimation in dynamic systems.

The basic idea behind a particle filter is to represent the probability of the robot in a random position using a particle. As new input about the world become available, more accurate is the position of the particle. This is done by compering the visual of the robot and the hypothetical visual of the particle, that can be obtained through a laser.

The different steps to make a filter are:
1. **Initialization**: generate an initial set of particles
1. **Prediction**: propagate each particle forward and introduce process noise
1. **Update or Correction**: compute the likelihood of the observed measurements, update the weights and normalize them
1. **Resampling**: select particles with higher weights with higher probability for the next iteration and discard particles with lower weights and replicate particles with higher weights to maintain a constant number of particles
1. **Estimation**: estimate the system's state based on the weighted sum of the remaining particles

In theory this sounds good, bur in practice this is so hard to achive computationally speaking, so instead of creating and destroing new particles in each iteration we rearange them to new locations

## Difficulties
Thanks to the professor most of the heavy code part could be done and understood easily, so I had not many probles with the code itself.

But I have encountered an issue that I can not fix. This has to do with this specific lines of the function of virtual_laser_beam:
```python
x = int(start_x + dx * i)
y = int(start_y + dy * i)

if map_image[y, x] == OBSTACLE_VALUE:
  return (x, y)
```
So what happens is that y and x eventually converts in float insted of int as originaly expected and because of that it generates an error when trying to extract "map_image[y, x]" since ints have to be entered into the array to be able to access its position. In the code that the professor originaly gave us only "dx * i" had int() and all my other classmates did not have an issue with this. To fix this I did what you see above, but doing this made the meassurement of laser in y negative, making it imposible to localizate my robot. 

What bothers me is that I tried everything to make this work knowing that finally all the particles end up joining together and quickly, but it would not locate the robot because of that.

## Conclusions
I am glad that the particles converge quickly, but it is frustrating not knowing how to fix the issue that I have already talked about.

[video](https://youtube.com/shorts/ZGP72opciQU?feature=share)