# Mesh Generation for HiFiLES

HiFiLES currently supports just 2 mesh formats - the Gambit neutral format (.neu), and the Gmsh format (.msh).  All meshes must follow the specifications laid out in the documentation of each format (see [Gambit specifications](http://web.stanford.edu/class/me469b/handouts/gambit_write.pdf), [Gmsh specifications](http://geuz.org/gmsh/doc/texinfo/gmsh.html#MSH-ASCII-file-format)).  In particular, care must be taken to ensure the proper orientation of each element - i.e. clockwise vs. counter-clockwise ordering of a triangle or quadrilateral.

### Gmsh Tutorial
Gmsh is a freely-available unstructured mesh-generation program available at http://geuz.org/gmsh/.  It is capable of producing 2D and 3D meshes around complex geometries.  The geometry may either be specified within Gmsh, or by importing a neutral CAD file (IGES, STEP, and STL formats available).  One very useful feature of Gmsh is its .geo file, which controls the geometry and mesh via scripting in a simple text file.  Full documentation is available at http://geuz.org/gmsh/doc/texinfo/gmsh.html, but here are a few basic requirements to keep in mind:
