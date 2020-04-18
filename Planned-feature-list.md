
* Interactive pasteboard - Racket Graphical Interface Toolkit
* 2d drawing commands
    * Create vectors
        * Create Rectangle
        * Create Circle
        * Create Ellipse
        * Create Polygon
        * Create Star
        * Draw Polyline
        * Create tangent lines
        * Create Arc
        * Draw Curve
        * Create Text
        * Convert text to curves
        * Text on Curve
    * Transform objects
        * Translate
        * Scale
        * Rotate
        * Reflect
        * Align
* Rulers
* Guidelines
* Snapping
* Tool database
* Toolpath commands - Within this category, drilling and fluting essentially reduce to the problem of converting our vector representation into a series of g-code commands; they present no technical problem in themselves. Profile, pocket, and inlay toolpaths require the computation of offset polygons. Inlay toolpaths have the additional requirement that we convert all angles greater than 180 degrees into arcs with radius equal to the tool radius, but this is a minor technical problem compared to computing offset polygons. To compute arbitrary offset polygons of a given polygon, we might compute the straight skeleton of the given polygon, a la CGAL. Typical implementations of algorithms that compute the straight skeleton of a given polygon depend on a doubly linked list of the polygon's vertices. This is an imperative datatype, and using it in Racket would be bad form. We should use an alternative datatype in the functional tradition; a zipper. So, given a polygon represented as a zipper of vertices, we must compute the straight skeleton of the given polygon. The most legible explanation of a straight skeleton algorithm implementation that I've seen is [Felkel and Obdrzalek's 'Straight Skeleton Implementation.'](http://www.dma.fi.upm.es/personal/mabellanas/tfcs/skeleton/html/documentacion/Straight%20Skeletons%20Implementation.pdf) Additionally, MetaPict has procedures and structures for creating and modifying vectors and computing curve intersections, key components of a straight skeleton algorithm implementation.
    * Drilling toolpath
    * Fluting toolpath
    * Profile toolpath
    * Pocketing toolpath
    * Inlay toolpath
* Input and output
    * Supported file formats
        * SVG
        * EPS
        * DXF
        * AI
        * PDF
    * Post processors and TAP file output
*3d preview - Obviously, Pict3D. Perhaps, Text and Paths for Pict3D. Technical insight: representing the material as a heightmap allows us to simulate the effects of a toolpath as painting with a circular grayscale brush that only paints pixels lighter than the brush at each point, which encodes our intuition that a tool only removes material, and never adds it. A typical end mill would be represented by a solid color circle with radius equal to the tool radius, the color of which would transition from light to dark as the z-coordinate is adjusted. A ball-nose end mill would be represented by a grayscale radial gradient in the circle, once more with radius equal to the tool radius.