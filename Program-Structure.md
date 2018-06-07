## TileViewer.cpp
Main entry point for the program, initializes panorama list, parses flags, etc.

## STViewer.cpp
ST scaling version of the program.  Called on by TileViewer.cpp, and performs all the OpenGL draw calls and etc.

## CubePoints.cpp
Class used to generate a field of vertex points for the Geometry shader to draw quads from

Also used to update quad groups depth levels, and individual quad depth levels

Rebinding our VBO data also takes place in this class

## Camera.cpp
Handle camera-related functions like drawing placing and drawing viewports, updating ModelView matricies, updating FOV, etc

## Controls.cpp
Control things

## ImageHandler.cpp
Deal with images.  Loading them in, decompressing them, initializing the texture atlases, putting decompressed images into said atlases, etc.

## ImageQueue.cpp
Thread safe (though not robustly-so) queue for passing pointers to decompressed image data through to the main thread, which holds the OpenGL context and so must be the one to actually make the calls to load in texture data to the GPU.

This is done so we can move all the slow image loading and decompression calls to background threads without interrupting display calls.

## InternetDownload.cpp
Class used to download files through arbitrary URIs

## ShaderHelper.cpp
Wrapper class used to keep Shader loading, compiling, linking, etc neatly organized.