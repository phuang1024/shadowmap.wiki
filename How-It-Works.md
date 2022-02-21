# How Shadow Mapping Works

## What Is Shadow Mapping?

Shadow Mapping is a rendering technique which is fast and moderately realistic (although
none of those for my code).

We can quickly project a scene onto the camera's view using geometry. However, this projected
scene doesn't have shadows. Raytracing, another rendering technique, solves this problem
by simulating light bouncing around the scene, which will allow the renderer to compute whether
light hits a surface. See Wikipedia for more info.

However, raytracing is slow, because many samples and bounces are needed to remove noise.
Shadow mapping solves this problem by first computing shadows from the lights, and then projecting
the scene to the camera. This is explained in more depth below.

## Depth Maps

First, a depth map is generated for each light. This is an image where each pixel is interpreted
as a length instead of a color. The depth map is calculated in all directions around the light,
unlike a camera. The resulting depth map is a projection of the sphere around the light onto a plane.
You can think of it like flattening the Earth into a map.

Here is an example depth map with a cube in the scene:

![](https://github.com/phuang1024/shadowmap/blob/main/docs/depth.jpg)
