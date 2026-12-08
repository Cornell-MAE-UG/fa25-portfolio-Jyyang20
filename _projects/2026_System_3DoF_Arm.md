---
layout: project
title: "3-DoF Robotic Arm"
description: "Modeling and simulation of the open-loop response of a flexible robotic arm under varying payloads."
technologies: [MATLAB, System Dynamics, Mechanical Vibrations, Transfer Functions, Robotics]
image: /assets/images/three-link-response.png
---

## Project Overview

For our System Dynamics course (MAE 3260) at Cornell, we were tasked with exploring a system of interest and applying the concepts we learned throughout the semester. Our group chose to analyze a 3-DoF robotic arm, specifically looking at its system modeling, open-loop response, and active control.

For my portion of the project, I modeled and simulated the open-loop response of a flexible robotic arm. I was particularly interested in how varying payloads would influence the dynamic characteristics and elastic deformation of the system.

I approached this by first modeling a single flexible link before expanding the model to a full three-link robotic arm.

## System Modeling

To account for the structural flexibility of the robotic arm, each link was modeled as a beam with its first bending mode considered. This allowed me to look at both the rigid body rotation and elastic deformation of each link.

The following parameters were utilized throughout the analysis.

| Parameter | Link 1 | Link 2 | Link 3 |
| --- | --- | --- | --- |
| Length (m) | 0.15 | 0.13 | 0.10 |
| Mass (kg) | 0.25 | 0.20 | 0.12 |
| Joint Damping (N·m·s/rad) | 0.05 | 0.035 | 0.02 |
| Flexural Rigidity (N·m²) | 5 | 5 | 5 |
| Elastic Damping Parameter | 0.02 | 0.02 | 0.02 |

The structural properties of each link were kept constant throughout the simulations so that I could specifically look at the effects of payload variation on the system response.

## Single-Link Flexible Arm

To begin the analysis, I modeled a single flexible link with one motor applying an input torque at the joint. The motion of the system was separated into two components: rigid body rotation at the joint and elastic deformation at the tip of the beam.

Utilizing the cantilever beam deflection equation, I determined the equivalent bending stiffness of the link. I then developed a coupled second-order equation of motion consisting of the mass, damping, and stiffness matrices of the system.

By taking the Laplace transform of the governing equations, I was able to determine a transfer function relating the motor input torque to the elastic tip deformation.

### Open-Loop System Response

![Single-link open-loop response]({{ "/assets/images/single-link-response.png" | relative_url }})

A step torque of 0.001 Nm was applied to the motor, and the elastic tip deformation was evaluated over two seconds. A sinusoidal torque input was also considered to analyze the frequency response of the system through Bode plots.

| Payload | Elastic Frequency | Peak Deflection |
| --- | --- | --- |
| 0.05 kg | 188.40 Hz | 1.71 µm |
| 0.15 kg | 170.76 Hz | 1.77 µm |
| 0.25 kg | 164.89 Hz | 1.77 µm |

From the results, increasing the payload decreased the elastic frequency of the system by approximately 12.5%, while causing a slight increase in peak elastic deflection.

This demonstrated how the dynamic characteristics of the arm could change even when its geometry and structural stiffness remained unchanged.

## 3-DoF Flexible Robotic Arm

Following the analysis of the single-link system, I expanded the model to include three rotational and three elastic deformation coordinates.

Utilizing the same governing equations and MATLAB, I was able to account for the coupling between the motion of each link. The robotic arm was modeled around an initial holding configuration of -60, 30, and 30 degrees at its respective joints.

Similar to the single-link system, step torque inputs of 0.001 Nm were applied to each joint individually under three different payload conditions.

### Open-Loop System Response

![Three-link open-loop response]({{ "/assets/images/three-link-response.png" | relative_url }})

The results below demonstrate the response of the flexible robotic arm when a step torque is applied at its first joint.

| Payload | Elastic Frequency | Peak Deflection |
| --- | --- | --- |
| 0.05 kg | 172.86 Hz | 4.18 µm |
| 0.15 kg | 172.36 Hz | 4.04 µm |
| 0.25 kg | 172.04 Hz | 3.97 µm |

Similar to the single-link system, increasing the payload decreased the elastic frequency of the robotic arm. However, unlike the single-link system, the peak elastic deflection decreased as the payload increased under the same applied torque.

This highlighted the differences in dynamic behavior between an isolated flexible link and a coupled multi-link system.

## Takeaways

Through this project, I was able to apply concepts from system dynamics and mechanics of materials to model the dynamic behavior of a flexible robotic arm.

What I found particularly interesting was how the structural properties, payload, and coupling between links influenced the overall response of the system. Starting with a single-link model also allowed me to develop an understanding of the governing dynamics before applying them to a more complex three-link system.

## References

- Subedi, D., Tyapin, I., and Hovland, G. [Dynamic Modeling of Planar Multi-Link Flexible Manipulators](https://www.mdpi.com/2218-6581/10/2/70). Robotics, 2021.

