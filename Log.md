# 10/01/2021

* The compute shader's seed texture seems to be zero
* The CPU and GPU Perlin Noise should be using the same seed texture
* The GPU should output the seed texture (which is now shown in IMGUI as the third image)
* We should not execute generatePerlinNoise() every frame (only on pushing 'generate')

# 12/01/2021

RESULTS !!!!!!!!!!
Res: 512x512
CPU: 48.285 ms
GPU: 0.405 ms

* Investigate why the framerate is so low (It's not GPU Perlin Noise PRESUMABLY)

# 23/01/2021

* Fixed performance (it was the PerlinCPU being called every frame)
* Uploaded the perlin noise texture to blades.vert
* The grass moves in steps 
* Next time: Figure out why the grass is not moving smoothly, probably has to do with the fact that we aren't treating the perlinNoise as a texture, but as an imageTexture!

# 03/02/2021

* Changed the perlinNoise imageTexture into a Texture, this made the sampling smoother (because the Texture going from 0-1 works better than the imageTexture going from 0-512)
* Maybe it will be helpful to visualize the perlinNoise Texture on the patch for debugging purposes 

# 16/02/2021

* Started implementing the visualization of the perlinNoise texture on the patch for debugging purposes
* Cleaned the code
* Removed warnings