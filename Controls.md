# Mouse Controls
Right click will open a dialog menu.  Does not seem to work in fullscreen mode across the 5-Panel display for some odd reason.


# Keyboard Controls
| Key | Action |
| --- | --- |
| Arrow Keys | Rotate around panorama |
| wasd | Rotate around panorama |
| WASD | Rotate around panorama _but faster_ |
| n | Next panorama (Also applies inside GUI selection) |
| p | Previous panorama (Also applies inside GUI selection) |
| L | Toggle between Linear or Nearest texture filtering |
| h | Toggle horizontal stereo mode |
| r | Reset camera pitch and FOV |
| R | Reload the current panorama |
| f | Toggle Fullscreen |
| Space | Select Pano in GUI Selection Mode |
| 1 | Render Textures for "Left Eye" **See Note** |
| 2 | Render Textures for "Right Eye" **See Note** |
| 3 | Reload Shader Program |
| 4 | _If in Debug Mode_ Rebind eye VAO |
| F1-F3 | Reload Shader Program |
| F4 | Open GUI Pano Selection Mode |
| F6 | Decrease Camera Stepping (deprecated) |
| F7 | Increase Camera Stepping (deprecated) |
| F8 | Toggle ST Texture Scaling |
| F9 | Take Screenshot (GLUT intercepts normal prntscrn key) |
| PGUP | Zoom Out (Increase FOV) |
| PGDN | Zoom In (Decrease FOV) |
| Mousewheel Up | Zoom In (Decrease FOV) |
| Mousewheel Down | Zoom Out (Decrease FOV) |
| ESC | Exit program |

**Note:** Textures for each eye are stored in particular slots (0-5 left eye, 6-11 right eye).  This toggles between displaying one or the other _for the left eye only_.  The purpose of this is to quickly toggle between two pano sets without going through a loading process, which can distract from detail changes.

To make use of this: Hit 'h' to enable horizontal stereo mode, this will load in textures for the right eye.  Once loaded, hit 'h' again to disable stereo mode, and then use 1/2 to toggle between loaded textures.  This can eventually be tweaked  to allow a comparison mode where any arbitrary panorama can be loaded into the second texture atlas, allowing comparisons of the same eye at different resolutions.