# Tree-Scene

## Project Overview
This project is an interactive 3D natural environment developed as part of the CS360 Computer Graphics Lab course at the College of Computer and Information Sciences (CCIS), Princess Nourah bint Abdulrahman University (PNU). It demonstrates the fundamental concepts of hierarchical modeling, depth testing, lighting mechanics, and real-time animation using OpenGL and the GLUT library.

## Key Features & Technical Implementation

### Hierarchical 3D Primitive Modeling
The structural assets of the environment are built using native geometric primitives:  

Tree Structure: The trunk and side branches are shaped using scaled and rotated glutSolidCube primitives. The organic leaf canopy is created using multi-layered, overlapping glutSolidSphere structures.  
Environment Details: Features a wide terrain ground generated via GL_QUADS, compound "fluffy" clouds, apples, an individual high-precision sphere for the sun, and non-uniformly scaled spheres (glScalef) to represent flattened river rocks around the base of the tree.

### Depth and Lighting Configuration
Spatial Depth: Enabled GL_DEPTH_TEST to ensure appropriate 3D spatial sorting and to prevent farther objects from bleeding through closer geometries.  
Illumination: Configured a custom positional light source using GL_LIGHT0 to add depth, shadows, and physical volume to the models.  
Material Rendering: Integrated GL_COLOR_MATERIAL so object surface color choices interact organically with the active lighting system.

### Animation & Real-Time Interactions
Cloud Drift: A continuous horizontal path animation that mirrors directions automatically when encountering predefined boundary limits.  
Gravity Simulation: A vertical falling animation applied to the apples to mimic physical gravity.  
Keyboard Inputs:
Pressing F triggers the apple's falling animation sequence.  
Pressing Space clears the current runtime offsets and resets the scene to its default parameters.

### Output
<img width="365" height="287" alt="image" src="https://github.com/user-attachments/assets/fdbdbc72-208d-450a-ab5a-3d226fba0215" />

