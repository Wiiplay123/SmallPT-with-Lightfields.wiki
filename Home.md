Welcome to the SmallPT-with-Lightfields wiki!

This is mainly focused on making a renderer/viewer for the Portable Raymap format. (I'm calling it that because it's based on Portable Bitmap format, and Raymap sounds cool!)

The PRM format is made to store ray position, direction, and color without the large file size involved in storing ray positions and directions. This is done by predicting the ray positions and directions by ordering the rays by position and direction. Backwards rendering will make this easier, by emitting rays from the exact positions and directions required for this.

The Portable Raymap format works like this:

Line 1 is the magic number (R1), this is different from P1-P6 because it's R instead of P.
Line 2 is the multiplier, which is both the square root of the amount of ray-intersect points per face of the cube and the square root of the amount of rays intersecting each point.

The rest of the file is color data in groups of 3 numbers. The position and direction of the rays is predictable through the multiplier number and the index of the color data. For instance, if the multiplier is 2 (not enough for a real image but this is an example), then the color data of 255 255 255 0 0 0 255 255 255 0 0 0 255 255 255 0 0 0 will put white at the top left front of the cube pointing in the first direction that point casts rays in. 0 0 0 will still be in that first point, but at the next direction that point casts rays in.

However, on the fifth set of 3 numbers (a vector), it will move to the next point. This fifth set is 255 255 255, so the second point's first ray cast will be white.

Through this method, there is no need to include the position or direction information of rays in the Portable Raymap file, as the position and direction can be predicted by the "index" of each vector of color data.

This will dramatically reduce the file size of a lightfield by making a predictable shape with predictable positions and directions for rays.