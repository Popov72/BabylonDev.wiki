The link to the demo is: https://popov72.github.io/FluidRendering/dist/index.html

The demo itself is comprised of several sub-demos:

![image](https://user-images.githubusercontent.com/4152247/178147456-9557e7de-313a-45d5-a463-d7ff9ba8a3d7.png)

# Particle system

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoParticleSystem.ts

It shows how a standard particle system can be rendered as a fluid by simply setting `particleSystem.renderAsFluid = true`.

| Particle system | Same particle system rendered as fluid |
|-----------------|-----------------------------------|
|![image](https://user-images.githubusercontent.com/4152247/178147736-b91a4430-e8a8-4e32-96a6-28fbba721ca1.png)|![image](https://user-images.githubusercontent.com/4152247/178147701-c863445f-2002-4b12-9190-98cd2d61ea1c.png)|

If using the **Generate diffuse texture** setting:

![image](https://user-images.githubusercontent.com/4152247/178147857-9a461e19-60fc-4677-a572-d48f46f59a3e.png)

With the generated diffuse texture being:

![image](https://user-images.githubusercontent.com/4152247/178147869-fc8caa7f-1a22-49f9-819b-880565d7fd70.png)

# Particle custom shape

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoParticleCustomShape.ts

This demo is showing how to use `fluidRenderer.addVertexBuffer()` to render the famous Dude as a list of particles and to make the particles fall apart using a simple simulation (NOT a fluid simulation!).

The particles are generated thanks to the `PointsCloudSystem` class, which is also able to generate vertex colors, so the **Generate diffuse texture** is enabled by default in this demo.

Starting position:

![image](https://user-images.githubusercontent.com/4152247/178148348-547895da-5a15-48a5-b68a-582ae93c1fff.png)

Frame near the end of the demo:

![image](https://user-images.githubusercontent.com/4152247/178148286-85d20edb-5cfa-4ea6-aee5-0c2a481f5b18.png)

# Precomputed particles - rendering only

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoPrecomputeRendering.ts

This demo displays a precomputed animation of around 80000 particles. The precomputed particle positions are coming from https://github.com/ttnghia/RealTimeFluidRendering/releases/tag/Datasets (**SphereDropGround** dataset).

![image](https://user-images.githubusercontent.com/4152247/178148512-07f8384e-010c-4b95-a182-cc6908ce5c83.png)

