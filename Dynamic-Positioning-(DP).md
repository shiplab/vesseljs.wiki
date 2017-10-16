# What is Dynamic Positioning Systems?
The Norwegian classification society(DnV) defines it as a free-floating vessel which maintains its position( fixed location or predetermined track) exclusively by means of thrusters. 

> the great success with PID-based autopilot systems in the 70s and the development of local area positioning systems suggest that 3 decoupled PID controllers could be used to control the horizontal motion of a ship in surge,sway and yaw exclusively by means of thruster and propellers[FOSSEN,2014 p. 231]

The concept was called Dynamic Positioning(DP) system and it is ones of main applications for the Guidance,Navigation and Control (GNC) system in marine craft. 
# Table of Content
* [Main Components](#main-components)
* [The DP library](#the-dp-library)
* [Case Study](#case-study)

## Main Components


### Guidance System
Guidance is the system that computes the desired path in terms of position, velocity and acceleration based on the environment and vessel sensors to be used by the motion control. The system computes the information and send the results to the motion control system. The most advances system also try to optimize the trajectory in terms of fuel consumption, time, and may includes features like collision avoidance,weather routing,etc.
To simplify  Guidance is the one that answer: where should we go?
> Disclaimer: In the currently version the Guidance system is not implemented, the designer needs to feed the system the desired path.

### Control
the heart of the DP system, it process the desired path and calculates the action necessary to control the forces and moments to be provided by the craft in order to satisfy the control objective. The design of the control involves in project of the feedback and feedforward control laws. The output of this components is the allocation of each actuator(propellers, shaft,azimuth,...) input.
In other words Control is the computation that respond How should we do it.
> In the currently library, there is tools for developing the 3 PID , the actuators(propellers,shaft,...) and model the vessel motion behavior. 
### Model
Model is the dynamic of the marine craft due the environment and the actuators. In simulation, this is the discrete physical equations that depict the behavior of the vessel, usually ODE. For the DP only 3 dynamics are studied: surge,sway and yaw.
### Navigation
If Guidance is where we should go, and control is how should we do it, Navigation  tries to answer where are we in terms of the path. More specific is the science of directing a craft by determined its position(velocity and acceleration as well),course and distance traveled [FOSSEN, 2014]. This usually done by the Global Navigation Satellite System (GNSS) combined with motion sensors.The system also feature observers that filter and estimate all variables necessary for the guidance system. The advances ones uses observers like Kalman filter and inertial navigation system (INS).

## The DP Library
![DPDiagram](https://github.com/hmgaspar/vesseljs/blob/master/examples/images/DPLibrary01.png)

### Input
The Library requires that the vessel.js has some elements in it to proper work, they are:
* An vessel dynamic behavior, where given the thrust forces, it will return the vessel Yaw, Surge and Sway values of it.
* An Path in terms of desired Yaw,Surge and Sway values.
* Thrusters parameters.The parameters necessary are the efficiency coefficient, the thruster position,maximum rotation and maximum energy supplied to it.

### Output
3D Forces Vectors and their respective position in the vessel. So with a N thrusters in (x,y,z) position the return values will be N 3D Forces vector in the (x,y,z) position.
### Variables
control error: the difference between the desired path and the current values of the Yaw,Surge,Sway.
### Parameters
The parameters will depend on the control law chosen by the designer. For the classic model, 3 PID decoupled it require at least 13 parameters:
* proportional gain (one for each PID. Total 3)
* integral gain (one for each PID. Total 3)
* derivative gain (one for each PID. Total 3)
* derivative filter (one for each PID. Total 3)
* sample time.

the numbers of  parameters will scale if the DP also require filters,observers or decoupled filters. 

## Case Study

DP system is the control of the surge, sway and yaw by the means of thruster. A simple case for it would be:
![Simple Case](https://github.com/hmgaspar/vesseljs/blob/master/examples/images/SimpleCaseStudy.png )

An example of the diagram application can be seen in [here](https://hmgaspar.github.io/vesseljs/examples/DP/API03.html). The example simulate a "block" vessel under the influence of drag forces, once the DP is turn on the block is able to go to the desired position. The Control law is 3 PID with feedback linearization, allowing that the block parameters to not interfere with the dynamic nor the non-linear dynamic of the drag and thruster.  


