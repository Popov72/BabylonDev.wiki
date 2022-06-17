The fluid rendering implementation is based on the classic paper from Simon Green: [Screen Space Fluid
Rendering for Games](https://developer.download.nvidia.com/presentations/2010/gdc/Direct3D_Effects.pdf).

# Overview

As the title says, it's a screen space technic, meaning in Babylon.js a number of 2D post processes applied after the 3D scene has been rendered into a 2D texture.

The inputs are simply a list of 3D coordinates representing the particles. Those particles can be generated from any source: a regular particle system (`ParticleSystem` / `ParticleSystemGPU` in Babylon.js), a real fluid simulation (subject for another doc page) or even custom user code. As long as you are able to produce a list of 3D coordinates, you can use the fluid renderer to display them as a fluid.

## Depth Rendering

The first step is to render each particle as a sphere in a depth buffer. Strictly speaking, a 3D sphere can project to an ellipse in a 2D perspective projection, but in practice sticking with spheres work fine and is lighter/easier on computation.

![image](https://user-images.githubusercontent.com/4152247/174349783-656973e1-9ae2-4887-9d8d-718c5d8c35a5.png)

Here's a diffuse rendering to better see the particles:

![image](https://user-images.githubusercontent.com/4152247/174350337-ebdcb42c-f27c-4c58-9a35-95fcfb466a2e.png)

