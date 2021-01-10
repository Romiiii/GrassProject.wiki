# 10/01/2021

* The compute shader's seed texture seems to be zero
* The CPU and GPU Perlin Noise should be using the same seed texture
* The GPU should output the seed texture (which is now shown in IMGUI as the third image)
* We should not execute generatePerlinNoise() every frame (only on pushing 'generate')