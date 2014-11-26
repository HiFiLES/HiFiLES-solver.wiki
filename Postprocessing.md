HiFiLES can output several data formats for postprocessing.

RAW DATA

Raw field data can be written in either Tecplot (*.plt) or Paraview (*.vtu in serial, *.pvtu in parallel) data formats. The choice of Tecplot/Paraview output is determined by the parameter 'write_type' in the input file. In parallel runs outputting Paraview data, the *.pvtu files are header files containing a list of *.vtu files, which are stored in a subdirectory created by the code. Each *.vtu file corresponds to a separate mesh partition. Tecplot data files are also written per-partition but are written directly to the run location rather than a subdirectory.

The displayed mesh consists of the computational mesh with each element subdivided into sub-elements. The number of sub-elements is controlled by the input parameter 'p_res'. For example, in a quad mesh there will be (p_res-1)*(p_res-1) sub-elements. Note that the mesh points do not correspond to the solution points.

DIAGNOSTIC FIELDS

INTEGRAL DIAGNOSTICS

HISTORY FILE

PRESSURE AND FRICTION COEFFICIENTS