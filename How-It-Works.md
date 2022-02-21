# How Shadow Mapping Works

## What Is Shadow Mapping?

Shadow Mapping is a rendering technique which is fast and moderately realistic (but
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

In a depth map, the pixel's value represents how close the nearest thing is.

Here is an example depth map with a cube in the scene:

![](https://github.com/phuang1024/shadowmap/blob/main/docs/depth.jpg)

The dark areas around the cube indicate that they are infinitely far away, which means there is no
object there. The cube brightens near the vertex, indicating that the vertex is closer to the light
than other parts.

## Shadow or not?

![](https://github.com/phuang1024/shadowmap/blob/main/docs/cube.jpg)

In that image, you can see that some faces are in light while others are not.

Let's say we are rendering a pixel that is one of the light faces. Using geometry, we can calculate
the 3D coordinates of the portion of the face the pixel is "seeing", which I will refer to as
"the voxel". With these coordinates, we can also calculate the distance from the voxel to the light,
say 2 meters. We can also calculate the 3D direction from the light to the voxel, and that direction
corresponds to one pixel on the depth map. We look at the corresponding pixel on the depth map, and
see that the value stored is also 2 meters. This means that the light hits something 2 meters away in
the given direction, and everything behind what it hits, that is with a distance more than 2 meters,
falls into the shadow cast by the object the light hits. In our case, we calculated that the closest
object is 2 meters, and our current voxel also happens to be 2 meters away. That means that our voxel
receives light from the lamp, and we update the color accordingly.

Next, if we are rendering a pixel on one of the dark faces, we can repeat the process and obtain the
distance from the light to the voxel, and the value of the corresponding pixel in the depth map. Let's
say we get 3 meters and 1 meter, respectively. This means that the light hits something 1 meter away
in this direction, but our voxel is 3 meters away. This means our voxel falls in the shadow of another
object, so we don't add the light's influence to the voxel.

The process described above is repeated for every light in the scene. One light might illuminate a voxel,
but another might not. We then repeat the whole thing for every pixel in the camera, and we get an image
with shadows.