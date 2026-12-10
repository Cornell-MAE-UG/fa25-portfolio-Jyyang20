---
layout: project
title: Beam-Style Torque Wrench Design
description: Mechanical Design, Material Selection, and Finite Element Analysis
technologies: [SolidWorks, ANSYS, MATLAB, Mechanics of Materials]
image: /assets/images/torque-wrench-cad.jpg
---

## Project Overview

For our Mechanics of Materials course, we were tasked with analyzing and improving the design of a beam-style torque wrench. The objective of this project was to increase the sensitivity of the wrench while considering the effects of yielding, fracture, and fatigue.

Throughout this project, we utilized analytical calculations, MATLAB, SolidWorks, and ANSYS to understand how geometry and material selection impact the mechanical performance of the wrench.

## Baseline Design

To begin the project, we analyzed the baseline torque wrench, which utilized M42 steel and had a 16-inch load arm.

Using the rated torque of 600 in-lbf, we calculated the applied force, maximum normal stress, and deflection by modeling the wrench as a cantilever beam.

| Parameter | Value |
| --- | --- |
| Material | M42 Steel |
| Load Arm | 16 in |
| Handle Width | 0.45 in |
| Handle Thickness | 0.50 in |
| Applied Force | 37.5 lbf |
| Maximum Nominal Normal Stress | 35.56 ksi |
| Load Point Deflection | 0.421 in |

Through finite element analysis in ANSYS, we found a maximum principal stress of 37.51 ksi, which was approximately 5.5% higher than our analytical calculations.

This difference can be attributed to the changes in geometry and localized stress concentrations near the transition between the handle and drive, which were not accounted for in our analytical calculations.

## Improved Design

### Geometry

![Improved torque wrench CAD]({{ "/assets/images/torque-wrench-cad.jpg" | relative_url }}){: .inline-image-r style="width: 300px"}

One of the primary objectives of the improved design was to achieve a deflection of at least 1 inch under the rated torque.

By looking at the relationship between bending stress, deflection, and beam geometry, we found that we could increase the sensitivity of the wrench by increasing the length of the handle without increasing the nominal bending stress under the same applied torque.

We increased the length of the handle from 16 to 25 inches while maintaining the same rectangular cross section of 0.45 by 0.50 inches.

We also incorporated fillets throughout the geometry to reduce stress concentrations near the transition between the handle and drive.

### Material Selection

For the improved design, we selected AISI 4340 steel tempered at 540°C.

When selecting the material, we considered its Young's modulus, yield strength, fracture toughness, fatigue strength, density, and cost.

| Material Property | Value |
| --- | --- |
| Young's Modulus | 30.9 Mpsi |
| Poisson's Ratio | 0.29 |
| Yield Strength | 140 ksi |
| Fracture Toughness | 33.7 ksi√in |
| Fatigue Strength at 100,000 Cycles | 75 ksi |
| Density | 0.285 lb/in³ |

Utilizing MATLAB, we evaluated the different failure mechanisms of the wrench alongside its deflection to determine whether the selected geometry and material met our design requirements.

## Finite Element Analysis

### Loading and Boundary Conditions

![Torque wrench loading conditions]({{ "/assets/images/torque-wrench-loading.jpg" | relative_url }})

To simulate the loading conditions of the improved wrench, we applied a transverse force of 24 lbf at the end of the 25-inch handle, representing the rated torque of 600 in-lbf.

The upper 0.40 inches of the square drive were constrained using a fixed support, and the geometry was meshed using 3,376 quadratic tetrahedral elements in ANSYS Static Structural.

### Stress Analysis

![Maximum principal stress]({{ "/assets/images/torque-wrench-stress.jpg" | relative_url }})

Through FEA, we found a maximum principal stress of 48.22 ksi near the transition between the handle and head and a maximum von Mises stress of 62.98 ksi near the base of the drive.

When looking at the longitudinal normal stress along the handle near the transition, we found a stress of 35.01 ksi, which was within approximately 1.5% of our analytical calculations.

This allowed us to see how closely our analytical calculations represented the stresses along the handle while also understanding the impact of localized stress concentrations throughout the geometry.

### Deflection Analysis

![Directional deformation]({{ "/assets/images/torque-wrench-deflection.jpg" | relative_url }})

From our analytical calculations, we predicted a deflection of 1.065 inches at the end of the handle.

Through FEA, we found a deflection of 1.121 inches, exceeding our design requirement of 1 inch and differing from our analytical calculations by approximately 5.2%.

The improved design increased the predicted deflection under the same applied torque from 0.421 inches in the baseline analytical model to 1.121 inches in the improved FEA model.

### Failure Analysis

Alongside our stress and deflection calculations, we evaluated the wrench under three different failure mechanisms: yielding, fracture, and fatigue.

| Failure Mechanism | Analytical FOS | FEA-Based FOS | Required FOS |
| --- | --- | --- | --- |
| Yielding | 3.94 | 2.22 | 2.00 |
| Fracture | 2.39 | 1.76 | 2.00 |
| Fatigue | 2.11 | 1.19 | 1.50 |

Although our analytical calculations met all three safety factor requirements, the localized stresses found through FEA showed that further design iterations would be necessary to meet the fracture and fatigue requirements.

Moving forward, I would look into further optimizing the fillets and geometry near the transition between the handle and drive to reduce these stress concentrations.

## Final Design Results

| Parameter | Improved Design |
| --- | --- |
| Material | AISI 4340 Steel |
| Load Arm | 25 in |
| Rated Torque | 600 in-lbf |
| Applied Force | 24 lbf |
| Maximum Principal Stress | 48.22 ksi |
| Maximum von Mises Stress | 62.98 ksi |
| Load Point Deflection | 1.121 in |
| Torque Sensitivity | 0.001869 in/(in-lbf) |
| Estimated Weight | 1.68 lb |
| Estimated Raw Material Cost | $1.49 |

## Reflection

### Manufacturing and Commercial Considerations

Before manufacturing and selling the wrench, I would look further into the manufacturability of the design, including the availability of the material, machining costs, and heat treatment processes.
From a consumer standpoint, I would also consider the ergonomics of the wrench, its ease of use, corrosion resistance, and how the wrench would perform under loading conditions exceeding its rated torque.

### Further Design and Manufacturing Knowledge

I would need to develop a better understanding of the manufacturing processes required to achieve the geometry and material properties of the wrench.
Alongside the raw material cost, I would need to consider the cost of machining, tooling, heat treatment, and quality control. I would also need to understand how to properly test and calibrate the wrench to ensure its accuracy and reliability.

### Resources and Technical Development

I would reach out to engineers and machinists with more experience in material selection and manufacturing to better understand the feasibility of our design.
I would also look into existing torque wrench designs, industry standards, and material specifications. From there, I would develop and physically test a prototype to understand how closely our analytical and FEA results represent the actual performance of the wrench.

### Lifelong Learning

As a mechanical engineer, there are always going to be areas of engineering that I have less experience in.
I think it is important to continuously take on projects outside of my current knowledge and develop an understanding of the first principles behind them.
I would practice this by taking on new technical challenges, learning from engineers with more experience, and applying what I learn from previous projects to future design decisions.
