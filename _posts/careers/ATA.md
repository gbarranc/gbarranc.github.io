---
layout: post
author: Gael Barranco
---



## ATA Engineering | Three term co-op
Jan 2025 – Dec 2026
![ATA](/images/ATA.png)


I stumbled upon ATA at UTK's 2025 Fall Engineering Expo, a semesterly, two-day career fair dedicated to employing the engineers. I was wide eyed and bushy tailed at the time, not knowing what I wanted to do--other than to learn.

With the fabulous conversation I had with AJ, I was hooked. I mean, who wouldn't want to work on spaceships, roller coasters, and national labs all in one place? And so, I interviewed, and eventually landed a 3 semester gig that spanned my sophomore and senior years.

While I was there, I picked up a few skills primarily related to analysis--how we can simulate real life conditions as accurately as we can. 

# Term I 

Buzzwords include: San Diego, geometry idealization, making assumptions, subdividing models, creating meshes, making more assumptions, applying loads and boundary conditions, and interpreting results.

This was my first time travelling alone, and my first time in San Diego. Rather, this was my first time far west with Texas as my runner up. Parts of me were terrified--primarily of the uncertainty and change, though that quickly subsided during my uber ride from the airport. 

I primarily learned NX in my first term with the goal being to learn the fundimentals of what analysis was. I think my favorite part of the training was the math--in particular response dynamics and how the equation of motion relates to the harmonic frequencies of a structure. Even after freshman year physics, F=ma is just as important as ever.

My project work did not deviate too much, as I primarily completed stress analysis on a transducer during my first term. I was both confused and impressed at the level of detail that goes into ensuring a subcomponent in a broader mission does not fail under launch conditions. Detail such as static/dynamic load cases, forced random vibration, and fatigue analysis. I got the priviledge to set up all such cases, and interpret them to the best of my ability. 

My first term, I learned a lot on the fundimentals of analysis, and I created a lot of what I would consider lifelong friends during this.

# Term II
Buzzwords include: Huntsville, neural networks, CFD, multiphysics, acoustics, and good ole structural analysis

A year has now passed and it is the summer between my junior and senior years. I'm now more certain in what I want out of this term and am excited to work my fellow interns again after over a year apart. It was also nice being a short 3 hour drive from Nashville, Atlanta, and Knoxville for the summer.

On week one, I was tasked with translating video data into usable csv data. My PM gave me hints at what to do (pytesseract) and then went on vacation immediately afterwards. I took what he said and built a pipeline that leverages pytesseract as the primary engine to interpret data, but it was pretty bad (~60% accuracy), no matter how much I cleaned the data. Since he was gone, I decided to swing for the fenses and create my own engine trained on the very data we are trying to extract. So, I spend a couple days reasearching Pytorch neural networks and deployed my own with my own bells and whistles (4 heads and loops of distorted test data). In short, I was sucessful in training my own CNN model to interpret video data into excel tables with greater accuracy than a pretrained open sourced model--which was completely out of my wheelhouse but all the more satisfying to complete.

Upon the completion of this project, I was given the opportunity to transition to CFD and determine the drag coefficient of an orbital vehicle. I was told to discretize this in pointwise and solve it in chem--two programs i've never touched. This task was difficult--but not impossible. Days of reviewing documentation pass and I compile my findings into a powerpoint. To validate my numbers, I compare them to idealized bodies such as cylinders and cubes of equal comparison and find that the difference between models is ~20% (which i consider to be a win since the actual geometry is not as idealized). As an introduction to CFD, I'd consider this a satisfying conclusion.

The CFD did not stop here, as immediately after, I was roped into analyzing pipe flow in a thrust system. I was introduced to Star-CCM+ and immediatley fell in love. Here, I learned how truly important a prism layer was, polyhedral meshing, and the basic characteristics of choked flow. This was also the first project where I was able to sit in the design meetings, participating in the discussion and reacting to desing changes. Sorry to spoil, but this will go down as my favorite project while at ATA, both becuase of the overall mission and of the impact I had on the project itself.

# Term III

Buzzwords include: San Diego again, modal analysis, more CFD, genetic algorithms, travel, and saying goodbye.


My third and final term with ATA! 

Bulletpoints for now since im still actively in it.


●	Created correlation models of aerospace vehicles and ran normal modes contributing to ground vibration testing. Implemented bolt modelling technique which uses 30% less elements with a 1% difference in natural frequencies.

●	Developed test fixture simulation, determining frequencies and tuning design to increase natural frequencies by 20% to meet mission requirements.

●	Generated load spectra for modal shakers on customer sites, contributing to data acquisition in modal testing (Sine sweep, multi-sine, random vibration).

●	Processed accelerometer time data into the frequency domain to solve for mode shapes at customer site.

●	Designed gimbal mount for fiberscope in SolidWorks that controls rotation with 0.1° of precision in 4 degrees of freedom.

●	Contributed to development of composite matrix network modelling repository by refactoring subprocesses in terms of generating solid matrix and automated redundant tasks to be instantaneous.

●	Simulated proof pressure test case of vessel, flagging potential failure points related to ground support equipment.