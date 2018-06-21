## TileViewer.cpp
Main entry point for the program, initializes panorama list, parses flags, etc.

## STViewer.cpp
ST scaling version of the program.

## STViewerCallbacks.h
Header-only file for GL callbacks (required as member functions are not tolerated by the GLUT API)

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

## SafeQueue.cpp
Simple thread-safe templated queue for safely passing data between threads

## InternetDownload.cpp
Class used to download files through arbitrary URIs

## Shader.cpp
Wrapper class used to keep Shader loading, compiling, linking, etc neatly organized.

## Shared.h
Misc shared defines

## KinectControl.cpp
Simple Kinect implementation for Panorama GUI control

## RemoteClient.cpp
Simple socket interface for talking to a webserver, allowing for remote selection of panoramas from say, a phone