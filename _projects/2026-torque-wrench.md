---
layout: project
title: Torque Wrench
description: Materials analysis MAE 3270
technologies: [None]
image: [/assets/images/deflections.png]
---


# 1. Baseline Design
## 1.1 Results
1. Hand calculations were performed using a MATLAB script. The following results were calculated:

deflection = 0.421 in
stress = 35.56 ksi
safety against yield = 10.41
safety against fracture = 1.19
safety against fatigue = 4.22

2. When performing ANSYS, the following values were calculated:

deflection = 0.467 in
stress = 96.16 ksi

![Torque wrench: baseline design showing deflection]({{"/assets/images/baseline_deflection.png" | relative_url}})

## 1.2 Questions
1. The FEM stress is 170.4% greater than that of the hand calculated stress. This is because the FEM is taking into account that there is a singularity where the lever joins with the tip of the wrench since there is no fillet. If we were to keep refining the mesh, this singularity would increase.

2. The FEM displacement is 10.9% greater than the hand calculated displacement. The stress being distributed in the shear directions likely helps the beam bend a bit more than estimated.

# 2. Aluminum Design

# 2.1 Results
1. 
![CAD with dimensions]({{"/assets/images/CAD_labelled.png" | relative_url}})

2. I am using Aluminum 7055, T7751. It is more flexible than steel while still being stronger than most other relatively cheap materials. It has the following parameters:

Young's Modulus = 10,000 ksi
Poisson's Ratio = 0.33
Ultimate Strength = 88.1 ksi
Fracture Toughness = 27.5 ksi*in^.5
Fatigue Strength = 50 ksi

3. In the following model, The part in yellow/green is where a displacement of 0 was applied, and the part in red is where a force of 600lbf*in/20in = 30lbf is applied.
![Loaded ANSYS diagram]({{"/assets/images/loads.png" | relative_url}})

4. 
![Stress contour plot w/ maximum stress]({{"/assets/images/stress-contours.png" | relative_url}})

Since the maximum stress was occuring along a single line in the mesh, likely because of meshing issues, I also investigated the point on the fillet where I would expect to see the maximum stress.

![Stress contour plot w/ real maximum stress]({{"/assets/images/calm-stress.png" | relative_url}})

5. The FEM puts the maximum normal stress along the back of the tip of the wrench at 63.35ksi. After talking to TAs, I will do analysis investigating the maximum normal stress at the fillet, which is 31.17ksi. The deflection at the load is 1.33in.

6. 
Weight: 0.703lb
Cost: $1.96
The aluminum is recyclable, has excellent corrosion resistance and average machinability.

# 2.2 Questions
1. It's important to know if it releases any toxic particles since people will be around it a lot. I would want to know the carbon footprint of the wrench, and since someone will be holding it, it should be in a comfortable shape to hold.

2. I would need to know how aluminum and any paint coatings on it breaks down, how torque wrenches are manufactured and shaped, and how to investigate stress in more complicated shapes.

3. To gather more knowledge, I'd first ask people within the lab. If they don't have the answers, I'm sure there are textbooks with the information out there.

4. Lifelong learning is essential -- especially in an engineering discipline -- because information is constantly updating. Furthermore, different projects require different information, so to branch out, there will almost certainly be new skills that need to be developed. To foster lifelong learning, I will have goals on skills I want to learn and choose projects that align with those goals.