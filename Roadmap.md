This is the project roadmap.

Tasks to do the next time
* Set up coordinates for the OpenGL view.
* Compute the set of OSM primitives to be rendered
* * Find out which OSM primitives moved into the view and which moved out of the view
* Construct the geometry for each primitive according to the style definition (most of the work).
* Render all geometries.
* * This should support displacement and textures.

Managing the geometries is done by grouping the geometries by Z-Layer and texture, then subdividing those groups if as soon as there are too many elements. We then use one VBO for each of the groups. The geometry is written to that VBO and then used to render those elements.

Generating the geometries is the hardest part. Some things might be ported from GLG2D.