Welcome to the GerberParser wiki!

GerberParser is a C++ library that parses Gerber files and Drill files used in PCB production.

The original motivation for this project is to provide a means of producing DXF files suitable for laser cutting solder paste stencils. But the code has been written in such a way that it can be easily re-used for other similar tasks.

A very simple application to output a gerber to DXF may look like this:

    // pszText the text of the gerber file code to read this is omitted.
    const char* pszText;
    // pszDXFfile the path of a dxf output file, code to populate this is also omitted.
    const char* pszDXFfile;

    CGerberParser parser;
    parser.Parse(pszText);
    CGerberRender* pRender = CGerberRender::Create(OUTPUT_DXF);
    pRender.Open(pszDXFOutput);
    parser.Render(pRender, 0.0);

The Parse method parses the gerber into an ordered set of commands, together with supporting apertures, macros and states.

The Render method outputs the gerber as a DXF file.

## CGerberParser class

This class represents a parsed gerber file. 

### Render methods
Several methods are provided for rendering:

- void Render(CGerberRender* pRender, double deflate);
- void Render(CGerberRender* pRender, CLayer* pLayer, double deflate);
- void Render(CGerberRender* pRender, CLayer* pLayer);
- void RenderParts(CGerberRender* pRender, CLayer* pPartsLayer, double dInflate);

deflate is a distance by which each rendered aperture is reduced. This might be used to compensate for cut thickness.

dInflate is a distance by which each rendered part is increased. This might be used to add a clearance around each part.

These methods also introduce CLayer and indirectly CPart. Gerber files can contain comments output by the generating software, these can be exploited to separate commands into layers (board outline and parts layers). Similarly comments can be used to assign commands to the parts they relate to. 

### CLayer
This class describes layers found within the gerber.
The constructor for CLayer is

    CLayer(const char* pszName, unsigned char nColourIndex, const char* pszRegex);

As the parser processes comments the comment text is compared with pszRegex, when a match is found following commands are assigned to that layer.

CGerberParser provides the AddLayer method to allow layers to be added. 

    void AddLayer(CLayer* pLayer);

CGerberRender also provides methods for layers:

    void AddLayer(CLayer* pLayer);
    CLayer* GetLayer(const char* pszName);
    std::map<std::string, CLayer*>* GetLayers(); 

The following code shows how layers for board outline and pads might be added:

	CLayer* pOutline = new CLayer("Outline", 4, ".*Draw board outline.*");
	pRender->AddLayer(pOutline);
	CLayer* pPads = new CLayer("Pads", 3, ".*Draw Parts.*");
	pRender->AddLayer(pPads);
        parser.AddLayer(pOutline);
        parser.AddLayer(pPads);

The outline regex matches comments like

    G04 ----------------- Draw board outline (positive)* 
    
and the pads regex matches

    G04 ---------------- Draw Parts, Pads, Traces, Vias and Text (positive)*

NOTE that each layer instance is shared between the parser and render classes.

### CParts
This class describes parts from comments in the gerber.
It is assumed that the comment for a part comes before commands for the part, and that it includes the part reference.
CGerberParser exposes

    void SetPartRegex(const char* pszBefore, const char* pszAfter);

This method sets regex for the comment part to be ignored before the part reference and that to be ignored after.

Example
    parser.SetPartRegex(" Draw part ", "");

will match comments like

    G04 Draw part C1*

and will extract the part reference C1

Commands following such comments are assigned to that part.

## CGerberRender classes

A number of rendering classes are derived from CGerberRender. Each of these renders the contents of the gerber to a specific target. The following have been implemented so far:

- CGerberRender
- CGerberRenderDXF

CGerberRender is the base class from which all others should be derived.

### Create static method
The Create method is used to create an appropriate renderer for the required output type.

# CDrillsParser

This class parser Excellon drills files.

Like CGerberParser it has Parse and Render methods:

    void Parse(const char* pszText);

    void Render(CGerberRender* pRender, CLayer* pLayer, double dMinDiameter);

The render methods renders any holes above dMinDiameter using the specified layer.
This is useful say to include mounting holes in any output, so that stencils can be secured to the board.

Currently it only handles drill holes, it does not handle any routing modes.

#Limitations

This initial version only supports rectangular apertures, but is designed such that including further aperture types is straightforward. 

#TODO

1 Option to output polygons as LWPolyline records. I have now attempted this, and LWPolyline records can be seen in InkScape, but these cannot be viewed in Lasercut, even though ones produced in InkScape are viewable. This has now been resolved - LaserCut requires a 0 valued Z coordinate to be written as 0.0 rather than 0.000000

2 Finish coding aperature types and testing

3 Interpolations other than straight

4 Implement regions

5 Implement multisegment interpolation

6 Implement aperture blocks

7 Implement mirror, rotate and scale

8 Implement Step and repeat

#References

Excellon Drill Format
[[[https://web.archive.org/web/20150903024435/http://www.excellon.com/manuals/program.htm]]]

Gerber format specification
[[[https://www.ucamco.com/files/downloads/file/81/the_gerber_file_format_specification.pdf]]]
