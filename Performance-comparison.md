One of the main goals of this project is to improve the render times.

# Performance Tests
The GeometryGenerationPerformanceTest runs several scenarios through the OpenGL and Java2D renderer. It also generates a reference image for both results.

The frame limit is disabled for those tests. Normally, the OpenGL renderer limits the number of primitives generated per frame to increase the response time to the first draw.

## Drawing 100,000 nodes as triangles.
We draw 100,000 random test nodes as a triangle each. This tests how good the new algorithm handles simple, small geometries. Tested using 4 OpenGL threads and without asynchronous generation (between drawing the two frames).

|| Java2D | OpenGL
---|---|---
first draw | 1778ms | 479ms
second draw | 1696ms | 97ms

The draw time for the first frame was reduced to 27%, the time for the second frame to 6%. Especially the improved drawing time for subsequent frames makes JOSM much more usable.

## Drawing 100,000 nodes as octagons with border.
This is a more challenging example for OpenGL, since all octagons need to be converted to triangles before drawing them.

|| Java2D | OpenGL
---|---|---
first draw | 6141ms | 1452ms
second draw | 5210ms | 175ms

Time for the second draw was reduced to 3,3% (factor: 30)

## Drawing 10,000 octagons with different colors (20 draws per node)

|| Java2D | OpenGL
---|---|---
first draw | 3250ms | 990ms
second draw | 3041ms | 33ms

# Real life performance data
It is difficult to compare the real performance, since OpenGL has a different drawing strategy (paint as soon as possible, even if parts are missing) than Java2D (repaint everything). When running josm, we can still measure some times that relate to how responsive the map view feels for the user.

## A field scene

Tested was a field scene with several ways, a few labels and some landuse areas.

|| Java2D | OpenGL
---|---|---
first data on screen | 104ms | 315ms
first full draw | 104ms | 315ms
move map view a bit | 42ms | 6ms
hover one line | 49ms | 21ms
select one line | 50ms | 20ms
select everything | 101ms | (65 + 55 + 86)ms = 206ms

# An urban area
An urban area with lots of buildings, some streets.
