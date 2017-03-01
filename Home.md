Welcome to the GerberParser wiki!

GerberParser is a C++ library that parses Gerber files and Drill files used in PCB production.

The original motivation for this project is to provide a means of producing DXF files suitable for laser cutting solder paste stencils. But the code has been written in such a way that it can be easily re-used for other similar tasks.

## GerberParser class

This class represents a parsed gerber file. It exposes methods to parse and then render a gerber file.

A very simple application may look like this:


    // pszText the text of the gerber file code to read this is omitted.
    const char* pszText;
    // pszDXFfile the path of a dxf output file, code to populate this is also omitted.
    const char* pszDXFfile;

    CGerberParser parser;
    parser.Parse(pszText);
    CGerberRenderDXF render;
    render.Open(pszDXFOutput);
    parser.Render(&render, 0.0);

The Parse method parses the gerber into an ordered set of commands, together with supporting apertures, macros and states.


This initial version only supports rectangular apertures, but is designed such that including further aperture types is straightforward. 

#TODO

1 Option to output polygons as LWPolyline records

2 Finish coding aperature types and testing

3 Interpolations other than straight

4 Implement regions

5 Implement multisegment interpolation

6 Implement aperture blocks

7 Implement mirror, rotate and scale

8 Implement Step and repeat

