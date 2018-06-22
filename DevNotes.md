### Steve Cutchin

curl is a file downloader.
need a JSON parser to simply reading parsing the structure of the JSON file.
experimenting with jsonlib


***


### Michael Burke

Explanation on CubePoints calculations:
* In the constructor, the parameter `maxResDepth` is the power of 2 for how many tiles in a single face, across a single axis to generate.  EX: `maxResDepth = 3` means 2^3 = 8 tiles for any given face on a single axis.
* `m_faceDimensions` is a variable to store the result of the above calculation
* `m_faceQuads` is the total number of tiles per face that will exist (`m_faceDimensions` squared)
* `m_positions` is a float vector that holds every data point for every quad for the entire cube
* `m_perRow` is the number of data points for one axis of one face
* `m_TILESTEP` is the unit distance between center points of any two adjacent tiles.  Currently hardcoded to calculate distances clamped to a scale of 0.0 to 1.0.  This can be modified by changing the 1.0f in `m_TILESTEP = (1.0f / (float)m_faceDimensions)`
* `m_TILEWIDTH` is the unit distance to the edge of a quad from its center point
* `m_faceDistance` is the unit distance of how far from the origin (0,0,0) to place faces
* `m_NumVertices` is how many quad center points to pass into our Vertex Shader when drawing (rest of the points are generated in Geometry Shader)


In CubePoints::QuadSetDepth :
* Certain faces will have rows or columns inverted due to some screwy ST coordinate calculations, and needing to rotate textures the correct way
* `quadToChange` is the starting index position in `m_positions` of the quad we want to update
* `numQuadsToChange` determines if we want to upgrade a group of quads (say, from Depth 1 to Depth 2) or just a lone quad (being set to maximal depth).  Returned int is by axis, so total number is numQuadsToChange^2
* `depthQuadRow` returns the Texture Row based on depth (EX: Depth 0 -> 1 on Quad (3,4) would return 1, which is the appropriate texture row)
* `depthQuadCol` does the same as above but for column position
* `startRow` gives us the correct offset for which row the group of quads to be updated should start on (Bottom-most row)
* `startCol` same but for column (Left-most column)


_TODO:_ Actually detail why these bitwise operations op the wise bits they do

Geometry Shader:
* `int wl = (0x01 << (3 - vin[0].vDepth))` calculates the denominator for our ST scaling ratio (1,2,4, or 8)
* `float segl = 1.0 / (wl * 1.0)` gives us our ST scaling ratio
* `int idx = ((vin[0].vFace + 4) % 6) / 2` calculates, for any given face, which of xyz should be set to 0 for generating the four corners of a quad (which plane should the quad lay on)
* `int flip = (vin[0].vFace >> 2) ^ (vin[0].vFace & 1)` determines if the quads along this face will have an additional ST coordinate flipped on its axis.  Faces (0 indexed) 1, 3, and 4 have an additional flip.  
* `int n =  ((( (vin[0].vFace&2) | (vin[0].vFace&4)) >> vin[0].vFace-2) << 1) * flip` determines the index of the vector that needs to be flipped.  Face 1 (back face) flips along the X axis (index 0), Faces 3/4 flip along Z axis (index 2)

Inside getST:
* `pos = (pos + vec4(0.5, 0.5, 0.5, 1.0)) * segl` Minimum and maximum unit positions of points at -0.5 and 0.5 respectively, this shifts them into OpenGL texture coordinates 0.0 - 1.0 and then multiplies by the ST scaling ratio.  If we change the unit distance used in CubePoints, this will need to be modified.
* `pos[n] = (((segl * 1.0) - pos[n])*flip) + ((flip^1) * pos[n])` if `flip` was calculated to be not 0, this will wrap the given ST coordinate around its axis.  Otherwise, the value will remain unchanged.
* `pos[1] = (segl * 1.0) - pos[1]` Only top and bottom faces don't use Y coordinates for ST, so default to flipping it for all faces
* `pos[idx] = pos[2]` shift Z value to idx position per face (Gives us XY for Front/Back, ZY for Left/Right, and XZ for Top/Bottom, which aligns with the plane they rest on)