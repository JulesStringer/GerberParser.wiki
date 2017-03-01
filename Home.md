Welcome to the GerberParser wiki!

GerberParser is a C++ library that parses Gerber files and Drill files used in PCB production.

The original motivation for this project is to provide a means of producing DXF files suitable for laser cutting solder paste stencils. But the code has been written in such a way that it can be easily re-used for other similar tasks.

## GerberParser class



This initial version only supports rectangular apertures, but is designed such that including further aperture types is straightforward. 

TODO
1. Option to output polygons as LWPolyline records
2. Finish coding aperature types and testing
3. Interpolations other than straight
4. Implement regions
5. Implement multisegment interpolation
6. Implement aperture blocks
7. Implement mirror, rotate and scale
8. Implement Step and repeat

