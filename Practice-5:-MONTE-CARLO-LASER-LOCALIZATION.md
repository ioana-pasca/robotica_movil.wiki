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
Thanks to the professor most of the intricate coding aspects were comprehensively addressed, making the code more accessible and facilitating my understanding. Consequently, I encountered minimal challenges with the code itself.

Nonetheless, we needed to do some functions, for example the "initialize_particles" function. This involved the generation of initial particle positions, taking into consideration constraints that prohibited them from spawning within walls or outside the map. To accomplish this, I devised a method to generate particles until the specified conditions were met. Valid particles were then added to the list, and when the maximum particle count was reached, the list was returned.

The "virtual_laser_beam" and "getParticleLaserData" functions only has a little modification compared to what the teacher gave us. In "virtual_laser_beam" I changed the name of the array of the map. In the "getParticleLaserData" funtion I added a step in the laser rays wich made the computational consumption less heavy and adapt it to a particle, that is only a change of name variables.

The last function I revised was "compute_particle_weights," where I assigned each particle a weight based on its error in relation to the distance calculated by the robot's laser and the distance of the particle's laser. I have taken into account a very small error to have a better localization.

While these modifications contribute to the filter's satisfactory performance, achieving optimal results requires careful consideration of laser calculations, as previously mentioned, and maintaining a particle count below 500.

However, I encountered a challenging issue that proved difficult to resolve. I overlooked the conversion of coordinates from the laser's "real world" to pixels on the map. Consequently, I inadvertently introduced float numbers into the map image array, causing errors since integer values are required for array entries.

## Conclusions
It was hard figuring out some errors, but in the end I made it. I have noticed that, due to the heavy computational process, it causes some lag while showing the particles so it does not alling perfectly always while recording, so that is why in some examples it shows strangly.

[video](https://youtube.com/shorts/ZGP72opciQU?feature=share)
[![Video Thumbnail](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P5/video_thumbnail_particle.png)](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P5/particle_buena_.mp4)