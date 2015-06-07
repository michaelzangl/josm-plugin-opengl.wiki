On this page, I will be publishing regular Reports on the current status of the project.

# OpenGL panel included in map view.

I began creating the plugin. Currently, it's main task is to allow the user to switch to an OpenGL view instead of the normal map view (and switch back).

One main challenge to allow this was to pack the JOGL libraries with the plugin. The default packing of JOSM plugins does not work with JOGL, since libraries are just added to the main jar and all the native libraries would get mixed up in the process. JOGL expects all of it's jar files to be in a single directory, so i wrote a simple unpack script that unpacks the libraries from the plugin file into the plugin data directory. This has the disadvantage that we need twice the disk space, but it does not need any changes or hacks for JOGL and it should work on all platforms JOGL supports.

When activated, the plugin adds a new button to the toolbar that switches to the OpenGL view. That view currently only displays a white triangle.