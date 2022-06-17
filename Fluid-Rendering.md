The fluid rendering implementation is based on the classic paper from Simon Green: [Screen Space Fluid
Rendering for Games](https://developer.download.nvidia.com/presentations/2010/gdc/Direct3D_Effects.pdf).

# Overview

As the title says, it's a screen space technic, meaning in Babylon.js a number of 2D post processes applied after the 3D scene has been rendered in a 2D texture.

The inputs are simply a list of 3D coordinates representing the particles. Those particles can be generated from any source: a regular particle system (`ParticleSystem` / `ParticleSystemGPU` in Babylon.js), a real fluid simulation (subject for another doc page) or even custom user code. As long as you are able to produce a list of 3D coordinates, you can use the fluid renderer to display them as a fluid.

