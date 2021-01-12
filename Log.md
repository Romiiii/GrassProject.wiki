# 10/01/2021

* The compute shader's seed texture seems to be zero
* The CPU and GPU Perlin Noise should be using the same seed texture
* The GPU should output the seed texture (which is now shown in IMGUI as the third image)
* We should not execute generatePerlinNoise() every frame (only on pushing 'generate')

# 11/01/2021

RESULTS !!!!!!!!!!
Res: 512x512
CPU: 48.285 ms
GPU: 0.405 ms

* Investigate why the framerate is so low (It's not GPU Perlin Noise PRESUMABLY)
