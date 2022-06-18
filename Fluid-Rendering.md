The fluid rendering implementation is based on the classic paper from Simon Green: [Screen Space Fluid
Rendering for Games](https://developer.download.nvidia.com/presentations/2010/gdc/Direct3D_Effects.pdf). You can refer to this doc for more in-depth information as I won't always give too much details for some of the steps.

![image](https://user-images.githubusercontent.com/4152247/174438836-b7b5949a-b2fe-4297-ba20-d0742f7cd45a.png)

# Overview

As the title says, it's a screen space technic, meaning in Babylon.js a number of 2D post processes applied after the 3D scene has been rendered into a 2D texture.

The inputs are simply a list of 3D coordinates representing the particles. Those particles can be generated from any source: a regular particle system (`ParticleSystem` / `ParticleSystemGPU` in Babylon.js), a real fluid simulation (subject for another doc page) or even custom user code. As long as you are able to produce a list of 3D coordinates, you can use the fluid renderer to display them as a fluid.

## Depth Rendering

The first step is to render each particle as a sphere in a depth buffer. Strictly speaking, a 3D sphere can project to an ellipse in a 2D perspective projection, but in practice sticking with spheres work fine and is lighter/easier on computation.

![image](https://user-images.githubusercontent.com/4152247/174353686-0bdccced-5f9f-43a6-b761-08f5730ee103.png)

Here's a diffuse rendering to better see the particles:

![image](https://user-images.githubusercontent.com/4152247/174350337-ebdcb42c-f27c-4c58-9a35-95fcfb466a2e.png)

The depth must be a linear depth so that the blur post processes work as expected (see next step)! So, the depth texture is created by recording the z coordinate (in view space) of each projected point of the sphere. In the code, the shaders used to generate this texture are [particleDepth.vertex.glsl](https://github.com/Popov72/FluidRendering/blob/main/src/assets/shaders/particleDepth.vertex.glsl) / [particleDepth.fragment.glsl](https://github.com/Popov72/FluidRendering/blob/main/src/assets/shaders/particleDepth.fragment.glsl).

The normals used for the diffuse rendering are computed thanks to the depth and the uv coordinates. The view space depth as well as the uv coordinates are converted to NDC space and these coordinates are transformed to view space by multiplying by the inverse projection matrix. We will describe the computation that converts Z from view space to NDC space a little further in the text as it is a question that comes often in the Babylon.js forums.

## Depth blurring

Blurring the depth is the important step of the technic, that's how you get the "fluidistic" look in the final rendering:

|Without blurring|With blurring|
|----------------|-------------|
|![image](https://user-images.githubusercontent.com/4152247/174353686-0bdccced-5f9f-43a6-b761-08f5730ee103.png)|![image](https://user-images.githubusercontent.com/4152247/174352468-af7b726f-7254-45b7-bc5c-af2b175ca274.png)|
|![image](https://user-images.githubusercontent.com/4152247/174350337-ebdcb42c-f27c-4c58-9a35-95fcfb466a2e.png)|![image](https://user-images.githubusercontent.com/4152247/174352066-a2139d6e-d1cf-4736-81e0-4bc73670d5bf.png)|

As explained in [1](#ref1)

# References

1. <a name="ref1">[Screen Space Fluid
Rendering for Games](https://developer.download.nvidia.com/presentations/2010/gdc/Direct3D_Effects.pdf) by Simon Green</a>
1. <a name="ref2">[Implementation of the i3D2018 paper "A Narrow-Range Filter for Screen-Space Fluid Rendering"](https://github.com/ttnghia/RealTimeFluidRendering) by Nghia Truong</a>. The bilateral filtering is implemented in [filter-bigaussian.fs.glsl](https://github.com/ttnghia/RealTimeFluidRendering/blob/master/Shaders/filter-bigaussian.fs.glsl)